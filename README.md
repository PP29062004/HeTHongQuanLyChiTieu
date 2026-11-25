# ViSmart | Quản lý tài chính cá nhân

ViSmart là ứng dụng web giúp người dùng ghi nhận thu chi, theo dõi số dư và xem lại tình hình tài chính theo tháng. Từ cùng một giao diện, người dùng có thể theo dõi mục tiêu tiết kiệm, khoản vay và giá trị các khoản đầu tư.

> **English overview** · ViSmart is an ASP.NET Core MVC web app for tracking personal income, expenses, savings goals, loans, and investments. It uses Razor, EF Core, SQL Server, and ASP.NET Core Identity. [Technical overview and setup in English](docs/README.en.md).

**C# · ASP.NET Core MVC (.NET 8) · Razor · Entity Framework Core · SQL Server · Chart.js**

[Chức năng](#chức-năng) · [Kiến trúc](docs/architecture.md) · [Chạy trên máy](#chạy-trên-máy) · [Luồng trải nghiệm](#luồng-trải-nghiệm)

## Chức năng

| Nghiệp vụ | Người dùng có thể làm gì |
| --- | --- |
| Tài khoản và thu chi | Tạo tài khoản tài chính, phân loại thu chi và ghi giao dịch. Hệ thống cập nhật số dư theo giao dịch. |
| Mục tiêu tiết kiệm | Đặt số tiền, hạn hoàn thành và theo dõi tiến độ. |
| Nợ và khoản vay | Ghi nhận khoản vay, lãi suất và từng lần trả nợ. Xem số tiền còn phải trả và lịch sử thanh toán. |
| Đầu tư | Ghi giá trị ban đầu, cập nhật giá trị hiện tại và theo dõi lãi hoặc lỗ. |
| Báo cáo tháng | Xem tổng thu, tổng chi, chênh lệch thu chi và biểu đồ chi tiêu theo danh mục. |
| Tỷ giá và cảnh báo | Tra cứu tỷ giá, quy đổi tiền tệ và nhận thông báo trong ứng dụng. **Survival Mode** được bật khi kiểm tra thấy tổng số dư dưới 500.000 đồng. |
| Quản trị | Quản lý tài khoản đăng nhập và vai trò, xem dữ liệu nghiệp vụ và báo cáo theo người dùng. |

## Cách ứng dụng xử lý dữ liệu

- Khi tạo giao dịch, khoản thu làm tăng số dư và khoản chi làm giảm số dư của tài khoản tương ứng. Mã nguồn nằm trong [QuanLyGiaoDichController.cs](src/ViSmart.Web/Controllers/QuanLyGiaoDichController.cs).
- Báo cáo lọc giao dịch theo người dùng, tháng và năm, sau đó tính **tiền tiết kiệm trong kỳ = tổng thu − tổng chi**. Mã nguồn nằm trong [BaoCaoController.cs](src/ViSmart.Web/Controllers/BaoCaoController.cs).
- ASP.NET Core Identity xác thực người dùng. Các controller quản trị yêu cầu vai trò `Admin`. Xem [sơ đồ kiến trúc và dữ liệu](docs/architecture.md).

## Chạy trên máy

**Yêu cầu** · [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0), Git và SQL Server. Cấu hình mặc định dùng SQL Server Express LocalDB trên Windows và tạo cơ sở dữ liệu `ViSmart`.

```bash
git clone https://github.com/PP29062004/QLTCN_ViSmart.git
cd QLTCN_ViSmart
dotnet tool restore
cd src/ViSmart.Web
dotnet ef database update
dotnet run --launch-profile http
```

Mở [http://localhost:5253](http://localhost:5253) và dùng **Đăng ký** để tạo tài khoản người dùng.

Nếu dùng Visual Studio, mở solution [ViSmart.sln](ViSmart.sln) ở thư mục gốc của repository.

### Cấu hình tùy chọn

Chạy các lệnh cấu hình sau từ thư mục `src/ViSmart.Web`.

Nếu dùng một SQL Server khác, đặt `ConnectionStrings__DefaultConnection` trong biến môi trường của terminal trước khi chạy migration và ứng dụng. Ví dụ PowerShell dưới đây dùng xác thực Windows.

```powershell
$env:ConnectionStrings__DefaultConnection = 'Server=localhost;Database=ViSmart;Integrated Security=True;TrustServerCertificate=True'
```

Để dùng màn hình tỷ giá, lấy khóa từ [ExchangeRate-API](https://www.exchangerate-api.com/) và lưu với .NET User Secrets trong môi trường Development.

```bash
dotnet user-secrets set "ExchangeRateApi:ApiKey" "<your-api-key>"
```

Để trải nghiệm khu vực quản trị, đặt cả email lẫn mật khẩu riêng trước khi khởi động lại ứng dụng. Chọn mật khẩu có chữ hoa, chữ thường, số và ký tự đặc biệt. Đăng nhập bằng email đã đặt rồi mở `/Admin/BaoCao`.

```bash
dotnet user-secrets set "SeedAdmin:Email" "vismart-admin@example.test"
dotnet user-secrets set "SeedAdmin:Password" "<your-strong-password>"
```

## Luồng trải nghiệm

1. Đăng ký và tạo tài khoản tài chính với số dư ban đầu là 0 đồng.
2. Tạo danh mục thu **Lương** và danh mục chi **Ăn uống**.
3. Ghi khoản thu **8.000.000 đồng** và khoản chi **350.000 đồng** vào cùng tài khoản trong tháng hiện tại.
4. Mở **Báo cáo tổng quan** của tháng đó. Số dư tài khoản và chênh lệch thu chi đều là **7.650.000 đồng** với bộ dữ liệu này.
5. Tạo một mục tiêu tiết kiệm và thêm số tiền đã tích lũy để xem tỷ lệ hoàn thành.

## Nhóm thực hiện

Đồ án chuyên ngành Hệ thống thông tin, 2025. Nhóm thực hiện gồm **Phạm Thanh Phúc** và **Lý Hưng Thành**.
