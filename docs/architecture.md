# Kiến trúc ViSmart

[Trang dự án](../README.md) · [English overview](README.en.md)

ViSmart dùng ASP.NET Core MVC để phục vụ trang Razor. Các controller truy vấn và ghi dữ liệu qua `ApplicationDbContext`. ASP.NET Core Identity quản lý xác thực và vai trò. Dịch vụ tỷ giá gọi API bên ngoài qua `HttpClient`.

```mermaid
flowchart LR
    Browser[Trình duyệt] --> MVC[ASP.NET Core MVC]
    MVC --> Views[Razor và Chart.js]
    MVC --> Controllers[Controller nghiệp vụ và Admin]
    Controllers --> Identity[ASP.NET Core Identity]
    Controllers --> EF[ApplicationDbContext]
    Identity --> EF
    EF --> SQL[(SQL Server)]
    Controllers --> Rates[ExchangeRateService]
    Rates --> Provider[ExchangeRate-API]
    Controllers --> Survival[SurvivalModeService]
    Survival --> EF
```

## Cấu trúc mã nguồn

| Thư mục | Vai trò |
| --- | --- |
| [`Controllers/`](../Controllers) và [`Views/`](../Views) | Các màn hình và xử lý nghiệp vụ phía người dùng. |
| [`Areas/Admin/`](../Areas/Admin) | Quản lý người dùng, vai trò và xem dữ liệu tài chính. |
| [`Models/Data/`](../Models/Data) | Thực thể và ánh xạ quan hệ cho EF Core. |
| [`Models/ViewModels/`](../Models/ViewModels) | Mô hình dữ liệu phục vụ trang báo cáo. |
| [`Services/`](../Services) | Tích hợp tỷ giá và kiểm tra ngưỡng Survival Mode. |
| [`Migrations/`](../Migrations) | Lịch sử thay đổi lược đồ SQL Server. |
| [`wwwroot/`](../wwwroot) | CSS, JavaScript và các thư viện giao diện. |

## Quan hệ dữ liệu chính

```mermaid
erDiagram
    ApplicationUser ||--o{ TaiKhoan : so_huu
    ApplicationUser ||--o{ GiaoDich : ghi_nhan
    ApplicationUser ||--o{ MucTieu : dat
    ApplicationUser ||--o{ NoKhoanVay : theo_doi
    ApplicationUser ||--o{ DauTu : theo_doi
    ApplicationUser ||--o{ ThongBao : nhan
    ApplicationUser ||--o{ BaoCao : co
    TaiKhoan ||--o{ GiaoDich : ghi_nhan
    DanhMuc ||--o{ GiaoDich : phan_loai
    DanhMuc ||--o{ MucTieu : phan_loai
    NoKhoanVay ||--o{ LichSuTraNo : co
    LoaiDauTu ||--o{ DauTu : phan_loai
```

[Ánh xạ cơ sở dữ liệu](../Models/Data/ApplicationDbContext.cs) · [Khởi tạo ứng dụng](../Program.cs)
