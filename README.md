# Student Management System

A simple Student Management System built using **Blazor, ASP.NET Core, Entity Framework Core, and SQL Server**.

## Project Overview

The Student Management System is a web application designed to manage basic student information. It allows users to register students and view the records stored in a SQL Server database.

## Technologies Used

- **Frontend:** Blazor, HTML, CSS, Bootstrap
- **Backend:** C#, ASP.NET Core
- **ORM:** Entity Framework Core 10
- **Database:** SQL Server LocalDB
- **IDE:** Visual Studio 2026 Community
- **Version Control:** Git and GitHub

## Features

### 1. Student Registration
- Enter student name.
- Enter email address.
- Enter branch.
- Save student information to SQL Server.

### 2. View Student Records
- Retrieve student records from SQL Server.
- Display student information in a table.
- Automatically refresh the list after adding a student.

## Project Structure

```text
StudentManagementSystem/
│
├── StudentManagementSystem/
│   ├── Components/
│   │   └── Pages/
│   │       └── Students.razor
│   ├── Data/
│   │   └── ApplicationDbContext.cs
│   ├── Models/
│   │   └── Student.cs
│   ├── Migrations/
│   ├── wwwroot/
│   ├── Program.cs
│   ├── appsettings.json
│   └── StudentManagementSystem.csproj
│
├── .gitignore
└── README.md
```

## Database Configuration

The application uses SQL Server LocalDB.

Database name: `StudentManagementDB`

Table name: `Students`

| Column | Data Type |
|---|---|
| Id | int (Primary Key) |
| Name | nvarchar |
| Email | nvarchar |
| Branch | nvarchar |

### Connection String

Configure the `DefaultConnection` entry in `appsettings.json`:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=(localdb)\\MSSQLLocalDB;Database=StudentManagementDB;Trusted_Connection=True;MultipleActiveResultSets=true;TrustServerCertificate=True"
  }
}
```

## How to Run the Project

### Prerequisites

- Visual Studio 2026 Community
- .NET 10 SDK or compatible SDK with .NET 10 targeting support
- SQL Server LocalDB
- Git

### Step 1: Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/StudentManagementSystem.git
```

### Step 2: Open the project

Open `StudentManagementSystem.sln` in Visual Studio.

### Step 3: Restore NuGet packages

```bash
dotnet restore
```

### Step 4: Start SQL Server LocalDB

```powershell
sqllocaldb start MSSQLLocalDB
```

### Step 5: Create or update the database

Open Visual Studio Package Manager Console and execute:

```powershell
Update-Database
```

### Step 6: Run the application

Press `F5` in Visual Studio or execute:

```bash
dotnet run
```

Navigate to the `/students` route to access student registration and records.

## Future Improvements

- Update student details.
- Delete student records.
- Add student search functionality.
- Add form validation.
- Implement user authentication.

## Author

Developed as a learning project to understand Blazor, ASP.NET Core, Entity Framework Core, SQL Server connectivity, and GitHub version control.
