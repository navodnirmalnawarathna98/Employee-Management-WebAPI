# Employee Management Web API

A beginner-friendly ASP.NET Core Web API project demonstrating CRUD operations using Entity Framework Core and SQL Server.

---

## Project Overview

This project teaches how to build a complete Employee Management REST API using:

* ASP.NET Core Web API
* Entity Framework Core
* SQL Server
* Swagger/OpenAPI
* Dependency Injection
* DTO Validation
* CRUD Operations

The project is designed for students and beginners who want to learn modern Web API development with .NET.

---

## Features

✔ Create Employee

✔ Get All Employees

✔ Get Employee By ID

✔ Update Employee

✔ Delete Employee

✔ SQL Server Integration

✔ Entity Framework Core

✔ Swagger Documentation

✔ Custom API Route Naming

---

## Technologies Used

| Technology            | Version |
| --------------------- | ------- |
| ASP.NET Core          | .NET 8  |
| Entity Framework Core | Latest  |
| SQL Server            | 2019+   |
| Swagger               | OpenAPI |
| Visual Studio         | 2022    |

---

## Project Structure

```text
SampleApiApp
│
├── Controllers
│   └── EmployeeController.cs
│
├── Models
│   ├── Entities
│   │   └── Employee.cs
│   │
│   └── DTOs
│       └── AddEmployeeDto.cs
│
├── Utili
│   └── DBConnection.cs
│
├── Migrations
│
├── Program.cs
│
└── appsettings.json
```

---

## Step 1 – Create ASP.NET Core Web API

1. Open Visual Studio 2022
2. Click Create New Project
3. Select ASP.NET Core Web API
4. Configure Project Name
5. Click Create

### Visual Guide

![Create Project](docs/images/create-project.png)

---

## Step 2 – Create Employee Entity

Create:

```text
Models
└── Entities
    └── Employee.cs
```

```csharp
public class Employee
{
    public int EmployeeId { get; set; }
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public string Email { get; set; }
    public string PhoneNumber { get; set; }
    public string Department { get; set; }
    public string Position { get; set; }
    public decimal Salary { get; set; }
    public DateTime HireDate { get; set; }
    public bool Status { get; set; }
}
```

---

## Step 3 – Configure SQL Server Connection

Open:

```json
appsettings.json
```

```json
"ConnectionStrings": {
  "DefaultConnection": "Server=YOUR_SERVER;Database=EmployeeDB;Trusted_Connection=True;TrustServerCertificate=True;"
}
```

### Visual Guide

![SQL Server Name](docs/images/sql-server-name.png)

---

## Step 4 – Create DbContext

Create:

```text
Utili
└── DBConnection.cs
```

Register DbContext in Program.cs:

```csharp
builder.Services.AddDbContext<DBConnection>(options =>
    options.UseSqlServer(
        builder.Configuration.GetConnectionString("DefaultConnection")
    ));
```

---

## Step 5 – Create Migration

Open Package Manager Console:

```powershell
Add-Migration InitialCreate
```

Then:

```powershell
Update-Database
```

### Visual Guide

![Migration](docs/images/migration.png)

---

## Step 6 – Create DTO

Create:

```text
Models
└── DTOs
    └── AddEmployeeDto.cs
```

Features:

* Required Validation
* Email Validation
* Phone Validation
* Salary Validation

---

## Step 7 – Create Employee Controller

Create:

```text
Controllers
└── EmployeeController.cs
```

Inject DB Context:

```csharp
private readonly DBConnection _context;

public EmployeeController(DBConnection context)
{
    _context = context;
}
```

---

## API Endpoints

### Get All Employees

```http
GET /api/Employee
```

Returns all employees.

---

### Get Employee By ID

```http
GET /api/Employee/{id}
```

Example:

```http
GET /api/Employee/1
```

---

### Create Employee

```http
POST /api/Employee
```

Sample Request:

```json
{
  "firstName": "John",
  "lastName": "Smith",
  "email": "john@gmail.com",
  "phoneNumber": "0771234567",
  "department": "IT",
  "position": "Software Engineer",
  "salary": 120000
}
```

---

### Update Employee

```http
PUT /api/Employee/{id}
```

Example:

```http
PUT /api/Employee/1
```

---

### Delete Employee

```http
DELETE /api/Employee/{id}
```

Example:

```http
DELETE /api/Employee/1
```

---

## Swagger Testing

Run the application using the green Run button in Visual Studio.

Swagger will automatically open in your browser.

### Visual Guide

![Swagger Home](docs/images/swagger-home.png)

### Test Endpoint

1. Click Try it Out
2. Enter data
3. Click Execute
4. View Response

![Get Employees](docs/images/get-all.png)

---

## Custom API Naming

Default Route:

```csharp
[Route("api/[controller]")]
```

URL:

```http
/api/Employee
```

Custom Route:

```csharp
[Route("api/employees")]
```

URL:

```http
/api/employees
```

Custom Action Name:

```csharp
[HttpGet("all")]
```

URL:

```http
GET /api/employees/all
```

---

## Recommended REST Naming

```http
/api/employees
/api/students
/api/products
/api/orders
```

---

## Learning Outcomes

After completing this project you will understand:

* ASP.NET Core Web API Fundamentals
* Entity Framework Core
* SQL Server Integration
* Dependency Injection
* DTO Validation
* CRUD Operations
* Swagger Documentation
* REST API Design

---

## Author

Developed for educational purposes to help students learn ASP.NET Core Web API development.

---

## License

This project is available under the MIT License.
