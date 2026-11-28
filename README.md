# Employee Onboarding (Blazor WebAssembly + ASP.NET Core Web API)

A full-stack employee management app built with **.NET 8**. The Blazor WebAssembly front end talks to an ASP.NET Core Web API, which stores data in SQL Server through Entity Framework Core.

## Features

- List all employees in a searchable, sortable, paged table
- Add, edit and delete employees
- Form validation with data annotations (required fields, email format, date of birth not in the future)
- Success and error notifications
- Swagger UI for testing the API

## Tech stack

| Layer | Technology |
|---|---|
| Front end | Blazor WebAssembly, MudBlazor |
| Back end | ASP.NET Core Web API (.NET 8) |
| Data access | Entity Framework Core 8 |
| Database | Microsoft SQL Server (LocalDB for development) |
| API docs | Swagger / OpenAPI |

## Project structure

```
API/        ASP.NET Core Web API: controller, service layer, EF Core DbContext
UI/         Blazor WebAssembly client built with MudBlazor components
Utility/    Shared Employee model used by both the API and the UI
```

The API follows a simple layered design: `EmpController` → `IEmployeeService` / `EmployeeService` → `EmployeeDbContext`. The service is registered with dependency injection, and the shared `Utility` project keeps the API and the UI on the same model.

## API endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/Emp/GetAllEmployees` | List all employees |
| GET | `/Emp/GetEmployee?id={id}` | Get one employee |
| POST | `/Emp/AddEmployee` | Add an employee |
| PUT | `/Emp/UpdateEmployee` | Update an employee |
| DELETE | `/Emp/DeleteEmployee?id={id}` | Delete an employee |

## Running locally

Requirements: .NET 8 SDK and SQL Server LocalDB (installed with Visual Studio).

1. Clone the repository and open `TestEmpOnboarding.sln` in Visual Studio.
2. Check the connection string in `API/appsettings.json`. By default it uses LocalDB:
   `Server=(localdb)\MSSQLLocalDB;Database=EmployeeDB;Trusted_Connection=True;TrustServerCertificate=True`
3. Set **multiple startup projects** (right-click the solution → *Configure Startup Projects*) and start both **API** and **UI** using their `https` profiles.
4. The API runs on `https://localhost:7207` (Swagger at `/swagger`) and creates the `EmployeeDB` database on first run. The UI runs on `https://localhost:7221`.

## Author

**Renil Muhammad**, Software Engineer (.NET), Riyadh
[LinkedIn](https://www.linkedin.com/in/renilmuhammad/) · [GitHub](https://github.com/renil555)
