# Clinical Management System

An ASP.NET Core MVC web application for managing clinic staff accounts and patient records, with role-based sign-in for Admin, Receptionist, Doctor, Pharmacist and Lab users.

> Status: work in progress. See [Known limitations](#known-limitations) for what is and is not implemented on this branch.

## Features

- Login page that authenticates against a SQL Server stored procedure and keeps the signed-in user in the session.
- After login, the user is redirected according to their role.
- Admin dashboard with separate pages to list, add, edit, delete (deactivate) and activate/deactivate:
  - Receptionists
  - Doctors
  - Pharmacists
  - Lab technicians
- Receptionist area with a patient management page (list, add, edit) and form validation on name and phone number. See the limitations below regarding the current state of this code.
- Logout, which clears the session.

## Tech stack

- .NET 8 (`net8.0`), ASP.NET Core MVC with Razor views
- SQL Server, accessed with `Microsoft.Data.SqlClient` (ADO.NET and stored procedures; no Entity Framework)
- Bootstrap and jQuery (served from `wwwroot/lib`), Google Fonts (Inter)

## Project structure

```
ClinicalManagementSystem.sln
ClinicalManagementSystem/
  Controllers/    Account, Admin, Home, Receptionist controllers
  Models/         Doctor, Lab, Pharmacist, Receptionist, Role, User
  ViewModel/      Login, Patient, StaffCreate, User view models
  Repository/     ADO.NET data access (stored procedure calls)
  Service/        Service layer between controllers and repositories
  Views/          Razor views (Account, Admin, Home, Receptionist, Shared)
  wwwroot/        CSS, JavaScript, images, client libraries
  Program.cs      Service registration, session and routing
  appsettings.json
```

## Getting Started

### Prerequisites

- .NET 8 SDK
- SQL Server (a local instance or SQL Server Express)

### Clone

```
git clone https://github.com/vineesha-dev0912/ClinicalManagementSystem.git
cd ClinicalManagementSystem
```

### Configure the connection string

Edit `ClinicalManagementSystem/appsettings.json` and set `ConnStrMVC` for your SQL Server. The default value is:

```
Server=.;Database=ClinicalCMS_DB;Trusted_Connection=True;TrustServerCertificate=True
```

### Database

The application reads and writes data only through SQL Server stored procedures (for example `sp_LoginUser`, `sp_GetAllUsers`, `sp_GetDoctors`, `sp_InsertDoctor`) and uses tables such as `Users` and `Roles`. The database is not created automatically: there are no Entity Framework migrations, and this repository does not contain a schema or SQL script. You must create the `ClinicalCMS_DB` database, its tables and the stored procedures yourself before the application can work.

### Run

```
cd ClinicalManagementSystem
dotnet run
```

The default route opens the login page. The launch profiles in `Properties/launchSettings.json` use `http://localhost:5134` and `https://localhost:7099`.

## Roles

The login redirects users by role name (`Admin`, `Receptionist`, `Doctor`, `Pharmacist`, `Lab`):

| Role | Redirect target | Implemented in this repository |
|------|-----------------|--------------------------------|
| Admin | Admin dashboard | Yes |
| Receptionist | Receptionist dashboard | Controller and views exist (see limitations) |
| Doctor | `Doctor/TodayAppointments` | No controller or views |
| Pharmacist | `Pharmacist/Index` | No controller or views |
| Lab | `Lab/Index` | No controller or views |

## Screenshots

_Screenshots coming soon._

## Known limitations

- The code on `master` does not currently compile. `ReceptionistController` calls `_patientService` (`GetAllPatients`, `AddPatient`, `UpdatePatient`), but no patient service or repository is declared or registered anywhere in the project.
- Appointments and billing are not implemented; there are no models, controllers or views for them.
- Doctor, Pharmacist and Lab roles are redirected to controllers that do not exist.
- No database schema or stored procedure scripts are included.
- Passwords are passed to the `sp_LoginUser` stored procedure as plain strings, and the user list query reads the password back into a view model. Hashing is not done in the application code.
- There is no authorization on the controllers: pages such as `/Admin/...` are not guarded by an authentication or role check in the code.
- Several admin actions that change data (`DeleteDoctor`, `DeleteReceptionist`, etc.) are handled by GET requests.
- `RoleRepository` reads a connection string named `DefaultConnection`, which is not defined in `appsettings.json` (only `ConnStrMVC` is).
- No automated tests are included.

## License

Released under the [MIT License](LICENSE).

## Author

Vineesha Albert A

- GitHub: https://github.com/vineesha-dev0912
- LinkedIn: https://www.linkedin.com/in/vineeshaalbert/