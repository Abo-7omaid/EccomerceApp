# EcommerceApp — C# WinForms Starter

Early **C# Windows Forms** (.NET Framework 4.7.2) desktop lab starter configured to connect to a local **SQL Server LocalDB** database file.

> **Status:** Initial project skeleton (lab/learning setup). Full business logic and UI forms are not implemented in this repository.

---

## What's Inside

- `Form1.cs` / `Form1.Designer.cs` — Main Windows Forms window shell
- `ServerName.cs` / `ServerName.Designer.cs` — Secondary form shell
- `DBConnection.cs` — Helper class reading the connection string from `Properties.Settings.Default.connection`
- `App.config` — Application configuration referencing `(LocalDB)\MSSQLLocalDB`
- `EcommerceApp.csproj` — Visual Studio project targeting `.NET Framework v4.7.2` (`WinExe`)

---

## Prerequisites

- **Windows** with **Visual Studio** (`.NET desktop development` workload)
- **.NET Framework 4.7.2** Developer Pack
- **SQL Server Express LocalDB**

---

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/Abo-7omaid/EccomerceApp.git
   ```
2. Open `EcommerceApp.csproj` in Visual Studio.
3. Update the `AttachDbFilename` path in `App.config` to match the local path of your `.mdf` database file.
4. Build and run (`F5`).

---

## Maintenance Notes

- This repo contains committed Visual Studio build outputs (`bin/`, `obj/`) and sample `.mdf`/`.ldf` database files from the original initial commit. Consider adding a standard Visual Studio `.gitignore` before further development.

---

## Author

**Ahmed Alrubaiee** — [github.com/Abo-7omaid](https://github.com/Abo-7omaid)
