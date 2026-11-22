# Giải thích chi tiết Dự án DS03 — Hệ thống Mô phỏng Đặt xe (Ride-Hailing Microservices)

> **Mục tiêu tài liệu:** Dành cho người mới tiếp cận từ con số 0 có thể hiểu **bản chất bài toán**, **kiến trúc toàn hệ thống**, **từng đoạn code/SQL quan trọng**, **cách lý thuyết môn Các Hệ Thống Phân Tán (8 chương)** được áp dụng vào thực tế, và **trả lời mạch lạc các câu hỏi vấn đáp của giảng viên**.

---

## Mục lục

1. [Phần 1: Bức tranh toàn cảnh — Từ chưa biết gì đến hiểu bài toán](#phần-1-bức-tranh-toàn-cảnh--từ-chưa-biết-gì-đến-hiểu-bài-toán)
2. [Phần 2: Đối chiếu Lý thuyết môn "Các hệ thống phân tán" (8 Chương) vào Dự án DS03](#phần-2-đối-chiếu-lý-thuyết-môn-các-hệ-thống-phân-tán-8-chương-vào-dự-án-ds03)
3. [Phần 3: Giải phẫu chi tiết từng Thành phần & Code thực tế](#phần-3-giải-phẫu-chi-tiết-từng-thành-phần--code-thực-tế)
4. [Phần 4: Mô phỏng từng bước 3 Luồng Nghiệp Vụ Cốt Lõi](#phần-4-mô-phỏng-từng-bước-3-luồng-nghiệp-vụ-cốt-lõi)
5. [Phần 5: 7 Bất biến (Invariants I01–I07) & Cách chống Race Condition](#phần-5-7-bất-biến-invariants-i01i07--cách-chống-race-condition)
6. [Phần 6: Bộ 20 Câu hỏi & Trả lời Vấn đáp Chuyên sâu](#phần-6-bộ-20-câu-hỏi--trả-lời-vấn-đáp-chuyên-sâu)
7. [Phần 7: Kịch bản 9 bước Demo bắt buộc & Lệnh thực chiến](#phần-7-kịch-bản-9-bước-demo-bắt-buộc--lệnh-thực-chiến)

---

## Phần 1: Bức tranh toàn cảnh — Từ chưa biết gì đến hiểu bài toán

### 1.1 Bài toán thực tế là gì và tại sao nó khó khi làm phân tán?

Hãy tưởng tượng bạn làm một ứng dụng đặt xe giống **Grab/Uber** thu nhỏ:
1. Hành khách mở web, chọn điểm đón và điểm đến, bấm **Đặt xe**.
2. Hệ thống tính giá cước cố định, **giữ tiền (authorize)** trong ví/thẻ hành khách.
3. Hệ thống **tìm tài xế đang rảnh gần nhất** và **giữ chỗ tài xế đó** trong 30 giây.
4. Tài xế nhận được lời mời, bấm **Chấp nhận (Accept)** -> **Bắt đầu chuyến (Start)** -> **Hoàn thành (Complete)**.
5. Hệ thống **trừ tiền thật (Capture)** và gửi **Thông báo (Notification)** cho cả hành khách lẫn tài xế.

Nếu viết kiểu truyền thống (Monolith + 1 Database duy nhất), mọi thứ rất dễ vì có `BEGIN TRANSACTION ... COMMIT` của SQL bảo vệ. Nhưng theo yêu cầu đề tài **DS03** (`COURSE PROJECT SPECIFICATION.md`, §7.2):
- Hệ thống **bắt buộc tách thành nhiều microservices độc lập** chạy ở các tiến trình/container riêng biệt.
- **Mỗi service có Database riêng** và **cấm tuyệt đối** service này chọc thẳng vào Database của service kia.

Từ đây nảy sinh 5 vấn đề sống còn của **Hệ thống phân tán**:
1. **Không có giao dịch SQL xuyên DB (No Distributed ACID):** `trip-service` không thể mở 1 SQL transaction để vừa sửa bảng `trips`, vừa trừ tiền ở `payment-db`, vừa khóa tài xế ở `driver-db`.
2. **Lỗi cục bộ (Partial Failure):** Nếu `payment-service` trừ tiền xong rồi sập nguồn trước khi kịp báo lại cho `trip-service` thì sao? Hoặc hành khách bấm hủy giữa lúc hệ thống đang tìm tài xế?
3. **Tin nhắn mạng bị mất, lặp hoặc đến sai thứ tự:** RabbitMQ chỉ đảm bảo *At-least-once* (gửi ít nhất 1 lần — tức là có thể gửi lặp 2-3 lần), hoặc lệnh *Hủy giữ tiền* (`payment.void`) có thể đến trước lệnh *Giữ tiền* (`payment.authorize`).
4. **Tranh chấp đồng thời (Concurrency / Race Condition):**
   - 2 hành khách bấm đặt xe ở cùng 1 mili-giây khi chỉ có 1 tài xế rảnh -> Tuyệt đối không được gán cùng 1 tài xế cho cả 2 chuyến!
   - Hành khách bấm nút "Đặt xe" 10 lần liên tiếp do lag mạng -> Không được tạo 10 chuyến đi hay giữ tiền 10 lần!
   - Tài xế bấm "Nhận chuyến" đúng lúc hành khách bấm "Hủy chuyến" -> Ai thắng và dọn dẹp phần còn lại thế nào?
5. **Mất đồng bộ thời gian (No Global Clock):** Máy chủ này nhanh/chậm hơn máy chủ kia vài mili-giây hoặc vài giây -> Không thể dùng giờ hệ thống (`Date.now()`) để phân xử sự kiện nào mới hơn.

---

### 1.2 Kiến trúc tổng thể của DS03

Hệ thống chạy qua Docker Compose (`compose.yaml`), sử dụng **Node.js 24 LTS + TypeScript + Fastify 5**, **PostgreSQL 16** (6 DB container riêng biệt), **RabbitMQ 4.1**, và **React 19 + Vite**.

```mermaid
flowchart LR
  UI["Web UI (React :3000)"] -->|HTTP REST + JWT| GW["API Gateway (:8080)"]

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

  TR <-->|"ride.commands / trip.replies (Outbox+Inbox)"| MQ{{"RabbitMQ (:5672 / UI :15672)"}}
  MQ <-->|"payment.commands"| PAY
  MQ <-->|"matching.commands (Competing Consumers)"| M1["matching-service #1 (:8084)"]
  MQ <-->|"matching.commands (Competing Consumers)"| M2["matching-service-2 (:8084)"]
  MQ <-->|"driver.commands / driver.trip-events"| DR
  MQ -->|"notification.events (trip.*)"| NOTI

  M1 -->|"Internal REST: available / reserve / release"| DR
  M2 -->|"Internal REST: available / reserve / release"| DR
  TR -->|"Internal REST: confirm"| DR
```

#### Bảng chi tiết các thành phần (theo `compose.yaml` và `README.md`)

| Thành phần | Port nội bộ | Public ra Host? | Database riêng | Vai trò chính | Phụ trách |
| :--- | :---: | :---: | :---: | :--- | :---: |
| `web-ui` | `80` (Nginx) | `127.0.0.1:3000` | — | Giao diện React cho Passenger & Driver (polling 2s, gửi heartbeat 5s) | TV1 |
| `api-gateway` | `8080` | `127.0.0.1:8080` | — | Điểm vào duy nhất: verify JWT, RBAC, rate limit, CORS, chặn `/internal/*`, gắn `X-Correlation-ID` | TV1 |
| `identity-service` | `8081` | Không | `identity-db` | Đăng ký, đăng nhập (`bcrypt` cost 12), phát hành JWT (`HS256`, 15 phút) | TV1 |
| `driver-service` | `8082` | Không | `driver-db` | Trạng thái tài xế (`AVAILABLE`, `RESERVED`, `ON_TRIP`, `OFFLINE`), GPS/heartbeat, Atomic Reserve, Confirm, Release, Fencing, TTL job | TV3 |
| `trip-service` | `8083` | Không | `trip-db` | Đặt chuyến (`Idempotency-Key`), tính giá Haversine (`pricing.ts`), quản lý vòng đời chuyến, **Saga Orchestrator** & Background Reconciler | TV2 |
| `matching-service` **(×2 instance)** | `8084` | Không | `matching-db` | Hai container (`matching-service` & `matching-service-2`) chạy kiểu Competing Consumers: nhận lệnh tìm xe, giữ DB lease, gọi REST sang Driver để reserve | TV3 |
| `payment-service` | `8085` | Không | `payment-db` | Thanh toán mô phỏng (`AUTHORIZED`, `DECLINED`, `VOIDED`, `CAPTURED`), cơ chế Tombstone, hỗ trợ Chaos mode test lỗi | TV2 |
| `notification-service` | `8086` | Không | `notification-db` | Lắng nghe sự kiện `trip.*` từ `ride.events`, chống trùng lặp bằng Inbox + Unique Constraint, phục vụ `GET /notifications/me` | TV1 |
| `rabbitmq` | `5672` (AMQP) | `127.0.0.1:15672` (UI) | `rabbit-data` volume | Message Broker định tuyến commands/events, retry 3 tầng (`1s/5s/15s`), Dead-Letter Queue (`.dlq`) | Chung / TV3 |

> **Tại sao chỉ mở 3 port ra `127.0.0.1` (`3000`, `8080`, `15672`)?**
> Để bảo mật theo nguyên tắc **Defense in Depth** (chiều sâu phòng thủ): người dùng bên ngoài tuyệt đối không thể truy cập trực tiếp vào PostgreSQL hay gọi thẳng vào API nội bộ (`/internal/*`) của `driver-service`, `payment-service`, `matching-service`. Mọi container giao tiếp với nhau qua mạng nội bộ Docker `backend`.

---

## Phần 2: Đối chiếu Lý thuyết môn "Các hệ thống phân tán" (8 Chương) vào Dự án DS03

Phần này liên kết **trực tiếp** kiến thức từ giáo trình *Distributed Systems (3rd Edition)* (`slides.01.pptx` – `slides.08.pptx`) và các đề ôn tập/giữa kỳ trong thư mục `Các hệ thông phân tán` với code thực tế của DS03.

### Chương 1: Introduction — Đặc trưng, Tính trong suốt & Tính mở (`slides.01.pptx`)
1. **Hai đặc điểm cốt lõi của Hệ thống phân tán:**
   - *Collection of autonomous computing elements (Tập hợp các thành phần tính toán độc lập):* 7 backend containers + 6 PostgreSQL + RabbitMQ chạy thành các process hoàn toàn tách biệt, không dùng chung RAM/biến toàn cục/file để giao tiếp.
   - *Single coherent system (Hiển thị như một hệ thống thống nhất):* Nhờ `api-gateway` và `web-ui`, người dùng chỉ thấy một ứng dụng đặt xe duy nhất tại `http://localhost:3000`, không hề thấy sự tồn tại của RabbitMQ, 2 instance Matching hay 6 DB phía sau.
2. **Distribution Transparency (Tính trong suốt phân tán):**
   - **Access & Location Transparency:** Client gọi `POST http://localhost:8080/trips` với JSON giống hệt nhau, không cần biết `trip-service` nằm ở đâu hay có IP là gì. Bên trong Docker network, các service gọi nhau qua tên dịch vụ DNS (`http://driver-service:8082`) thay vì IP tĩnh.
   - **Replication Transparency:** `matching-service` được nhân bản thành 2 container (`matching-service` và `matching-service-2`) cùng lắng nghe queue `matching.commands`. `trip-service` gửi lệnh `matching.find_driver` mà không cần biết bản sao nào sẽ xử lý.
   - **Failure Transparency:** Khi `payment-service` bị tắt tạm thời giữa luồng hoàn thành chuyến (kịch bản E03), `trip-service` giữ trạng thái `COMPLETED` (`CAPTURE_PENDING`), Outbox/RabbitMQ giữ lệnh `payment.capture` và retry tự động đến khi `payment-service` bật lại và trừ tiền thành công.
   - *Lưu ý mức độ trong suốt (Degree of transparency):* Theo slide Chương 1, không nên che giấu lỗi hoàn toàn bằng mọi giá (ví dụ chờ vô hạn). Khi upstream chết quá 2 giây, `api-gateway` chủ động trả về `503 SERVICE_UNAVAILABLE` để UI hiển thị thông báo rõ ràng mà không bị treo.
3. **Openness & Interoperability (Tính mở & khả năng tương tác):**
   - Giao tiếp dựa trên giao thức chuẩn mở: HTTP/REST + JSON (kiểm tra bằng Zod schema) và AMQP 0-9-1 (RabbitMQ) với cấu trúc `Envelope` chuẩn hóa (`schemaVersion: 1`). Nhờ chuẩn giao diện rõ ràng (`docs/contracts.md`), các service của 3 thành viên khác nhau tích hợp mượt mà.

### Chương 2: Architectures — Kiến trúc phân tầng, RESTful & Message Broker (`slides.02.pptx`)
1. **Architectural Styles (Phong cách kiến trúc):**
   - **Layered / 3-Tier Architecture:** Presentation (`web-ui`) → Edge/API Gateway (`api-gateway`) → Processing Layer (6 business services) → Data Layer (6 PostgreSQL DB).
   - **Event-Driven & Resource-Based (RESTful) Hybrid:** Kết hợp RESTful cho tương tác đồng bộ tức thời (như xác nhận tài xế `/confirm`, truy vấn vị trí/trạng thái) và Publish/Subscribe + Message Queuing cho các bước xử lý dài hạn/bất đồng bộ (Saga).
2. **Tại sao dùng Message Broker (RabbitMQ) thay vì kết nối trực tiếp?** *(Câu hỏi Chương 2 — `Cau hoi thi giua ky.docx`)*
   - Nếu $N$ service gọi chéo trực tiếp qua REST/wrapper cho mọi luồng nghiệp vụ, số đường kết nối và chi phí tích hợp tăng theo $O(N^2)$, đồng thời gây chặt chẽ phụ thuộc thời gian (nếu `notification-service` chết, `trip-service` sẽ lỗi theo).
   - Nhờ RabbitMQ đóng vai trò **Message Broker (Hub)**, chi phí tích hợp giảm xuống $O(N)$: `trip-service` chỉ cần phát sự kiện `trip.*` lên exchange `ride.events`, còn `driver-service` và `notification-service` tự đăng ký queue riêng để nhận mà `trip-service` không cần biết đến chúng.

### Chương 3: Processes & Virtualization — Event-driven FSM & Docker Containers (`slides.03.pptx`)
1. **Mô hình xử lý trên Server (Single-threaded Event-driven FSM vs. Multi-threading):** *(Câu hỏi Chương 3)*
   - Mỗi microservice dùng **Node.js + Fastify** hoạt động theo mô hình **Event Loop bất đồng bộ (Non-blocking I/O / Event-driven FSM)**.
   - Để tránh quá tải tài nguyên và tối ưu đồng thời: mỗi service sử dụng Connection Pool PostgreSQL (`max: 10` kết nối trong `src/common/src/platform.ts`) và giới hạn luồng xử lý song song từ RabbitMQ bằng `prefetch(5)` (mỗi consumer nhận tối đa 5 message chưa ACK cùng lúc).
2. **Ảo hóa mức Hệ điều hành (OS-level Virtualization — Docker Containers):** *(Câu hỏi Chương 3)*
   - Thay vì dùng Hypervisor VM nặng nề tốn hàng GB RAM cho mỗi service, dự án chạy 15 container trên Docker Compose với giới hạn tài nguyên nhẹ nhàng (`mem_limit: 256m` cho backend app, `192m` cho mỗi DB, `512m` cho RabbitMQ), chia sẻ nhân Linux của Docker Desktop nhưng cô lập hoàn toàn tiến trình, mạng và hệ thống tệp.

### Chương 4: Communication — Transient vs. Persistent, Sync vs. Async (`slides.04.pptx`)
Theo bài tập Chương 4 (`Cau_hoi_bai_tap_chuong_4.docx`), hệ thống phân biệt rạch ròi 2 loại giao tiếp:
1. **Transient Synchronous Communication (HTTP/REST):**
   - Dùng cho các hành động cần kết quả tức thì để phản hồi người dùng: `POST /auth/login`, `POST /trips`, `PUT /drivers/me/location`, hoặc `trip-service` gọi `POST /internal/drivers/:id/confirm` khi tài xế bấm Accept (timeout `2000ms`, không có buffer lưu hộ nếu đối phương tắt máy).
2. **Persistent Asynchronous Communication (Message-Oriented Middleware — RabbitMQ):**
   - Cơ chế **Store-and-Forward**: Mọi command và event đi qua RabbitMQ đều bật `durable: true` cho Exchange/Queue và `persistent: true` (`delivery_mode = 2`) cho message.
   - Dù service nhận (`payment-service` hoặc `notification-service`) bị tắt hoàn toàn, message vẫn nằm an toàn trên đĩa của RabbitMQ và sẽ được chuyển tiếp ngay khi service nhận khởi động lại.

### Chương 5: Naming — Flat Names, Structured Names & Discovery (`slides.05.pptx`)
1. **Flat Names (Pure Identifiers — Định danh phẳng không mang nghĩa vị trí):**
   - Toàn bộ thực thể nghiệp vụ và thông điệp dùng **UUID v4**: `userId`, `driverId`, `tripId`, `eventId`, `correlationId`, `causationId`, `reservationId`, `claim_token`. Mọi service có thể tự sinh ID độc lập mà không lo trùng lặp.
2. **Structured Names (Không gian tên có cấu trúc):**
   - **Service Discovery qua Docker DNS:** Tên dịch vụ có cấu trúc đọc được như `driver-service:8082`, `trip-db:5432`, `rabbitmq:5672` được Docker internal DNS tự động phân giải sang IP container.
   - **Phân cấp Topic Routing Key trong RabbitMQ:** Ví dụ `trip.requested`, `trip.accepted`, `trip.started`, `trip.completed`, `trip.cancelled`, `trip.paid` được bind bằng wildcard `trip.*` vào queue `notification.events` và `driver.trip-events`.

### Chương 6: Coordination — Đồng hồ Logic, Phiên bản & Loại trừ tương hỗ (`slides.06.pptx`)
1. **Vấn đề Đồng hồ Vật lý (Clock Drift/Skew) & Giải pháp Đồng hồ Logic (Lamport's Idea):**
   - Dù mỗi `Envelope` có trường `occurredAt` (ISO timestamp), hệ thống **không bao giờ dùng thời gian vật lý để quyết định thứ tự trạng thái** giữa các service khác nhau (vì đồng hồ các container/máy có thể lệch nhau).
   - Thay vào đó, hệ thống dùng các **bộ đếm đơn điệu (Monotonic Counters)** tương tự nguyên lý Lamport Logical Clock:
     - `version` trên bảng `trips`, `drivers`, `payments` (tăng +1 mỗi lần đổi trạng thái).
     - `aggregateVersion` và `matchAttempt` trong `Envelope`.
     - `reservation_version` trên bảng `drivers` (đóng vai trò **Fencing Token** tăng dần để phát hiện các lệnh `confirm`/`release` cũ đến muộn).
2. **Distributed Mutual Exclusion & Lease Coordination (Không dùng thuật toán bầu chọn phức tạp):**
   - Hai instance `matching-service` cùng chia sẻ `matching-db` và phối hợp qua cơ chế **Database Lease (`claim_token`, `claimed_until`)** kết hợp `SELECT ... FOR UPDATE SKIP LOCKED` (chiếm quyền xử lý độc quyền một `match_attempt` trong 15 giây). Nếu instance giữ lease bị crash, sau 15 giây hết hạn, instance còn lại tự động thu hồi công việc mà không cần chạy thuật toán Bully hay Ring.

### Chương 7: Consistency & Replication — Nhất quán mạnh cục bộ vs. Nhất quán cuối cùng (`slides.07.pptx`)
1. **Data-centric Consistency (Đánh đổi Nhất quán và Hiệu năng):**
   - **Strong Consistency cục bộ (trong 1 Service):** Các bất biến sống còn như *"Một tài xế chỉ phục vụ tối đa 1 chuyến tại 1 thời điểm"* (I01) hoặc *"Một hành khách chỉ có tối đa 1 chuyến đang chạy"* (I03) yêu cầu **Strong Consistency**, được đảm bảo bằng giao dịch ACID của PostgreSQL, Conditional Update (`WHERE status = 'AVAILABLE'`), và Partial Unique Index.
   - **Eventual Consistency toàn cục (xuyên các Services):** Trạng thái giữa `trip-db`, `payment-db`, `driver-db` và `notification-db` không đồng bộ tức thì cùng một mili-giây mà đạt **Eventual Consistency** (nhất quán cuối cùng) thông qua Saga Orchestration + Transactional Outbox + Background Reconciler. Khi không còn thao tác mới, toàn hệ thống sẽ hội tụ về trạng thái hợp lệ (ví dụ: Trip `CANCELLED` ↔ Payment `VOIDED` ↔ Driver `AVAILABLE`).
2. **Client-centric Consistency (Read-Your-Writes):**
   - Trong `POST /trips`, `trip-service` chỉ trả HTTP `201` sau khi đã `COMMIT` bảng `trips` vào `trip-db`. Do đó, khi Web UI gọi tiếp `GET /trips/me/active` hay `GET /trips/{id}`, hành khách chắc chắn nhìn thấy ngay chuyến vừa đặt.

### Chương 8: Fault Tolerance — Failure Model, Reliable Messaging & Recovery (`slides.08.pptx`)
1. **Mô hình lỗi (Failure Model):**
   - Hệ thống giả định lỗi thuộc dạng **Crash-Recovery (Halting/Fail-recovery)** — service có thể chết bất ngờ giữa lúc chạy và bật lại sau đó — và **Omission / Timing failures** (mất gói mạng, HTTP timeout 2s, message đến lặp hoặc sai thứ tự). (Lưu ý: Không xử lý lỗi Byzantine/hỏng ổ đĩa vật lý của DB hay RabbitMQ vì nằm ngoài phạm vi MVP).
2. **Các kỹ thuật chịu lỗi đã cài đặt trong code:**
   - **Failure Detection:** Endpoint `/health`, `/ready`, `/dependencies`; cơ chế **Heartbeat** 5 giây/lần của tài xế (`last_seen_at` quá 30s tự chuyển `OFFLINE`); **Lease expiry** 15s ở Matching; **Offer TTL** 30s ở Driver và **Saga Deadline** 90s ở Trip.
   - **Reliable Messaging (At-least-once + Dedup = Effectively-once):** Dùng **Transactional Outbox** (`outbox` table) + **Publisher Confirms** + **Manual ACK** (`noAck: false`, chỉ ACK sau khi DB commit) + **Inbox Deduplication** (`processed_messages`).
   - **Bounded Retry & Dead-Letter Queue:** Lỗi tạm thời được retry tối đa 3 lần qua các hàng đợi trễ `1s -> 5s -> 15s`, quá 3 lần hoặc lỗi định dạng (`PermanentError`/`ZodError`) sẽ đẩy vào `<queue>.dlq`.
   - **Recovery:** **Backward Recovery** (Saga Compensation hủy chuyến trước điểm Pivot bằng `matching.cancel_attempt`, `driver.release`, `payment.void`) và **Forward Recovery** (sau điểm Pivot `IN_PROGRESS`, không hủy nữa mà kiên trì retry `payment.capture` đến khi `PAID`).

---

## Phần 3: Giải phẫu chi tiết từng Thành phần & Code thực tế

### 3.1 Bộ khung nền tảng dùng chung (`src/common/src/`)
Thư mục `src/common` **không chứa nghiệp vụ**, chỉ chứa các tiện ích hạ tầng dùng chung cho các services:

- **`platform.ts` (Fastify App Factory, Auth, Correlation ID, Error Format):**
  - Giới hạn kích thước body HTTP là **10 KB** (`bodyLimit: 10 * 1024`) chống tấn công payload lớn (đã test S04).
  - Tự động đọc header `x-correlation-id` (nếu là UUID hợp lệ) hoặc tự sinh UUID mới (`genReqId`), gắn vào mọi dòng log Pino và trả lại header `X-Correlation-ID`.
  - Che giấu thông tin nhạy cảm trong log (`redact: ['req.headers.authorization', 'req.headers.cookie', 'req.headers.x-internal-token']`).
  - Cấu hình JWT `@fastify/jwt`: thuật toán `HS256`, `iss: 'ds03'`, `aud: 'ride'`, hạn `15m`.
  - Chuẩn hóa mọi lỗi trả về dạng `{ code, message, correlationId }` và cung cấp sẵn 3 endpoint giám sát: `/health`, `/ready`, `/dependencies`.
- **`internal-auth.ts`:**
  - Hàm `verifyInternal(req)` kiểm tra header `x-internal-token` bằng `crypto.timingSafeEqual` (so sánh thời gian hằng số, chống timing attack). Nếu biến môi trường `INTERNAL_TOKEN` thiếu hoặc ngắn hơn 16 ký tự, lập tức trả `503 INTERNAL_AUTH_NOT_CONFIGURED` chứ không bỏ qua auth.
- **`migrate.ts`:**
  - Tự động chạy các file SQL đánh số (`001_init.sql`,...) khi service khởi động, lưu vào bảng `schema_migrations`.
  - Dùng `SELECT pg_advisory_xact_lock(730301)` để nếu `matching-service` và `matching-service-2` cùng khởi động vào chung `matching-db`, chỉ 1 instance chạy migration, instance kia chờ xong rồi bỏ qua an toàn.
- **`messaging.ts`, `outbox.ts`, `rabbit.ts`, `consumer.ts`:**
  - **`Envelope` chuẩn (`messaging.ts`):** Mọi message gửi qua RabbitMQ bắt buộc đi qua `envelopeSchema` (Zod) với các trường: `eventId`, `type`, `schemaVersion: 1`, `occurredAt`, `correlationId`, `causationId`, `producer: { service, instanceId }`, `aggregateId`, `aggregateVersion`, `matchAttempt`, `payload`.
  - **`startOutboxPoller` (`outbox.ts`):** Cứ mỗi `500ms` (hoặc ngay lập tức khi gọi `.trigger()`), poller mở DB transaction, lấy tối đa 10 bản ghi `status = 'PENDING' AND next_attempt_at <= now()` bằng `FOR UPDATE SKIP LOCKED`, publish lên RabbitMQ (với `persistent: true` và publisher confirms). Publish thành công mới cập nhật `status = 'SENT'`; nếu broker lỗi, tăng `attempt_count` và dời `next_attempt_at` thêm 2 giây.
  - **`setupTopology` (`rabbit.ts`):** Khởi tạo 4 exchange (`ride.commands` direct, `ride.events` topic, `ride.retry` direct, `ride.dlq` direct), 7 main queue (`payment.commands`, `matching.commands`, `driver.commands`, `trip.replies`, `trip.driver-events`, `driver.trip-events`, `notification.events`) cùng bộ 3 hàng đợi retry (`retry.1s`, `retry.5s`, `retry.15s`) và `.dlq` cho từng queue.
  - **`startConsumer` (`consumer.ts`):** Dùng cho `driver-service` và `matching-service` — kiểm tra kích thước message tối đa `64 KB`, parse `Envelope`, mở DB transaction gọi `markProcessed(client, eventId)` (`INSERT INTO processed_messages ... ON CONFLICT DO NOTHING`) trước khi chạy `handler`. Nếu trùng `eventId`, rollback và `ack` ngay (log `MESSAGE_DEDUPED`). Nếu gặp `PermanentError`/`SyntaxError`/`ZodError` -> đẩy thẳng vào `ride.dlq`. Nếu gặp lỗi kỹ thuật -> đẩy vào `ride.retry` với header `'x-retry-count'` tăng dần (tối đa 3 lần), rồi mới `ack` bản tin gốc.
  *(Ghi chú chi tiết code: `trip-service`, `payment-service`, `notification-service` tự cài đặt vòng lặp consumer riêng trong `src/consumer.ts` của từng service với cùng cơ chế `1s/5s/15s` + DLQ nhưng dùng `channel.sendToQueue` trực tiếp và header `retryCount`).*

---

### 3.2 Nhóm Service của TV1: `identity-service`, `api-gateway`, `notification-service`, `web-ui`

1. **`identity-service` (`src/services/identity-service/src/app.ts`):**
   - Bảng `users(id, email UNIQUE, name, password_hash, role, created_at)`.
   - `POST /auth/register`: Hash mật khẩu bằng `bcrypt.hash(password, 12)` (giới hạn 8–72 byte UTF-8 đúng chuẩn bcrypt).
   - `POST /auth/login`: Nếu email không tồn tại, code vẫn chạy `bcrypt.compare` với một **chuỗi hash giả cố định** (`$2b$12$C6UzMDM...`) để thời gian phản hồi khi sai email và sai mật khẩu tương đương nhau (chống tấn công dò email qua thời gian - Timing Attack). Nếu đúng, cấp JWT có `userId` và `role`, hết hạn sau 15 phút (`900s`).
2. **`api-gateway` (`src/services/api-gateway/src/app.ts`):**
   - Mọi request từ client đều đi qua hook `onRequest`:
     - Chặn ngay `403 INTERNAL_ROUTE_BLOCKED` nếu URL bắt đầu bằng `/internal` hoặc chứa `..`, `\`.
     - Cho phép đi qua không cần JWT với `/health`, `/ready`, `/dependencies`, `OPTIONS`, `POST /auth/login`, `POST /auth/register`.
     - Các route còn lại bắt buộc `await authenticate(req)` (verify JWT ngay tại Gateway) và kiểm tra quyền theo vai trò qua hàm `allowed(role, method, path)`.
     - **Chống giả mạo header:** Xóa sạch `x-user-id`, `x-user-role`, `x-internal-token` trước khi proxy sang service phía sau (`rewriteRequestHeaders`), đồng thời truyền `x-correlation-id`.
   - **Rate Limiting (`@fastify/rate-limit`):** `10 req/phút` theo IP cho `/auth/*`; `30 req/phút` theo `userId` cho `POST /trips`; `120 req/phút` theo `userId` cho các API còn lại (tránh việc nhiều người dùng chung 1 mạng Wi-Fi bị chia sẻ quota polling của nhau).
   - **Timeout & Không retry POST:** Proxy đặt timeout `2000ms`, `maxRetriesOn503: 0`, `retriesCount: 0` để tránh việc Gateway tự ý gọi lại `POST` gây trùng lặp hoặc treo request.
3. **`notification-service` (`src/services/notification-service/src/app.ts`, `consumer.ts`):**
   - Bind queue `notification.events` vào `ride.events` với routing key `trip.*`.
   - Chỉ nhận 6 loại event: `trip.requested`, `trip.accepted`, `trip.started`, `trip.completed`, `trip.cancelled`, `trip.paid`.
   - Trong cùng 1 DB transaction: ghi `processed_messages(event_id)` -> nếu mới, lặp qua `Set([passengerId, driverId])` để insert vào bảng `notifications` (có ràng buộc `UNIQUE(user_id, event_id, type)`). Dù nhận lặp 10 lần cũng chỉ có tối đa 1 thông báo cho mỗi người.
   - `GET /notifications/me?since=`: Trả về tối đa 200 thông báo gần nhất sắp theo `created_at DESC`.
4. **`web-ui` (`src/web-ui/src/App.tsx`):**
   - Giao diện React chia luồng Passenger và Driver.
   - Dùng `setTimeout` polling mỗi **2 giây** gọi `/notifications/me`, `/trips/me/active` hoặc `/trips/:id`, `/drivers/me`, `/trips/offers`, `/payments/:id`.
   - Khi Driver ở trạng thái khác `OFFLINE`, gửi **heartbeat** `PUT /drivers/me/location` mỗi **5 giây**.
   - Lưu `bookingKey` (UUID `Idempotency-Key`) trong `useRef`: chỉ tạo key mới khi người dùng đổi điểm đón/đến hoặc đặt chuyến thành công, giúp việc bấm thử lại khi rớt mạng luôn gửi đúng key cũ.

---

### 3.3 Nhóm Service của TV2: `trip-service` & `payment-service`

1. **`trip-service` (`src/services/trip-service/src/app.ts`, `consumer.ts`, `pricing.ts`):**
   - **Tính giá cước (`pricing.ts`):** Dùng công thức **Haversine** tính khoảng cách đường chim bay theo tọa độ `(lat, lng)`. Giá mở cửa `12.000đ + 10.000đ/km`, làm tròn đến hàng nghìn (`Math.round(rawFare / 1000) * 1000`), tối thiểu `12.000đ`. Lưu bằng số nguyên (`integer` VND) để tránh sai số số thực, và **đóng băng (`quotedFare`)** ngay khi tạo Trip (`authorizedAmount = captureAmount = quotedFare`).
   - **Tạo chuyến Idempotent (`POST /trips`):**
     1. Khóa giao dịch theo `passenger_id`: `SELECT pg_advisory_xact_lock(hashtextextended($1, 0))` — khóa này rất quan trọng vì nếu 2 request song song cùng lúc chưa có dòng nào trong DB thì `SELECT ... FOR UPDATE` không khóa được dòng chưa tồn tại!
     2. Tra bảng `idempotency_keys(user_id, key)`: nếu đã có và cùng `request_hash` (SHA-256 của body) -> trả về chuyến cũ (`200 OK`); nếu khác `request_hash` -> báo lỗi `422 IDEMPOTENCY_KEY_REUSED`.
     3. Kiểm tra **Invariant I03** (có chuyến nào chưa ở trạng thái `PAID`/`CANCELLED` không, đồng thời DB cũng có index `CREATE UNIQUE INDEX one_active_trip ON trips(passenger_id) WHERE status NOT IN ('PAID', 'CANCELLED')`). Nếu có -> `409 ACTIVE_TRIP_EXISTS`.
     4. Trong **cùng 1 DB transaction**: Insert vào `idempotency_keys`, insert vào `trips` (`status = 'REQUESTED'`, `saga_deadline = now() + 90s`), insert 2 bản ghi vào `outbox`: command `payment.authorize` (lên `ride.commands`) và event `trip.requested` (lên `ride.events`), rồi `COMMIT` và kích hoạt Outbox poller ngay lập tức.
   - **Cơ chế CAS (Compare-And-Swap) chuyển trạng thái:**
     - Mọi thay đổi trạng thái trên `trips` đều có điều kiện `WHERE id = $1 AND status = <expected_status>` và tăng `version = version + 1`. Nếu bị race condition khiến `rowCount === 0`, lập tức trả `409 CONFLICT`.
     - **Accept chuyến (`POST /trips/:id/accept`):** Chuyển `DRIVER_ASSIGNED -> ACCEPTING` và `COMMIT` **trước** khi gọi HTTP `POST /internal/drivers/:id/confirm` sang `driver-service` (timeout 2s), tuyệt đối không giữ DB transaction mở qua lời gọi mạng! Sau khi có kết quả mới mở transaction thứ 2: nếu OK -> `ACCEPTING -> ACCEPTED` + outbox `trip.accepted`; nếu lỗi/timeout -> `ACCEPTING -> COMPENSATING` (lý do `DRIVER_CONFIRM_UNCERTAIN`).
     - **Start chuyến (`POST /trips/:id/start`):** Điểm **Pivot** chuyển `ACCEPTED -> IN_PROGRESS`. Sau điểm này không thể hủy chuyến nữa (`POST /cancel` sẽ trả `409 TOO_LATE_TO_CANCEL`).
     - **Complete chuyến (`POST /trips/:id/complete`):** Chuyển `IN_PROGRESS -> COMPLETED`, `payment_status = 'CAPTURE_PENDING'`, ghi outbox command `payment.capture` và event `trip.completed`.
     - **Cancel chuyến (`POST /trips/:id/cancel`):** Chuyển sang `COMPENSATING`, ghi outbox cùng lúc tới 3 lệnh bù trừ (tùy tiến độ chuyến): `matching.cancel_attempt`, `driver.release` (nếu đã có `driver_id` & `reservation_id`), và `payment.void`.
   - **Background Reconciler (chạy mỗi 2 giây trong `consumer.ts`):**
     1. Quét các chuyến đang `COMPENSATING` (`FOR UPDATE SKIP LOCKED`): Nếu thiếu cờ `comp_match_ack`, `comp_driver_ack`, hoặc `comp_payment_ack` (mà chưa có lệnh nào tương ứng đang `PENDING` hoặc mới gửi trong vòng 10 giây), tự động chèn lại lệnh bù trừ vào `outbox`. Khi cả 3 điều kiện đều thỏa -> chuyển sang `CANCELLED` + phát `trip.cancelled`.
     2. Quét **Saga Timeout**: các chuyến ở trạng thái `REQUESTED`, `SEARCHING`, `DRIVER_ASSIGNED`, `ACCEPTING` bị quá `saga_deadline` (90 giây) -> chuyển sang `COMPENSATING` với lý do `SAGA_TIMEOUT`.
     3. Quét **Offer Timeout**: các chuyến ở `DRIVER_ASSIGNED` bị quá `offer_deadline` (30 giây) -> nếu `match_attempt < 3`, tăng `match_attempt`, xóa `driver_id`, phát `matching.find_driver` tìm tài xế mới; nếu hết 3 lượt -> chuyển sang `COMPENSATING` (`OFFER_EXPIRED`).

2. **`payment-service` (`src/services/payment-service/src/app.ts`, `consumer.ts`):**
   - Bảng `payments(trip_id PRIMARY KEY, passenger_id, amount, status, version)`.
   - `payment.authorize`: Nếu chưa có dòng nào cho `trip_id` -> tạo dòng `AUTHORIZED` (hoặc `DECLINED` nếu bật `CHAOS_PAYMENT=decline`) + reply vào `outbox`. Nếu đã có dòng trạng thái `VOIDED` hoặc `TOMBSTONED` (**trường hợp lệnh void đến trước authorize**) -> từ chối giữ tiền và trả `payment.authorize_rejected_cancelled`! Nếu đã `AUTHORIZED` -> trả lại `payment.authorized` idempotent.
   - `payment.void`: Nếu đang `AUTHORIZED` -> chuyển `VOIDED`. **Nếu chưa có dòng Payment nào** (`cur.rows.length === 0`) -> **chèn ngay một dòng Tombstone** `INSERT INTO payments (trip_id, amount, status) VALUES ($1, 0, 'VOIDED')` để chặn mọi lệnh `authorize` đến muộn! Nếu đã `CAPTURED` -> không cho void (`payment.void_rejected`).
   - `payment.capture`: Kiểm tra đang `AUTHORIZED` và khớp số tiền (`amount === cur.rows[0].amount`), chuyển sang `CAPTURED` + outbox `payment.captured`. Nếu đã `CAPTURED` rồi -> vẫn trả về `payment.captured` (idempotent, không trừ tiền 2 lần).
   - **Chaos Mode:** Nếu đặt env `CHAOS_PAYMENT=technical` hoặc header `x-chaos-mode: technical`, consumer cố tình ném Exception để kích hoạt cơ chế Retry `1s/5s/15s` và đẩy sang `payment.commands.dlq` (dùng cho test X03).

---

### 3.4 Nhóm Service của TV3: `driver-service` & `matching-service`

1. **`driver-service` (`src/services/driver-service/src/app.ts`, `consumer.ts`, `jobs.ts`):**
   - Bảng `drivers(id, status, latitude, longitude, current_trip_id, reservation_id, reservation_version, reserved_until, last_seen_at, version)`.
   - **External API cho Driver:**
     - `GET /drivers/me`: Tự động tạo hồ sơ `OFFLINE` một cách idempotent theo `userId` từ JWT (không cần `identity-service` gọi sang DB của Driver).
     - `PUT /drivers/me/status`: Chỉ cho chuyển qua lại `AVAILABLE` / `OFFLINE` khi `status IN ('AVAILABLE', 'OFFLINE') AND current_trip_id IS NULL AND reservation_id IS NULL`. Nếu đang `RESERVED` hoặc `ON_TRIP` -> trả `409 INVALID_STATE_TRANSITION`.
     - `PUT /drivers/me/location`: Cập nhật `latitude`, `longitude`, `last_seen_at = now()` ở mọi trạng thái mà không làm thay đổi `status` hay `current_trip_id`.
   - **Internal API (bảo vệ bằng `verifyInternal`) & Fencing Token:**
     - `GET /internal/drivers/available`: Lọc `status = 'AVAILABLE' AND last_seen_at >= now() - interval '60 seconds'`, sắp xếp theo khoảng cách Euclid tăng dần, **tie-break theo `id ASC`** để danh sách ứng viên mang tính tất định (deterministic).
     - `POST /internal/drivers/:id/reserve`: Chạy câu lệnh **Atomic Conditional Update**:
       ```sql
       UPDATE drivers
       SET status = 'RESERVED',
           current_trip_id = $1,
           reservation_id = $2,
           reservation_version = reservation_version + 1,
           reserved_until = now() + interval '30 seconds',
           version = version + 1,
           updated_at = now()
       WHERE id = $3 AND status = 'AVAILABLE'
       RETURNING reservation_version, reserved_until
       ```
       Nếu `rowCount === 0`, kiểm tra lại: nếu đúng là đang giữ chính `(tripId, reservationId)` đó và chưa hết hạn -> trả `200 OK` (Idempotent retry); ngược lại trả `409 DRIVER_NOT_AVAILABLE`.
     - `POST /internal/drivers/:id/confirm`: Bắt buộc khớp cả 4 điều kiện: `status = 'RESERVED'`, `current_trip_id = $2`, `reservation_id = $3`, `reservation_version = $4`, và `reserved_until > now()`. Thành công mới chuyển sang `ON_TRIP`. Nếu đã `ON_TRIP` với đúng `(tripId, reservationId)` -> trả `200 OK` idempotent.
     - `POST /internal/drivers/:id/release` (và consumer `driver.release` trong `driver.commands`): Chỉ release về `AVAILABLE` nếu khớp cả `current_trip_id` VÀ `reservation_id`. Nếu tài xế hiện đang mang `reservation_id` khác -> trả về `STALE_RELEASE` (no-op) để **không giải phóng nhầm chuyến mới**.
   - **Background Jobs (`jobs.ts`):**
     - *Reservation Expiry Job (chạy mỗi 2s):* Quét `status = 'RESERVED' AND reserved_until < now()` bằng `FOR UPDATE SKIP LOCKED`, trả tài xế về `AVAILABLE` và ghi event `driver.reservation_expired` vào `outbox` trong cùng transaction.
     - *Heartbeat Offline Job (chạy mỗi 10s):* Chuyển `AVAILABLE -> OFFLINE` nếu `last_seen_at < now() - interval '30 seconds'`. Tuyệt đối không động vào tài xế `RESERVED` hay `ON_TRIP`.
   - **Consumer `driver.trip-events`:** Lắng nghe `trip.completed` và `trip.cancelled` để giải phóng tài xế (`current_trip_id = $2`) về `AVAILABLE` (lưu ý `trip.cancelled` chỉ dọn nếu đang `'RESERVED'` hoặc `'AVAILABLE'`).

2. **`matching-service` (`src/services/matching-service/src/consumer.ts`, `jobs.ts`):**
   - Chạy **2 container song song** (`matching-service` và `matching-service-2`) cùng kết nối vào `matching-db` và cùng lắng nghe queue `matching.commands`.
   - **Tách biệt nhận message và xử lý mạng (`consumer.ts`):**
     - Khi nhận `matching.find_driver`: Chỉ thực hiện `INSERT INTO match_attempts ... VALUES (..., 'PENDING', ...) ON CONFLICT (trip_id, attempt) DO NOTHING` rồi commit và `ACK` ngay! (Nhờ `ON CONFLICT`, nếu `cancel_attempt` đã tạo dòng `CANCEL_REQUESTED` trước đó thì lệnh `find_driver` đến muộn bị vô hiệu hóa hoàn toàn!).
     - Khi nhận `matching.cancel_attempt`: Chèn/cập nhật dòng trong `match_attempts` thành `CANCEL_REQUESTED` (tombstone sống sót qua restart). Nếu đã `CANCELLED` sẵn rồi thì gửi lại `matching.attempt_cancelled` một cách idempotent.
   - **Worker & Lease Recovery (`jobs.ts` - chạy mỗi `500ms`):**
     - Chiếm quyền xử lý 1 công việc bằng câu SQL `FOR UPDATE SKIP LOCKED LIMIT 1` (ưu tiên `CANCEL_REQUESTED` trước, sau đó đến `PENDING`, hoặc các dòng `RUNNING`/`RESERVING` bị **hết hạn lease `claimed_until < now()`** do worker khác bị chết giữa chừng).
     - Gán `claim_token = randomUUID()`, `claimed_until = now() + 15s`, `claimed_by = INSTANCE_ID`.
     - **Quy tắc vàng chống nhân đôi giữ chỗ:** Trước khi gọi `POST /internal/drivers/:id/reserve`, worker sinh `reservationId` và **commit xuống DB** (`status = 'RESERVING', candidate_driver_id = ..., reservation_id = ...`).
       - Nếu worker này bị kill giữa lúc gọi REST, sau 15s worker ở instance còn lại lấy lại công việc thấy đã có sẵn `candidate_driver_id` và `reservation_id` -> gọi lại REST với **đúng `reservationId` đó** (an toàn tuyệt đối nhờ idempotency của `driver-service`).
       - Nếu không còn tài xế nào nhận (tất cả đều bị loại trừ hoặc trả 409) -> cập nhật `FAILED` và ghi `matching.no_driver` vào `outbox`.
       - Khi update kết quả (`RESERVED` / `FAILED` / `CANCELLED`), luôn kiểm tra `WHERE trip_id=$1 AND attempt=$2 AND claim_token=$3` (**Fencing claim token** để tránh worker bị treo mạng tỉnh dậy ghi đè lên kết quả của worker mới).

---

## Phần 4: Mô phỏng từng bước 3 Luồng Nghiệp Vụ Cốt Lõi

### 4.1 Luồng 1: Happy Path — Đặt chuyến đến Thanh toán thành công (Kịch bản E01)

```mermaid
sequenceDiagram
  autonumber
  participant P as Passenger UI
  participant GW as API Gateway
  participant T as Trip Service (Saga)
  participant Pay as Payment Service
  participant M as Matching (x2)
  participant D as Driver Service
  participant N as Notification Service

  P->>GW: POST /trips (Idempotency-Key)
  GW->>T: Proxy + X-Correlation-ID
  T->>T: TX: advisory lock + insert trips(REQUESTED) + outbox(payment.authorize, trip.requested)
  T-->>P: HTTP 201 {id, status: REQUESTED, quotedFare}

  T->>Pay: MQ [ride.commands -> payment.commands]: payment.authorize
  Pay->>Pay: TX: inbox + insert payments(AUTHORIZED) + outbox(payment.authorized)
  Pay-->>T: MQ [trip.replies]: payment.authorized

  T->>T: TX: inbox + CAS REQUESTED->SEARCHING + outbox(matching.find_driver)
  T->>M: MQ [matching.commands]: matching.find_driver
  M->>M: TX: inbox + insert match_attempts(PENDING)
  M->>D: REST GET /internal/drivers/available
  D-->>M: Danh sách tài xế AVAILABLE (gần nhất)
  M->>M: TX: lưu candidate_driver_id + reservation_id (RESERVING)
  M->>D: REST POST /internal/drivers/:id/reserve
  D->>D: Atomic UPDATE WHERE status='AVAILABLE' -> RESERVED
  D-->>M: HTTP 200 {reservationVersion}
  M->>M: TX: RESERVED + outbox(matching.driver_reserved)
  M-->>T: MQ [trip.replies]: matching.driver_reserved
  T->>T: TX: SEARCHING->DRIVER_ASSIGNED (offer_deadline=30s)

  Note over P,D: Driver UI poll thấy offer -> Tài xế bấm Accept
  D->>T: POST /trips/:id/accept (qua Gateway)
  T->>T: TX1: CAS DRIVER_ASSIGNED->ACCEPTING
  T->>D: REST POST /internal/drivers/:id/confirm (tripId, reservationId, reservationVersion)
  D->>D: Kiểm tra fencing + chưa hết hạn -> ON_TRIP
  D-->>T: HTTP 200 OK
  T->>T: TX2: CAS ACCEPTING->ACCEPTED + outbox(trip.accepted)

  Note over T,D: Tài xế bấm Start (PIVOT) -> Complete
  D->>T: POST /trips/:id/start -> CAS ACCEPTED->IN_PROGRESS + outbox(trip.started)
  D->>T: POST /trips/:id/complete -> CAS IN_PROGRESS->COMPLETED (CAPTURE_PENDING) + outbox(payment.capture, trip.completed)

  T->>Pay: MQ [payment.commands]: payment.capture
  Pay->>Pay: TX: inbox + AUTHORIZED->CAPTURED + outbox(payment.captured)
  Pay-->>T: MQ [trip.replies]: payment.captured
  T->>T: TX: COMPLETED->PAID (saga_status=COMPLETED) + outbox(trip.paid)

  T-->>N: MQ [ride.events -> notification.events]: trip.*
  N->>N: TX: inbox + insert notifications (1 lần/user)
```

---

### 4.2 Luồng 2: Tài xế Từ chối hoặc Hết hạn 30s — Rematch (Kịch bản E04)

Khi tài xế nhận được offer (`DRIVER_ASSIGNED`) nhưng bấm **Reject** (`POST /trips/:id/reject`), hoặc im lặng quá **30 giây** (`driver.reservation_expired` / `offer_deadline`):
1. `trip-service` dùng CAS chuyển `DRIVER_ASSIGNED -> SEARCHING`, thêm `driver_id` vào mảng `rejected_driver_ids`, xóa `driver_id = null`, `reservation_id = null`, và tăng `match_attempt = match_attempt + 1`.
2. Đồng thời ghi vào `outbox`: lệnh `driver.release` (giải phóng tài xế vừa từ chối về `AVAILABLE`).
3. Nếu `match_attempt <= 3`: `trip-service` phát lại lệnh `matching.find_driver` kèm danh sách `excludedDriverIds = rejected_driver_ids`. `matching-service` lọc bỏ các tài xế đã từ chối và thử gán người tiếp theo.
4. Nếu `match_attempt > 3` (hoặc không còn tài xế nào khác -> `matching.no_driver`): `trip-service` chuyển sang `COMPENSATING` để hủy giữ tiền (`payment.void`) rồi chốt `CANCELLED`.

---

### 4.3 Luồng 3: Hành khách Hủy chuyến & Saga Compensation (Kịch bản E02)

```mermaid
flowchart TD
  A["Hành khách gọi POST /trips/:id/cancel"] --> B{"Trip đã qua Pivot\n(IN_PROGRESS / COMPLETED / PAID)?"}
  B -- Có --> C["Trả lỗi 409 TOO_LATE_TO_CANCEL"]
  B -- Chưa --> D["CAS sang COMPENSATING\n(Ghi nhận lý do PASSENGER_CANCELLED)"]
  D --> E["Ghi 3 lệnh bù trừ vào Outbox (cùng 1 TX):\n1. matching.cancel_attempt\n2. driver.release (nếu đã có driver/reservation)\n3. payment.void"]
  E --> F{"Chờ đủ 3 điều kiện xác nhận?\n- comp_match_ack (hoặc match_attempt=0)\n- comp_driver_ack (hoặc driver_id=null)\n- comp_payment_ack (hoặc VOIDED/DECLINED)"}
  F -- Chưa đủ --> G["Background Reconciler quét mỗi 2s\nphát lại lệnh còn thiếu"]
  G --> F
  F -- Đã đủ cả 3 --> H["Chuyển Trip -> CANCELLED\nPhát event trip.cancelled -> Notification"]
```

**Điểm mấu chốt:** Trip **không bao giờ** chuyển thẳng sang `CANCELLED` ngay khi nhận HTTP `POST /cancel`. Trạng thái `CANCELLED` là lời cam kết rằng **cả Matching, Driver và Payment đều đã dọn dẹp xong (có ACK xác nhận)**.

---

## Phần 5: 7 Bất biến (Invariants I01–I07) & Cách chống Race Condition

### 5.1 Bảng 7 Bất biến sống còn của hệ thống

| Mã | Bất biến (Invariant) | Cơ chế bảo vệ trong Code / SQL |
| :---: | :--- | :--- |
| **I01** | Một tài xế có **tối đa 1** `current_trip_id` / `reservation_id` hợp lệ | `driver-db`: `UPDATE drivers ... WHERE id = $3 AND status = 'AVAILABLE'` (Row lock nguyên tử trên 1 dòng). |
| **I02** | Không có 2 Trip cùng trạng thái `ACCEPTED`/`IN_PROGRESS` cho cùng 1 tài xế | `driver-service` `confirm` kiểm tra fencing (`reservation_id`, `reservation_version`) + `trip-service` CAS trên bảng `trips`. |
| **I03** | Một hành khách có **tối đa 1** Trip chưa kết thúc (`status NOT IN ('PAID', 'CANCELLED')`) | `trip-db`: `pg_advisory_xact_lock` + Partial Unique Index `one_active_trip ON trips(passenger_id) WHERE status NOT IN ('PAID', 'CANCELLED')`. |
| **I04** | Một Payment cho 1 Trip không bị authorize/capture/void lặp | `payment-db`: `trip_id PRIMARY KEY`, `SELECT ... FOR UPDATE`, bảng `processed_messages(event_id)`. |
| **I05** | `CANCELLED` chỉ sau khi cleanup có ACK; `PAID` chỉ sau khi `CAPTURED` | Saga `COMPENSATING` kiểm tra 3 cờ `comp_match_ack`, `comp_driver_ack`, `comp_payment_ack`; `COMPLETED` chờ `payment.captured`. |
| **I06** | Message cũ không ghi đè state mới hay giải phóng nhầm reservation mới | `reservation_id` + `reservation_version` (Fencing), `match_attempt`, `claim_token`, `version` trên Trip. |
| **I07** | Không consumer nào được `ACK` message trước khi commit nghiệp vụ và ghi outbox reply | Mọi consumer đều `noAck: false`, chạy DB `COMMIT` xong mới gọi `channel.ack(msg)`. |

### 5.2 Phân tích 4 Kịch bản Tranh chấp (Race Condition) khó nhất

1. **Race 1 — 2 Hành khách đặt cùng lúc 1 Tài xế duy nhất (`tests/concurrency/c01.ts`):**
   - `matching-service` #1 và `matching-service-2` cùng đọc được tài xế D đang `AVAILABLE` và đồng loạt gọi `POST /internal/drivers/D/reserve`.
   - Tại `driver-db`, PostgreSQL tự động khóa dòng của tài xế D: transaction nào tới trước đổi `status = 'RESERVED'`, trả `200 OK`; transaction thứ hai thấy `status != 'AVAILABLE'` nên `rowCount = 0`, nhận `409 DRIVER_NOT_AVAILABLE`, báo `matching.no_driver` để Trip thứ 2 hoàn tiền (`payment.void`) và kết thúc `CANCELLED`.
2. **Race 2 — 10 request `POST /trips` song song của cùng 1 Hành khách (`tests/concurrency/c02.ts` & C03):**
   - Nếu cùng `Idempotency-Key`: `pg_advisory_xact_lock` xếp hàng tuần tự 10 request theo `userId`. Request 1 tạo Trip + lưu `idempotency_keys`; 9 request còn lại đọc thấy key cũ và trả đúng cùng 1 `tripId` (hoặc `422` nếu khác body).
   - Nếu khác `Idempotency-Key` (như bài test C02): Request 1 tạo Trip thành công, 9 request sau đụng `activeTrip` check (và lớp bảo hiểm cuối cùng là Partial Unique Index `one_active_trip`), nhận đều `409 ACTIVE_TRIP_EXISTS`, không bị lỗi 500.
3. **Race 3 — Tài xế bấm `Accept` (hoặc `Start`) đồng thời Hành khách bấm `Cancel`:**
   - **Nếu Accept vs. Cancel:** `Accept` chuyển Trip sang `ACCEPTING`, nhả DB lock rồi mới gọi REST `confirm` sang Driver. Trong lúc đó nếu `Cancel` chạy thắng và đổi Trip sang `COMPENSATING`, thì sau khi REST `confirm` trả về, bước thứ hai của `Accept` thực hiện CAS `WHERE id = $1 AND status = 'ACCEPTING'` sẽ có `rowCount = 0` -> trả `409 ACCEPT_CANCELLED`! Driver lỡ lên `ON_TRIP` nhưng vì `Trip` đã ở `COMPENSATING` kèm `driver_id` và `reservation_id`, Reconciler lập tức gửi `driver.release` để giải phóng tài xế về `AVAILABLE`.
   - **Nếu Start vs. Cancel:** Cả hai cùng cạnh tranh trực tiếp trên 1 dòng của bảng `trips` ở `trip-db` (`ACCEPTED -> IN_PROGRESS` vs. `ACCEPTED -> COMPENSATING`). PostgreSQL chỉ cho đúng 1 bên thắng: nếu `Start` thắng -> `Cancel` nhận `409 TOO_LATE_TO_CANCEL`; nếu `Cancel` thắng -> `Start` nhận `409 CONFLICT`.
4. **Race 4 — Message đến muộn / đảo thứ tự (`payment.void` trước `payment.authorize`, hoặc `driver.release` trễ):**
   - `payment.void` đến khi chưa từng có bản ghi Payment -> tạo ngay dòng **Tombstone `VOIDED`**. Khi `payment.authorize` đến sau -> thấy dòng `VOIDED` -> từ chối và trả `payment.authorize_rejected_cancelled`.
   - `driver.release` của chuyến A đến trễ khi tài xế đã nhận chuyến B (`reservation_id` mới) -> `driver-service` kiểm tra `WHERE current_trip_id = $2 AND reservation_id = $3` không khớp -> trả `STALE_RELEASE`, tài xế của chuyến B hoàn toàn bình yên vô sự.

---

## Phần 6: Bộ 20 Câu hỏi & Trả lời Vấn đáp Chuyên sâu

Dưới đây là 20 câu hỏi trọng tâm giảng viên hay hỏi khi chấm đồ án Hệ phân tán (đối chiếu trực tiếp với `plan_DS03_v5.md` §11.2 và bộ câu hỏi các chương).

---

#### Câu 1: Tại sao nhóm dùng **Saga Orchestration** (do `trip-service` điều phối) thay vì **Two-Phase Commit (2PC)** hay **Saga Choreography**?
- **Không dùng 2PC:** 2PC yêu cầu các DB phải giữ khóa (lock) tài nguyên trên cả `trip-db`, `payment-db`, `driver-db` xuyên suốt quá trình chờ mạng (blocking protocol). Nếu một node chết ở Phase 2 hoặc coordinator chết, toàn bộ hệ thống bị treo khóa (blocking), làm giảm nghiêm trọng tính sẵn sàng (Availability) và hiệu năng.
- **Chọn Saga Orchestration thay vì Choreography:** Quy trình đặt xe có nhiều nhánh rẽ phức tạp (authorize → match → rematch tối đa 3 lần → accept/confirm → cancel/compensate đồng bộ 3 nơi → timeout 90s). Dùng Orchestration đặt toàn bộ state machine tập trung tại `trip-service` giúp dễ đọc luồng, dễ theo dõi trạng thái tổng thể (`saga_status`, `comp_*_ack`), tránh vòng lặp sự kiện chéo nhau giữa các service như ở Choreography.

#### Câu 2: Tại sao phải dùng **Transactional Outbox Pattern**? Nếu sửa DB xong rồi gọi `channel.publish()` trực tiếp thì gặp lỗi gì?
- Đó là **Dual-Write Problem (Bài toán ghi kép không nguyên tử)**. DB và RabbitMQ là 2 hệ thống khác nhau, không thể gộp vào 1 transaction.
  - Nếu **Publish trước khi DB Commit**: nếu DB rollback thì các service khác đã nhận được tin giả!
  - Nếu **DB Commit xong rồi mới Publish**: nếu service bị kill/sập điện đúng ở khoảng giữa 2 lệnh này (crash window), dữ liệu DB đã thay đổi nhưng message vĩnh viễn biến mất -> chuyến đi kẹt mãi mãi.
- **Cách DS03 giải quyết:** `trip-service`, `payment-service`, `driver-service`, `matching-service` ghi thay đổi nghiệp vụ và ghi message vào bảng `outbox` trong **cùng một DB transaction ACID** (`insertOutbox`). Sau đó `startOutboxPoller` (`src/common/src/outbox.ts`) chạy nền cứ 500ms đọc bảng `outbox` (`FOR UPDATE SKIP LOCKED`), publish lên RabbitMQ có xác nhận rồi mới cập nhật `SENT`.

#### Câu 3: Có Outbox rồi tại sao vẫn cần **Inbox Pattern (`processed_messages`)**? Vì sao nói là **Effectively-once** chứ không phải **Exactly-once delivery**?
- Vì mạng và broker chỉ đảm bảo **At-least-once delivery** (giao ít nhất 1 lần). Outbox Poller có thể gửi lặp (ví dụ: đã publish lên RabbitMQ thành công nhưng server crash đúng trước dòng `UPDATE outbox SET status = 'SENT'`, khi bật lại nó sẽ publish lần 2), hoặc RabbitMQ redeliver khi mất kết nối trước khi nhận `ack`.
- Do đó phía nhận dùng bảng `processed_messages(event_id PRIMARY KEY)` trong **cùng transaction** xử lý nghiệp vụ (`INSERT INTO processed_messages ... ON CONFLICT DO NOTHING`).
- Ta gọi đây là **Effectively-once processing** (hiệu quả như xử lý 1 lần): bản tin trên mạng vẫn có thể đến nhiều lần (*At-least-once*), nhưng kết hợp **Inbox deduplication** + **Business Idempotency** khiến tác động lên dữ liệu nghiệp vụ chỉ xảy ra **duy nhất 1 lần**.

#### Câu 4: Tại sao câu lệnh `UPDATE drivers ... WHERE id = $3 AND status = 'AVAILABLE'` đảm bảo không bao giờ gán trùng tài xế mà không cần dùng khóa ứng dụng hay `SELECT ... FOR UPDATE` trước?
- Trong PostgreSQL (mức cô lập mặc định `READ COMMITTED`), một câu lệnh `UPDATE` đơn lẻ tự động đặt **row-level exclusive lock** lên dòng thỏa mãn `id = $3`.
- Nếu 2 transaction từ `matching-service` #1 và #2 cùng chạy lệnh này đồng thời: Transaction A đến trước khóa dòng đó, sửa `status = 'RESERVED'`, commit. Transaction B bị chặn chờ Transaction A xong; ngay khi A commit, PostgreSQL đánh giá lại mệnh đề `WHERE` trên phiên bản dữ liệu mới nhất -> thấy `status` giờ là `'RESERVED'` (không còn `'AVAILABLE'`) -> trả về `rowCount = 0` cho B. Nhờ đó chỉ có **tối đa 1 người thắng** (Invariant I01).

#### Câu 5: Tại sao khi tài xế bấm Nhận chuyến (`POST /trips/:id/accept`), `trip-service` phải chuyển sang **`ACCEPTING`** rồi mới gọi REST sang `driver-service`, mà không giữ DB transaction mở luôn khi gọi REST?
- **Không giữ DB transaction khi gọi mạng (HTTP):** Nếu mạng chậm hoặc `driver-service` treo 2 giây, giữ transaction sẽ giữ luôn row lock trên bảng `trips` và chiếm connection trong DB pool (`max: 10`), dễ gây nghẽn toàn service (connection pool exhaustion) hoặc deadlock nếu có request `cancel` gọi tới.
- **Vai trò trạng thái `ACCEPTING`:** Đóng vai trò khóa logic (CAS) `DRIVER_ASSIGNED -> ACCEPTING` để ngăn không cho request `accept` hoặc `reject` thứ 2 nhảy vào cùng lúc, đồng thời ghi dấu `accepting_since` để nếu `trip-service` crash ngay sau khi gọi `confirm` thành công thì có dấu vết mà đối soát/bù trừ.

#### Câu 6: **Fencing Token** (`reservationId` + `reservationVersion`) là gì? Tại sao chỉ dùng `tripId` là không đủ?
- Fencing Token là một thẻ định danh/số phiên bản tăng đơn điệu gắn vào mỗi lượt cấp tài nguyên (`reservation_id` UUID và `reservation_version` tăng +1 mỗi lần `reserve`).
- **Ví dụ nếu chỉ dùng `tripId`:** Giả sử tài xế X được gán cho chuyến T1 lần 1 (sau đó bị timeout/reject và được giải phóng), rồi giả sử có tình huống chuyến T1 rematch lại trúng tài xế X lần 2 (hoặc gói tin `release` của lần giữ chỗ cũ bị kẹt mạng đến muộn khi tài xế đã chuyển sang giữ chỗ mới). Nếu chỉ kiểm tra `tripId`, gói tin `release` cũ hoặc `confirm` cũ có thể vô tình hủy/xác nhận nhầm phiên giữ chỗ mới.
- Với Fencing Token, `driver-service` kiểm tra khớp cả `current_trip_id`, `reservation_id` và `reservation_version` (`confirm` kiểm tra cả 3, `release` kiểm tra `tripId` + `reservationId`; khác `reservationId` thì trả `STALE_RELEASE` không làm gì cả).

#### Câu 7: Tại sao khi hủy chuyến phải chuyển sang **`COMPENSATING`** và chờ đủ ACK thay vì đặt `CANCELLED` ngay lập tức?
- Vì hủy chuyến trên hệ thống phân tán là một chuỗi hành động bất đồng bộ ở 3 nơi (`matching.cancel_attempt`, `driver.release`, `payment.void`). Nếu vừa gửi lệnh đi mà đặt ngay `CANCELLED`:
  1. Hành khách thấy app báo "Đã hủy" và được phép đặt chuyến mới ngay (vì index `one_active_trip` chỉ kiểm tra `NOT IN ('PAID', 'CANCELLED')`), trong khi tiền của chuyến cũ có thể chưa kịp void hoặc tài xế chưa kịp giải phóng.
  2. Nếu `payment-service` lúc đó đang sập, việc đặt `CANCELLED` sớm sẽ khiến background job bỏ qua không biết cần phải gửi lại lệnh `payment.void` -> tạo ra **tiền bị giữ oan (orphan hold)** hoặc **tài xế bị kẹt trạng thái `RESERVED` vĩnh viễn**.
- Vì vậy phải giữ ở `COMPENSATING` và chỉ lên `CANCELLED` khi đã nhận đủ `comp_match_ack`, `comp_driver_ack`, `comp_payment_ack` (Invariant I05).

#### Câu 8: **Điểm chốt (Pivot Transaction)** trong dự án nằm ở đâu? Trước Pivot và sau Pivot xử lý lỗi khác nhau thế nào?
- Điểm chốt (Pivot) là thao tác **Bắt đầu chuyến (`POST /trips/:id/start` chuyển `ACCEPTED -> IN_PROGRESS`)** tại `trip-service/src/app.ts`.
- **Trước Pivot (`REQUESTED` -> `ACCEPTED`):** Hành khách chưa lên xe di chuyển. Nếu có lỗi, timeout hoặc hủy -> thực hiện **Backward Recovery (Saga Compensation)**: hoàn trả mọi thứ về trạng thái ban đầu (`matching.cancel_attempt`, `driver.release`, `payment.void`).
- **Sau Pivot (`IN_PROGRESS` -> `COMPLETED` -> `PAID`):** Chuyến xe đã thực sự chạy trên thực tế. Không được hủy chuyến hay `void` tiền nữa (gọi `/cancel` trả `409 TOO_LATE_TO_CANCEL`). Nếu bước `payment.capture` gặp sự cố kỹ thuật -> thực hiện **Forward Recovery**: giữ `COMPLETED` (`paymentStatus = 'CAPTURE_PENDING'`) và kiên trì retry/replay cho đến khi trừ tiền thành công lên `PAID`.

#### Câu 9: **Tombstone** trong `payment-service` và `matching-service` giải quyết vấn đề gì?
- Giải quyết vấn đề **Thông điệp đến sai thứ tự (Out-of-order messages)** khi hủy đồng thời:
  - **Ở `payment-service`:** Hành khách đặt chuyến xong hủy ngay lập tức. Lệnh `payment.void` vì lý do mạng có thể đến `payment-service` **trước** lệnh `payment.authorize`. Nếu bỏ qua vì "chưa thấy payment", lát sau `payment.authorize` đến sẽ giữ tiền của một chuyến đã hủy! Vì vậy `payment.void` chèn một **Tombstone** `status = 'VOIDED', amount = 0`. Khi `payment.authorize` đến muộn nhìn thấy Tombstone này sẽ trả về `payment.authorize_rejected_cancelled` thay vì giữ tiền.
  - **Ở `matching-service`:** Lệnh `matching.cancel_attempt` đến trước `matching.find_driver` sẽ chèn ngay dòng `match_attempts` với `status = 'CANCEL_REQUESTED'` (tombstone). Khi `matching.find_driver` đến muộn, câu lệnh `ON CONFLICT (trip_id, attempt) DO NOTHING` giữ nguyên trạng thái `CANCEL_REQUESTED`, ngăn không cho tìm xe nữa.

#### Câu 10: Cơ chế **Retry 3 tầng (`1s -> 5s -> 15s`) và DLQ** hoạt động thế nào? Tại sao không dùng `channel.nack(msg, false, true)`?
- Nếu dùng `nack(requeue=true)` khi gặp lỗi DB hoặc lỗi code, RabbitMQ lập tức đẩy message quay lại đầu queue và gửi lại cho consumer trong vòng chưa tới 1 mili-giây -> tạo thành **vòng lặp vô hạn (poison pill / tight loop)** làm CPU tăng 100% và nghẽn toàn bộ các message hợp lệ phía sau.
- **Cách DS03 làm:** Dùng **Dead-Letter Exchange (DLX) kết hợp Per-Queue TTL**:
  - Có 3 retry queue có thời gian sống (`x-message-ttl`) là `1s`, `5s`, `15s`, cấu hình `x-dead-letter-routing-key` trỏ ngược về main queue (`src/common/src/rabbit.ts`, `trip-service/src/consumer.ts`, `payment-service/src/consumer.ts`, `notification-service/src/consumer.ts`).
  - Gặp lỗi tạm thời lần 1 -> đẩy vào `.retry.1s` (sau 1s tự hết hạn rớt về main queue); lần 2 -> `.retry.5s`; lần 3 -> `.retry.15s`; quá 3 lần (hoặc gặp lỗi vĩnh viễn như sai JSON/Zod schema) -> đẩy sang `.dlq` để con người/admin kiểm tra và replay sau khi sửa lỗi.

#### Câu 11: Tại sao ứng dụng phải tự quản lý `retryCount` / `x-retry-count` trên AMQP header và **chờ Publisher Confirm xong mới ACK** bản tin gốc?
- **Vì sao tự quản lý `retryCount`:** RabbitMQ có header `x-death`, nhưng theo thiết kế của nhóm (`plan_DS03_v5.md` §5.5), tự ghi rõ `retryCount` / `x-retry-count` giúp logic kiểm tra ngân sách retry trong code tường minh và độc lập, còn `x-death` để chẩn đoán.
- **Vì sao Confirm publish rồi mới ACK bản tin gốc:** Nếu `ack` bản tin gốc trước rồi mới publish sang retry queue/DLQ mà đúng lúc đó server crash hoặc mất kết nối RabbitMQ -> bản tin biến mất hoàn toàn! Ngược lại, chờ `channelWrapper.publish(...)` / `sendToQueue(...)` callback thành công (Publisher Confirm) rồi mới `ack` bản tin gốc: trường hợp xấu nhất là crash giữa lúc Confirm và ACK thì message bị lặp 1 bản ở consumer, và **Inbox (`processed_messages`)** sẽ lọc trùng an toàn tuyệt đối (không bao giờ mất tin).

#### Câu 12: Hai instance `matching-service` chạy song song chia việc và phục hồi lỗi cho nhau như thế nào?
- **Chia tải (Load Balancing):** Cả 2 container (`matching-service` và `matching-service-2`) cùng lắng nghe trên một queue `matching.commands` theo mô hình **Competing Consumers** (`prefetch=5`), nên RabbitMQ tự phân phát lệnh đều cho cả 2.
- **Phục hồi lỗi (Lease Recovery):** Cả 2 cùng kết nối tới `matching-db`. Khi một worker lấy 1 `match_attempt` để xử lý, nó lấy bằng `FOR UPDATE SKIP LOCKED` và đặt **Lease 15 giây** (`claimed_until = now() + 15s`, `claim_token = UUID`). Nếu container #1 bị kill giữa chừng khi đang giữ lease, sau 15 giây `claimed_until < now()`, job nền của container #2 (chạy mỗi 500ms trong `matching-service/src/jobs.ts`) tự động giành lại công việc đó với `claim_token` mới để xử lý tiếp.

#### Câu 13: Tại sao `matching-service` phải lưu `candidate_driver_id` và `reservation_id` xuống DB **trước khi** gọi HTTP `reserve` sang `driver-service`?
- Giả sử `matching-service` gọi `reserve` với `reservationId = R1` sang `driver-service` thành công, nhưng **bị crash trước khi kịp lưu `R1` xuống `matching-db`**. Khi khởi động lại (hoặc instance #2 tiếp quản), nếu nó tự sinh một `reservationId = R2` mới để tìm xe tiếp, tài xế cũ vẫn đang bị khóa bởi `R1` ở `driver-service` (bị mồ côi 30 giây), hoặc sinh ra 2 giữ chỗ cho cùng 1 lượt match.
- Bằng cách lưu `candidate_driver_id` và `reservation_id = R1` xuống `matching-db` **trước khi** gọi mạng, nếu crash xảy ra sau khi REST thành công:
  - Worker mới đọc DB thấy đã có `R1` -> gọi lại `POST /internal/drivers/:id/reserve` với đúng `R1`. `driver-service` nhận ra trùng `(driverId, tripId, R1)` nên trả về `200 OK` (Idempotent) chứ không tạo giữ chỗ mới.
  - Nếu chuyến bị hủy trong lúc worker đang gọi REST, worker xử lý `CANCEL_REQUESTED` đọc được `R1` trong DB nên biết chính xác cần gọi `release` cho ai và mã giữ chỗ nào.

#### Câu 14: Hệ thống phát hiện tài xế rớt mạng bằng cách nào? Tại sao sau 30s mất heartbeat chỉ chuyển `AVAILABLE -> OFFLINE` mà **không** chuyển `RESERVED` hay `ON_TRIP` sang `OFFLINE`?
- **Cơ chế phát hiện:** Web UI (`App.tsx`) của tài xế gửi `PUT /drivers/me/location` mỗi **5 giây** (đóng vai trò Heartbeat cập nhật `last_seen_at = now()`). Background job trong `driver-service/src/jobs.ts` kiểm tra mỗi 10 giây: tài xế `AVAILABLE` nào có `last_seen_at < now() - 30s` bị chuyển thành `OFFLINE`, và API tìm xe chỉ lấy tài xế có `last_seen_at >= now() - 60s`.
- **Tại sao không ép `RESERVED` / `ON_TRIP` về `OFFLINE`:**
  - Nếu tài xế đang `RESERVED` mà rớt mạng: việc hết hạn giữ chỗ đã có **TTL 30s (`reserved_until`)** và phát sự kiện `driver.reservation_expired` để `trip-service` điều phối tìm xe khác đồng bộ. Nếu job heartbeat tự ý ép về `OFFLINE` mà không báo cho `trip-service` sẽ gây lệch trạng thái giữa 2 service.
  - Nếu tài xế đang `ON_TRIP` (đã đón khách): trên thực tế tài xế có thể đi vào hầm/khu vực mất sóng 4G tạm thời trong lúc chở khách; tự ý hủy hoặc chuyển `OFFLINE` giữa chuyến sẽ phá hỏng chuyến đi đang chạy!

#### Câu 15: Làm sao theo vết (Distributed Tracing) một yêu cầu đi qua nhiều microservices và RabbitMQ?
- Mọi request đi vào `api-gateway` đều được gắn một `X-Correlation-ID` (UUID v4).
- Gateway chuyển tiếp header `x-correlation-id` sang service; `trip-service` lưu nó vào cột `trips.correlation_id` và nhét vào trường `correlationId` của mọi RabbitMQ `Envelope`, đồng thời gắn `causationId = messageTruoc.eventId` để lần theo chuỗi nhân quả (*Event A sinh ra Command B sinh ra Event C*).
- Tất cả log (Pino structured JSON) đều in ra `service`, `instanceId`, `correlationId`, `tripId`, `eventId`, `operation`. Khi debug hoặc demo, chỉ cần chạy `scripts/logs-by-trip.ps1 <tripId>` là gom được toàn bộ nhật ký xuyên suốt từ Gateway → Trip → Payment → Matching → Driver → Notification.

#### Câu 16: Hệ thống bảo mật thế nào ở tầng biên và tầng dịch vụ? (Đối chiếu Specification §4.5)
- **Xác thực & Mật khẩu:** Hash mật khẩu bằng `bcryptjs` (cost 12), dùng dummy hash chống timing attack ở `/auth/login`. JWT `HS256` thời hạn ngắn 15 phút (`iss: 'ds03'`, `aud: 'ride'`), secret lấy từ `.env` (không đưa lên Git, `.env.example` chỉ chứa mẫu).
- **Phòng thủ nhiều lớp (Defense in Depth):**
  - `api-gateway` verify JWT, kiểm tra RBAC (`PASSENGER` vs `DRIVER`), Rate Limiting, giới hạn body 10 KB, chặn `/internal/*`, xóa header giả mạo (`x-user-id`, `x-user-role`, `x-internal-token`).
  - **Service phía sau không tin Gateway mù quáng:** Mọi business service đều tự gọi `authenticate(req)` kiểm tra lại JWT và **kiểm tra Ownership** (ví dụ `trip-service` `GET /trips/:id` kiểm tra `passenger_id === req.user.userId || driver_id === req.user.userId`, `payment-service` kiểm tra `passenger_id === req.user.userId`).
  - Endpoint `/internal/*` dùng `INTERNAL_TOKEN` so sánh bằng `crypto.timingSafeEqual`.

#### Câu 17: Điểm nghẽn cổ chai (Bottleneck) và Điểm lỗi đơn (SPOF) của kiến trúc hiện tại là gì? Khi tăng số instance `matching-service` lên thì sao?
- **SPOF (Single Point of Failure):** Trong phạm vi đồ án trên 1 máy (Docker Compose), các thành phần hạ tầng như **RabbitMQ (1 node)**, **API Gateway (1 node)**, và mỗi **PostgreSQL DB (1 node cho từng service)** là SPOF. Nếu bản thân RabbitMQ hoặc 1 DB chết hẳn và hỏng volume thì luồng liên quan dừng lại. (Các service xử lý nghiệp vụ có outbox nên nếu service chết mà DB còn, dữ liệu vẫn được bảo toàn để phục hồi sau khi restart).
- **Bottleneck khi scale `matching-service`:** Dù `matching-service` có thể chạy 2, 3 hay nhiều instance, tất cả các instance vẫn gọi REST về **một `driver-service` và một `driver-db`** duy nhất để tranh chấp `UPDATE drivers ... WHERE status = 'AVAILABLE'`. Do đó `driver-db` (và số lượng kết nối pool) là điểm nghẽn cổ chai; tăng quá nhiều instance `matching-service` khi ít tài xế sẽ làm tăng tỷ lệ xung đột `409` chứ không tăng tốc tuyến tính.

#### Câu 18: Nếu tắt ngang một service (như `payment-service` trong E03) hoặc restart RabbitMQ giữa chừng thì hệ thống phản ứng ra sao?
- **Trường hợp tắt `payment-service` sau khi tài xế bấm Complete (`E03`):**
  - `trip-service` vẫn cập nhật Trip sang `COMPLETED` (`paymentStatus: CAPTURE_PENDING`) và lưu lệnh `payment.capture` vào `outbox`, rồi đẩy sang RabbitMQ `payment.commands`.
  - Vì `payment-service` đang tắt, message nằm an toàn trong hàng đợi `payment.commands` trên RabbitMQ (nhờ `durable: true`, `persistent: true`). Người dùng vẫn xem được chi tiết chuyến và UI không bị sập.
  - Ngay khi chạy `docker compose up -d payment-service`, `payment-service` kết nối lại RabbitMQ, nhận message `payment.capture`, trừ tiền `CAPTURED`, trả reply `payment.captured`, và `trip-service` chốt chuyến sang `PAID`, đồng thời `notification-service` gửi thông báo cho 2 người.
- **Trường hợp tắt RabbitMQ:** Các REST API vẫn nhận yêu cầu và lưu `outbox` xuống PostgreSQL (trạng thái `PENDING`), chỉ tạm thời báo `/dependencies` là broker `down`. Khi RabbitMQ lên lại (dữ liệu hàng đợi còn nhờ volume `rabbit-data`), `Outbox Poller` ở các service tự động đẩy toàn bộ tin nhắn tồn đọng đi tiếp.

#### Câu 19: Mô hình nhất quán của DS03 là gì? Liên hệ định lý **CAP / PACELC**?
- Theo **CAP Theorem**: Khi xảy ra phân vùng mạng (Partition - P) giữa các service, không thể vừa đảm bảo tính nhất quán tức thời toàn cục (C) vừa đảm bảo sẵn sàng (A):
  - **Trong nội bộ 1 Service (ví dụ `driver-service` / `driver-db`):** Chọn **CP** (Consistency + Partition Tolerance) bằng PostgreSQL ACID để đảm bảo bất biến tuyệt đối (không bao giờ 1 tài xế nhận 2 chuyến).
  - **Xuyên giữa các Microservices (`trip` ↔ `payment` ↔ `driver` ↔ `notification`):** Chọn **AP + Eventual Consistency** (dựa trên mô hình **BASE**: *Basically Available, Soft state, Eventually consistent*). Ngay cả khi `notification-service` hay `payment-service` đang tắt, `trip-service` vẫn sẵn sàng nhận yêu cầu và ghi `outbox`, sau đó hội tụ về nhất quán cuối cùng qua Saga và Reconciler.

#### Câu 20: Tại sao không dùng `occurredAt` (giờ vật lý) để kiểm tra sự kiện mới/cũ mà phải dùng `version`, `aggregateVersion`, `reservationVersion`?
- Theo lý thuyết Chương 6 (*Clock Synchronization*), đồng hồ vật lý trên các máy/container khác nhau luôn tồn tại **Clock Drift** (trôi đồng hồ) và **Clock Skew** (độ lệch). Do đó không thể khẳng định sự kiện A có `occurredAt` nhỏ hơn sự kiện B thì chắc chắn xảy ra trước.
- Thay vào đó, dự án dùng số phiên bản tăng đơn điệu (**Logical Sequence / Version Numbers**): `trips.version`, `drivers.reservation_version`, `envelope.aggregateVersion`, `match_attempt`. Mọi kiểm tra CAS (`WHERE version = ...`) và Fencing Token đều dựa vào số nguyên tăng dần tại nguồn sự thật (Authoritative DB), hoàn toàn miễn nhiễm với sai lệch đồng hồ vật lý.

---

## Phần 7: Kịch bản 9 bước Demo bắt buộc & Lệnh thực chiến

Theo `COURSE PROJECT SPECIFICATION.md` (§7.4) và `plan_DS03_v5.md` (§9), buổi bảo vệ cần trình diễn đủ **9 tình huống** dưới đây (thời gian ~7–10 phút):

| # | Yêu cầu Specification | Cách thực hiện & Bằng chứng chỉ cho thầy xem |
| :---: | :--- | :--- |
| **1** | **Khởi động các service độc lập** | Chạy `npm.cmd run up` (hoặc `docker compose ps`), kiểm tra `http://localhost:8080/health`. Mở log thấy mỗi container có `SERVICE_NAME` và `INSTANCE_ID` riêng. |
| **2** | **Tài xế online (Available)** | Đăng nhập Driver trên Web UI (`driver@demo.local` / `DemoPass123!`), bật Online -> UI gửi `PUT /drivers/me/status` và tự động gửi heartbeat `PUT /drivers/me/location` mỗi 5 giây. |
| **3** | **Hành khách đặt chuyến** | Đăng nhập Passenger ở trình duyệt khác (`passenger1@demo.local`), chọn điểm đón/đến tại Hà Nội và bấm Đặt chuyến -> Xem `POST /trips` (có `Idempotency-Key`), Trip chuyển `REQUESTED -> SEARCHING`, hiển thị `correlationId`. |
| **4** | **Matching chọn tài xế** | Xem log của `matching-service` và `matching-service-2` (hoặc RabbitMQ UI tại `http://localhost:15672`), thấy lệnh `matching.find_driver` được 1 instance xử lý, gọi `/internal/drivers/:id/reserve`, Trip lên `DRIVER_ASSIGNED`. |
| **5** | **Tài xế chấp nhận và hoàn thành chuyến** | Trên Driver UI bấm **Chấp nhận (`accept`)** -> **Bắt đầu (`start`)** -> **Hoàn thành (`complete`)**. Quan sát trạng thái chuyển `ACCEPTED -> IN_PROGRESS -> COMPLETED -> PAID`, Payment chuyển `CAPTURED`, cả 2 bên nhận Notification đúng 1 lần. |
| **6** | **2 hành khách cùng đặt 1 tài xế (Concurrency)** | Chạy lệnh `npm.cmd run test:concurrency` (gồm `c01.ts` và `c02.ts`). Chỉ ra trong kết quả (`artifacts/c01.json`): 2 khách cùng đặt khi có 1 tài xế -> **đúng 1 chuyến thắng** (`DRIVER_ASSIGNED`), chuyến thua tự hoàn tiền về `CANCELLED`; và test `c02.ts` bắn 10 request song song cho 1 khách -> **1 thành công, 9 nhận HTTP 409**. |
| **7** | **Dừng 1 service giữa luồng nghiệp vụ** | Khi chuyến đang `IN_PROGRESS`, chạy `powershell -ExecutionPolicy Bypass -File scripts/kill-service.ps1 payment-service`, rồi cho tài xế bấm **Hoàn thành (`complete`)**. Chỉ ra Trip dừng ở `COMPLETED` với `paymentStatus: CAPTURE_PENDING` và message `payment.capture` đang nằm chờ an toàn trong queue `payment.commands` trên RabbitMQ UI. |
| **8** | **Chứng minh Retry / Queue / Compensation** | Dùng kịch bản E02 (hủy chuyến thấy `COMPENSATING -> CANCELLED`, Payment `VOIDED`, Driver `AVAILABLE`) hoặc bật chaos để xem message đi qua `.retry.1s / .retry.5s / .retry.15s` vào `.dlq`. |
| **9** | **Khởi động lại service và xử lý tiếp** | Chạy `docker compose up -d payment-service`. Quan sát `payment-service` tự kết nối RabbitMQ, lấy tin `payment.capture` đang chờ, xử lý trừ tiền `CAPTURED` đúng 1 lần, đẩy Trip lên `PAID` và gửi thông báo. |

### Bộ lệnh thao tác nhanh khi demo & kiểm thử

```powershell
# 1. Khởi chạy toàn bộ hệ thống + seed tài khoản demo (UI :3000, Gateway :8080, RabbitMQ :15672)
npm.cmd run up

# 2. Chạy tự động các kịch bản E2E (E01: Happy path, E02: Cancel/Compensation, E03: Kill/Restart Payment, E04: Reject/Rematch)
npm.cmd run e2e -- E01
npm.cmd run e2e -- E02
npm.cmd run e2e -- E03
npm.cmd run e2e -- E04

# 3. Chạy kiểm thử đồng thời (C01: 2 khách 1 xe, C02: 10 booking song song 1 khách)
npm.cmd run test:concurrency

# 4. Gom toàn bộ log xuyên suốt các container của 1 chuyến đi theo Trip ID
powershell -ExecutionPolicy Bypass -File scripts/logs-by-trip.ps1 <trip-uuid>

# 5. Giả lập crash service và bật lại
powershell -ExecutionPolicy Bypass -File scripts/kill-service.ps1 payment-service
docker compose up -d payment-service

# 6. Làm sạch toàn bộ DB/volume để demo lại từ đầu
powershell -ExecutionPolicy Bypass -File scripts/reset-demo.ps1
```
