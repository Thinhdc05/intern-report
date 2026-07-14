# Week 1 Report

**Intern:** Dinh Cong Thinh

**Team:** Platform - Adtech

**Duration:** Week 1

---

# 1. Overview

Trong tuần đầu tiên, em tập trung vào hai nhóm kiến thức nền tảng cho Java Backend: **Java Core** và **Linux Fundamentals**. Với Java Core, em ôn lại các khái niệm quan trọng như OOP, SOLID, Interface, Abstract Class, Static, Collections, thread-safe alternatives và Exception Handling. Với Linux, em tìm hiểu các nhóm lệnh cơ bản phục vụ công việc backend như quản lý file, phân quyền, process, xử lý text, network utilities, system monitoring, shell scripting và system logs.

Qua tuần này, em nhận ra Java Core giúp em xây dựng tư duy thiết kế code, còn Linux giúp em hiểu môi trường mà ứng dụng backend sẽ chạy thực tế. Vì vậy, em không chỉ học cú pháp hoặc học lệnh riêng lẻ, mà cố gắng hiểu vấn đề phía sau: vì sao cần SOLID, khi nào dùng Interface thay vì Abstract Class, vì sao không nên lạm dụng Static, vì sao HashMap không thread-safe, hoặc vì sao backend developer cần biết đọc log, kiểm tra process và theo dõi tài nguyên hệ thống.

---

# 2. Learning Summary

| Area | Topics | What I Understood | Status |
|---|---|---|---|
| OOP & SOLID | Encapsulation, Abstraction, Inheritance, Polymorphism, SOLID | OOP là nền tảng để tổ chức object, còn SOLID là nguyên tắc giúp dùng OOP đúng hơn để code dễ mở rộng và bảo trì | Nắm được ý tưởng chính |
| Interface / Abstract / Static | CAN-DO vs IS-A, static thuộc về class | Hiểu khi nào nên dùng Interface, Abstract Class và vì sao không nên lạm dụng Static cho dữ liệu động | Cần luyện thêm qua code |
| Collections | ArrayList, LinkedList, HashMap, thread-safe alternatives | Hiểu sự khác nhau về performance và vì sao HashMap/ArrayList không thread-safe | Nắm cơ bản |
| Exception Handling | Checked/Unchecked, try-catch-finally, try-with-resources | Hiểu mục tiêu của exception handling là xử lý lỗi rõ ràng, không nuốt lỗi và không làm mất stack trace | Nắm cơ bản |
| Linux Fundamentals | File system, permissions, process, text processing, network, monitoring | Biết các nhóm lệnh backend thường dùng và hiểu ý nghĩa của permission, process, pipe, log | Đã đọc hiểu và thực hành lệnh cơ bản |

---

# 3. Learning Details

## 3.1 Java Core

Trong tuần này, em ôn lại các phần nền tảng của Java Core gồm OOP, SOLID, Interface, Abstract Class, Static, Collections và Exception Handling. Thay vì chỉ ghi nhớ định nghĩa, em cố gắng hiểu từng kiến thức giải quyết vấn đề gì khi thiết kế và maintain code.

- Với **OOP**, em hiểu rõ hơn vai trò của 4 tính chất chính. Encapsulation giúp bảo vệ trạng thái object, Abstraction giúp che giấu chi tiết triển khai, Inheritance giúp tái sử dụng code nhưng dễ gây tight coupling nếu lạm dụng, còn Polymorphism giúp cùng một hành vi có nhiều cách thực thi khác nhau. Em cũng phân biệt lại Overriding là runtime polymorphism, còn Overloading là compile-time polymorphism.

- Với **SOLID**, em hiểu đây không phải là tính chất mới của Java, mà là các nguyên tắc giúp áp dụng OOP đúng hơn. Ví dụ, SRP giúp tránh God Class, OCP hướng đến mở rộng bằng class mới thay vì sửa code cũ, LSP giúp tránh thiết kế kế thừa sai như `Ostrich extends Bird` nhưng không thể `fly()`, ISP khuyến khích chia nhỏ interface, còn DIP là nền tảng để hiểu Dependency Injection trong Spring Boot.

- Với **Interface, Abstract Class và Static**, em ghi nhớ cách phân biệt theo bản chất: Abstract Class phù hợp với quan hệ **IS-A**, còn Interface phù hợp với khả năng **CAN-DO**. Static thuộc về class chứ không thuộc về object, nên phù hợp cho constant hoặc utility method, nhưng không nên lạm dụng để lưu dữ liệu động vì dễ gây lỗi trong môi trường nhiều thread và làm code khó test.

- Với **Collections**, em nắm được sự khác nhau cơ bản về performance giữa `ArrayList`, `LinkedList` và `HashMap`. `ArrayList` mạnh ở truy cập theo index, `LinkedList` phù hợp hơn với thao tác thêm/xóa ở đầu hoặc cuối, còn `HashMap` dùng cơ chế hash để tìm kiếm trung bình O(1). Em cũng hiểu rằng `ArrayList` và `HashMap` không thread-safe, nên trong môi trường nhiều thread cần cân nhắc các lựa chọn như `ConcurrentHashMap`, `CopyOnWriteArrayList` hoặc `BlockingQueue` tùy bài toán đọc/ghi.

- Với **Exception Handling**, em phân biệt được Checked và Unchecked Exception, hiểu vai trò của `try-catch-finally`, `try-with-resources` và custom exception. Điểm em ghi nhớ nhất là không được nuốt exception bằng block `catch` rỗng, cần log lỗi phù hợp, catch exception cụ thể trước exception chung, và không nên dùng exception thay cho logic điều kiện thông thường.

---

## 3.2 Linux Fundamentals

Ở phần Linux, em tập trung vào các nhóm lệnh và khái niệm thường dùng khi vận hành hoặc debug ứng dụng backend. Em không chỉ học từng lệnh riêng lẻ, mà cố gắng hiểu nhóm lệnh đó phục vụ tình huống nào trong thực tế.

- Với **File System và Permissions**, em hiểu Linux bắt đầu từ root `/`, các thư mục như `/etc`, `/var`, `/home`, `/tmp`, `/proc` có vai trò khác nhau. Em cũng hiểu cách đọc permission theo user/group/others, cách dùng `chmod`, `chown`, `umask`, và vì sao permission quan trọng khi chạy script hoặc ghi log.

- Với **Process Management**, em làm quen với `ps`, `top`, `htop`, `kill`, `nohup`, `jobs`, `fg`, `bg`. Em hiểu một ứng dụng backend khi chạy sẽ là một process có PID, có thể kiểm tra bằng `ps -ef | grep java`, theo dõi tài nguyên bằng `top`, hoặc chạy nền bằng `nohup java -jar app.jar &`.

- Với **Process Lifecycle**, em tìm hiểu các khái niệm `fork`, `exec`, `wait` và zombie process. Phần này giúp em hiểu process không chỉ là một dòng hiển thị trên terminal, mà có vòng đời riêng trong hệ điều hành.

- Với **Text Processing và I/O Redirection**, em thấy các lệnh `grep`, `sed`, `awk`, `cut`, `sort`, `uniq` rất hữu ích khi đọc log. Ví dụ `grep ERROR app.log | wc -l` giúp đếm số dòng lỗi, còn pipe `|` giúp kết hợp nhiều lệnh nhỏ thành một luồng xử lý. Em cũng hiểu thêm về `stdout`, `stderr`, `>`, `>>`, `2>` và `2>&1`.

- Với **Network, Monitoring và Logs**, em tìm hiểu `curl`, `wget`, `ss`, `netstat`, `df`, `du`, `free`, `iostat`, `journalctl`. Điểm em rút ra là nhiều lỗi backend không chỉ đến từ code, mà có thể đến từ port bị chiếm, disk đầy, thiếu RAM, service chết hoặc log báo lỗi hệ thống.

---

# 4. Practice

Trong tuần này, em chủ yếu thực hành ở mức đọc hiểu, ghi chú lại kiến thức và chạy thử một số ví dụ/lệnh cơ bản. Với Java Core, em đọc hiểu các ví dụ minh họa OOP, SOLID, Interface/Abstract Class, Collections và Exception Handling. Với Linux, em chạy thử các lệnh như `ls`, `chmod`, `ps`, `grep`, `curl`, `df`, `free`, `top`, `journalctl`.

Em chưa áp dụng các kiến thức này vào một project lớn, nhưng việc tự hệ thống lại thành note/cheat sheet giúp em nắm rõ hơn các điểm dễ nhầm và dễ bị hỏi như Interface vs Abstract Class, Overriding vs Overloading, HashMap vs ConcurrentHashMap, Checked vs Unchecked Exception, hoặc `grep`, `awk`, `sed` khác nhau như thế nào.

---

# 5. Reflection and Difficulties

Trong tuần đầu tiên, em nhận ra khó khăn lớn nhất là lượng kiến thức khá rộng. Java Core tập trung vào tư duy thiết kế code, còn Linux lại tập trung vào môi trường vận hành và các lệnh thực tế. Nếu chỉ học theo kiểu ghi nhớ định nghĩa hoặc nhớ lệnh, em rất dễ quên.

Vì vậy, em cố gắng học bằng cách tự đặt câu hỏi: "Kiến thức này giải quyết vấn đề gì?", "Nếu dùng sai thì hậu quả là gì?", "Trong backend thực tế sẽ gặp ở đâu?". Ví dụ, với SOLID, em không chỉ nhớ tên từng chữ cái mà cố gắng hiểu vì sao class nhiều trách nhiệm sẽ khó sửa. Với Linux, em không chỉ nhớ lệnh `grep`, mà hiểu nó giúp lọc log khi debug lỗi.

Một số phần em vẫn cần luyện thêm là áp dụng SOLID vào code thật, tự chọn đúng collection trong từng bài toán, viết shell script đơn giản và dùng các lệnh Linux để phân tích log hoặc kiểm tra process trong tình huống thực tế.

---

