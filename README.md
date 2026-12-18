# 🎓 VisionAttend: University Smart Attendance System

> **AI-powered biometric face recognition and Master Slot academic attendance management platform**

[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-3.0%2B-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![OpenCV](https://img.shields.io/badge/OpenCV-LBPH%20%2B%20Haar%20Cascade-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)](https://opencv.org/)
[![MySQL](https://img.shields.io/badge/MySQL-8.0%2B%20%2F%20XAMPP-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![License](https://img.shields.io/badge/License-Academic%20%2F%20MIT-brightgreen?style=for-the-badge)](#-license)

---

## 📑 Table of Contents

- [Executive Summary](#-executive-summary)
- [Visual Tour](#-visual-tour)
- [Evolution Across Project Phases](#-evolution-across-project-phases-phase-1--phase-5)
- [Technical Architecture & Stack](#️-technical-architecture--stack)
- [Project Directory Structure](#-project-directory-structure)
- [Relational Database Schema](#️-relational-database-schema)
- [Installation & Local Setup](#-installation--local-setup-windows--mac--linux)
- [Default Demo Credentials](#-default-demo-credentials)
- [Step-by-Step User & Testing Workflow](#-step-by-step-user--testing-workflow)
- [Cloud Deployment Guidelines](#️-cloud-deployment-guidelines-railway--render)
- [Security & Privacy Features](#-security--privacy-features)
- [Contributors & Academic Credits](#-contributors--academic-credits)
- [License](#-license)

---

## 📌 Executive Summary

**VisionAttend** is a full-stack smart attendance and academic scheduling system designed for universities and higher education institutions. It eliminates proxy attendance and tedious manual roll-calling through:

- **Real-time AI face verification** (OpenCV + LBPH Face Recognizer)
- **Structured Master Slot Scheduling** (Slots A, B, C, D)
- **An audit-proof attendance workflow** (Draft, Teacher Permission, Automated Absence Marking, and Multi-filter Analytics)

---

## 🌟 Visual Tour

| **1. Master Slot Timetable** | **2. Auto-Generated Course Timetable** |
|:---:|:---:|
| ![Master Slot Timetable](university_smart_attendance/screenshots/VisionAttend_GitHub_Screenshots/01_master_slot_timetable.png) | ![Generated Course Timetable](university_smart_attendance/screenshots/VisionAttend_GitHub_Screenshots/02_generated_course_timetable.png) |

| **3. Teacher Dashboard & Schedule** | **4. Student Roster & Face Registration** |
|:---:|:---:|
| ![Teacher Dashboard](university_smart_attendance/screenshots/VisionAttend_GitHub_Screenshots/03_teacher_dashboard.png) | ![Students and Face Registration](university_smart_attendance/screenshots/VisionAttend_GitHub_Screenshots/04_students_face_registration.png) |

| **5. AI Real-Time Face Verification** | **6. Attendance Session Submission** |
|:---:|:---:|
| ![Face Verification Ready](university_smart_attendance/screenshots/VisionAttend_GitHub_Screenshots/05_face_verification_ready.png) | ![Attendance Submitted](university_smart_attendance/screenshots/VisionAttend_GitHub_Screenshots/06_attendance_submitted.png) |

| **7. Analytics & Reports Summary** | **8. Detailed Audit Trail & Method Logs** |
|:---:|:---:|
| ![Attendance Reports Summary](university_smart_attendance/screenshots/VisionAttend_GitHub_Screenshots/07_attendance_reports_summary.png) | ![Attendance Reports Details](university_smart_attendance/screenshots/VisionAttend_GitHub_Screenshots/08_attendance_reports_details.png) |

---

## 🚀 Evolution Across Project Phases (Phase 1 – Phase 5)

```mermaid
graph LR
    P1[Phase 1: Core Attendance Engine & Draft Workflow] --> P2[Phase 2: Administrative Portal & Course Management]
    P2 --> P3[Phase 3: OpenCV AI Face Biometric Engine]
    P3 --> P4[Phase 4: Comprehensive Reports & Export Analytics]
    P4 --> P5[Phase 5: Master Slot Timetable & Cloud Deployment]
```

### 🔹 Phase 1: Core Attendance Engine & Strict Lifecycle

- **Role-Based Access Control (RBAC):** Distinct authentication portals for **Admin**, **Teacher**, and **Student**.
- **University Slot Structure:** Initial mapping of standard institutional slots (**Slot A, Slot B, Slot C, Slot D**).
- **Draft Attendance Rule:** Attendance sessions launch in `draft` mode with a customizable active timer window.
- **Permission Present Rule:** Teachers can mark students `Present with Permission` with a **mandatory written reason** (e.g., On-Duty, Medical, Lab assignment).
- **Strict Submission Guarantee:**
  - `Draft` sessions do **NOT** affect official percentages or conducted class tallies until finalized.
  - On **Submit Attendance**, verified students remain `Present`, permitted students become `Present with Permission`, and unverified students are automatically transitioned to `Absent`.
- **Class Cancellation:** Conducted sessions can be marked `Cancelled` with a recorded justification. Cancelled classes are excluded from student percentage calculations.

---

### 🔹 Phase 2: Complete Administrative Hierarchy & Enrollment

- **Department Management:** Add and manage academic departments (e.g., CSE, ECE, MECH, IT).
- **Class & Cohort Structure:** Configure classes, year levels (e.g., III Year), and sections (A, B, C).
- **Curriculum & Subjects:** Maintain the course catalogue with subject codes and names.
- **Faculty & Student Profiles:** Manage faculty employee profiles and student registration numbers.
- **Course Offering Assignments:** Bind `Subject + Class + Slot + Teacher + Academic Year + Semester + Room/Lab`.
- **Bulk & Individual Enrollment:** Single-click batch enrollment of entire student classes into courses, or granular individual student enrollments.

---

### 🔹 Phase 3: AI Face Biometric Engine (OpenCV + LBPH)

- **Face Dataset Capture:**
  - Automated 30-frame cropped grayscale facial dataset capture per student (`User.<student_id>.<index>.jpg`).
  - Native OpenCV desktop camera / DroidCam integration with live bounding box, pose guidance, and visual counter.
  - Browser-based WebRTC camera capture fallback with Base64 frame streaming for web clients.
  - Preprocessing pipeline: grayscale conversion, Haar Cascade frontal face detection (`haarcascade_frontalface_default.xml`), and bilinear normalization to `200x200` resolution.
- **Model Training Pipeline:**
  - Fast, lightweight **Local Binary Patterns Histograms (LBPH)** recognizer (`cv2.face.LBPHFaceRecognizer_create()`).
  - Built-in 80/20 train-test cross-validation engine that evaluates and displays real-time model accuracy metrics.
  - Model serialization to `trainer/trainer.yml` along with a JSON metadata audit log (`model_metadata.json`).
- **In-Session Face Verification:**
  - Camera verification is strictly restricted to **students enrolled in that specific course offering**.
  - Multi-frame confirmation threshold (minimum 7 consistent detections) to eliminate false-positive spikes.
  - Color-coded feedback:
    - 🟩 **Green:** Enrolled & Verified (`PRESENT - SAVED IN DRAFT`)
    - 🟧 **Orange:** Recognized but not enrolled in this course
    - 🟥 **Red:** Unknown / Unregistered Face

---

### 🔹 Phase 4: Analytics, Multi-filter Reports & Print Audits

- **Comprehensive Reports Dashboard:** Accessible to Admins and Teachers with aggregated metrics.
- **Advanced Filtering Engine:** Filter records by **Course Offering**, **Class/Section**, **Student Name / Reg No**, **Attendance Status** (`Present`, `Permission`, `Absent`, `Pending`), and **Date Range**.
- **Key Performance Indicators (KPIs):**
  - Total Classes Conducted vs Attended
  - Individual & Class-wide Attendance Percentage
  - Total Present, Absent, and Permission Counts
- **Audit-Trail Transparency:** View the exact marking method for every record:
  - `face_recognition`: Verified via AI Biometric Camera
  - `teacher_permission`: Granted manually by faculty with a recorded reason
  - `automatic`: Defaulted to absent upon teacher submission
- **Print & PDF Generation:** Built-in clean print layout stylesheet with a university header for compliance documentation and parent meetings.

---

### 🔹 Phase 5: Master Slot Timetable Engine & Auto-Sync

- **Institutional Master Slot Timetable:**
  - Configure recurring slot rules once (e.g., Slot A = Mondays 1:00 PM – 3:00 PM, Slot B = Tuesdays 10:00 AM – 12:00 PM).
  - Weekly master timetable grid visualization across all slots and days.
- **Multi-Course Auto-Propagation:**
  - When a slot rule is added or edited, it automatically applies to **all active courses assigned to that slot**.
  - When a new course offering is created, existing slot timings are instantly synthesized into timetable entries.
- **Room / Lab Customization:** Individual course assignments preserve specific venue metadata (e.g., `CV Lab`, `Room 304`).
- **Non-Destructive Database Migrations (`init_db.py`):**
  - Upgrades the schema without losing existing student profiles, face datasets, trained models, or attendance logs.
  - Protects historic timetable rows that already have attached session logs.
- **Synchronize All Courses Utility:** One-click re-syncing button in the Admin Timetable interface.

---

### 🎨 Bonus Features & UI/UX Enhancements

- **Dynamic Theme Engine:** Switch between **Cyberpunk Dark**, **Modern Light**, **Glassmorphism**, and **University Slate** themes with instant client persistence.
- **Profile Avatar Management:** Upload and manage personalized user profile pictures with server-side validation and secure storage.
- **Self-Service Password Security:** Role-aware `Change Password` feature with Werkzeug `generate_password_hash` verification, length constraints, and session safety.
- **Production & Cloud Deploy Ready:** Includes configurations for **Railway** (`railway.toml`) with persistent volumes for `/data` (datasets and `trainer.yml`) and **Render** (`render.yaml`).

---

## 🏗️ Technical Architecture & Stack

```
VisionAttend Platform
├── 🌐 Presentation Tier
│   ├── Flask Jinja2 Dynamic HTML5 Templates
│   ├── Responsive Vanilla CSS3 (Custom Glassmorphism, Print Media Queries)
│   └── Vanilla JavaScript (WebRTC Camera Streams, Live Filter DOM Updates, Theme Toggle)
│
├── ⚙️ Application Tier (Python 3.10+ / Flask)
│   ├── app.py (MVC Controller, RBAC Auth Decorators, Reporting & Session Logic)
│   ├── face_service.py (Computer Vision Pipeline, Haar Cascade & LBPH Services)
│   └── config.py (Environment-aware DB & Path configuration)
│
├── 👁️ AI / Computer Vision Tier
│   ├── OpenCV (opencv-contrib-python-headless 4.10.0.84)
│   ├── Haar Cascade Frontal Face Detector
│   ├── Local Binary Patterns Histograms (LBPH) Face Recognizer
│   └── NumPy Array Preprocessing & Accuracy Evaluator
│
└── 🗄️ Persistence Tier
    ├── MySQL 8.0 / MariaDB (PyMySQL Driver with DictCursor)
    └── Persistent File Storage (dataset/ for crops, trainer/ for trainer.yml, uploads/ for avatars)
```

---

## 📂 Project Directory Structure

```
university_smart_attendance/
│
├── dataset/                                # Cropped facial training images (User.<id>.<idx>.jpg)
├── trainer/                                # Trained LBPH binary model & training metadata
│   ├── trainer.yml
│   └── model_metadata.json
│
├── screenshots/                            # Documentation screenshots & guides
│   └── VisionAttend_GitHub_Screenshots/
│
├── static/
│   ├── css/
│   │   └── style.css                       # Main UI styles, theme variables, print queries
│   ├── js/                                 # Frontend helper scripts
│   └── uploads/
│       └── profile_pics/                   # User profile avatar uploads
│
├── templates/                              # Jinja2 HTML Templates
│   ├── base.html                           # Master base layout with navigation & theme injector
│   ├── login.html                          # Portal authentication page
│   ├── admin_dashboard.html                # Admin high-level analytics & navigation
│   ├── teacher_dashboard.html              # Teacher schedule, active slots & sessions
│   ├── student_dashboard.html              # Student subject-wise attendance percentages
│   ├── attendance_session.html             # Live session room (Draft, AI Face Verification, Manual Override)
│   ├── attendance_reports.html             # Multi-filter interactive reporting & print views
│   ├── manage_timetable.html               # Master slot timetable builder & course schedule
│   ├── edit_slot_schedule.html             # Slot rule modifier
│   ├── manage_departments.html             # Department management CRUD
│   ├── manage_classes.html                 # Class and section management CRUD
│   ├── manage_subjects.html                # Subject syllabus and course catalogue
│   ├── manage_teachers.html                # Faculty management
│   ├── manage_students.html                # Student profiles, face registration & model training
│   ├── manage_offerings.html               # Course allocation to faculty, slots & rooms
│   ├── manage_enrollments.html             # Student course enrollments (Batch & Individual)
│   ├── change_password.html                # Password update security portal
│   └── theme_menu.html                     # Visual theme switcher component
│
├── app.py                                  # Core Flask application, endpoints & business logic
├── face_service.py                         # OpenCV Haar Cascade detection, LBPH training & verification
├── init_db.py                              # Database initialization, migration & default seed data
├── config.py                               # Environment configurations & dynamic paths
├── database.sql                            # Full relational SQL DDL schema
├── requirements.txt                        # Python package dependencies
├── railway.toml                            # Railway cloud deployment manifest
├── render.yaml                             # Render deployment manifest
└── DEPLOYMENT_STEPS.txt                    # Cloud deployment guide
```

---

## 🗄️ Relational Database Schema

```mermaid
erDiagram
    users ||--o{ teachers : "identifies"
    users ||--o{ students : "identifies"
    departments ||--o{ classes : "contains"
    departments ||--o{ subjects : "offers"
    departments ||--o{ teachers : "employs"
    classes ||--o{ students : "enrolls"
    slots ||--o{ slot_schedules : "defines"
    slots ||--o{ course_offerings : "allocated_to"
    subjects ||--o{ course_offerings : "teaches"
    teachers ||--o{ course_offerings : "instructs"
    classes ||--o{ course_offerings : "attends"
    course_offerings ||--o{ enrollments : "has"
    students ||--o{ enrollments : "registers"
    course_offerings ||--o{ timetable_entries : "schedules"
    slot_schedules ||--o{ timetable_entries : "synchronizes"
    course_offerings ||--o{ attendance_sessions : "holds"
    attendance_sessions ||--o{ attendance_records : "logs"
    students ||--o{ attendance_records : "receives"
```

---

## ⚡ Installation & Local Setup (Windows / Mac / Linux)

### 1. Prerequisites

- **Python 3.10 to 3.12**, installed and added to your `PATH`.
- **MySQL Server** (via **XAMPP**, **WampServer**, or native MySQL Community Server).
- A working **webcam** or **DroidCam** client for face capture.

### 2. Navigate to the Project Folder

```bash
cd university_smart_attendance
```

### 3. Create & Activate a Virtual Environment

**Windows (PowerShell):**
```powershell
python -m venv .venv
.\.venv\Scripts\activate
```

**Linux / macOS:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

### 5. Configure the MySQL Database

1. Open the **XAMPP Control Panel** and start **MySQL** and **Apache**.
2. By default, the application connects to `localhost:3306` as user `root` with an empty password.
3. Custom database credentials can be set in `config.py` or as environment variables:
   ```python
   MYSQL_HOST = "localhost"
   MYSQL_PORT = 3306
   MYSQL_USER = "root"
   MYSQL_PASSWORD = ""
   MYSQL_DATABASE = "smart_attendance"  # or "university_db"
   ```

### 6. Initialize & Migrate the Database

Run the setup script to generate tables, slot rules, and default seed accounts:

```bash
python init_db.py
```

*Expected output:*
```
Database upgraded successfully for Phase 5.
Existing students, faces, attendance and reports are preserved.
Admin   : admin / admin123
Teacher : jeena / teacher123
Student : sreekanth / student123
```

### 7. Run the Application

```bash
python app.py
```

Open your browser and go to 👉 **http://127.0.0.1:5000**

---

## 🔑 Default Demo Credentials

| Role | Username | Password | Default Permissions |
|:---|:---|:---|:---|
| 👑 **Administrator** | `admin` | `admin123` | Full system access, Master Timetable, Face Model Training, Student/Faculty CRUD, Reports |
| 👨‍🏫 **Faculty / Teacher** | `jeena` | `teacher123` | Today's Schedule, Start Attendance Sessions, Run AI Face Verification, Permission Marking, Reports |
| 🎓 **Student** | `sreekanth` | `student123` | View Personal Attendance Percentage, Subject Breakdown, Attended/Conducted Counts |

> ⚠️ **Note:** These are demo credentials for local testing only. Change all passwords before any real or cloud deployment.

---

## 📖 Step-by-Step User & Testing Workflow

```mermaid
sequenceDiagram
    autonumber
    actor Admin as 👑 Admin
    actor Teacher as 👨‍🏫 Teacher
    actor Student as 🎓 Student
    participant System as 💻 VisionAttend Platform
    participant AI as 👁️ OpenCV LBPH Model

    Admin->>System: 1. Setup Master Slots & Day Timings
    Admin->>System: 2. Create Course Offering & Assign to Slot A
    System-->>System: Auto-synchronizes timetable entries
    Admin->>System: 3. Register Student Face (Captures 30 frames)
    Admin->>AI: 4. Click "Train Face Model" (Generates trainer.yml)

    Teacher->>System: 5. Open Today's Timetable & Start Draft Session
    Teacher->>AI: 6. Launch "Start Face Verification"
    Student->>AI: Shows face to camera
    AI-->>System: Verifies enrollment & marks "Present" in Draft

    Teacher->>System: 7. Mark any on-duty student "Present with Permission" + reason
    Teacher->>System: 8. Click "Submit Attendance"
    System-->>System: Confirms Present/Permission, sets pending to Absent

    Student->>System: 9. Check real-time updated attendance % on dashboard
    Admin->>System: 10. Filter & Print Attendance Reports
```

---

## ☁️ Cloud Deployment Guidelines (Railway / Render)

### Railway Deployment

1. Create a project on [Railway.app](https://railway.app/).
2. Attach a **MySQL Database Service**.
3. Deploy the web repository to a **Railway Web Service**.
4. Attach a **Railway Persistent Volume** mounted at `/data`.
5. Configure the environment variables:

   | Variable | Value |
   |:---|:---|
   | `SECRET_KEY` | `your-secure-random-secret` |
   | `MYSQL_HOST` | `${{MySQL.MYSQLHOST}}` |
   | `MYSQL_PORT` | `${{MySQL.MYSQLPORT}}` |
   | `MYSQL_USER` | `${{MySQL.MYSQLUSER}}` |
   | `MYSQL_PASSWORD` | `${{MySQL.MYSQLPASSWORD}}` |
   | `MYSQL_DATABASE` | `${{MySQL.MYSQLDATABASE}}` |
   | `MYSQL_CREATE_DATABASE` | `0` |
   | `VISIONATTEND_DATA_DIR` | `/data` |

### Render Deployment

A ready-to-use `render.yaml` manifest is included. See `DEPLOYMENT_STEPS.txt` for the full cloud deployment guide.

---

## 🔒 Security & Privacy Features

- **Biometric Boundary Protection:** Facial training datasets (`dataset/`) and serialized weights (`trainer.yml`) are excluded from Git repositories via `.gitignore`.
- **Enrolled Student Validation:** Face verification checks identity against **only students enrolled in that specific subject and section**, stopping students from marking attendance in the wrong class.
- **Cryptographic Passwords:** Passwords are hashed with `Werkzeug.security` (PBKDF2-HMAC-SHA256).
- **SQL Injection Prevention:** 100% parameterized SQL queries via PyMySQL.
- **Session Protection:** Role verification decorators (`@login_required(role)`) on every administrative and faculty route.

---

## 👥 Contributors & Academic Credits

Developed as an advanced academic project for **Smart University Attendance Management & Computer Vision Automation**.

- **Project Lead & Developer:** V Sreekanth
- **Supervisor / Faculty:** Dr. R. Jeena
- **Institution:** Department of Computer Science and Engineering

---

## 📄 License

This project is licensed under the **MIT License**. Feel free to use and adapt it for academic, institutional, or learning purposes.
