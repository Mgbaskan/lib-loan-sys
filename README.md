<h1 align="center">Library Loan System</h1>

<p align="center">A C# Windows Forms desktop application for library catalog, member, loan and return management backed by SQL Server.</p>

<p align="center">
  <img alt="C#" src="https://img.shields.io/badge/C%23-512BD4?style=flat-square" />
  <img alt=".NET Framework 4.7.2" src="https://img.shields.io/badge/.NET%20Framework%204.7.2-512BD4?style=flat-square" />
  <img alt="SQL Server" src="https://img.shields.io/badge/SQL%20Server-CC2927?style=flat-square" />
  <img alt="WinForms" src="https://img.shields.io/badge/WinForms-334155?style=flat-square" />
  <a href="LICENSE.txt"><img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-64748b?style=flat-square" /></a>
</p>

## Overview

Library Loan System is a desktop library management project with separate operational forms, a shared UI styling layer and SQL Server data access. It is designed around catalog management and the book lending lifecycle.

## Modules

| Module | Responsibility |
| --- | --- |
| Books | Catalog and stock management |
| Members | Library member records |
| Authors & categories | Catalog classification and reference data |
| Loans | Record book lending |
| Active loans | View outstanding lending records |
| Returns | Process book returns |

## Technology stack

| Layer | Technology |
| --- | --- |
| Desktop UI | C# / Windows Forms |
| Runtime | .NET Framework 4.7.2 |
| Database | Microsoft SQL Server |
| Data access | Microsoft.Data.SqlClient |
| Development | Visual Studio / NuGet |

## Getting started

1. Install Visual Studio with the .NET desktop development workload and the .NET Framework 4.7.2 targeting pack.
2. Clone the repository:

   ```bash
   git clone https://github.com/Mgbaskan/lib-loan-sys.git
   cd lib-loan-sys
   ```

3. Review [database/lib_loan_sys.sql](database/lib_loan_sys.sql) and run the adapted script in SQL Server Management Studio to initialize `KutuphaneDB`. The script contains instance-specific file paths and compatibility level 170; adjust these for your SQL Server installation and version before execution.
4. Open [LibraryLoanSystem.sln](LibraryLoanSystem.sln) in Visual Studio and restore NuGet packages.
5. Check the connection settings in [Database.cs](LibraryLoanSystem/DataAccess/Database.cs). The default uses the local SQLEXPRESS instance with Windows authentication.
6. Build and launch the solution with F5.

## Project structure

```text
lib-loan-sys/
├── LibraryLoanSystem.sln
├── LibraryLoanSystem/
│   ├── Forms/          # Management screens and shared UI helpers
│   ├── DataAccess/     # Database connection and query helpers
│   ├── Properties/
│   └── Program.cs      # Application entry point
├── database/
│   └── lib_loan_sys.sql
└── docs/
    └── LibraryLoanSystem_Sunum.pptx
```

## Documentation

- [Database schema](database/lib_loan_sys.sql)
- [Project presentation (Turkish, PowerPoint)](docs/LibraryLoanSystem_Sunum.pptx)

## Current scope

This is a desktop educational project. Review database configuration, permissions and connection security before deploying it in a real library environment.

## License

See [LICENSE.txt](LICENSE.txt) for the MIT license.
