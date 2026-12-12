# GHR Intern-Track

## Smart Internship Tracking and Verification System

GHR Intern-Track is a web-based internship management system designed to centralize the complete internship lifecycle for **Students, Companies, Faculty, and Training & Placement (T&P) administrators**.

The system helps colleges track internship applications, selected interns, attendance, tasks, feedback, completion status, certificates, and verification from a single platform.

---

## 1. Main Objectives

- Centralize the college internship process.
- Allow students to create profiles and apply for internships.
- Allow companies to post internships and manage applications.
- Allow companies to manage selected interns.
- Track student attendance during internships.
- Assign and track internship tasks.
- Allow companies to review submitted tasks and give feedback/rating.
- Allow faculty to monitor assigned students and internship progress.
- Track internship completion and company remarks.
- Upload and verify internship certificates.
- Provide T&P administrators with centralized verification and monitoring.

---

## 2. Technology Stack

### Frontend

- HTML5
- CSS3
- Vanilla JavaScript
- Responsive dashboard UI

### Backend

- Node.js
- Express.js

### Database

- SQLite3

### Other Packages

- **bcrypt** – password hashing
- **express-session** – session management
- **multer** – file uploads
- **nodemailer** – email functionality
- **qrcode** – QR-code functionality
- **nodemon** – development server auto-restart

The project uses CommonJS modules and does not require React, Angular, Vue, MongoDB, or MySQL.

---

## 3. User Roles

### Student

Students can:

- Register and log in.
- Create and manage their profile.
- Browse internship opportunities.
- Apply for internships.
- Track application status.
- View selected/confirmed internships.
- View internship-related tasks.
- Submit task work where supported.
- View attendance information.
- View feedback/progress information.
- Upload internship certificates.

### Company

Companies can:

- Create and manage company profiles.
- Post internship opportunities.
- View applications.
- Shortlist/select students.
- Manage selected interns.
- Mark attendance.
- Assign internship tasks.
- Review submitted tasks.
- Give student ratings and feedback.
- Update internship completion status and company remarks.
- Manage internship certificates.

### Faculty

Faculty functionality is primarily monitoring-oriented. Faculty can monitor assigned students and view relevant internship information such as:

- Attendance
- Company tasks
- Student progress
- Company feedback
- Internship information

Faculty write access is restricted where required by the application workflow.

### T&P / Administrator

T&P users can manage and verify internship-related information, including:

- Internship verification
- Company verification
- Self-found internship verification
- Certificate verification
- Faculty assignment
- Internship monitoring

---

## 4. Major Modules

### Student Module

- Student registration/login
- Student profile
- Internship search
- Internship applications
- Application tracking
- Selected internship tracking
- Internship tasks
- Attendance information
- Progress/feedback
- Certificate upload

### Company Module

- Company registration/login
- Company profile
- Internship posting
- Application management
- Selected interns
- Manage Intern
- Attendance management
- Task management
- Feedback and rating
- Internship completion
- Certificate management

### Faculty Module

- Faculty dashboard
- Assigned student monitoring
- Internship monitoring
- Attendance monitoring
- Task monitoring
- Progress and feedback monitoring

### T&P Module

- T&P dashboard
- Internship verification
- Company verification
- Self-found internship verification
- Certificate verification
- Faculty assignment

---

## 5. Internship Workflow

```text
Student Registration
        |
        v
Student Profile
        |
        v
Search / View Internship
        |
        v
Apply for Internship
        |
        v
Company Reviews Application
        |
        +----> Rejected
        |
        +----> Shortlisted / Interview
        |
        v
Selected / Confirmed
        |
        v
Internship Starts
        |
        +----> Attendance
        |
        +----> Company Tasks
        |          |
        |          v
        |      Student Submission
        |          |
        |          v
        |      Company Review
        |
        +----> Faculty Monitoring
        |
        v
Internship Completion
        |
        v
Certificate Upload
        |
        v
Verification
```

---

## 6. Task Management Workflow

```text
Approved / Selected Intern
          |
          v
Company Creates Task
          |
          v
Task Appears on Student Dashboard
          |
          v
Student Works on Task
          |
          v
Student Submits Task
          |
          v
Company Reviews Task
          |
          +----> Approved
          |
          +----> Rejected / Revision
          |
          v
Faculty Can Monitor Task Progress
```

The current database supports task statuses including:

- `PENDING`
- `SUBMITTED`
- `APPROVED`
- `REJECTED`

---

## 7. Attendance Module

The project includes attendance tracking connected to an internship and student.

Attendance supports:

- Present
- Absent
- Leave
- Attendance date
- Remarks/marking information through the existing application flow

Each attendance record is associated with:

- Internship
- Student
- Attendance date
- Status
- User who marked the attendance

The database prevents duplicate attendance records for the same student, internship, and date.

> Note: Student check-in/check-out with working-hours calculation is a planned/extendable enhancement and should be implemented without replacing the existing attendance workflow.

---

## 8. Feedback and Rating

Companies can provide feedback for students and assign a rating from **1 to 5**.

Feedback records include:

- Internship
- Student
- Feedback giver
- Giver role
- Rating
- Comments
- Created date/time

Faculty and T&P roles can also participate in the existing feedback workflow according to their permissions.

---

## 9. Internship Completion

Companies can update internship completion information for selected interns.

The completion module supports information such as:

- Completion status
- Completion date
- Company remarks

This information can be used for internship monitoring and final verification.

---

## 10. Certificate Management

The system supports internship certificate handling, including:

- Certificate upload
- Certificate information
- Company-side certificate management
- T&P certificate verification

Uploaded files are stored in the project's `uploads/` directory.

---

## 11. Project Structure

```text
GHR-Intern-Track/
│
├── database/
│   ├── database.js
│   ├── schema.sql
│   └── intern-track.db
│
├── public/
│   ├── css/
│   │   ├── style.css
│   │   └── tnp-self-found-verification.css
│   │
│   ├── js/
│   │   └── app.js
│   │
│   ├── index.html
│   ├── login.html
│   ├── register.html
│   ├── student-dashboard.html
│   ├── student-profile.html
│   ├── student-progress.html
│   ├── student-certificates.html
│   ├── internships.html
│   ├── my-applications.html
│   ├── company-dashboard.html
│   ├── company-profile.html
│   ├── company-internships.html
│   ├── company-applications.html
│   ├── company-certificates.html
│   ├── post-internship.html
│   ├── faculty-dashboard.html
│   ├── faculty-profile.html
│   ├── tnp-dashboard.html
│   ├── tnp-company-verification.html
│   ├── tnp-internship-verification.html
│   ├── tnp-self-found-verification.html
│   ├── tnp-certificate-verification.html
│   └── tnp-faculty-assignment.html
│
├── routes/
│   └── auth.js
│
├── utils/
│   └── mailer.js
│
├── uploads/
│
├── server.js
├── package.json
├── package-lock.json
└── README.md
```

---

## 12. Database Tables

The SQLite database contains the main entities required by the system, including:

- `users`
- `student_profiles`
- `faculty`
- `companies`
- `self_found_internships`
- `internships`
- `internship_applications`
- `offers`
- `internship_tasks`
- `attendance`
- `feedback`
- `certificates`
- `verification_logs`
- `notifications`
- `internship_completion`

The exact schema is available in:

```text
database/schema.sql
```

---

## 13. Installation

### Prerequisites

Install:

- Node.js
- npm

Verify installation:

```bash
node --version
npm --version
```

### Install Dependencies

Open a terminal inside the project folder:

```bash
npm install
```

---

## 14. Run the Application

Start the server:

```bash
npm start
```

For development with automatic restart:

```bash
npm run dev
```

The application runs at:

```text
http://localhost:3000
```

Open the address in a web browser.

---

## 15. Database

The project uses SQLite and includes an existing database file:

```text
database/intern-track.db
```

The database schema is defined in:

```text
database/schema.sql
```

Database initialization and migration logic is handled through:

```text
database/database.js
```

### Important

Do not delete the existing database if you want to preserve the included project data.

For major database changes, keep a backup of:

```text
database/intern-track.db
```

---

## 16. File Uploads

Uploaded documents are stored in:

```text
uploads/
```

The project uses `multer` for handling file uploads.

Examples include internship-related PDF/document submissions and certificates.

---

## 17. Important Configuration

The main server configuration is in:

```text
server.js
```

The current application server uses port:

```text
3000
```

The main authentication/API routes are available under:

```text
/api/auth
```

---

## 18. Security Features

The project includes:

- Password hashing with bcrypt
- Session-based authentication
- Role-based access control
- Student/company/faculty/T&P access restrictions
- Ownership checks for internship-related operations
- File upload handling
- Database foreign-key relationships
- Duplicate attendance prevention

Backend authorization should always be used instead of relying only on frontend restrictions.

---

## 19. Existing Improvements in This Build

This build includes improvements around:

- Company Dashboard → My Interns → Manage Intern
- Company daily attendance management
- Company task assignment and review
- Company rating and feedback
- Internship completion and company remarks
- Faculty monitoring
- Faculty monitoring access restrictions
- Internship assignment checks for faculty monitoring
- Database migration support for monitoring-related functionality
- Certificate management and verification

---

## 20. Troubleshooting

### Server does not start

Run:

```bash
npm install
npm start
```

Check whether another application is already using port `3000`.

### Database problems

Make a backup of:

```text
database/intern-track.db
```

Then inspect:

```text
database/schema.sql
```

and:

```text
database/database.js
```

### Uploaded file not visible

Check that:

```text
uploads/
```

exists and that the server has access to the directory.

### Frontend API errors

Open the browser Developer Tools:

```text
F12 → Console
F12 → Network
```

Check the failing API request and its response.

---

## 21. Future Enhancements

Possible future improvements include:

- Student check-in/check-out attendance
- Automatic working-hours calculation
- Weekly attendance reports
- Monthly attendance reports
- Attendance charts
- Task completion percentage
- Automated task/deadline notifications
- Advanced internship analytics
- Exportable attendance/task reports
- QR-based attendance verification

These enhancements should be integrated into the existing architecture rather than replacing the current system.

---

## 22. Project Summary

**Project Name:** GHR Intern-Track

**Project Type:** Smart Internship Tracking and Verification System

**Frontend:** HTML, CSS, Vanilla JavaScript

**Backend:** Node.js + Express.js

**Database:** SQLite3

**Primary Users:** Students, Companies, Faculty, T&P

**Purpose:** Centralized internship management, monitoring, task tracking, attendance, feedback, completion, and certificate verification.

---

## 23. Quick Start

```bash
cd GHR-Intern-Track
npm install
npm start
```

Then open:

```text
http://localhost:3000
```

---

## License

This project is intended for academic/project demonstration and internship-management purposes.
