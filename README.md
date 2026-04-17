# 📋 Employee Task Management System


## 📖 About the Project

The Employee Task Management System is a web-based application designed to simplify how organizations assign, track, and manage work across their teams. Built using **PHP** and **MySQL** with **XAMPP** as the local development environment, the system offers a clean and intuitive interface for both administrators and employees.

**Key capabilities:**
- Administrators can create and delegate tasks to specific employees
- Employees can view their assigned tasks, update progress, and receive notifications
- Everyone can filter and sort tasks by status, priority, or due date

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | HTML, CSS, Bootstrap 5.3.3, Font Awesome 4.7.0 |
| Backend | PHP 7.4+ |
| Database | MySQL / MariaDB 5.7+ |
| Server | Apache (via XAMPP v8.0+) |
| DB Admin | phpMyAdmin |

---

## ⚙️ System Requirements

**Hardware:**
- Processor: Intel Core i3 or equivalent
- RAM: 4 GB or higher
- Storage: 20 GB free disk space
- Display: 1024 × 768 resolution or higher

**Software:**
- XAMPP v8.0 or higher
- PHP 7.4 or higher
- MySQL / MariaDB 5.7 / 10.4 or higher
- Any modern browser (Chrome, Firefox, etc.)

---

## 🚀 Installation & Setup

1. **Install XAMPP** from [https://www.apachefriends.org/](https://www.apachefriends.org/) and start **Apache** and **MySQL** services.

2. **Clone / Extract the project** into the XAMPP `htdocs` folder:
   ```
   C:/xampp/htdocs/employee-task-management/
   ```

3. **Create the database** via phpMyAdmin:
   - Open `http://localhost/phpmyadmin`
   - Create a new database named `task_management_db`
   - Import the file `task_management_db.sql` included in the project

4. **Configure the database connection** in `DB_connection.php`:
   ```php
   $sName   = "localhost";
   $uName   = "root";
   $pass    = "";           // set your MySQL password if any
   $db_name = "task_management_db";
   ```

5. **Run the application** by visiting:
   ```
   http://localhost/employee-task-management/
   ```

---


## 🗄️ Database Schema

**`users` table** — stores admin and employee accounts  
**`tasks` table** — stores tasks with assignment and status info  
**`notifications` table** — stores in-app notifications per user

The `tasks.assigned_to` column is a foreign key referencing `users.id`.

---

## 👤 User Roles

| Feature | Admin | Employee |
|---------|:-----:|:--------:|
| View dashboard stats | ✅ | ✅ |
| Create / assign tasks | ✅ | ❌ |
| Edit / delete any task | ✅ | ❌ |
| Update own task status | ❌ | ✅ |
| Manage user accounts | ✅ | ❌ |
| View own tasks only | ❌ | ✅ |
| Receive notifications | ✅ | ✅ |

---

## 🔐 Security Features

- Passwords hashed using `password_hash()` (bcrypt) and verified with `password_verify()`
- PHP session management — every protected page validates the session
- Role-based access control (RBAC) — admin-only pages redirect unauthorized users
- Prepared statements (PDO) used throughout to prevent SQL injection

---

## ✅ Testing Summary

All core features were manually tested with both Admin and Employee accounts:

| Feature | Status |
|---------|--------|
| Login with valid / invalid credentials | ✅ Pass |
| Admin creates and assigns a task | ✅ Pass |
| Employee views and updates task status | ✅ Pass |
| Admin edits / deletes a task | ✅ Pass |
| Admin adds / removes a user | ✅ Pass |
| Notifications display correctly | ✅ Pass |
| Logout destroys session | ✅ Pass |
| Employee blocked from admin pages | ✅ Pass |

---

## 🔮 Future Enhancements

- **Email Notifications** — PHPMailer / SMTP alerts for task assignments and deadlines
- **Priority Levels** — Low / Medium / High / Critical flags on tasks
- **File Attachments** — Upload documents or images to tasks
- **Task Comments** — Per-task comment threads for team communication
- **Analytics Dashboard** — Chart.js visualizations for task completion rates
- **Mobile Responsive Design** — Enhanced CSS for smartphone and tablet support
- **REST API** — RESTful API layer for mobile or third-party integrations

---

## 📚 References

- PHP Documentation — https://www.php.net/docs.php
- MySQL Reference Manual — https://dev.mysql.com/doc/
- Bootstrap 5 Docs — https://getbootstrap.com/docs/5.3/
- XAMPP — https://www.apachefriends.org/
- W3Schools PHP — https://www.w3schools.com/php/