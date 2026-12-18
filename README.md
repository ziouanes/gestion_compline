# Complaint Management System

A Windows desktop application for recording and following up customer complaints. Each complaint links a bill, a trader and a customer, and moves through statuses until it is closed. Access is controlled by user accounts with two roles.

## Features

- Login form backed by a users table, with two roles:
  - Role 1 (administrator): all screens, including updating any complaint and managing users
  - Role 2 (agent): add complaints, process open complaints and view the complaint list
- Add a complaint: bill number, trader name and phone, customer name and phone, entry date, complaint description, notes, status, complaint type and receiver
- Process complaints ("recive compline"): pick a complaint that is still open, unanswered or in progress, update its details, status and the person who solved it, or delete it
- Update any complaint ("update compline", administrators only)
- Complaint statuses: OPEN, NOTE RESPONE, UNDER PROCESSE, CLOSE
- List of all complaints with export to Excel (Microsoft Office Interop)
- User management: add users with a role, change a user's password, delete users
- MDI main window with log in / log out menu
- Visual Studio Setup projects to build an installer

## Tech Stack

- C# / Windows Forms, .NET Framework 4.7.2
- Microsoft SQL Server (`System.Data.SqlClient`)
- Microsoft.Office.Interop.Excel 15.0
- Visual Studio Installer Projects (`Setup`, `Setup22`)

## Project Structure

```
p2.sln
p2/
  Program.cs          Entry point and SQL Server connection
  acceulle.cs         Main MDI window and menu (enabled according to role)
  Form1.cs            Login form
  add_compline.cs     New complaint
  edit.cs             Process open complaints
  EDITALL.cs          Update any complaint
  allcompline.cs      Complaint list and Excel export
  new user.cs         Add a user
  updateusers.cs      Change password / delete users
Setup/, Setup22/      Installer projects
```

## Database

The application uses a SQL Server database with these tables:

- `admin_1` - users (`id`, `userid`, `Role_1`, `password_1`)
- `Compline` - complaints (`Compline_id`, `bill_number`, `Trader_name`, `trader_phone`, `customer_name`, `customer_phone_number`, `date_enter_compline`, `explain_complain`, `notic`, `State_of_complaine`, `complain_type`, `reciver`, `solved_by`)

No schema script is included; create these tables before running the application.

## Getting Started

### Prerequisites

- Windows with Visual Studio
- .NET Framework 4.7.2
- Microsoft SQL Server
- Microsoft Excel (for the Excel export)

### Setup

1. Create the database and the tables listed above, and add a first user with role `1`.
2. Set your SQL Server connection string in `p2/Program.cs`.
3. Open `p2.sln` in Visual Studio, restore the NuGet packages and run the `p2` project.

## Usage

1. Open **Connection > Log_in** and sign in.
2. Use **Add_compline** to record a new complaint.
3. Use **recive compline** to work on open complaints and update their status.
4. Use **Show all compline** to see every complaint and export the list to Excel.
5. Administrators can use **update compline** and **update Users** to edit any complaint and manage accounts.
