# DepartmentEmployeeApp 🏢👨‍💼

A modern web application for managing departments and employees, built with **ASP.NET Core MVC**, **Entity Framework Core**, and **SQLite**, with full user authentication and authorization using **ASP.NET Core Identity**.

---

## 🔐 Authentication & Authorization
This system includes a complete **Authentication & Authorization** module:

- 🔑 **User Registration & Login** using ASP.NET Core Identity.
- 🔒 Only authenticated users can:
  - Add, edit, or delete departments.
  - Add, edit, or delete employees.
- 👀 Anonymous users can:
  - View department or employee details only.
- 🧭 Identity UI integrated with areas & Razor Pages.
- 🚪 Secure logout via dropdown.

---

## 💡 Features
- Create, edit, delete, and view **departments**.
- Create employees and assign them to departments using a dropdown.
- View, edit, and delete employee information.
- Authentication required for modifying data.
- Anonymous users can only view data.
- Simple, modern, and calm UI with a dark navbar and soft gray background.
- Bootstrap 5 integration for responsive design.

---

## 🛠️ Technologies Used
- ASP.NET Core MVC (.NET 8)
- Entity Framework Core (Code-First)
- ASP.NET Core Identity
- SQLite
- Bootstrap 5

---

## 🚀 Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/Ahmed-Akl-20/DepartmentEmployeeApp.git
2. Open the solution in Visual Studio.

3. Open Package Manager Console and run:
- Add-Migration InitialCreate
- Update-Database

4. Press F5 or click Run to launch the application.

📂 Project Structure
- /Controllers → Contains logic for DepartmentsController and EmployeesController.

- /Models → Includes Department and Employee classes with relationships.

- /Views → Razor views for both modules.

- /Data → Contains AppDbContext for EF Core and Identity.

- /Areas/Identity → ASP.NET Identity Pages (Login, Register, Manage).

👨‍💻 Developed By
Ahmed Ashraf
📧 aklahmed535@gmail.com
🔗 [LinkedIn](https://www.linkedin.com/in/ahmedakl20?lipi=urn%3Ali%3Apage%3Ad_flagship3_profile_view_base_contact_details%3BFSlPvMctSg6E820uh1%2FSIg%3D%3D)

📌 Notes
- Make sure you have .NET 9 SDK installed.

- This project is ideal for beginners who want to learn ASP.NET Core MVC with EF Core and Authentication in a real-world example.

