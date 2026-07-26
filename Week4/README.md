# Week 4 Report

**Intern:** Đinh Công Thịnh

**Team:** Platform - Adtech

**Duration:** Week 4

---

# 1. Overview

Trong tuần thứ tư, em tập trung vào ba nhóm kiến thức quan trọng của Java Backend: **Database**, **Logging** và **Java I/O & Async I/O**. Đây là tuần nối tiếp các phần nền tảng trước (Java Core, Collections, Design Patterns, Testing), chuyển dần sang các thành phần hệ thống mà ứng dụng backend phải làm việc hàng ngày.

Với Database, em tìm hiểu MySQL/PostgreSQL, tối ưu SQL bằng EXPLAIN, Index (B+Tree), Normalization, Transaction, ACID và Isolation Levels. Với Logging, em nắm SLF4J/Logback, Log Levels, Appenders, Structured Logging, Log Aggregation và ảnh hưởng của logging tới hiệu năng. Với I/O, em học Blocking vs Non-blocking, Java NIO/NIO.2, Selector, Event Loop, Memory-mapped File và Zero-copy — những kỹ thuật giúp backend phục vụ nhiều kết nối đồng thời với ít Thread hơn.

Qua tuần này, em nhận ra điểm chung của cả ba nhóm: hệ thống phải xử lý dữ liệu **đúng** (Database/ACID), **quan sát được** khi có sự cố (Logging), và không bị “nghẽn” vì chờ I/O chậm hơn CPU rất nhiều lần (NIO/Async). Em cố gắng không chỉ nhớ định nghĩa, mà hiểu mỗi khái niệm sinh ra để giải quyết vấn đề gì trong backend thực tế.

---

# 2. Learning Summary

| Area | Topics | What I Understood | Status |
|---|---|---|---|
| Database | MySQL/PostgreSQL, EXPLAIN, Index/B+Tree, Normalization, Transaction, ACID, Isolation | Database không chỉ lưu dữ liệu mà còn đảm bảo consistency, tốc độ truy vấn và an toàn khi nhiều Transaction chạy song song; Index và Normalization giải quyết hai bài toán khác nhau | Nắm ý tưởng chính, đã cài đặt, đã thực hành SQL + EXPLAIN cơ bản |
| Logging | SLF4J Facade, Logback/Log4j2, Levels, Appenders, Pattern, Structured Logging, ELK | SLF4J tách API khỏi implementation; Level/Appender/Pattern là ba lớp riêng; Structured + Centralized Logging là điều kiện để debug hệ thống nhiều service | Đã thực hành Logger trong Spring Boot |
| Java I/O & NIO | Blocking vs Non-blocking, Channel/Buffer, Selector, Event Loop, NIO.2, Zero-copy | I/O chậm hơn CPU là gốc rễ; Non-blocking ≠ Asynchronous; Selector/Event Loop giúp ít Thread phục vụ nhiều kết nối | Nắm khái niệm, cần luyện code thêm |
| Async I/O nâng cao | Callback Hell, CompletableFuture, Reactive Streams/Backpressure, Async File I/O, Direct Buffer | Lập trình theo Event khác tư duy tuần tự; Backpressure tránh OOM; Zero-copy/`sendfile()` giảm copy thừa khi truyền dữ liệu lớn | Đọc hiểu lý thuyết, chưa áp dụng sâu |

---

# 3. Learning Details

## 3.1 Database

**MySQL & PostgreSQL**

Cả hai đều là RDBMS dùng SQL, tổ chức dữ liệu theo bảng với Primary Key / Foreign Key. MySQL thiên về tốc độ và sự đơn giản (web app vừa/nhỏ); PostgreSQL tuân thủ chuẩn SQL chặt hơn và giàu tính năng nâng cao (JSON, Window Function, CTE...). Khi cài đặt cần quan tâm port (3306 / 5432), đặt password cho superuser ngay, và tạo user riêng cho ứng dụng thay vì dùng root trong code.

Trong Spring Boot, kết nối đi qua JDBC + Connection Pool (thường là HikariCP). Em hiểu Pool quan trọng vì mở/đóng kết nối TCP tới Database rất đắt: Pool giữ sẵn một nhóm connection tái sử dụng, tránh tạo mới cho mỗi request.



---

**SQL Optimization & EXPLAIN**

Database không chạy SQL đúng theo thứ tự viết. Query Optimizer phân tích câu lệnh và chọn Execution Plan có chi phí ước tính thấp nhất dựa trên thống kê (số dòng, Index hiện có, phân bố giá trị...). Optimizer cân nhắc: có nên dùng Index không, JOIN bảng nào trước, có cần sort trung gian không.

`EXPLAIN` giúp xem plan trước khi chạy thật. Các cột em chú ý:

| Cột | Ý nghĩa |
|---|---|
| `type` | Cách truy cập: `ALL` (full scan), `ref`, `range`, `const`... |
| `key` | Index thực sự được dùng (NULL = không dùng Index) |
| `rows` | Số dòng ước tính phải đọc |
| `Extra` | `Using filesort`, `Using temporary`... |

**Ghi nhớ:** `type = ALL` và `key = NULL` gần như chắc chắn là Full Table Scan — dấu hiệu cần Index hoặc viết lại câu truy vấn. Nên `EXPLAIN` các SQL chậm trước khi tối ưu “mù”.

---

**Index (B+Tree)**

Index giống mục lục sách: tìm theo B+Tree với độ phức tạp khoảng O(log n) thay vì quét O(n). Trong InnoDB:

- Node trung gian chỉ chứa key + con trỏ định tuyến, không chứa dữ liệu thật.
- Node lá chứa dữ liệu (Clustered Index / PK) hoặc giá trị cột + con trỏ tới bản ghi (Secondary Index).
- Các node lá được liên kết theo thứ tự → range scan (`BETWEEN`, `>`, `ORDER BY`) đi ngang giữa các lá, không phải quay lại gốc mỗi lần.

Trade-off rõ ràng: SELECT nhanh hơn, nhưng mỗi INSERT/UPDATE/DELETE phải cập nhật cả Index → ghi chậm hơn và tốn dung lượng. Vì vậy không tạo Index cho mọi cột, chỉ cho cột thường xuất hiện trong WHERE, JOIN, ORDER BY, GROUP BY.

**Ghi nhớ:** Index đánh đổi tốc độ đọc lấy tốc độ ghi. Bảng users 10 triệu dòng mà `WHERE email = ...` không có Index sẽ Full Table Scan.

---

**Normalization**

Chuẩn hóa giảm dư thừa và tránh anomaly:

- **Update Anomaly:** cùng một thông tin lặp nhiều nơi → sửa sót → dữ liệu không nhất quán.
- **Insert Anomaly:** không thêm được bản ghi mới vì thiếu thông tin bắt buộc đi kèm.
- **Delete Anomaly:** xóa một dòng vô tình mất luôn thông tin khác.

1NF: mỗi ô một giá trị (không nhét `"0901,0902"` vào một cột). 2NF: mọi cột không khóa phụ thuộc toàn bộ khóa chính. 3NF: không phụ thuộc bắc cầu — ví dụ `orders(order_id, customer_id, customer_city)` nên tách `customer_city` sang bảng `customers`.

Đôi khi hệ thống chấp nhận **denormalization** có kiểm soát (đọc nhiều, ghi ít) để giảm JOIN. Normalization tối ưu cấu trúc; Index tối ưu tốc độ truy vấn — hai việc khác nhau.

**Ghi nhớ:** Chuẩn hóa quá mức cũng có giá (nhiều JOIN). Denormalization là đánh đổi có chủ đích, không phải sai thiết kế.

---

**Transaction, ACID & Isolation**

Transaction = hoặc tất cả thành công (`COMMIT`), hoặc tất cả hủy (`ROLLBACK`). Ví dụ chuyển tiền: trừ A rồi cộng B — nếu bước 2 lỗi mà không ROLLBACK thì tiền “bay”. Spring `@Transactional` tự BEGIN khi vào method, COMMIT khi xong, ROLLBACK khi có Exception.

ACID gắn với ví dụ chuyển tiền giúp em nhớ rõ hơn:

| Thuộc tính | Ý nghĩa trong chuyển tiền |
|---|---|
| Atomicity | Trừ A và cộng B cùng xảy ra hoặc cùng không |
| Consistency | Tổng số dư A + B trước/sau không đổi; thỏa constraint |
| Isolation | Transaction khác không thấy trạng thái “đã trừ A, chưa cộng B” |
| Durability | Sau COMMIT, số dư mới còn dù server tắt ngay |

Ba lỗi đồng thời em phân biệt bằng “đọc lại thấy gì”:

- **Dirty Read:** đọc dữ liệu chưa COMMIT → có thể là dữ liệu “ma” nếu bên kia ROLLBACK.
- **Non-repeatable Read:** cùng một dòng, hai lần đọc ra hai giá trị vì Transaction khác đã UPDATE + COMMIT ở giữa.
- **Phantom Read:** cùng điều kiện lọc, số dòng thay đổi vì có INSERT/DELETE + COMMIT ở giữa.

| Isolation Level | Dirty | Non-repeatable | Phantom |
|---|---|---|---|
| Read Uncommitted | Có | Có | Có |
| Read Committed | Không | Có | Có |
| Repeatable Read | Không | Không | Hiếm (InnoDB gần như tránh nhờ MVCC + Next-Key Lock) |
| Serializable | Không | Không | Không |

PostgreSQL mặc định Read Committed; MySQL InnoDB mặc định Repeatable Read. Isolation càng cao càng an toàn nhưng concurrency càng thấp vì khóa nhiều hơn.

**Ghi nhớ:** Thao tác liên quan chặt phải cùng Transaction; chọn Isolation Level = đánh đổi giữa đúng và nhanh.

---

## 3.2 Logging

**SLF4J, Logback, Log4j2**

Trước SLF4J, mỗi framework (Log4j, JUL, Logback...) có API riêng — đổi framework phải sửa hàng loạt chỗ gọi log, và thư viện bên thứ ba còn có thể dùng framework khác nhau. SLF4J là Facade: code chỉ gọi `Logger` / `LoggerFactory`, còn Logback hay Log4j2 là implementation phía sau.

- **Logback:** mặc định với Spring Boot, hiệu năng tốt.
- **Log4j2:** hỗ trợ Async Logger mạnh (LMAX Disruptor), cấu hình linh hoạt XML/JSON/YAML.

**Ghi nhớ:** Code nên phụ thuộc SLF4J, không gắn cứng Log4j/Logback API — đúng tinh thần Facade/DIP đã học ở tuần trước.

---

**Log Levels, Appenders & Pattern**

Levels theo thứ bậc: TRACE < DEBUG < INFO < WARN < ERROR. Bật một level sẽ ghi luôn mọi level nghiêm trọng hơn. Development thường DEBUG; Production nên INFO/WARN vì DEBUG/TRACE sinh quá nhiều log. Có thể cấu hình level riêng theo package (ví dụ root = INFO nhưng `com.example.payment` = DEBUG) để soi sâu một module mà không “ngập” cả hệ thống.

Appender quyết định đích đến:

- **Console:** tiện khi dev, không lưu lâu dài.
- **File / Rolling File:** lưu lâu; Rolling cắt theo size hoặc theo ngày, tránh một file phình vô hạn.
- **Async Appender:** đẩy log vào Queue, Thread riêng ghi ra đích — Thread xử lý request không chờ Disk I/O.

Pattern quyết định cấu trúc dòng log. Ví dụ đọc được:
`2026-07-22 09:30:15.123 INFO [http-nio-8080-exec-3] com.example.UserService - User login success. userId=15`
→ Timestamp, Level, Thread, Class, Message. Thread name rất hữu ích khi debug hệ thống đa luồng.

**Ghi nhớ:** Logger tạo nội dung; Appender quyết định ghi đi đâu; Pattern quyết định format — ba lớp tách biệt. Một Logger có thể gắn nhiều Appender cùng lúc.

---

**Structured Logging & Centralized Logging**

Log plain text dễ đọc bằng mắt nhưng khó để máy lọc — tìm `userId=15` trong hàng triệu dòng bằng regex dễ nhầm với số 15 xuất hiện ngẫu nhiên. Structured Logging (JSON/key-value) giúp máy query chính xác và thống kê (đếm order `status=SUCCESS` trong 1 giờ).

Ở hệ thống nhiều server/service, SSH từng máy mở từng file rất chậm. Mô hình phổ biến:

`Spring Boot → Logback (JSON) → File → Filebeat → Elasticsearch → Kibana`

Filebeat thu thập, Elasticsearch lưu + index để tìm nhanh, Kibana là giao diện lọc theo thời gian/từ khóa. Structured Logging là điều kiện thuận lợi để stack này hoạt động hiệu quả — đặc biệt với microservices.

**Ghi nhớ:** Logging ≠ Debug bằng IDE. Debug chỉ có khi đang phát triển; Log là nguồn gần như duy nhất để điều tra sự cố đã xảy ra trên Production.

---

**Performance Impact**

Mỗi dòng log phải format string + Disk I/O — I/O chậm hơn RAM rất nhiều. Cách giảm ảnh hưởng:

1. Production hạn chế DEBUG/TRACE.
2. Dùng Async Appender.
3. Tránh log trong vòng lặp lớn (ghi 1 lần tổng hợp thay vì từng phần tử).
4. Parameterized logging thay vì nối chuỗi:

```java
// Luôn tạo chuỗi dù DEBUG có được ghi hay không
logger.debug("User " + username + " logged in at " + time);

// SLF4J chỉ format khi DEBUG thực sự được ghi
logger.debug("User {} logged in at {}", username, time);
```

**Ghi nhớ:** Logging không miễn phí — cần cân bằng “đủ thông tin để debug” và “không làm chậm hệ thống”.

---

## 3.3 Java I/O & NIO

**Vì sao I/O quyết định throughput Backend**

Phần lớn thời gian xử lý request không nằm ở CPU tính toán, mà ở chờ I/O (Database, network, file). CPU tính bằng nano giây; I/O đĩa/mạng tính bằng milli giây — chậm hơn cả nghìn lần. Cách tổ chức thời gian chờ (block Thread hay để Thread làm việc khác) quyết định hệ thống phục vụ được bao nhiêu request đồng thời.

---

**Blocking vs Non-blocking**

| Tiêu chí | Blocking I/O | Non-blocking I/O |
|---|---|---|
| Khi chờ dữ liệu | Thread đứng chờ, không làm gì khác | Lời gọi trả về ngay |
| Số Thread cho nhiều kết nối | Nhiều (thường 1 Thread / kết nối) | Ít hơn nếu dùng Selector |
| Độ phức tạp | Đơn giản, code tuần tự | Phức tạp hơn |
| Rủi ro | Tốn RAM + Context Switching khi hàng chục nghìn kết nối | Busy Waiting nếu tự vòng lặp kiểm tra |

**Ghi nhớ:** Blocking = chờ. Non-blocking = không chờ, nhưng **bắt buộc** kết hợp Selector để tránh Busy Waiting.

---

**Java IO vs NIO, Selector & Event Loop**

Java IO dùng Stream (blocking, tuần tự từng byte/ký tự). Java NIO dùng **Channel** (đọc/ghi trên cùng một kết nối) + **Buffer** (đọc/ghi theo khối dữ liệu), hỗ trợ non-blocking.

Selector cho phép một Thread đăng ký theo dõi hàng nghìn Channel và hỏi OS một lần: “Channel nào sẵn sàng?” (OP_ACCEPT, OP_CONNECT, OP_READ, OP_WRITE). Thread chỉ xử lý danh sách rút gọn — đây là Multiplexing.

Event Loop = nhận Event → xử lý → chờ Event tiếp theo, thường chạy trên rất ít Thread (nền tảng Netty, Vert.x, Spring WebFlux). Single-threaded giúp giảm Context Switching và race condition, **miễn là** mỗi Event xử lý nhanh. Lỗi phổ biến nhất khi mới học: gọi Blocking I/O hoặc tính toán nặng trong Event Loop → nghẽn cả hệ thống, không riêng một kết nối.

**Ghi nhớ:** Selector không tự đọc/ghi dữ liệu — chỉ báo Channel sẵn sàng. Event Loop dựa trên Selector; tuyệt đối không block trong Event Loop.

---

**NIO.2, Memory-mapped File & Zero-copy**

Điểm em hay nhầm và đã làm rõ:

- **Non-blocking (NIO):** Thread tự chủ động hỏi lại qua Selector.
- **Asynchronous (NIO.2):** Thread giao việc cho OS/framework, được gọi lại qua Callback/`CompletionHandler` hoặc `Future` khi xong — không cần tự poll (`AsynchronousFileChannel`, `AsynchronousSocketChannel`).

Memory-mapped File ánh xạ file vào RAM qua `FileChannel.map()` → `MappedByteBuffer`, truy cập như mảng (`buffer.get(5000)`), giảm system call, hiệu quả với file lớn / random access.

Zero-copy giảm số lần copy trung gian khi truyền dữ liệu (ví dụ file → mạng). Trong Java: `FileChannel.transferTo()` tận dụng `sendfile()` của OS. Em so sánh mức độ “ít copy”:

| Cách | Mức copy (ước lượng) |
|---|---|
| Đọc vào Heap Buffer rồi ghi Socket | Nhiều: đĩa → OS → Heap → OS → mạng |
| Direct Buffer (`allocateDirect`) | Ít hơn: OS truy cập được vùng ngoài Heap |
| `transferTo()` + `sendfile()` | Ít nhất: gần như đĩa → mạng, không qua JVM |

Kỹ thuật này xuất hiện nhiều ở Kafka, Netty, Web/File Server phục vụ file lớn.

**Ghi nhớ:** High-performance I/O = giảm số Thread + giảm thời gian chờ + giảm số lần copy + giảm system call — không phải một kỹ thuật đơn lẻ.

---

## 3.4 Event Loop & Async I/O

**Single-threaded Event Processing**

Event Loop đơn giản gồm: Event Queue + vòng lặp lấy Event ra xử lý + Selector/OS là nguồn sinh Event. Một Thread xử lý tuần tự nhiều Event của nhiều kết nối — khác hẳn mô hình 1 Thread / 1 kết nối. Điều kiện bắt buộc vẫn là: handler phải ngắn, không chèn Blocking.

---

**Callback Hell & CompletableFuture**

Khi nhiều bước Async nối tiếp (bước sau phụ thuộc kết quả bước trước), Callback lồng nhau tạo Callback Hell: thụt lề sâu, mất luồng logic, lỗi xử lý rải rác từng tầng. `CompletableFuture` (tương tự Promise) nối chuỗi:

- `thenApply` — nhận kết quả trước, trả kết quả mới
- `thenAccept` — xử lý kết quả cuối
- `exceptionally` — gom lỗi một nơi

Code đọc gần như tuần tự dù bên dưới vẫn Async.

**Ghi nhớ:** Callback Hell là vấn đề cấu trúc/đọc được, không phải Async “sai”; CompletableFuture giải quyết cách viết, không thay đổi bản chất bất đồng bộ.

---

**Reactive Streams & Backpressure**

Reactive Streams xử lý dữ liệu theo luồng bất đồng bộ: Publisher, Subscriber, Subscription, Processor. Nếu Publisher phát 100.000 dòng/giây trong khi Subscriber chỉ ghi file được 1.000 dòng/giây mà không kiểm soát, buffer phình → có thể Out of Memory. Backpressure: Subscriber `request(n)` báo khả năng tiếp nhận; Publisher chỉ phát đúng số đó rồi chờ request tiếp.

**Ghi nhớ:** Backpressure = Subscriber kéo theo khả năng xử lý, không để Publisher đẩy ào ạt.

---

**Async File I/O & Zero-copy nâng cao**

`AsynchronousFileChannel` nhận kết quả bằng `Future` (tự kiểm tra `isDone()`) hoặc `CompletionHandler` (được gọi tự động). Quan trọng với Event Loop: đọc file Blocking trên Event Loop Thread sẽ kẹt toàn bộ; Async File I/O để I/O chạy “phía sau”.

Direct Buffer cấp phát ngoài Heap JVM để OS truy cập trực tiếp; kết hợp `sendfile()` đạt mức Zero-copy cao nhất trong các cách em so sánh ở phần trên.

**Ghi nhớ:** Lập trình Async chạy theo thứ tự Event xảy ra, không theo thứ tự dòng code từ trên xuống. Hiểu vấn đề gốc (I/O chậm hơn CPU) giúp nhớ vì sao cần từng kỹ thuật, thay vì học thuộc rời rạc.

---

# 4. Practice

**Database:** Em tạo database mẫu Student Management: tạo bảng, CRUD, SELECT/JOIN/GROUP BY/ORDER BY. Em dùng `CREATE INDEX` kết hợp `EXPLAIN` để so sánh Execution Plan trước/sau khi có Index (quan sát `type`, `key`, `rows` thay đổi như thế nào), và thực hành `BEGIN` / `COMMIT` / `ROLLBACK` để thấy Transaction bảo vệ tính toàn vẹn khi một câu lệnh trong chuỗi bị lỗi.

**Logging:** Em tạo Logger bằng SLF4J trong Spring Boot, thử các level TRACE → ERROR, đổi `logging.level.root` để quan sát lọc log. Em cấu hình ghi đồng thời Console + File, chỉnh Pattern (Timestamp, Thread, Logger, Message), ghi Exception bằng `log.error()` để xem Stack Trace, và thử ghi lượng log lớn với các Level khác nhau để cảm nhận ảnh hưởng hiệu năng. Em cũng thử parameterized logging `{}` để hiểu vì sao cách này tốt hơn nối chuỗi.

**I/O / Async:** Em chủ yếu đọc hiểu lý thuyết, tự so sánh Blocking vs Non-blocking, Non-blocking vs Asynchronous, vai trò Selector/Event Loop, và các API NIO.2 / `transferTo()` / Direct Buffer. Phần này em chưa tự viết nhiều demo chạy được; tuần tới sẽ luyện bằng ví dụ nhỏ để củng cố.

---

# 5. Reflection and Difficulties

Tuần này lượng kiến thức rộng và trừu tượng hơn các tuần trước. Database buộc em nghĩ về tính đúng khi nhiều request ghi cùng lúc; Logging buộc em nghĩ về quan sát hệ thống khi không còn debug bằng IDE; I/O buộc em nghĩ về tài nguyên Thread và độ trễ.

Khó khăn lớn nhất nằm ở nhóm Non-blocking / Asynchronous / Event Loop / Backpressure — dễ nhầm khái niệm và khó hình dung nếu chưa có demo chạy thật. Em cố gắng học bằng cách luôn hỏi: “Kỹ thuật này giải quyết nút thắt nào của I/O chậm hơn CPU?” Cách này giúp em liên kết Index với Full Table Scan, Async Appender với Disk I/O, Selector với Busy Waiting, Backpressure với OOM.

Một số phần cần luyện thêm: viết SQL có Index và đọc EXPLAIN thành thạo (không chỉ biết `type=ALL` là xấu), cấu hình Logback (Rolling/Async + JSON), và tự code ví dụ Selector / CompletableFuture / AsynchronousFileChannel.

---

