# College Management System (CMS) 🎓

A role-based web application for managing academic operations — built as a BCA major project at NMKRV College for Women (2024–2025). Streamlines student records, faculty course assignments, attendance, and results through dedicated dashboards for each user role.

## 👥 User Roles

| Role | Capabilities |
|---|---|
| **Admin** | Manage teachers & students, assign/manage courses, add co-teachers, approve/disqualify student registrations, publish notifications, view dashboard stats |
| **Class Teacher** | View assigned & co-taught courses, mark attendance, create exams, enter/view results, manage student lists per course |
| **Student** | View attendance records, check published exam results, update personal profile, view notifications |

## 🛠️ Tech Stack

- **Frontend:** HTML, CSS, JavaScript
- **Backend:** PHP (procedural, mysqli)
- **Database:** MySQL (via phpMyAdmin)
- **Environment:** XAMPP (Apache + MySQL + PHP)
- **UI Framework:** Ruang Admin dashboard theme

## 📂 Project Structure

```
cms-main/
├── Admin/             # Admin dashboard, teacher/student/course management
├── ClassTeacher/       # Attendance, exams, results, student lists
├── Student/            # Student dashboard, attendance, results, profile
├── Includes/           # Shared DB connection & session handling
├── DATABASE FILE/      # cms.sql — full database schema
├── css/, media/, img/  # Static assets
├── vendor/             # Third-party libraries (jQuery, Font Awesome)
├── admin_login.php
├── student_login.php
├── teacher_login.php
├── one_time.php        # New user registration
└── index.php           # Landing / role-select page
```

## ✅ Key Features

- Role-based authentication with session management
- Admin approval workflow for new student registrations
- Co-teacher assignment (multiple faculty linked to one course)
- Date-based attendance tracking and viewing
- Exam creation and results publishing per course
- 20 documented test cases across Admin/Teacher/Student flows — all passing (functional, validation, security, and usability testing)

## 🚀 Setup & Run Locally

1. Install [XAMPP](https://www.apachefriends.org/) and start Apache + MySQL
2. Clone this repo into your `htdocs` folder:
   ```
   git clone <your-repo-url>
   ```
3. Open phpMyAdmin and create a database named `cms`
4. Import the schema from `DATABASE FILE/cms.sql`
5. Check `Includes/dbcon.php` matches your local MySQL credentials (default: host `localhost`, user `root`, no password)
6. Visit `http://localhost/cms-main/index.php` in your browser

## 🔮 Future Enhancements

- Parent portal for tracking child's attendance and academic progress
- Automated email/SMS alerts for attendance, exams, and announcements
- Mobile app (Android/iOS)
- Granular role-based access control

## 📄 Project Report

Full project documentation (SRS, system design, ER/UML diagrams, and test case tables) is available in the accompanying project report PDF.

## 👤 Author

**Fathima Farheen MK**
📧 fathimafarheen.m@gmail.com
🔗 [LinkedIn](https://linkedin.com/in/fathima-farheen-m-348486300) · [GitHub](https://github.com/FathimaFarheen-ai)

---

## ⚠️ Usage & Copyright

© 2026 Fathima Farheen MK. All rights reserved.

This project is provided for portfolio and viewing purposes only.

Unauthorized copying, modification, redistribution or reuse is prohibited.
