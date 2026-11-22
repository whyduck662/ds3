# DS03 — Hệ thống Mô phỏng Đặt xe Phân tán (Ride-Hailing Microservices)

Hệ thống mô phỏng đặt xe theo kiến trúc **Microservices phân tán** (tương tự Grab/Uber thu nhỏ), triển khai trên **15 Docker containers** với **Database-per-Service** hoàn toàn tách biệt. Dự án giải quyết các bài toán cốt lõi của Hệ thống phân tán: **Saga Orchestration**, **Eventual Consistency**, **Transactional Outbox/Inbox**, **Fencing Token**, **Database Lease**, và **Crash Recovery**.

> **Tài liệu trình bày & chuyên sâu:**
> - Trình chiếu tương tác (mở trực tiếp trên trình duyệt): [docs/presentation.html](docs/presentation.html)
> - Giải phẫu chi tiết code & lý thuyết: [docs/GIAI_THICH_CHI_TIET_DU_AN_DS03.md](docs/GIAI_THICH_CHI_TIET_DU_AN_DS03.md)
> - Hợp đồng API/Event liên dịch vụ: [docs/contracts.md](docs/contracts.md) · OpenAPI: [docs/openapi/identity-gateway-notification.yaml](docs/openapi/identity-gateway-notification.yaml)
> - Báo cáo Word & Tổng hợp kiểm thử: [docs/report.docx](docs/report.docx) · [docs/tong-hop-ket-qua-kiem-thu-ds03.md](docs/tong-hop-ket-qua-kiem-thu-ds03.md)

---

## 1. Thành viên Nhóm & Phân công

| Vai trò | Họ và tên | Mã sinh viên | Phạm vi phụ trách |
| :---: | :--- | :---: | :--- |
| **TV1** | **Tô Thanh Phương** | `B23DCAT242` | `identity-service`, `api-gateway`, `notification-service`, `web-ui`, Docker Compose (`compose.yaml`), tích hợp & kịch bản E2E |
| **TV2** | **Nguyễn Tấn Dũng** | `B23DCVT106` | `trip-service` (Đặt chuyến, Haversine Pricing, **Saga Orchestrator**, Background Reconciler), `payment-service` (Tombstone, Chaos Mode) |
| **TV3** | **Hà Quốc Anh** | `B23DCVT014` | `driver-service` (Atomic Reserve, Heartbeat, Fencing Token, TTL Jobs), `matching-service` (**×2 containers**, Database Lease 15s), Concurrency Tests (`C01`, `C02`) |

---

## 2. Kiến trúc Tổng thể (15 Containers)

Hệ thống chạy bằng **Node.js 24 LTS + TypeScript + Fastify 5**, **PostgreSQL 16** (6 database container độc lập), **RabbitMQ 4.1**, và **React 19 + Vite**. Mọi service giao tiếp qua mạng nội bộ Docker `backend`; chỉ 3 cổng được bind ra `127.0.0.1` là `3000` (`web-ui`), `8080` (`api-gateway`) và `15672` (RabbitMQ UI).

```mermaid
flowchart LR
  UI["web-ui (React :3000)"] -->|HTTP REST + JWT| GW["api-gateway (:8080)"]

  GW -->|/auth, /users| ID["identity-service (:8081)"]
  GW -->|/trips| TR["trip-service (:8083) - Saga + Pricing"]
  GW -->|/drivers| DR["driver-service (:8082)"]
  GW -->|/payments read-only| PAY["payment-service (:8085)"]
  GW -->|/notifications| NOTI["notification-service (:8086)"]

  ID --- ID_DB[("identity-db")]
  TR --- TR_DB[("trip-db")]
  DR --- DR_DB[("driver-db")]
  PAY --- PAY_DB[("payment-db")]
  NOTI --- NOTI_DB[("notification-db")]
  M1 --- M_DB[("matching-db")]
  M2 --- M_DB

  TR <-->|"ride.commands / trip.replies (Outbox + Inbox)"| MQ{{"RabbitMQ 4.1 (:5672 / UI :15672)"}}
  MQ <-->|"payment.commands"| PAY
  MQ <-->|"matching.commands (Competing Consumers)"| M1["matching-service #1 (:8084)"]
  MQ <-->|"matching.commands (Competing Consumers)"| M2["matching-service-2 (:8084)"]
  MQ <-->|"driver.commands / driver.trip-events"| DR
  MQ -->|"notification.events (trip.*)"| NOTI

  M1 -->|"Internal REST: available / reserve / release"| DR
  M2 -->|"Internal REST: available / reserve / release"| DR
  TR -->|"Internal REST: confirm"| DR
```

### Bảng chi tiết các thành phần ([compose.yaml](compose.yaml))

| Thành phần | Port nội bộ | Public Host | Database riêng | Vai trò chính |
| :--- | :---: | :---: | :---: | :--- |
| `web-ui` | `80` (Nginx) | `127.0.0.1:3000` | — | Giao diện React cho Passenger & Driver (polling `2s`, heartbeat `5s`, giữ `Idempotency-Key` khi retry) |
| `api-gateway` | `8080` | `127.0.0.1:8080` | — | Điểm vào duy nhất: verify JWT, RBAC, rate limit, CORS, chặn `/internal/*`, timeout `2000ms`, gắn `X-Correlation-ID` |
| `identity-service` | `8081` | Không | `identity-db` | Đăng ký, đăng nhập (`bcryptjs` cost 12 + dummy hash chống timing attack), cấp JWT (`HS256`, `15m`) |
| `driver-service` | `8082` | Không | `driver-db` | Quản lý trạng thái tài xế (`AVAILABLE`, `RESERVED`, `ON_TRIP`, `OFFLINE`), GPS/heartbeat, Atomic Reserve, Confirm, Release |
| `trip-service` | `8083` | Không | `trip-db` | Tạo chuyến idempotent, tính giá Haversine (`12.000đ + 10.000đ/km`), **Saga Orchestrator** & Background Reconciler (`2s`) |
| `matching-service` **(×2)** | `8084` | Không | `matching-db` | 2 container (`matching-service` & `matching-service-2`) chạy Competing Consumers, giữ DB Lease `15s`, gọi REST reserve |
| `payment-service` | `8085` | Không | `payment-db` | Thanh toán mô phỏng (`AUTHORIZED`, `DECLINED`, `VOIDED`, `CAPTURED`), cơ chế Tombstone & Chaos Mode (`CHAOS_PAYMENT`) |
| `notification-service` | `8086` | Không | `notification-db` | Lắng nghe `trip.*` từ `ride.events`, chống trùng 2 lớp (Inbox + `UNIQUE`), phục vụ `GET /notifications/me` |
| `rabbitmq` | `5672` | `127.0.0.1:15672` | `rabbit-data` | Message Broker (`ride.commands`, `ride.events`, `ride.retry`, `ride.dlq`), retry 3 tầng `1s/5s/15s`, DLQ |

---

## 3. Các Cơ chế Hệ thống Phân tán Cốt lõi

1. **Kiến trúc Lai (Hybrid RESTful + Event-Driven):**
   - **RESTful đồng bộ (HTTP):** Dùng ở biên Client (`api-gateway`, fail-fast timeout `2000ms`, `retriesCount: 0`) và các thao tác cần khóa tài nguyên tức thời (`GET /internal/drivers/available`, `POST /reserve`, `POST /confirm`).
   - **Event-Driven bất đồng bộ (RabbitMQ):** Tách rời thời gian cho luồng Saga dài hạn (`ride.commands`) và phát quảng bá sự kiện miền (`ride.events` topic `trip.*`), giúp hệ thống vẫn hoạt động khi một service downstream tạm ngưng.
2. **Saga Orchestration & Điểm chốt (Pivot Transaction):**
   - `trip-service` điều phối toàn bộ vòng đời chuyến qua CAS (`WHERE status = <expected>`).
   - **Điểm Pivot** là thao tác `POST /trips/:id/start` (`ACCEPTED → IN_PROGRESS`).
   - **Trước Pivot (Backward Recovery):** Khi hủy hoặc hết hạn (`saga_deadline` `90s`), chuyển sang `COMPENSATING`, phát đồng thời `matching.cancel_attempt`, `driver.release`, `payment.void` và chỉ chốt `CANCELLED` khi đủ 3 ACK.
   - **Sau Pivot (Forward Recovery):** Không cho hủy (`409 TOO_LATE_TO_CANCEL`). Nếu lỗi thu tiền khi `payment-service` sập, giữ `COMPLETED` (`CAPTURE_PENDING`) và kiên trì retry `payment.capture` đến khi `PAID`.
3. **Transactional Outbox + Inbox = Effectively-Once Processing:**
   - Nghiệp vụ và message đi kèm được ghi vào bảng `outbox` trong **cùng một SQL transaction** (`startOutboxPoller` quét mỗi `500ms` với `FOR UPDATE SKIP LOCKED`, bật `persistent: true`).
   - Phía consumer chỉ `ACK` (`noAck: false`) **sau khi đã DB `COMMIT`** và chèn `event_id` vào bảng `processed_messages (ON CONFLICT DO NOTHING)`.
4. **Kiểm soát Đồng thời (Concurrency), Fencing Token & Tombstone:**
   - **Khóa tài xế nguyên tử:** `UPDATE drivers SET status = 'RESERVED', ... WHERE id = $3 AND status = 'AVAILABLE'` đảm bảo chỉ tối đa 1 chuyến giành được tài xế.
   - **Chống đặt trùng / double-click:** `SELECT pg_advisory_xact_lock(hashtextextended($1, 0))` theo `passenger_id` + bảng `idempotency_keys` + Partial Unique Index `one_active_trip`.
   - **Fencing Token:** Mỗi lần giữ chỗ tăng `reservation_version + 1` cùng `reservation_id` UUID; `confirm` và `release` phải khớp đúng token (tránh lệnh đến muộn giải phóng nhầm chuyến mới — trả `STALE_RELEASE`).
   - **Tombstone:** Xử lý gói tin đảo thứ tự (`payment.void` đến trước `payment.authorize` chèn `VOIDED`; `matching.cancel_attempt` đến trước `find_driver` chèn `CANCEL_REQUESTED`).
5. **Nhân bản 2 container `matching-service` & Chịu lỗi (Fault Tolerance):**
   - Hai instance cùng chia sẻ `matching-db` (migration khóa bằng `pg_advisory_xact_lock(730301)`), phối hợp qua **Database Lease 15 giây** (`claim_token`, `claimed_until`, `FOR UPDATE SKIP LOCKED`) và lưu trước `candidate_driver_id` + `reservation_id` (`RESERVING`) trước khi gọi HTTP `/reserve`.
   - Lỗi tạm thời trên RabbitMQ đi qua **3 tầng Retry (`1s → 5s → 15s`)** bằng Per-Queue TTL + Dead-Letter Exchange; quá 3 lần hoặc lỗi schema (`PermanentError`/`ZodError`) được chuyển sang `.dlq`.
   - **Distributed Tracing & Bảo mật:** Mọi request và `Envelope` mang `correlationId` & `causationId` (truy vết xuyên container bằng `scripts/logs-by-trip.ps1`); Gateway xác thực JWT, RBAC, Rate Limit (`10/30/120 req/min`), giới hạn body `10 KB`; API `/internal/*` dùng `INTERNAL_TOKEN` kiểm tra bằng `crypto.timingSafeEqual`.

---

## 4. 7 Bất biến Sống còn (Invariants I01–I07)

| Mã | Bất biến (Invariant) | Cơ chế bảo vệ trong Code / SQL |
| :---: | :--- | :--- |
| **I01** | Một tài xế có **tối đa 1** `current_trip_id` / `reservation_id` hợp lệ | `driver-db`: `UPDATE drivers ... WHERE id = $3 AND status = 'AVAILABLE'` |
| **I02** | Không có 2 Trip cùng `ACCEPTED`/`IN_PROGRESS` cho 1 tài xế | `driver-service` `confirm` kiểm tra Fencing Token (`reservation_id`, `reservation_version`) + Trip CAS |
| **I03** | Một hành khách có **tối đa 1** Trip chưa kết thúc (`PAID`/`CANCELLED`) | `trip-db`: `pg_advisory_xact_lock` + Partial Unique Index `one_active_trip` |
| **I04** | Một Payment cho 1 Trip không bị authorize/capture/void lặp | `payment-db`: `trip_id PRIMARY KEY`, `SELECT ... FOR UPDATE`, bảng `processed_messages` |
| **I05** | `CANCELLED` chỉ sau đủ ACK bù trừ; `PAID` chỉ sau `CAPTURED` | Kiểm tra 3 cờ `comp_match_ack`, `comp_driver_ack`, `comp_payment_ack`; chờ `payment.captured` |
| **I06** | Message cũ không ghi đè state mới hay giải phóng nhầm reservation mới | `reservation_id`, `reservation_version`, `match_attempt`, `claim_token`, `trips.version` |
| **I07** | Không consumer nào `ACK` trước khi commit nghiệp vụ và ghi outbox reply | Mọi consumer dùng `noAck: false`, chỉ gọi `channel.ack(msg)` sau `COMMIT` |

---

## 5. Hướng dẫn Cài đặt & Khởi chạy

### Yêu cầu môi trường
- **Node.js 24 LTS** (`>= 24 < 25`) và **npm**
- **Docker Desktop** đang chạy ở chế độ **Linux containers**

### Khởi chạy toàn hệ thống (PowerShell)

```powershell
# 1. Cài đặt dependencies (chỉ cần chạy lần đầu)
npm.cmd ci

# 2. Tạo .env tự động (nếu chưa có), build & bật 15 containers (--wait healthy), seed tài khoản mẫu
npm.cmd run up
```

> Trên PowerShell dùng `npm.cmd` để tránh bị chặn execution policy với `npm.ps1`. Script `scripts/start.ps1` cũng hỗ trợ thao tác tương tự. File `.env` chứa credentials ngẫu nhiên và **không** được commit lên Git.

### Điểm truy cập & Tài khoản Demo mặc định

| Thành phần | URL | Thông tin đăng nhập |
| :--- | :--- | :--- |
| **Web UI (React)** | http://localhost:3000 | **Passenger 1:** `passenger1@demo.local` / `DemoPass123!`<br>**Passenger 2:** `passenger2@demo.local` / `DemoPass123!`<br>**Driver 1:** `driver@demo.local` / `DemoPass123!`<br>**Driver 2:** `driver2@demo.local` / `DemoPass123!` |
| **API Gateway** | http://localhost:8080/health | Điểm vào REST API duy nhất |
| **RabbitMQ Management** | http://localhost:15672 | User `ride`, mật khẩu lấy biến `RABBITMQ_PASSWORD` trong `.env` |

---

## 6. Kịch bản 9 bước Demo bắt buộc & Lệnh Kiểm thử

Hệ thống đáp ứng đầy đủ 9 tình huống demo theo đặc tả (`COURSE PROJECT SPECIFICATION.md` §7.4):

| # | Tình huống Demo | Cách thực hiện & Lệnh PowerShell |
| :---: | :--- | :--- |
| **1** | **Khởi động các service độc lập** | `npm.cmd run up` rồi chạy `docker compose ps` kiểm tra 15 container & `http://localhost:8080/health` |
| **2–5** | **Driver Online → Đặt xe → Matching → Accept/Start/Complete → PAID** | Thao tác trực tiếp trên 2 trình duyệt tại `http://localhost:3000` (hoặc chạy tự động `npm.cmd run demo -- 2-5` / `npm.cmd run e2e -- E01`) |
| **6** | **2 hành khách đặt cùng 1 tài xế & 10 request song song** | `npm.cmd run test:concurrency` (`c01.ts`: 1 thắng / 1 `CANCELLED`; `c02.ts`: 1 `201` / 9 `409`) |
| **7** | **Dừng 1 service giữa luồng nghiệp vụ** | Khi chuyến đang `IN_PROGRESS`: `powershell -ExecutionPolicy Bypass -File scripts/kill-service.ps1 payment-service`, cho tài xế bấm **Complete** → Trip dừng ở `COMPLETED (CAPTURE_PENDING)` |
| **8** | **Chứng minh Retry / Queue / Compensation** | Xem message `payment.capture` chờ trong `payment.commands` trên RabbitMQ UI `:15672`, hoặc chạy `npm.cmd run demo -- cancel` (`E02`) xem `COMPENSATING → CANCELLED` |
| **9** | **Khởi động lại service và tiếp tục xử lý** | `docker compose up -d payment-service` → tự động trừ tiền `CAPTURED` và đẩy Trip lên `PAID` (hoặc chạy trọn chuỗi 7–9: `npm.cmd run demo -- 7-9`) |

### Bộ lệnh kiểm thử, truy vết log & vận hành

```powershell
# Kiểm tra kiểu, build, unit test & integration test (DB/MQ test riêng)
npm.cmd run typecheck
npm.cmd run build
npm.cmd test
powershell -ExecutionPolicy Bypass -File scripts/test-tv1.ps1

# Smoke test & Kịch bản E2E riêng lẻ (E01: Happy path, E02: Cancel, E03: Kill Payment, E04: Reject/Rematch)
npm.cmd run smoke
npm.cmd run e2e -- E01
npm.cmd run e2e -- E02
npm.cmd run e2e -- E03
npm.cmd run e2e -- E04

# Benchmark hiệu năng API đọc & Kiểm thử UI Playwright
npm.cmd run benchmark
npm.cmd run test:ui
npm.cmd run test:ui:business

# Gom toàn bộ JSON log xuyên 6 services của một chuyến đi theo Trip ID
powershell -ExecutionPolicy Bypass -File scripts/logs-by-trip.ps1 <trip-uuid>

# Xóa toàn bộ Docker volumes của ds03, khởi động & seed lại từ đầu để demo mới
powershell -ExecutionPolicy Bypass -File scripts/reset-demo.ps1
```

### Chạy kiểm thử nghiệm thu tổng hợp (`verify:tv1`)
- `npm.cmd run verify:tv1`: Chạy `typecheck`, `build`, `unit` và kiểm tra Docker; tự cập nhật báo cáo tại [docs/tong-hop-ket-qua-kiem-thu-ds03.md](docs/tong-hop-ket-qua-kiem-thu-ds03.md) và lưu minh chứng đã che secrets vào `docs/evidence/kiem-thu-du-an-ds03/`.
- `npm.cmd run verify:tv1 -- --full`: Bổ sung `deploy/compose.test.yaml`, integration tests, UI fixture, startup/seed, smoke, `E01–E04` tuần tự, UI nghiệp vụ, `C01/C02` và `P01` (không chạy đồng thời với demo thủ công dùng chung tài khoản).
- `npm.cmd run verify:tv1 -- --deployment-only`: Chạy lại phần deployment sau lỗi build/network. Chạy `npm.cmd run check:summary` để tổng hợp lại các lượt kiểm tra hiện có.

### Phát triển từng backend riêng lẻ ngoài Docker
Khi chạy riêng một workspace (ví dụ `npm.cmd run dev --workspace identity-service`), cần cấu hình `JWT_SECRET`, `INTERNAL_TOKEN` đồng nhất giữa các service, `DATABASE_URL` trỏ tới DB riêng của chính service đó (không dùng hostname Docker DNS khi chạy từ host) và `RABBITMQ_URL`. API Gateway hỗ trợ cấu hình upstream qua `IDENTITY_URL`, `DRIVER_URL`, `TRIP_URL`, `PAYMENT_URL`, `NOTIFICATION_URL`.

---

## 7. Cấu trúc Thư mục Dự án

```text
src/
  services/
    identity-service/     # TV1: Đăng ký, đăng nhập, bcrypt, JWT
    api-gateway/          # TV1: Proxy, verify JWT, RBAC, rate limit, Correlation ID
    notification-service/ # TV1: Consumer ride.events (trip.*), Inbox dedup
    trip-service/         # TV2: Đặt chuyến, Haversine pricing, Saga Orchestrator, Reconciler
    payment-service/      # TV2: Authorize/Void/Capture, Tombstone, Chaos mode
    driver-service/       # TV3: Trạng thái, GPS heartbeat, Atomic reserve, Fencing confirm/release
    matching-service/     # TV3: Matching worker (×2 instances), Lease 15s, SKIP LOCKED
  web-ui/                 # TV1: Giao diện React 19 cho Passenger & Driver
  common/                 # Hạ tầng dùng chung (platform, outbox, consumer, rabbit, migrate, internal-auth)
deploy/                   # Dockerfiles & compose.test.yaml
scripts/                  # start/reset/kill/logs, demo seed & runner, Playwright UI, benchmark P01
tests/
  e2e/                    # Smoke test & kịch bản E01–E04 qua Gateway
  concurrency/            # Kiểm thử tranh chấp đồng thời C01 & C02
  integration/            # Integration tests TV1 & Recovery
  *.test.ts               # Unit tests cho từng service & common modules
docs/                     # presentation.html, hướng dẫn chi tiết, contracts, report.docx & evidence
compose.yaml              # Định nghĩa 15 containers, network backend & 7 volumes
```
