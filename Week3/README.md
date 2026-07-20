# BÁO CÁO THỰC TẬP - TUẦN 3
**Thực tập sinh:** Đinh Công Thịnh  
**Bộ phận:** Platform - Adtech  
**Thời gian:** Tuần 3  
**Chủ đề:** Java Concurrency & Docker Fundamentals  

---

## 1. OVERVIEW (TỔNG QUAN)
Trong tuần học thứ 3, em tập trung nghiên cứu hai mảng kiến thức bổ trợ cực kỳ quan trọng cho lập trình viên Backend trong môi trường thực tế:
*   **Java Concurrency (Lập trình đa luồng nâng cao):** Tìm hiểu vòng đời của Thread, cơ chế Thread Pool (`ExecutorService`), các phương pháp đồng bộ hóa dữ liệu để giải quyết Race Condition (`synchronized`, `Lock`, `Atomic`) và tư duy bất đồng bộ cơ bản với `CompletableFuture`.
*   **Docker Fundamentals (Đóng gói và vận hành ứng dụng):** Tiếp cận các khái niệm về ảo hóa dạng Container, phân tích kiến trúc Docker, Dockerfile, cơ chế Layering, Storage, Networking và cách quản lý multi-container với Docker Compose.

---

## 2. LEARNING SUMMARY (BẢNG TỔNG HỢP TIẾN ĐỘ)

| Lĩnh vực | Nội dung tìm hiểu | Chi tiết bản chất đã nắm | Trạng thái |
| :--- | :--- | :--- | :--- |
| **Java Concurrency** | Vòng đời Thread & Quản lý | Hiểu các trạng thái từ `NEW` đến `TERMINATED`, phân biệt `start()` và `run()`. | Đã hoàn thành |
| | Thread Pool & ExecutorService | Cơ chế tái sử dụng luồng thông qua hàng đợi `BlockingQueue` để tiết kiệm tài nguyên. | Đã hoàn thành |
| | Đồng bộ hóa (Synchronization) | Hiểu bản chất Race Condition và cách giải quyết bằng khóa bi quan/khóa lạc quan. | Đã hoàn thành |
| | Lớp Atomic (Atomic classes) | Cơ chế không dùng khóa (lock-free) dựa trên cơ chế CAS. | Đã hoàn thành |
| | CompletableFuture | Lập trình bất đồng bộ (Async) song song hóa các tác vụ độc lập. | Đã hoàn thành |
| | Reactive Programming (Basic) | Mô hình lập trình bất đồng bộ theo hướng dữ liệu (data stream), kết hợp với event-driven và non-blocking I/O. | Hiểu khái niệm |
| **Docker** | Container & Architecture | Phân biệt Container vs VM — container dùng chung kernel của Host, khởi động nhanh và nhẹ. | Đã hoàn thành |
| | Dockerfile | Nắm vững cấu trúc và các chỉ thị phổ biến: `FROM`, `WORKDIR`, `COPY`, `RUN`, `EXPOSE`, `CMD`. | Đã hoàn thành |
| | Image Layering & Optimization | Cơ chế Union File System, cơ chế Layer Cache và kỹ thuật Multi-stage build. | Đã hoàn thành |
| | Storage & Networking | Phân biệt Volume/Bind Mount; Nắm cơ chế Port Mapping và Bridge Network. | Đã hoàn thành |
| | Docker Compose | Cách quản lý, phối hợp chạy nhiều Container qua file `docker-compose.yml`. | Đã hoàn thành |

---

## 3. LEARNING DETAILS (CHI TIẾT KIẾN THỨC)

### 3.1 Java Concurrency
#### a. Vòng đời Thread & Quản lý luồng
*   **Vòng đời (Thread Lifecycle):** Trải qua các trạng thái `NEW` (vừa tạo bằng `new Thread()`), `RUNNABLE` (sau khi gọi `.start()`), `BLOCKED` (chờ khóa), `WAITING` (chờ vô thời hạn), `TIMED_WAITING` (chờ có thời hạn như `Thread.sleep()`), và `TERMINATED` (hoàn thành).
*   **Phân biệt `start()` và `run()`:** Gọi `.run()` chỉ là thực thi tuần tự method bình thường trên luồng hiện tại. Gọi `.start()` sẽ khiến JVM yêu cầu hệ điều hành tạo một Native Thread mới; Thread này sau đó sẽ thực thi phương thức `run()` để chạy song song.
*   **Hạn chế của việc tạo Thread thủ công:** Tạo quá nhiều Thread dẫn đến lỗi tràn bộ nhớ `OutOfMemoryError` (mỗi thread tốn ~1MB Stack) và nghẽn CPU do phải đổi cảnh liên tục (Context Switching).

#### b. Cơ chế hoạt động của Thread Pool & ExecutorService
*   **Ý tưởng chính:** Tạo ra một số lượng Thread cố định và giữ sống chúng (`corePoolSize`). Khi có tác vụ mới (Task), thay vì `new Thread()`, ta đẩy Task vào một hàng đợi an toàn đa luồng (`BlockingQueue`). Các Thread rảnh trong Pool sẽ tự nhặt Task ra xử lý.
*   **Lợi ích:** Tiết kiệm chi phí khởi tạo/hủy luồng trên hệ điều hành và giúp hạn chế quá tải khi lượng tác vụ tăng đột biến.

#### c. Cơ chế đồng bộ hóa (Synchronization)
*   **Race Condition:** Xảy ra khi nhiều luồng đồng thời đọc/ghi vào một vùng dữ liệu chung (Shared State) dẫn đến sai lệch kết quả do các thao tác ghi đè lên nhau (ví dụ: thao tác tăng biến `count++` thực chất gồm 3 bước: Đọc -> Tính -> Ghi).
*   **So sánh các cơ chế giải quyết:**
    *   `synchronized`: Đồng bộ mức đơn giản nhất (Implicit Lock). `synchronized` sử dụng Monitor Lock của Object: chỉ thread giữ Monitor của đối tượng (ví dụ `synchronized(this)` là khóa `this`) mới được thực thi đoạn code đồng bộ; do đó khóa là trên object/monitor chứ không trực tiếp trên phương thức. An toàn nhưng cứng nhắc và có thể ảnh hưởng hiệu năng.
    *   `ReentrantLock`: Cơ chế khóa thủ công linh hoạt hơn, cho phép thử lấy khóa (`tryLock()`) hoặc cài đặt thời gian chờ tối đa (`tryLock(timeout)`) để tránh hiện tượng Deadlock.
    *   `Atomic Classes (AtomicInteger,...)`: Không dùng cơ chế khóa (lock-free) và sử dụng cơ chế phần cứng **CAS (Compare-And-Swap)** để thực hiện các phép toán nhỏ trên biến đơn lẻ một cách an toàn với hiệu năng cao (lưu ý: lock-free không đồng nghĩa wait-free).

#### d. CompletableFuture & Reactive Programming
*   **CompletableFuture:** Hỗ trợ lập trình bất đồng bộ (Asynchronous) giúp song song hóa các công việc độc lập (như gọi đồng thời 3 API để gom dữ liệu cho 1 trang Dashboard) và ghép kết quả lại; khi các tác vụ độc lập có thể chạy song song, tổng thời gian thường gần bằng thời gian của tác vụ chạy lâu nhất.
*   **Reactive Programming:** Mô hình lập trình bất đồng bộ theo hướng dữ liệu (data streams), thường kết hợp với event-driven và non-blocking I/O; nó giúp xử lý tải lớn bằng cách tránh block thread khi chờ I/O.

---

### 3.2 Docker Fundamentals
*   **Container vs Virtual Machine:** Virtual Machine (VM) phải chạy trên một hệ điều hành khách riêng (Guest OS), khởi động chậm và tốn RAM. Container của Docker đóng gói ứng dụng và dùng chung kernel của Host OS; cơ chế containerization chính dựa trên Linux Namespaces và cgroups, giúp khởi động nhanh và tiết kiệm tài nguyên.
*   **Kiến trúc Docker:** Gồm các thành phần chính: Docker Client (nhận lệnh từ dev) và Docker Daemon (tiến trình nền quản lý). Docker Daemon quản lý Image, Container, Volume và Network; luồng thao tác thường là: Docker Client → Docker Daemon → Image → Container (và các tài nguyên liên quan như Volume, Network).
*   **Cơ chế Layering & Cache:** Một Docker Image gồm nhiều layer read-only, thường tương ứng với các bước trong Dockerfile; nhờ Union File System các layer được ghép thành hệ thống file đồng nhất. Khi build lại, Docker tái sử dụng cache cho những layer không thay đổi; nhưng nếu một layer thay đổi thì layer đó và tất cả các layer phía sau nó sẽ được rebuild. Một số chỉ thị như `EXPOSE` hay `CMD` chủ yếu ảnh hưởng metadata hơn là nội dung filesystem.
*   **Storage (Lưu trữ):** Mặc định khi Container bị xóa, dữ liệu bên trong sẽ mất sạch. Docker giải quyết bằng:
    *   `Volume`: Vùng lưu trữ do Docker tự quản lý, an toàn và độc lập với vòng đời Container (thường dùng cho Database).
    *   `Bind Mount`: Gắn trực tiếp một thư mục từ máy thật vào Container (tiện lợi cho việc dev chỉnh sửa code/file cấu hình nhanh).
*   **Networking:** Giúp các Container liên lạc với nhau. Mặc định dùng mạng `bridge` (nằm trên cùng một host); Docker cũng hỗ trợ nhiều driver mạng khác nhau để kết nối container giữa các host.
*   **Docker Compose:** Giúp điều phối và khởi chạy cụm ứng dụng gồm nhiều Container (ví dụ: 1 app Java + 1 MySQL + 1 Redis) bằng một file cấu hình duy nhất `docker-compose.yml`.

---

## 4. PRACTICAL PRACTICE (THỰC HÀNH THỰC TẾ)
Em tập trung thực hành viết các ví dụ nhỏ, độc lập để trực quan hóa lý thuyết và đọc/mô phỏng cấu trúc dự án mẫu thay vì tự viết các project lớn để đảm bảo kiểm soát tốt code của mình.

### 4.1 Thực hành Java Concurrency (Các ví dụ cô đọng)

#### a. Quan sát Race Condition & Giải pháp sửa lỗi
Em viết một chương trình đơn giản: có 2 Thread cùng tăng một biến đếm chung lên 10,000 lần. 

*   **Khi chạy không đồng bộ (Không an toàn):** Kết quả in ra luôn nhỏ hơn 20,000 và thay đổi liên tục sau mỗi lần chạy (Race Condition).
*   **Khi sửa lỗi:** Em thử nghiệm lần lượt 3 giải pháp để so sánh sự khác biệt:
    1.  Dùng từ khóa `synchronized` bọc khối logic.
    2.  Dùng `ReentrantLock` bọc thủ công với khối `try-finally`.
    3.  Chuyển biến đếm sang `AtomicInteger`.

```java
// Ví dụ thực hành so sánh 3 cơ chế đồng bộ hóa
import java.util.concurrent.atomic.AtomicInteger;
import java.util.concurrent.locks.Lock;
import java.util.concurrent.locks.ReentrantLock;

public class SyncComparisonDemo {
    private int syncCount = 0;
    private int lockCount = 0;
    private final AtomicInteger atomicCount = new AtomicInteger(0);
    
    private final Lock lock = new ReentrantLock();

    // 1. Dùng synchronized
    public synchronized void incrementWithSync() {
        syncCount++;
    }

    // 2. Dùng Lock thủ công
    public void incrementWithLock() {
        lock.lock();
        try {
            lockCount++;
        } finally {
            lock.unlock(); // Đảm bảo luôn unlock kể cả khi lỗi
        }
    }

    // 3. Dùng Atomic (Không dùng khóa, dựa trên CAS)
    public void incrementWithAtomic() {
        atomicCount.incrementAndGet();
    }
}
```
*   **Kết quả rút ra:** Cả 3 cách đều cho ra kết quả chính xác tuyệt đối là 20,000. Tuy nhiên, dùng `AtomicInteger` thường chạy nhanh hơn vì không tốn chi phí khóa luồng (lock-free).

#### b. Thực hành ExecutorService (Tái sử dụng luồng)
Em thực hành tạo một `FixedThreadPool` giới hạn 2 Thread để xử lý tuần tự 4 tác vụ gửi log click quảng cáo.

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class ExecutorPractice {
    public static void main(String[] args) {
        ExecutorService pool = Executors.newFixedThreadPool(2);

        for (int i = 1; i <= 4; i++) {
            final int taskId = i;
            pool.submit(() -> {
                String threadName = Thread.currentThread().getName();
                System.out.println("Ghi log click #" + taskId + " qua: " + threadName);
                try { Thread.sleep(200); } catch (InterruptedException e) { }
            });
        }
        pool.shutdown();
    }
}
```
*   **Kết quả rút ra:** Chỉ có đúng 2 Thread tên `pool-1-thread-1` và `pool-1-thread-2` luân phiên nhau xử lý hết cả 4 tác vụ, chứng minh cơ chế tái sử dụng luồng thành công.

#### c. Thực hành CompletableFuture (Chạy song song)
Giả lập tình huống gọi đồng thời 2 API độc lập: Lấy thông tin Chiến dịch quảng cáo (Ad Campaign) và Lấy thông tin Ngân sách (Budget), sau đó gộp kết quả lại.

```java
import java.util.concurrent.CompletableFuture;

public class AsyncPractice {
    public static void main(String[] args) {
        long start = System.currentTimeMillis();

        // Chạy bất đồng bộ tác vụ 1
        CompletableFuture<String> campaignFuture = CompletableFuture.supplyAsync(() -> {
            try { Thread.sleep(300); } catch (Exception e) {} // Giả lập gọi API mất 0.3s
            return "Chiến dịch Tết 2026";
        });

        // Chạy bất đồng bộ tác vụ 2
        CompletableFuture<String> budgetFuture = CompletableFuture.supplyAsync(() -> {
            try { Thread.sleep(400); } catch (Exception e) {} // Giả lập gọi API mất 0.4s
            return "Ngân sách: 50M";
        });

        // Đợi cả 2 hoàn thành và kết hợp kết quả
        CompletableFuture<String> result = campaignFuture.thenCombine(budgetFuture, 
            (campaign, budget) -> campaign + " - " + budget);

        System.out.println("Kết quả: " + result.join());
        System.out.println("Tổng thời gian chạy song song: " + (System.currentTimeMillis() - start) + " ms");
    }
}
```
*   **Kết quả rút ra:** Tổng thời gian thực thi chỉ mất khoảng hơn 400ms (gần bằng thời gian của tác vụ chạy lâu nhất) thay vì mất 700ms nếu chạy tuần tự, khi các tác vụ thực sự độc lập và có thể chạy song song.

---

### 4.2 Thực hành Docker (Đọc hiểu & Vận hành lệnh cơ bản)

#### a. Phân tích cấu trúc Dockerfile mẫu của dự án Java Backend
Em đã đọc và phân tích cấu trúc một file Dockerfile tối ưu hóa kích thước dựa trên cơ chế Multi-stage Build:

```dockerfile
# Giai đoạn 1: Build ứng dụng (Dùng Image chứa đầy đủ Maven + JDK)
FROM maven:3.9.6-eclipse-temurin-21 AS builder
WORKDIR /app
COPY pom.xml .
# Tận dụng cache để tải trước dependency nếu file pom không đổi
RUN mvn dependency:go-offline 
COPY src ./src
RUN mvn clean package -DskipTests

# Giai đoạn 2: Tạo Image chạy thực tế (Chỉ dùng JRE siêu nhẹ)
FROM eclipse-temurin:21-jre-alpine
WORKDIR /run
# Chỉ copy đúng file jar đã build xong từ Stage 1 sang
COPY --from=builder /app/target/adtech-app.jar app.jar
EXPOSE 8080
CMD ["java", "-jar", "app.jar"]
```
*   **Phân tích điểm tối ưu:** 
    *   Sử dụng `eclipse-temurin:21-jre-alpine` giúp dung lượng Image cuối cùng giảm đáng kể so với việc bao gồm cả JDK và Maven.
    *   Tách phần `mvn dependency:go-offline` trước khi copy mã nguồn `src` để tận dụng cơ chế Layer Cache của Docker khi sửa đổi code Java.

#### b. Vận hành các lệnh Docker cơ bản bằng Terminal
Em đã đọc, phân tích và mô phỏng quy trình sử dụng các lệnh Docker cơ bản trong môi trường học/thử nghiệm.
*   `docker build -t adtech-app:v1 .` : Đọc Dockerfile ở thư mục hiện tại để tạo Image `adtech-app:v1`.
*   `docker run -d -p 8080:8080 --name my-running-app adtech-app:v1` : Khởi chạy Container dưới nền (`-d`), ánh xạ cổng 8080 của host vào cổng 8080 của Container và đặt tên Container là `my-running-app`.
*   `docker ps` : Liệt kê các Container đang chạy để kiểm tra trạng thái hoạt động và cổng kết nối.
*   `docker stop my-running-app` : Gửi tín hiệu dừng an toàn tới Container đang chạy.
*   `docker compose up -d` : Đọc file cấu hình `docker-compose.yml` để khởi tạo, kết nối mạng và chạy đồng thời các dịch vụ (ví dụ: ứng dụng Spring Boot và Redis).

---

## 5. REFLECTION & DIFFICULTIES (TỰ SỰ & KHÓ KHĂN)
*   **Khó khăn 1 (Đa luồng):** Ban đầu em gặp khó khăn khi hình dung cơ chế quản lý của JVM và sự khác nhau thực tế giữa các trạng thái `BLOCKED` và `WAITING`. Sau khi vẽ sơ đồ lifecycle và tự viết code debug, em đã hiểu `BLOCKED` là trạng thái thụ động chờ giật khóa (synchronized), còn `WAITING` là chủ động dừng chờ tín hiệu từ luồng khác.
*   **Khó khăn 2 (Bất đồng bộ):** Cú pháp Functional Programming của `CompletableFuture` (`thenApply`, `thenCombine`,...) ban đầu khá rối mắt do em quen viết kiểu tuần tự. Em đã vượt qua bằng cách chia nhỏ từng bước xử lý thay vì viết chuỗi xích (method chaining) quá dài ngay từ đầu.
*   **Khó khăn 3 (Docker):** Docker là mảng kiến thức hoàn toàn mới nên việc hình dung sự liên kết giữa Image, Container và Network khá trừu tượng. Sau khi phân tích kỹ mối quan hệ: **"Dockerfile là công thức -> Image là món ăn đóng hộp -> Container là mở hộp ra ăn"**, em đã nắm vững bản chất vận hành của nó.

---

