Nguyên nhân gốc rễ:


Thiếu tầng trung gian (Middleware/Filter): Trong một ứng dụng Spring Boot mặc định (không có Spring Security),
mọi Request từ Client gửi đến sẽ được DispatcherServlet định tuyến trực tiếp đến các Controller tương ứng.
Không có một "trạm gác" nào đứng giữa để kiểm tra danh tính người dùng.


Cơ chế "Mở mặc định": Spring Boot ưu tiên tính tiện dụng. Nếu bạn không khai báo bất kỳ thư viện bảo mật nào,
hệ thống sẽ coi tất cả các tài nguyên là công khai (public). Do đó, phương thức getAllProducts() sẽ thực thi
ngay lập tức khi có yêu cầu đến /products.

Thiếu Dependency: Tệp cấu hình dự án (pom.xml hoặc build.gradle) chưa có spring-boot-starter-security.
Đây là thư viện kích hoạt chuỗi bộ lọc (Filter Chain) để thực hiện xác thực (Authentication).