# ViSmart personal finance tracker

[Tiếng Việt](../README.md) · [Architecture and data model](architecture.md)

ViSmart is a coursework project built by **Pham Thanh Phuc** and **Ly Hung Thanh**. It gives users one place to record income and expenses, manage savings goals and loans, track investments, and review a monthly financial report.

## What the application demonstrates

- An ASP.NET Core MVC application with server-rendered Razor pages, EF Core migrations, and SQL Server persistence.
- Transaction-driven account balances. Income increases the balance and expenses decrease it.
- Monthly reporting with totals for income, spending by category, savings, debt, and investment performance.
- ASP.NET Core Identity authentication and a role-restricted administration area. Live exchange-rate lookup is optional and uses ExchangeRate-API.

## Run locally

Install Git, the [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0), and SQL Server. The default connection uses SQL Server Express LocalDB on Windows. For another instance, set the `ConnectionStrings__DefaultConnection` environment variable before applying migrations and launching the application.

```bash
git clone https://github.com/PP29062004/QLTCN_ViSmart.git
cd QLTCN_ViSmart
dotnet tool restore
cd src/ViSmart.Web
dotnet ef database update
dotnet run --launch-profile http
```

Open [http://localhost:5253](http://localhost:5253) and select **Đăng ký** to register. The interface is in Vietnamese. With a zero opening balance, record 8,000,000 VND in income and 350,000 VND in expenses in the same month. The expected closing balance and monthly net savings are both 7,650,000 VND.

For Visual Studio, open [ViSmart.sln](../ViSmart.sln) from the repository root.

To configure the optional admin account and exchange-rate integration, see [local configuration](../README.md#cấu-hình-tùy-chọn).
