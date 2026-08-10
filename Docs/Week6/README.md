# BÁO CÁO THỰC TẬP - TUẦN 6
**Thực tập sinh:** Đinh Công Thịnh  
**Bộ phận:** Platform - Adtech  
**Thời gian:** Tuần 6  
**Chủ đề:** ORM Fundamentals & Connection Pool Tuning  

---

## 1. OVERVIEW (TỔNG QUAN)
Trong tuần học thứ 6, em tập trung vào hai mảng kiến thức rất quan trọng trong phát triển Java Backend thực tế: **ORM (Object-Relational Mapping)** và **Connection Pool**. Đây là phần kiến thức giúp em hiểu rõ hơn cách dữ liệu Java được ánh xạ sang database, cách Hibernate vận hành ở bên trong, và cách tối ưu kết nối cơ sở dữ liệu để ứng dụng chạy ổn định hơn.

Với ORM, em tìm hiểu các khái niệm nền tảng của **JPA/Hibernate**, cơ chế mapping entity, relationship giữa các bảng, repository pattern, lazy/eager loading, cache và transaction management. Với Connection Pool, em đi sâu hơn vào **HikariCP**, cách cấu hình pool size, timeout, monitoring và các nguyên tắc tính toán để tránh deadlock hoặc nghẽn kết nối.

Sau tuần này, em hiểu rõ hơn rằng backend không chỉ là viết service và query SQL, mà còn là biết kiểm soát cách ứng dụng làm việc với database sao cho đúng, nhanh và ổn định trong môi trường nhiều request đồng thời.

---

## 2. LEARNING SUMMARY (BẢNG TỔNG HỢP TIẾN ĐỘ)

| Lĩnh vực | Nội dung tìm hiểu | Chi tiết bản chất đã nắm | Trạng thái |
| :--- | :--- | :--- | :--- |
| **ORM Fundamentals** | JPA/Hibernate basics | Hiểu ORM là lớp trung gian giúp map object Java với bảng quan hệ trong database | Đã hoàn thành |
| | Hibernate Architecture | Hiểu vai trò của `SessionFactory`, `Session`, `Transaction` trong vòng đời làm việc với database | Đã hoàn thành |
| | Entity Mapping | Nắm được các annotation phổ biến như `@Entity`, `@Table`, `@Id`, `@Column` | Đã hoàn thành |
| | Relationships | Hiểu `@OneToOne`, `@OneToMany`, `@ManyToOne`, `@ManyToMany` và cách dùng `mappedBy` | Đã hoàn thành |
| | Entity Lifecycle | Hiểu các trạng thái `Transient`, `Persistent`, `Detached`, `Removed` | Đã hoàn thành |
| | Lazy vs Eager Loading | Hiểu sự khác nhau về hiệu năng và khi nào nên ưu tiên `LAZY` | Đã hoàn thành |
| | N+1 Query Problem | Hiểu nguyên nhân và các hướng xử lý như join fetch, batch fetching | Đã hoàn thành |
| | Caching | Hiểu first-level cache, second-level cache và query cache ở mức khái niệm | Hiểu cơ bản |
| | Repository Pattern | Hiểu cách tổ chức lớp repository để tách business logic khỏi data access logic | Đã hoàn thành |
| | Transaction Management | Hiểu `@Transactional`, propagation và isolation ở mức ứng dụng | Đã hoàn thành |
| **Connection Pool** | HikariCP configuration | Hiểu các tham số như pool size, connection timeout, idle timeout | Đã hoàn thành |
| | Pool monitoring | Hiểu cách theo dõi connection leak, active/idle connection và hiệu năng pool | Hiểu cơ bản |
| | Deadlock prevention | Hiểu công thức sizing `pool_size = Tn × (Cm - 1) + 1` để tránh deadlock | Đã hoàn thành |
| | Performance tuning | Biết một số nguyên tắc sizing pool theo workload và CPU/core count | Đã hoàn thành |

---

## 3. LEARNING DETAILS (CHI TIẾT KIẾN THỨC)

### 3.1 ORM Fundamentals

#### a. JPA/Hibernate fundamentals
*   **ORM là gì:** ORM là cơ chế map dữ liệu giữa object trong Java và bảng trong relational database. Thay vì phải viết SQL thủ công cho mọi thao tác, ta có thể làm việc với entity và để ORM xử lý phần lớn việc chuyển đổi dữ liệu.
*   **JPA và Hibernate:** JPA là specification, còn Hibernate là một implementation phổ biến của JPA. Trong thực tế, JPA cho ta bộ annotation và interface chuẩn, còn Hibernate cung cấp engine thực thi phía sau.
*   **Hibernate Architecture:**
    *   `SessionFactory`: đối tượng nặng, được khởi tạo một lần và dùng chung để tạo session.
    *   `Session`: đại diện cho một phiên làm việc với database.
    *   `Transaction`: bao bọc một nhóm thao tác để đảm bảo tính nhất quán dữ liệu.

Ta hiểu rằng khi code ứng dụng, `SessionFactory` là phần nên tái sử dụng, còn `Session` thường gắn với một unit of work cụ thể. Đây là điểm rất quan trọng để tránh hiểu sai vai trò của từng lớp trong Hibernate.

#### b. Entity mapping và relationships
*   **Entity mapping:** Ta làm quen với các annotation như `@Entity`, `@Table`, `@Id`, `@GeneratedValue`, `@Column`, `@Enumerated`. Mục tiêu là biến class Java thành đại diện rõ ràng cho bảng dữ liệu.
*   **Relationships:** Ta hiểu cách biểu diễn quan hệ giữa các bảng bằng JPA:
    *   `@OneToOne`: một bản ghi liên kết với một bản ghi khác.
    *   `@OneToMany` và `@ManyToOne`: quan hệ phổ biến nhất trong thực tế, ví dụ một user có nhiều order.
    *   `@ManyToMany`: dùng khi hai thực thể có quan hệ nhiều-nhiều, nhưng cần cân nhắc vì dễ làm model phức tạp.
*   **Owning side và mappedBy:** Ta hiểu `mappedBy` giúp xác định phía sở hữu của relationship để tránh tạo dư thừa cột hoặc join table không cần thiết.

Điểm ta ghi nhớ nhất là mapping không chỉ để “chạy được”, mà phải được thiết kế đúng ngay từ đầu để tránh query phức tạp và lỗi cascade khó kiểm soát về sau.

#### c. Entity lifecycle
*   **Transient:** object mới tạo bằng `new`, chưa được Hibernate quản lý.
*   **Persistent:** entity đã được gắn với persistence context và Hibernate đang theo dõi thay đổi.
*   **Detached:** entity từng persistent nhưng hiện không còn gắn với session.
*   **Removed:** entity đã được đánh dấu xóa.

Qua phần này, ta hiểu rõ hơn vì sao cùng một object nhưng hành vi lại khác nhau tùy nó đang ở trạng thái nào. Đây là nền tảng để hiểu flush, dirty checking và cách Hibernate tự sinh SQL.

#### d. Lazy vs Eager Loading
*   **Lazy Loading:** chỉ tải dữ liệu liên quan khi thật sự cần. Đây thường là lựa chọn tốt hơn cho hiệu năng nếu được dùng đúng cách.
*   **Eager Loading:** tải luôn toàn bộ dữ liệu liên quan ngay từ đầu. Cách này tiện nhưng có thể làm query nặng hơn và kéo theo dữ liệu không cần thiết.
*   **Hiệu năng:** Ta hiểu rằng `EAGER` không đồng nghĩa tốt hơn. Trong nhiều trường hợp, nó tạo ra query lớn, làm tăng bộ nhớ và dễ gây N+1 nếu thiết kế chưa phù hợp.

#### e. N+1 Query Problem
*   **Bản chất:** Khi load một danh sách entity cha và sau đó mỗi entity cha lại sinh thêm query để lấy entity con, số query sẽ tăng từ 1 lên N+1.
*   **Cách phát hiện:** Ta có thể nhận ra N+1 qua log SQL hoặc khi thấy hệ thống chạy chậm bất thường dù dữ liệu không quá lớn.
*   **Hướng xử lý:**
    *   `join fetch` để lấy dữ liệu liên quan ngay từ một query.
    *   batch fetching để gom nhiều truy vấn nhỏ thành nhóm hợp lý.
    *   điều chỉnh mapping và fetch strategy tùy bài toán.

#### f. Caching
*   **First-level cache:** cache mặc định trong `Session`, giúp tránh query lặp lại trong cùng một phiên làm việc.
*   **Second-level cache:** cache chia sẻ ở mức `SessionFactory`, có thể dùng để giảm truy vấn lặp giữa các session.
*   **Query cache:** lưu kết quả của query, hữu ích trong một số tình huống đọc nhiều hơn ghi.

Ta hiểu rằng cache không phải lúc nào cũng bật là tốt. Cần cân nhắc tính nhất quán dữ liệu, tần suất cập nhật và chi phí invalidation.

#### g. Repository pattern implementation
*   Repository pattern là cách tách lớp truy cập dữ liệu ra khỏi business logic để code rõ ràng hơn.
*   Với Spring Data JPA, repository interface giúp ta thao tác dữ liệu mà không cần viết quá nhiều DAO thủ công.
*   Cách tổ chức này giúp service layer tập trung vào nghiệp vụ, còn repository lo phần truy vấn và lưu dữ liệu.

#### h. Transaction management
*   `@Transactional` giúp gom nhiều thao tác database thành một transaction thống nhất.
*   Ta tìm hiểu thêm về propagation và isolation để hiểu cách transaction lan truyền giữa các method và mức độ cô lập giữa các transaction.
*   Với backend thực tế, transaction rất quan trọng để tránh trạng thái dữ liệu bị ghi dở dang khi một bước trong chuỗi xử lý bị lỗi.

---

### 3.2 Connection Pool Theory

#### a. HikariCP configuration
*   **Pool sizing:** Cần cân nhắc số connection tối đa sao cho đủ phục vụ request nhưng không vượt quá khả năng của database.
*   **Connection timeout:** thời gian chờ tối đa để lấy được connection từ pool.
*   **Idle timeout:** thời gian connection rảnh trước khi bị đóng hoặc tái cấu trúc theo chính sách pool.

Ta hiểu rằng pool quá nhỏ sẽ gây nghẽn, còn pool quá lớn có thể làm database bị quá tải hoặc tăng độ trễ do tranh chấp tài nguyên.

#### b. Pool monitoring
*   Ta tìm hiểu các tín hiệu như connection leak, số connection active/idle, thời gian chờ lấy connection và dấu hiệu pool bị cạn.
*   Đây là phần rất thực tế vì nhiều vấn đề performance của backend không nằm ở code service mà nằm ở database connection bị sử dụng sai cách.

#### c. Deadlock prevention
*   Ta học công thức: `pool_size = Tn × (Cm - 1) + 1`
*   Trong đó:
    *   `Tn` = số thread tối đa.
    *   `Cm` = số connection tối đa mỗi thread cần.
*   Công thức này giúp đảm bảo pool đủ lớn để tránh deadlock khi nhiều thread cùng giữ một phần tài nguyên và chờ tài nguyên còn lại.

#### d. Performance optimization
*   Ta ghi nhớ một heuristic sizing phổ biến là: `(core_count * 2) + effective_spindle_count`
*   Ý nghĩa thực tế của công thức này là pool sizing nên dựa vào loại workload và đặc tính phần cứng, không nên chọn số connection hoàn toàn cảm tính.

---

## 4. PRACTICE (THỰC HÀNH THỰC TẾ)
Trong tuần này, em chủ yếu thực hành theo hướng đọc hiểu code mẫu, phân tích mapping, và quan sát cách ORM vận hành trong một ứng dụng Java backend. Em tập trung nhiều vào việc nhìn log SQL để hiểu Hibernate sinh query như thế nào, vì đây là cách trực quan nhất để nhận ra lazy loading, eager loading và N+1 query.

Em cũng đọc và phân tích một số cấu hình thường gặp trong Spring Boot như `spring.jpa.hibernate.ddl-auto`, `spring.jpa.show-sql`, `spring.jpa.properties.hibernate.format_sql`, cùng cấu hình HikariCP trong `application.yml` hoặc `application.properties`. Qua đó, em hiểu rõ hơn cách các cấu hình này ảnh hưởng trực tiếp đến runtime behavior của ứng dụng.

Ví dụ em ghi chú lại trong quá trình học:

```java
@Entity
@Table(name = "orders")
public class Order {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "user_id")
    private User user;
}
```

```java
public interface OrderRepository extends JpaRepository<Order, Long> {
    List<Order> findByUserId(Long userId);
}
```

```java
@Service
public class OrderService {
    private final OrderRepository orderRepository;

    public OrderService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }

    @Transactional
    public List<Order> getOrdersByUser(Long userId) {
        return orderRepository.findByUserId(userId);
    }
}
```

Từ các ví dụ này, em hiểu rõ hơn cách entity mapping, repository pattern và transaction management kết hợp với nhau trong một luồng xử lý thực tế.

---

## 5. THỰC HÀNH DỰ ÁN
Sau khi kết thúc các tuần học, em thực hành trên dự án Orderflow như một dự án tổng kết để tích hợp toàn bộ kiến thức đã học vào một hệ thống backend hoàn chỉnh. Dự án này tập trung vào module quản lý đơn hàng, nơi em thực hiện các tác vụ từ tạo đơn hàng, truy vấn dữ liệu cho đến lưu trữ và quản lý trạng thái. Thông qua dự án này, em không chỉ áp dụng ORM và connection pool mà còn kết nối với các kiến thức như Spring Boot, REST API, dependency injection, validation và exception handling. Qua quá trình thực hành, em hiểu rõ hơn rằng một hệ thống backend thực tế cần phối hợp nhiều tầng kiến thức để đảm bảo tính đúng đắn, hiệu năng và dễ bảo trì. Đây là bước chuyển từ học lý thuyết sang làm việc với một sản phẩm gần với thực tế.

### Các kiến thức áp dụng trong dự án Orderflow
- Spring Boot & Dependency Injection: xây dựng ứng dụng theo cấu trúc module rõ ràng.
- REST API: thiết kế endpoint cho tạo, đọc và cập nhật đơn hàng.
- DTO và Validation: truyền dữ liệu an toàn và kiểm tra đầu vào.
- Exception Handling: xử lý lỗi một cách thống nhất và dễ theo dõi.
- ORM/JPA/Hibernate: ánh xạ entity và thiết lập quan hệ dữ liệu.
- Repository Pattern: tách tầng truy xuất dữ liệu khỏi tầng nghiệp vụ.
- Transaction Management: bảo đảm dữ liệu nhất quán khi xử lý đơn hàng.
- Lazy/Eager Loading và N+1 query: tối ưu truy vấn dữ liệu.
- Connection Pool (HikariCP): cấu hình pool size, timeout và tối ưu hiệu năng kết nối.
- Monitoring và tuning: theo dõi connection leak và cải thiện độ ổn định hệ thống.

