# Chiến lược kiểm thử cho hệ thống Booking Service

## Phần 1 - Phân tích logic

**1. Thách thức kiểm thử trong kiến trúc Multi-Service (Giao tiếp qua REST API)**
Khi chia tách thành UserService, BookingService, và NotificationService, hệ thống đối mặt với những rủi ro mà kiến trúc nguyên khối (monolithic) ít gặp phải:
* **Sai lệch hợp đồng giao tiếp (Contract Mismatch):** UserService thay đổi cấu trúc JSON trả về (ví dụ: đổi `userId` thành `id`), nhưng BookingService không được cập nhật kịp thời, dẫn đến lỗi parse dữ liệu.
* **Lỗi mạng và độ trễ (Network & Latency):** Gọi API giữa các service có thể bị timeout hoặc mất kết nối.
* **Dữ liệu không đồng nhất:** Xử lý thất bại giữa chừng (ví dụ: đặt lịch thành công ở BookingService nhưng NotificationService sập, khách hàng không nhận được email xác nhận).

**2. Tại sao Unit Test là chưa đủ?**
Unit Test cô lập các class/method bằng cách làm giả (mock) mọi dependency bên ngoài.
* **Lỗ hổng:** Unit Test ở BookingService có thể pass 100% vì nó đang "tin" rằng NotificationService luôn trả về mã 200 OK như đã được mock. Nó hoàn toàn mù lòa trước các lỗi thực tế như sai URL, sai format JSON, hoặc logic lưu cơ sở dữ liệu bị lỗi cấu hình. Nó chỉ chứng minh code của bạn chạy đúng *nếu* thế giới bên ngoài hoàn hảo.

**3. Vai trò của các cấp độ kiểm thử khác**
* **Integration Test:** Xác minh xem phần code của bạn có tương tác đúng với các module thực tế của framework (như Spring Context) hoặc cơ sở dữ liệu hay không (thay vì mock DB).
* **API Test:** Xác minh xem endpoint của service có tuân thủ đúng định dạng request/response như tài liệu hay không, kiểm tra các mã lỗi HTTP (400, 401, 500) khi nhận đầu vào sai.
* **End-to-End (E2E) Test:** Đóng vai trò như một người dùng thực sự, kiểm tra toàn bộ luồng nghiệp vụ xuyên suốt từ UserService (Đăng nhập) -> BookingService (Đặt lịch) -> NotificationService (Nhận email).

---

## Phần 2 - Báo cáo Thiết kế Chiến lược Kiểm thử

### 1. Mô hình Kim tự tháp kiểm thử (Test Pyramid)
Để đảm bảo tốc độ phát triển và sự ổn định, hệ thống sẽ áp dụng Mô hình Kim tự tháp với tỷ lệ phân bổ như sau:
* **Tầng đáy (Unit Test) - Chiếm 70%:** Nhanh, chi phí bảo trì thấp. Tập trung vào logic tính toán nghiệp vụ (ví dụ: tính phí đặt lịch, kiểm tra giờ trống).
* **Tầng giữa (Integration & API Test) - Chiếm 20%:** Tốc độ vừa phải. Kiểm tra sự gắn kết với Database, các hàm Repository, và các API endpoints của từng service.
* **Tầng đỉnh (E2E Test) - Chiếm 10%:** Chậm và dễ "dòn" (brittle). Chỉ tập trung vào các luồng xương sống quan trọng nhất của doanh nghiệp (Happy paths).

### 2. Bộ công cụ kiểm thử (Tech Stack)
Hệ thống sử dụng hệ sinh thái Spring Boot với các công cụ chuyên biệt:
* **JUnit 5 & AssertJ:** Khung chạy test tiêu chuẩn và thư viện viết câu lệnh kiểm tra (assertions) tự nhiên, dễ đọc.
* **Mockito:** Làm giả (mock) các bean, service phụ thuộc để cô lập logic trong Unit Test.
* **Spring Boot Test:** Cung cấp context cho Integration Test.
    * Sử dụng `@DataJpaTest` để kiểm thử độc lập các truy vấn cơ sở dữ liệu (tự động rollback sau khi test).
    * Sử dụng `@WebMvcTest` để kiểm thử riêng biệt tầng Controller (routing, validation đầu vào) mà không cần load toàn bộ ứng dụng.
* **REST Assured:** Sử dụng cho API Test và E2E Test để giả lập các HTTP Request gửi tới các service thực và kiểm tra HTTP Response.

### 3. Thiết lập JaCoCo và Ngưỡng phủ mã (Coverage Thresholds)
JaCoCo sẽ được tích hợp vào build tool (Maven/Gradle) để tự động quét toàn bộ mã nguồn sau khi chạy test.
* **Chỉ số:** Cấu hình bắt buộc mức **80% Line Coverage** và **70% Branch Coverage** đúng theo quy tắc nghiệp vụ.
* **Tại sao cần ngưỡng tối thiểu?** Việc cấu hình tính năng `jacoco:check` (hoặc tương đương) sẽ đóng vai trò như một "người gác cổng". Nếu một lập trình viên đẩy lên đoạn code mới mà không viết test đi kèm làm tổng độ phủ tụt xuống dưới 80% hoặc 70%, quá trình build sẽ **Báo lỗi (Failed)** và từ chối hợp nhất code (Merge).

### 4. Giải pháp kiểm thử giao tiếp API giữa các Service
Để giải quyết bài toán các service phụ thuộc nhau khi test:
* **WireMock:** Khi test BookingService, chúng ta không gọi thẳng đến NotificationService thật (vì nó có thể chưa chạy hoặc làm chậm quá trình test). Thay vào đó, dùng WireMock để dựng một máy chủ HTTP giả, lập trình cho nó trả về các kịch bản JSON mong muốn (thành công, lỗi 500, timeout) để kiểm tra cách BookingService xử lý rủi ro từ network.

### 5. Tự động hóa kiểm thử trong quá trình Build (CI Automation)
Kiểm thử thủ công chỉ thực sự hiệu quả khi dùng cho Exploratory Testing (tìm lỗi tư duy). Quy trình chuẩn sẽ được tự động hóa:
* Mọi lượt Push code hoặc tạo Pull Request đều tự động kích hoạt một pipeline (VD: GitHub Actions, GitLab CI).
* Pipeline thực hiện tuần tự: Biên dịch mã nguồn -> Chạy Unit Test -> Chạy Integration Test -> Chạy JaCoCo để đo coverage.
* Nếu bất kỳ một test case nào bị *Fail* hoặc *Coverage không đạt ngưỡng*, Pull Request đó sẽ bị khóa, không cho phép đưa vào nhánh chính (main/master). Điều này đảm bảo không có code kém chất lượng lọt ra môi trường staging hoặc production.