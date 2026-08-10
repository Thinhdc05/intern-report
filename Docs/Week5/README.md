# Week 5 Report

**Intern:** Dinh Cong Thinh

**Team:** Platform - Adtech

**Duration:** Week 5

---

# 1. Overview

Sau bốn tuần học nền tảng Java Backend, tuần thứ năm em chuyển sang phần gần với công việc thực tế hơn: dùng **Spring Boot** để xây API, và tìm hiểu cách **bảo vệ API** trước khi request đi vào logic nghiệp vụ.

Nếu các tuần trước em học Java Core, Database, Logging, Concurrency... thì tuần này em thấy rõ hơn những kiến thức đó được dùng ở đâu trong một dự án thật. Ví dụ, nguyên lý Dependency Injection em đã gặp qua chữ D trong SOLID tuần 1, giờ Spring Boot hiện thực hóa nó bằng cách tự tạo và "tiêm" các đối tượng vào nhau. Transaction và ACID tuần 4 thì thường được đặt ở tầng Service khi xử lý nghiệp vụ. Logging tuần 4 cũng liên quan trực tiếp tới việc cấu hình mức log khác nhau giữa môi trường dev và prod.

Nội dung tuần này em chia thành ba nhóm chính:

- **Spring Boot & Spring MVC:** hiểu cách một request đi từ client vào server, qua các tầng xử lý, rồi tới database và trả kết quả về.
- **Xác thực và phân quyền:** hiểu sự khác nhau giữa "bạn là ai" và "bạn được làm gì", cùng các cách triển khai phổ biến như đăng nhập bằng session, token JWT, hoặc đăng nhập qua Google.
- **Giới hạn tần suất gọi API (Rate Limiting):** hiểu vì sao cần giới hạn số lần gọi API để hệ thống không bị quá tải hoặc bị lạm dụng.


---

# 2. Learning Summary

| Area | Topics | What I Understood | Status |
|---|---|---|---|
| Spring Boot | Tự cấu hình, IoC, tiêm phụ thuộc, vòng đời Bean, cấu hình theo môi trường | Spring Boot giúp khởi tạo dự án nhanh hơn; framework tự tạo và quản lý object thay vì mình tự `new` khắp nơi | Nắm ý tưởng chính, đã tạo project cơ bản |
| Spring MVC & REST | Luồng request, Controller/Service/Repository, thiết kế API | Mỗi tầng có một việc riêng; Controller chỉ tiếp nhận request, logic nghiệp vụ nằm ở Service | Nắm luồng xử lý, cần luyện viết API thêm |
| Xác thực (Authentication) | Session, JWT, đăng nhập qua bên thứ ba, Spring Security | Xác thực trả lời "bạn là ai"; kiểm tra này thường chạy trước khi request vào Controller | Đã thực hành cấu hình bảo mật cơ bản với Postman,đã từng sử dụng trong các dự án nhỏ |
| Phân quyền (Authorization) | Phân quyền theo vai trò, phân quyền theo ngữ cảnh | Phân quyền trả lời "bạn được làm gì"; có thể kiểm tra theo URL hoặc theo từng chức năng cụ thể | Đã thử phân quyền theo vai trò ADMIN |
| JWT | Cấu trúc token, token ngắn hạn/dài hạn, thu hồi token | Token JWT không che giấu nội dung, chỉ đảm bảo không bị sửa; không nên nhét mật khẩu vào token | Đã tạo và giải mã token thử nghiệm |
| Rate Limiting | Các thuật toán giới hạn, triển khai trong app hoặc qua Redis | Giới hạn số lần gọi API giúp bảo vệ hệ thống khỏi quá tải và brute-force | Đã thử giới hạn 5 request/phút bằng Postman |

---

# 3. Learning Details

## 3.1 Spring Boot Core

Tuần này em mới thực sự hiểu vì sao nhiều dự án backend Java chọn Spring Boot thay vì tự cấu hình từ đầu.

- Với **Spring Boot là gì**, em hiểu trước đây khi dùng Spring thuần, lập trình viên phải tự làm rất nhiều việc thủ công: khai báo cấu hình, cài web server riêng, tự chọn thư viện và xử lý xung đột phiên bản. Spring Boot giải quyết bằng cách "đóng gói sẵn" những phần hay dùng nhất: tự cấu hình khi phát hiện thư viện phù hợp, nhúng sẵn Tomcat bên trong file chạy (chỉ cần `java -jar app.jar`), và cung cấp các gói thư viện đã tương thích sẵn. Em hình dung nếu Spring Framework giống bộ dụng cụ rời rạc thì Spring Boot giống bộ đã lắp sẵn theo cấu hình phổ biến — cắm điện là chạy được, vẫn sửa được nếu cần.

- Với **tự cấu hình (Auto Configuration)**, điểm em thấy hay nhất là Spring Boot không "ép cứng" cấu hình. Nó chỉ tạo sẵn những gì cần thiết khi thấy điều kiện phù hợp — ví dụ có driver MySQL và đã khai báo URL database thì nó tự tạo kết nối. Nếu em tự viết cấu hình riêng thì Spring Boot sẽ ưu tiên cấu hình của em. Em hiểu đây là giá trị mặc định thông minh, không phải cấu hình bất biến.

- Với **IoC và Dependency Injection**, em liên kết lại kiến thức tuần 1: thay vì class tự `new` object phụ thuộc, Spring tạo và cung cấp object đó. Lợi ích em thấy rõ nhất là code dễ test hơn — khi viết unit test có thể thay object thật bằng object giả mà không cần khởi động cả ứng dụng. Trong ba cách tiêm phụ thuộc, em ghi nhớ nên ưu tiên tiêm qua constructor vì object được tạo ra đã có đủ dependency ngay từ đầu, không tồn tại trạng thái "chưa hoàn chỉnh".

- Với **vòng đời Bean**, em hiểu Bean là object do Spring quản lý, khác với object em tự `new` ngoài tầm kiểm soát của framework. Một Bean thường đi qua các bước: tạo object → tiêm dependency → chạy logic khởi tạo (`@PostConstruct`) → sử dụng → dọn dẹp khi tắt app (`@PreDestroy`). Phần lớn Service, Repository, Controller mặc định chỉ có một instance dùng chung cho toàn ứng dụng, vì chúng thường không lưu trạng thái riêng theo từng request.

- Với **cấu hình và Profile**, em hiểu vì sao không nên viết cứng URL database hay mật khẩu trong code. Cấu hình nên để trong file `application.yml`, tách theo môi trường: dev dùng database local và log chi tiết, prod dùng database thật và log ít hơn. Chỉ cần đổi profile khi chạy là cùng một bản code có thể chạy ở nhiều môi trường khác nhau — liên hệ trực tiếp với phần Logging em đã học tuần 4.

**Ghi nhớ:** Spring Boot giúp bắt đầu nhanh, nhưng bản chất vẫn là tổ chức code theo tầng, giảm phụ thuộc trực tiếp giữa các class, và tách cấu hình khỏi logic nghiệp vụ.

---

## 3.2 Spring MVC & REST API

Phần này giúp em trả lời câu hỏi quan trọng: "Khi gọi một API, request thực sự đi qua những đâu trước khi chạm database?"

- Với **mô hình MVC**, em hiểu ứng dụng được chia thành ba vai trò: phần dữ liệu và nghiệp vụ (Model), phần hiển thị (View), và phần tiếp nhận request (Controller). Với API backend hiện đại, "View" thường không còn là trang HTML mà là dữ liệu JSON trả về cho frontend hoặc mobile app tự hiển thị. Việc tách vai trò giúp sửa logic nghiệp vụ mà không ảnh hưởng cách client nhận dữ liệu, và ngược lại.

- Với **luồng request**, em ghi nhớ thứ tự: client gửi request → Tomcat nhận → chuỗi bộ lọc bảo mật (Filter Chain) kiểm tra → DispatcherServlet điều phối tới đúng Controller → Controller gọi Service → Service gọi Repository → Repository truy vấn database. Điểm em hay nhầm ban đầu là tưởng request đi thẳng vào Controller, nhưng thực tế còn nhiều tầng chạy trước đó — đặc biệt là phần kiểm tra đăng nhập và phân quyền.

- Với **Controller, Service, Repository**, em hiểu mỗi tầng chỉ nên làm một việc:
  - Controller: đọc dữ liệu từ request, gọi Service, trả kết quả — nên "mỏng", không chứa logic tính toán phức tạp.
  - Service: nơi đặt logic nghiệp vụ thật sự, ví dụ kiểm tra điều kiện, tính toán, gọi nhiều Repository cùng lúc. Em cũng hiểu vì sao `@Transactional` nên đặt ở đây: một nghiệp vụ như "tạo đơn hàng và trừ tiền" cần cả hai bước cùng thành công hoặc cùng hủy — nếu đặt transaction ở từng Repository riêng lẻ thì không đảm bảo được tính toàn vẹn.
  - Repository: chỉ lo đọc/ghi database, che giấu chi tiết câu SQL. Em thấy thú vị ở chỗ Spring Data JPA cho phép viết Repository chỉ bằng interface, framework tự sinh code dựa trên tên method.

- Với **thiết kế REST API**, em hiểu REST không phải là một công nghệ mới mà là cách đặt tên và tổ chức API cho dễ hiểu. URL nên dùng danh từ (`/orders`), hành động thể hiện qua HTTP method (GET để xem, POST để tạo, DELETE để xóa). Trả đúng mã trạng thái cũng quan trọng: 200 là thành công, 201 là tạo mới thành công, 404 là không tìm thấy, 401 là chưa đăng nhập, 403 là đã đăng nhập nhưng không đủ quyền. Em nhận ra nếu trả sai mã, client sẽ khó xử lý vì phải đoán qua nội dung message.

**Ghi nhớ:** Hiểu đúng thứ tự request giúp debug nhanh — lỗi 401/403 thường nằm ở tầng bảo mật trước Controller; lỗi 500 thường nằm ở logic nghiệp vụ hoặc database phía sau.

---

## 3.3 Xác thực (Authentication)

Phần này em tập trung hiểu "làm sao hệ thống biết người gọi API là ai".

- Với **sự khác nhau giữa xác thực và phân quyền**, em dùng ví dụ dễ nhớ: xác thực giống việc xuất trình thẻ nhân viên ở cổng — bảo vệ xác nhận "đúng là nhân viên A". Phân quyền là bước sau: "nhân viên A có được vào phòng server hay không?". Hai việc liên quan nhưng khác nhau. Em hay nhầm mã lỗi 401 (chưa xác thực) với 403 (đã xác thực nhưng không đủ quyền).

- Với **các cách xác thực phổ biến**, em hiểu không có cách nào "tốt nhất tuyệt đối", mà phụ thuộc loại ứng dụng:
  - **Session + Cookie:** server lưu thông tin đăng nhập, client gửi kèm cookie mỗi lần gọi. Phù hợp web truyền thống, nhưng khi chạy nhiều server cùng lúc thì phải đồng bộ session — nếu không, user đăng nhập ở server A mà request tiếp theo rơi vào server B sẽ bị coi là chưa đăng nhập.
  - **JWT (token):** server cấp một chuỗi token chứa thông tin user, client gửi kèm mỗi request. Server không cần lưu trạng thái đăng nhập — request nào mang token hợp lệ thì xử lý được, nên dễ mở rộng khi có nhiều server. Đổi lại, khó thu hồi token ngay lập tức nếu user đã logout hoặc bị khóa tài khoản.
  - **Đăng nhập qua Google/Facebook (OAuth2/OIDC):** ứng dụng không cần biết mật khẩu của user trên hệ thống khác, mà nhờ bên thứ ba xác nhận danh tính.
  - **API Key:** phù hợp khi hệ thống gọi hệ thống (máy gọi máy), không phù hợp cho người dùng cuối vì khó quản lý bảo mật chi tiết.

- Với **Spring Security và Filter Chain**, em hiểu rõ hơn sau khi thực hành: Spring Security không kiểm tra đăng nhập trong Controller, mà chặn request ngay từ tầng Filter — trước khi request vào logic nghiệp vụ. Em cấu hình thử: một số URL công khai (`/api/public/**`), một số URL yêu cầu quyền admin, còn lại phải đăng nhập. Khi gọi Postman không có thông tin xác thực, em nhận 401 ngay, dù chưa chạm tới code trong Controller. Lúc đó em mới thật sự tin vào sơ đồ luồng request đã học.

**Ghi nhớ:** Xác thực thường chạy trước Controller. Nếu API trả 401, em nên kiểm tra cấu hình bảo mật trước, không phải logic nghiệp vụ.

---

## 3.4 Phân quyền (Authorization)

Sau khi biết "bạn là ai", hệ thống cần quyết định "bạn được làm gì".

- Với **phân quyền theo vai trò (RBAC)**, em hiểu thay vì gán quyền lẻ tẻ cho từng người, hệ thống định nghĩa sẵn các vai trò như USER, MANAGER, ADMIN. Mỗi vai trò gắn với một nhóm quyền, rồi gán vai trò cho user. Cách này dễ quản lý khi có nhiều người dùng, gần giống cách phân chức vụ trong công ty thực tế. Hạn chế là khó diễn tả quy tắc phức tạp như "chỉ được sửa đơn hàng do chính mình tạo".

- Với **phân quyền theo thuộc tính (ABAC)**, hệ thống không chỉ nhìn vai trò mà còn xét thêm ngữ cảnh: ai là chủ sở hữu dữ liệu, dữ liệu thuộc phòng ban nào, thao tác diễn ra trong giờ hành chính hay không. Linh hoạt hơn nhưng cấu hình và bảo trì khó hơn.

- Với **kiểm tra quyền ở tầng method**, em hiểu có hai lớp phòng thủ có thể kết hợp:
  - Kiểm tra theo URL ở Filter Chain: phù hợp quy tắc đơn giản, ví dụ "/api/admin chỉ admin được vào".
  - Kiểm tra ngay trên method bằng `@PreAuthorize`: phù hợp quy tắc chi tiết hơn, ví dụ "chỉ admin hoặc chủ đơn hàng mới được sửa".

Em thử gắn `@PreAuthorize("hasRole('ADMIN')")` cho endpoint xóa dữ liệu, test bằng Postman với hai tài khoản khác role: tài khoản thường bị 403, tài khoản admin thực hiện được. Qua thực hành này em hiểu phân quyền không chỉ là lý thuyết mà có thể kiểm chứng rõ ràng.

**Ghi nhớ:** Phân quyền có thể kiểm tra sớm (theo URL) hoặc chi tiết (theo từng chức năng). Hai lớp bổ sung cho nhau, không thay thế nhau.

---

## 3.5 JWT — hiểu sâu hơn về token

Sau phần tổng quan ở Authentication, em đi sâu hơn vào JWT vì đây là cách em thấy được nhắc nhiều nhất trong API hiện đại.

- Trước đây em đã biết JWT gồm ba phần: **Header**, **Payload** và **Signature**, đồng thời cũng biết payload có thể được decode để xem nội dung. Tuy nhiên, sau khi tự tạo JWT và thử decode bằng các công cụ online, em hiểu rõ hơn rằng việc đọc được payload là đặc điểm thiết kế của JWT chứ không phải lỗ hổng bảo mật.Điều quan trọng nhất của JWT nằm ở **Signature**. Nếu payload bị chỉnh sửa (ví dụ đổi quyền từ `USER` thành `ADMIN`), chữ ký sẽ không còn hợp lệ và server sẽ từ chối token. Qua đó, em hiểu rõ hơn rằng JWT đảm bảo **tính toàn vẹn (integrity)** của dữ liệu chứ không đảm bảo **tính bí mật (confidentiality)**. Vì vậy, token chỉ nên chứa những thông tin cần thiết và tuyệt đối không lưu mật khẩu hoặc các dữ liệu nhạy cảm.

- Với **Access Token và Refresh Token**, em hiểu đây là cách cân bằng giữa bảo mật và trải nghiệm người dùng. Access Token sống ngắn (vài phút), gửi kèm mỗi request — nếu bị lộ thì thiệt hại giới hạn trong thời gian ngắn. Refresh Token sống lâu hơn (vài ngày/tuần), chỉ dùng để xin Access Token mới khi hết hạn, không gửi liên tục nên ít bị lộ hơn. Nhờ vậy user không phải đăng nhập lại liên tục, nhưng hệ thống vẫn giữ được mức an toàn hợp lý.

- Với **thu hồi token**, em hiểu điểm yếu cố hữu của JWT: vì server không lưu trạng thái, một token còn hạn và chữ ký hợp lệ thì vẫn được chấp nhận — kể cả khi user đã logout hoặc bị khóa. Giải pháp phổ biến là dùng Redis lưu danh sách token đã bị thu hồi (blacklist), kiểm tra thêm bước này ở Filter trước khi chấp nhận request. Em chưa tự triển khai phần này, nhưng hiểu vì sao cần Redis: bước kiểm tra chạy trên mọi request nên phải cực nhanh, và Redis lưu trong RAM phù hợp cho việc đó.

**Ghi nhớ:** JWT tiện cho hệ thống nhiều server, nhưng "stateless" có giá — khó thu hồi token ngay lập tức nếu không bổ sung thêm cơ chế blacklist.

---

## 3.6 Giới hạn tần suất gọi API (Rate Limiting)

Phần cuối tuần em học về cách bảo vệ hệ thống khỏi việc bị gọi quá nhiều lần trong thời gian ngắn.

- Với **vì sao cần Rate Limiting**, em hiểu không phải mọi request đều "vô harm". Một client gọi API liên tục — dù cố ý (brute-force mật khẩu, cào dữ liệu) hay vô ý (code client bị lỗi retry vô hạn) — đều có thể làm server, database và các user khác bị ảnh hưởng. Rate Limiting đặt "cổng" giới hạn: ví dụ mỗi user chỉ được gọi tối đa 100 lần/phút. Giống Authentication, nó thường chạy ở tầng middleware, trước khi request vào logic nghiệp vụ.

- Với **các thuật toán**, em không cố nhớ công thức mà tập trung hiểu ý tưởng:
  - **Fixed Window:** chia thời gian thành từng khung cố định (mỗi phút một khung), đếm request trong khung hiện tại. Đơn giản nhưng có lỗ hổng ở ranh giới hai khung — user có thể gửi dồn 200 request chỉ trong 2 giây nếu đúng lúc chuyển khung.
  - **Sliding Window:** luôn xét "60 giây gần nhất" thay vì khung cố định — chính xác hơn, nhưng tốn bộ nhớ hơn nếu lưu từng thời điểm request.
  - **Token Bucket:** hình dung một giỏ chứa token, token được thêm dần theo thời gian, mỗi request tiêu tốn 1 token. Cho phép gửi dồn một lúc nếu đã tích lũy đủ token — linh hoạt, phổ biến nhất.
  - **Leaky Bucket:** request được xử lý ra với tốc độ đều đặn, không cho burst — phù hợp khi hệ thống phía sau chỉ chịu được tốc độ ổn định.

- Với **cách triển khai**, em hiểu tùy quy mô hệ thống:
  - Trong app (Bucket4j): đơn giản, phù hợp khi chỉ chạy một server. Em đã thử giới hạn 5 request/phút cho một endpoint, gọi liên tục bằng Postman — 5 lần đầu thành công, lần thứ 6 trả 429 (quá nhiều request).
  - Qua Redis: cần khi chạy nhiều server, vì mỗi server có bộ đếm riêng trong RAM thì user có thể "lách" bằng cách request rơi vào server khác. Redis lưu bộ đếm dùng chung — tương tự cách Session dùng chung Redis em đã học ở phần Authentication.
  - Ở API Gateway: quản lý tập trung cho nhiều service, không cần mỗi service tự cài riêng.

- Với **cách trả response**, em hiểu nên trả đúng mã 429 (không phải 400 hay 500) kèm header báo client nên chờ bao lâu (`Retry-After`). Ngoài ra, nên trả thêm header cho biết còn bao nhiêu lượt gọi (`X-RateLimit-Remaining`) để client chủ động giảm tốc trước khi bị chặn — em đã thử thêm header này và quan sát giá trị giảm dần sau mỗi lần gọi.

**Ghi nhớ:** Rate Limiting bảo vệ cả hệ thống, không chỉ một user. Chọn thuật toán và cách triển khai phụ thuộc traffic thực tế và số lượng server.

---

# 4. Practice

Trong tuần này, em vừa đọc lý thuyết vừa thực hành một số phần để "nhìn thấy" kiến thức hoạt động, không chỉ đọc trên giấy.

**Spring Boot:** Em tạo project qua Spring Initializr, quan sát cấu trúc thư mục và class có `@SpringBootApplication`. Em tạo một Service và inject vào Controller bằng constructor, thêm `@PostConstruct`/`@PreDestroy` để in log khi Bean khởi tạo và khi app tắt. Em cũng thử tách cấu hình dev/prod bằng hai file `application-dev.yml` và `application-prod.yml`, đổi profile khi chạy để thấy URL database và mức log thay đổi.

**Spring MVC & REST:** Em chủ yếu đọc hiểu luồng request và cách tổ chức Controller/Service/Repository. Em chưa tự xây một API CRUD hoàn chỉnh có validation và xử lý lỗi tập trung — phần này em để luyện thêm tuần sau.

**Xác thực:** Em cấu hình SecurityFilterChain đơn giản: một endpoint public, một endpoint yêu cầu đăng nhập. Gọi Postman không có thông tin xác thực → nhận 401 ngay; có thông tin hợp lệ → request đi tiếp bình thường. Đây là lần đầu em thấy rõ Filter Chain thực sự chặn request trước Controller, không còn là sơ đồ trên giấy.

**Phân quyền:** Em bật `@EnableMethodSecurity`, gắn `@PreAuthorize("hasRole('ADMIN')")` cho endpoint xóa. Test với tài khoản thường → 403; tài khoản admin → xóa thành công.

**JWT:** Em tạo token đơn giản bằng thư viện jjwt, rồi copy token ra trang decode online. Em thấy payload đọc được rõ ràng dù không có secret key — từ đó hiểu vì sao không được nhét mật khẩu vào token. Em chưa làm đủ luồng login → refresh token → logout với blacklist.

**Rate Limiting:** Em dùng Bucket4j giới hạn 5 request/phút cho một endpoint, gọi liên tục bằng Postman. Lần thứ 6 trả 429. Em thêm header `X-RateLimit-Remaining` và quan sát số giảm dần sau mỗi lần gọi thành công.

---

# 5. Reflection and Difficultie
Đã va chạm các kiến thức này nên phần lớn hiểu và nắm được,không quá nhiều khó khăn.

---
