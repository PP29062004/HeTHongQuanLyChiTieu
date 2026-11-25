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

Solution [ViSmart.sln](../ViSmart.sln) nằm ở thư mục gốc, cùng với tài liệu trong `docs/`. Ứng dụng web nằm trong [`src/ViSmart.Web/`](../src/ViSmart.Web).

| Thư mục | Vai trò |
| --- | --- |
| [`Controllers/`](../src/ViSmart.Web/Controllers) và [`Views/`](../src/ViSmart.Web/Views) | Các màn hình và xử lý nghiệp vụ phía người dùng. |
| [`Areas/Admin/`](../src/ViSmart.Web/Areas/Admin) | Quản lý người dùng, vai trò và xem dữ liệu tài chính. |
| [`Models/Data/`](../src/ViSmart.Web/Models/Data) | Thực thể và ánh xạ quan hệ cho EF Core. |
| [`Models/ViewModels/`](../src/ViSmart.Web/Models/ViewModels) | Mô hình dữ liệu phục vụ trang báo cáo. |
| [`Services/`](../src/ViSmart.Web/Services) | Tích hợp tỷ giá và kiểm tra ngưỡng Survival Mode. |
| [`Migrations/`](../src/ViSmart.Web/Migrations) | Lịch sử thay đổi lược đồ SQL Server. |
| [`wwwroot/`](../src/ViSmart.Web/wwwroot) | CSS, JavaScript và các thư viện giao diện. |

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

[Ánh xạ cơ sở dữ liệu](../src/ViSmart.Web/Models/Data/ApplicationDbContext.cs) · [Khởi tạo ứng dụng](../src/ViSmart.Web/Program.cs)
