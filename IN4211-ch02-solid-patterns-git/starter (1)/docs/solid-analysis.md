# Phân tích vi phạm SOLID và Refactoring — Chương 2 (EduHub)

## 1. Các vi phạm SOLID trong `ClubManager` ban đầu

| Nguyên tắc | Vi phạm trong `ClubManager` | Cách khắc phục sau Refactor |
|---|---|---|
| **SRP** (Single Responsibility Principle) | `ClubManager` là một God Class đảm nhiệm đồng thời: validate dữ liệu, quản lý lưu trữ (`_clubs`, `_members`, `_events`), ghi log ra file/console, gửi thông báo (Email/Slack), và định dạng báo cáo. | Tách nghiệp vụ domain về `Club`, `Member`, `Event`; tách truy xuất dữ liệu về `Repositories/`; tách logic điều phối về `ClubService`, `EventService`, `ReportService`; tách logging về `Logging/`; tách thông báo về `Notifications/`. |
| **OCP** (Open/Closed Principle) | Dùng chuỗi `if/else` kiểm tra email (Gmail/Yahoo) hoặc loại báo cáo (Console/CSV) trực tiếp trong logic; thêm kênh thông báo hoặc định dạng báo cáo mới phải sửa mã nguồn cũ. | Áp dụng **Factory Pattern** (`INotificationServiceFactory`, `NotificationServiceFactory`) cho các kênh thông báo (`Email`, `Sms`, `Slack`) và **Strategy Pattern** (`IReportStrategy`, `ConsoleReportStrategy`, `CsvReportStrategy`) cho báo cáo. |
| **LSP** (Liskov Substitution Principle) | Các implementation phụ thuộc chặt vào hành vi cụ thể, không có hợp đồng (interface) rõ ràng để thay thế lẫn nhau. | Mọi implementation của `INotificationService`, `IReportStrategy`, `IClubRepository`, `IAppLogger` đều tuân thủ chặt chẽ contract của interface và có thể thay thế trong suốt ở Composition Root (`Program.cs`). |
| **ISP** (Interface Segregation Principle) | Toàn bộ thao tác dữ liệu gộp chung trong một class lớn thay vì các interface nhỏ, chuyên biệt. | Tách thành các repository và service interface nhỏ gọn: `IClubRepository`, `IMemberRepository`, `IEventRepository`, `IClubService`, `IEventService`, `IReportService`. |
| **DIP** (Dependency Inversion Principle) | Logic nghiệp vụ gọi trực tiếp `File.AppendAllText`, `Console.WriteLine` và tự khởi tạo các dependency cụ thể. | Các service chỉ phụ thuộc vào abstraction (`IAppLogger`, `INotificationService`, `IClubRepository`, ...); toàn bộ việc khởi tạo (`new`) được tập trung tại Composition Root (`Program.cs`). |

## 2. 4 Design Patterns được áp dụng

1. **Factory Pattern** (`Notifications/NotificationServiceFactory.cs`): Tạo `INotificationService` tương ứng theo `NotificationChannel` (`Email`, `Sms`, `Slack`).
2. **Decorator Pattern** (`Repositories/LoggingClubRepository.cs`): Bọc quanh `IClubRepository` để tự động ghi log các thao tác truy xuất dữ liệu mà không cần sửa `InMemoryClubRepository` hay `ClubService`.
3. **Strategy Pattern** (`Patterns/Strategies/`): Cho phép chuyển đổi linh hoạt định dạng xuất báo cáo (`ConsoleReportStrategy`, `CsvReportStrategy`) qua `ReportService`.
4. **Observer Pattern** (`Patterns/Observers/`): `EventService` thông báo sự kiện mới tạo tới danh sách `IEventObserver` (`EmailNotifier`, `LogNotifier`) mà không gắn cứng vào từng kênh xử lý.

## 3. Kiểm thử đơn vị (Unit Testing — AAA)

- `Ch02.Refactor.Tests/Domain/ClubTests.cs`: Kiểm thử `Club.Create`, giới hạn sức chứa `Club.HasRoom` ở biên 49/50 thành viên.
- `Ch02.Refactor.Tests/Domain/EventTests.cs`: Kiểm thử `Event.Register`, `Event.CheckIn`, tính tỷ lệ tham dự `AttendanceRate` và ngoại lệ khi check-in chưa đăng ký.
- `Ch02.Refactor.Tests/Patterns/PatternTests.cs`: Kiểm thử hành vi của cả 4 Design Pattern (Factory, Decorator, Strategy, Observer).
