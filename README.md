# Employee Registration System

<div align="center">

![GitHub repo size](https://img.shields.io/github/repo-size/Alok345/employee_ragistration-_form?style=for-the-badge)
![GitHub contributors](https://img.shields.io/github/contributors/Alok345/employee_ragistration-_form?style=for-the-badge)
![License](https://img.shields.io/github/license/Alok345/employee_ragistration-_form?style=for-the-badge)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

**A secure and streamlined web-based solution for employee data management.**

</div>

---

## 📝 Description
The **Employee Registration System** is a robust web application built to facilitate the seamless collection and management of employee records. Developed by **Alok345**, this project focuses on data integrity, ease of use, and a modular architecture to handle registration workflows efficiently.

---

## 🚀 Key Features
*   **Modular Architecture:** Separation of concerns using dedicated files for database configuration, logic, and UI.
*   **Secure Registration:** Validated input handling for employee details.
*   **Administrative Dashboard:** Dedicated admin interface to monitor and manage registered entries.
*   **Scalable Database Design:** Pre-configured MySQL integration for efficient data storage.
*   **Clean UI/UX:** User-friendly forms designed for quick onboarding and data entry.

---

## 💻 Tech Stack
| Category | Technology |
| :--- | :--- |
| **Backend** | PHP 8.x |
| **Database** | MySQL |
| **Frontend** | HTML5, CSS3, JavaScript |

---

## 📂 Project Structure
```text
employee_ragistration-_form/
├── admin.php           # Admin panel for data viewing
├── db_config.php       # Database connection settings
├── form_fields.php     # Reusable form component definitions
├── functions.php       # Core business logic and helpers
├── index.php           # Main landing page
└── register.php        # Processing script for form submissions
```

---

## ⚙️ Installation & Setup

Follow these steps to get the project running on your local machine:

### 1. Prerequisites
*   Install [XAMPP](https://www.apachefriends.org/index.html) or [WAMP](http://www.wampserver.com/).
*   Ensure your MySQL server is running.

### 2. Clone the Repository
```bash
git clone https://github.com/Alok345/employee_ragistration-_form.git
cd employee_ragistration-_form
```

### 3. Database Configuration
1. Open `db_config.php`.
2. Update the credentials to match your local database settings:
   ```php
   $host = 'localhost';
   $db   = 'your_database_name';
   $user = 'your_username';
   $pass = 'your_password';
   ```

### 4. Import Database
*   Open `phpMyAdmin`.
*   Create a new database and import the associated SQL schema (ensure you have the table structure defined).

---

## 📖 Usage
1. Move the folder to your web server's root directory (e.g., `htdocs` in XAMPP).
2. Navigate to `http://localhost/employee_ragistration-_form/index.php` in your browser.
3. Fill out the registration form to save data to your database.
4. Access the admin dashboard at `admin.php` to review submitted records.

---

## ⚖️ License
This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for more information.

---

<div align="center">
    <sub>Built with ☕ by Alok345</sub>
</div>