# Week 2 Report

**Intern:** Dinh Cong Thinh

**Team:** Platform - Adtech

**Duration:** Week 2

---

# 1. Overview

Sau tuần đầu tiên tập trung vào Java Core và Linux Fundamentals, sang tuần thứ hai em tiếp tục học sâu hơn các kiến thức nền tảng phục vụ cho Java Backend, gồm **Collections**, **Concurrent Collections**, **Design Patterns** và **Testing**.

Nếu tuần 1 giúp em củng cố lại các khái niệm cốt lõi như OOP, SOLID, Interface, Abstract class, Exception Handling và các thao tác Linux cơ bản, thì tuần 2 giúp em hiểu rõ hơn cách code Java được tổ chức, vận hành và kiểm thử trong thực tế. Nội dung tuần này không chỉ dừng ở việc biết cách sử dụng API, mà tập trung nhiều hơn vào việc hiểu cơ chế bên trong, ví dụ như ArrayList resize như thế nào, HashMap dùng `hashCode()` và `equals()` ra sao, vì sao cần ConcurrentHashMap trong môi trường nhiều thread, và Testing ảnh hưởng thế nào đến cách thiết kế class.

Trong quá trình học, em chủ yếu đọc tài liệu, xem ví dụ minh họa và đọc hiểu một số đoạn code/test cơ bản. Qua đó, em bắt đầu hình thành cách học hiệu quả hơn: không chỉ ghi nhớ định nghĩa, mà cố gắng hiểu vấn đề mà mỗi kiến thức sinh ra để giải quyết.

---

# 2. Learning Summary

| Area | Topics | What I Understood | Status |
|---|---|---|---|
| Collections | ArrayList, HashMap, HashSet, equals/hashCode | Hiểu cơ chế hoạt động bên trong và vì sao cần override đúng equals/hashCode khi dùng custom object | Nắm được cơ bản, cần thực hành thêm |
| Concurrent Collections | ConcurrentHashMap, BlockingQueue | Hiểu vì sao cần collection thread-safe và cách BlockingQueue hỗ trợ Producer - Consumer | Nắm ý tưởng chính |
| Design Patterns | Singleton, Factory, Observer, Strategy | Hiểu mỗi pattern sinh ra để giải quyết vấn đề gì, đặc biệt là Factory vs Strategy | Nắm ý tưởng, chưa áp dụng nhiều |
| Testing | JUnit 5, Mockito, Integration Test, Coverage | Hiểu mục tiêu của Unit Test, Mocking, Integration Test và giới hạn của Coverage | Đọc hiểu ví dụ cơ bản,có thể viết test case rồi, cần tự luyện thêm |

---

# 3. Learning Details

## 3.1 Collections

**ArrayList Internals**

ArrayList xây dựng trên mảng Object[] tự quản lý việc mở rộng (resize) khi đầy — copy toàn bộ dữ liệu sang mảng mới lớn hơn. get(index) là O(1), nhưng insert/remove ở giữa là O(n) vì phải dịch chuyển phần tử. Cần phân biệt size (số phần tử thực tế) và capacity (sức chứa trước khi resize).

**Ghi nhớ:** ArrayList phù hợp khi cần truy cập theo index hoặc thêm ở cuối, không phù hợp khi chèn/xóa nhiều ở giữa.

---

**HashMap Internals**

HashMap dùng hash table gồm nhiều bucket: hashCode() xác định bucket, equals() kiểm tra chính xác phần tử trong bucket. Từ Java 8, bucket quá nhiều phần tử (collision) sẽ chuyển từ linked list sang red-black tree để tăng tốc tìm kiếm. Khi vượt load factor, HashMap tự resize và phân bố lại dữ liệu.

**Ghi nhớ:** HashMap nhanh trung bình O(1), nhưng hiệu quả phụ thuộc vào hashCode(), equals() và cách phân bố dữ liệu vào bucket.

---

**HashSet Internals**

HashSet thực chất dùng HashMap bên trong — phần tử là key, value chỉ là object giả. add() dựa vào hashCode()/equals() để kiểm tra phần tử đã tồn tại chưa.

**Ghi nhớ:** HashSet = HashMap chỉ dùng key. Muốn hoạt động đúng với custom object thì bắt buộc override đúng equals() và hashCode().

---

**HashCode & Equals Contract**

== so sánh reference, equals() so sánh nội dung, hashCode() hỗ trợ phân nhóm vào bucket. Quy tắc bắt buộc: hai object equals() = true thì phải cùng hashCode(); ngược lại cùng hashCode() chưa chắc equals() = true (collision).

**Ghi nhớ:** Khi dùng object làm key HashMap hoặc phần tử HashSet, equals() và hashCode() phải được override cùng nhau, nếu không dữ liệu có thể bị lưu/tìm sai.

---

## 3.2 Concurrent Collections

**ConcurrentHashMap**

HashMap thường không an toàn khi nhiều thread cùng đọc/ghi. Collections.synchronizedMap() khóa toàn bộ Map nên giảm hiệu năng. ConcurrentHashMap dùng cơ chế đồng bộ chi tiết hơn (CAS + khóa phạm vi nhỏ), cho phép nhiều thread thao tác song song tốt hơn.

**Ghi nhớ:** ConcurrentHashMap phù hợp hơn HashMap/synchronizedMap khi cần Map thread-safe với nhiều thao tác đọc/ghi đồng thời.

---

**BlockingQueue**

Queue thường cần Consumer tự kiểm tra liên tục (busy waiting), tốn CPU. BlockingQueue tự block: take() chờ khi rỗng, put() chờ khi đầy — đóng vai trò buffer điều tiết tốc độ giữa Producer và Consumer, thường dùng trong thread pool, xử lý request, gửi email, ghi log.

**Ghi nhớ:** BlockingQueue = Queue + thread-safe + cơ chế chờ khi rỗng/đầy, phù hợp cho mô hình Producer-Consumer.

---

## 3.3 Design Patterns

**Singleton Pattern**

Đảm bảo toàn chương trình chỉ có 1 instance (VD: configuration, logger, connection manager) bằng cách ẩn constructor, lưu instance static và cung cấp getInstance(). Dễ bị lạm dụng, tạo global state, tăng coupling, làm unit test khó hơn.

**Ghi nhớ:** Singleton hữu ích khi cần 1 instance dùng chung, nhưng lạm dụng sẽ làm code khó test và khó mở rộng.

---

**Factory Pattern**

Gom logic tạo object (VD: VideoAd, BannerAd, PopupAd) vào một nơi thay vì để nhiều class tự if-else tạo object. Class sử dụng chỉ cần làm việc với interface/abstract type, không cần biết object cụ thể được tạo ra sao.

**Ghi nhớ:** Factory trả lời câu hỏi "tạo object nào?", tách logic khởi tạo ra khỏi logic nghiệp vụ.

---

**Observer Pattern**

Xây dựng quan hệ một-nhiều: khi Subject thay đổi trạng thái, các Observer đã đăng ký tự động được thông báo, không cần Subject gọi trực tiếp từng thành phần (VD: đơn hàng tạo xong → gửi email, SMS, cập nhật kho, ghi log). Nền tảng tư duy event-driven.

**Ghi nhớ:** Observer phù hợp khi 1 sự kiện xảy ra và nhiều thành phần khác nhau cần được thông báo/phản ứng.

---

**Strategy Pattern**

Đóng gói nhiều thuật toán/cách xử lý cùng 1 việc thành các class riêng cùng implement 1 interface (VD: PaymentStrategy cho Momo/Visa/PayPal), thay vì if-else ngày càng dài — tuân thủ Open/Closed Principle. Factory trả lời "tạo object nào", Strategy trả lời "dùng hành vi nào".

**Ghi nhớ:** Strategy phù hợp khi có 1 hành vi nhưng nhiều cách thực hiện, muốn đổi/mở rộng mà không sửa class chính.

---

## 3.4 Testing

**Unit Testing & JUnit 5**

Unit Test kiểm tra logic của 1 method/class nhỏ có đúng kỳ vọng không, dùng các assertion như assertEquals(), assertTrue(), assertThrows(). Một unit test tốt cần chạy nhanh, độc lập, không phụ thuộc database/file/API ngoài.

**Ghi nhớ:** Unit Test trả lời câu hỏi "logic của class/method này có đúng không?" trong phạm vi nhỏ và độc lập.

---

**Mocking**

Thay dependency thật (database, API thanh toán, email service) bằng object giả để test nhanh và ổn định hơn. Với Mockito: tạo mock bằng @Mock, giả lập kết quả bằng when().thenReturn(), kiểm tra lời gọi bằng verify().

**Ghi nhớ:** Mocking giúp cô lập logic cần test, tập trung vào class đang kiểm thử thay vì phụ thuộc hệ thống bên ngoài.

---

**Integration Testing**

Kiểm tra nhiều thành phần phối hợp (Controller, Service, Repository, Database) thay vì 1 class riêng lẻ. Trong Spring Boot dùng @SpringBootTest. Chạy chậm hơn Unit Test nhưng phát hiện được lỗi cấu hình, mapping request, query database.

**Ghi nhớ:** Unit Test kiểm tra từng phần riêng lẻ; Integration Test kiểm tra sự phối hợp giữa nhiều phần — không thay thế nhau.

---

**Test Coverage & Quality Metrics**

Coverage (line/branch/method, đo bằng JaCoCo) cho biết phần code đã được chạy qua khi test, không đảm bảo test có assertion đúng hay bao phủ đúng business logic.

**Ghi nhớ:** Coverage cao không đồng nghĩa test tốt — chất lượng test phụ thuộc việc có kiểm tra đúng hành vi quan trọng, bao phủ edge case/error case hay không.

---

# 4. Practice

Để củng cố kiến thức Testing, em có nhờ AI tạo một project Java cơ bản sử dụng Maven, JUnit 5 và Mockito. Project gồm một số class đơn giản như Calculator, DiscountService, PaymentService và OrderService.

Ở phần này, em chủ yếu đọc hiểu các ví dụ test được tạo sẵn hoặc được hỗ trợ tạo ở mức cơ bản, sau đó tự phân tích xem mỗi test đang kiểm tra điều gì.Đã luyện tập viết vài test case cơ bản.

Mặc dù chưa thể nói là đã thành thạo việc tự thiết kế test case từ đầu, phần thực hành này giúp em hình dung rõ hơn cách JUnit 5 và Mockito được sử dụng trong code Java thực tế. Em cũng nhận ra rằng muốn viết test tốt thì không chỉ cần biết cú pháp framework, mà còn phải hiểu logic nghiệp vụ, dependency giữa các class và các case quan trọng cần kiểm tra.

---

# 5. Learning Insights & Challenges

• **Học hiệu quả nhất khi hiểu bản chất vấn đề** (vì sao cần, bỏ đi thì sao, dùng ở đâu trong dự án thật) thay vì chỉ ghi nhớ khái niệm.

• **Khó khăn lớn nhất là xây dựng tư duy về cơ chế hoạt động bên trong**, không phải viết code — ví dụ chỉ thực sự hiểu ConcurrentHashMap khi hình dung được sự khác biệt giữa khóa toàn bộ Map và đồng bộ trên phạm vi nhỏ.

• **Với Testing, nhận ra Unit Test tốt không nằm ở số lượng hay tỉ lệ Coverage**, mà ở việc chọn đúng test case và cô lập được dependency — đây là phần cần luyện thêm nhiều.

---

