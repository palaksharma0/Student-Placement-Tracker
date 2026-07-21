# 🎓 Student Placement Tracker

![Python](https://img.shields.io/badge/Python-3.13-blue?style=for-the-badge&logo=python)
![Streamlit](https://img.shields.io/badge/Streamlit-Web_App-red?style=for-the-badge&logo=streamlit)
![SQLite](https://img.shields.io/badge/SQLite-Database-blue?style=for-the-badge&logo=sqlite)
![GitHub](https://img.shields.io/badge/GitHub-Repository-black?style=for-the-badge&logo=github)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

A modern **Placement Management System** built using **Python, Streamlit, SQLite, Pandas, and Plotly** to simplify and automate the student placement process in educational institutions.

---

# 📌 Overview

The **Student Placement Tracker** is a web-based placement management application designed to streamline and automate placement activities within educational institutions. It provides a centralized platform for managing student records, recruiter information, placement drives, and recruitment outcomes through an intuitive and user-friendly interface.

The application eliminates manual record management by digitizing placement operations, ensuring better data accuracy, faster access to information, and improved reporting capabilities. Interactive dashboards and analytical reports provide placement coordinators with valuable insights to monitor and evaluate placement performance efficiently.

---

# 🎯 Project Objectives

- Automate the placement management process.
- Maintain centralized student records.
- Manage recruiter and company information.
- Track student placement status.
- Generate placement reports and analytics.
- Improve decision-making through interactive dashboards.
- Reduce paperwork and manual data management.

---

# ✨ Key Features

## 👨‍🎓 Student Management

- Add Student Records
- Update Student Information
- Delete Student Records
- Search Students
- Maintain Academic Information

### 🏢 Company Management

- Register Recruiting Companies
- Update Company Information
- Store Eligibility Criteria
- Maintain Package Details

### 💼 Placement Management

- Assign Students to Companies
- Track Placement Status
- Maintain Placement Records
- Manage Placement History

### 📊 Dashboard & Analytics

- Total Students
- Total Companies
- Placement Statistics
- Interactive Graphs
- Visual Reports

### 📑 Reports

- Student Reports
- Company Reports
- Placement Reports
- Summary Reports

---

# 🛠 Technology Stack

| Category | Technology |
|----------|------------|
| Programming Language | Python |
| Framework | Streamlit |
| Database | SQLite |
| Data Processing | Pandas |
| Data Visualization | Plotly |
| Styling | CSS |
| Version Control | Git |
| Repository Hosting | GitHub |

---

# 🏗 System Architecture

```text
                           User
                             │
                             ▼
                      Login Module
                             │
                             ▼
                         Dashboard
          ┌──────────────┬──────────────┬──────────────┐
          ▼              ▼              ▼
   Student Module   Company Module  Placement Module
          │              │              │
          └──────────────┴──────────────┘
                         │
                         ▼
                   Reports Module
                         │
                         ▼
                  SQLite Database
```

---

# 📂 Project Structure

```text
Student-Placement-Tracker
│
├── app.py
├── config.py
├── requirements.txt
├── README.md
│
├── assets/
│   ├── logo.png
│   └── style.css
│
├── database/
│   ├── database.py
│   └── placement.db
│
├── docs/
│
├── modules/
│   ├── login.py
│   ├── dashboard.py
│   ├── student.py
│   ├── company.py
│   ├── placement.py
│   ├── reports.py
│
└── presentation/
```

---

# 📁 Module Description

### 🔐 Login Module

Responsible for user authentication and secure access to the system.

### 📊 Dashboard Module

Displays placement statistics, summary cards, charts, and analytical reports.

### 👨‍🎓 Student Module

Manages student information, including registration, profile updates, searching, and record maintenance.

### 🏢 Company Module

Stores recruiter information, hiring criteria, salary packages, and company details.

### 💼 Placement Module

Maintains placement records, student-company mapping, and placement status.

### 📑 Reports Module

Generates student, company, and placement reports with summarized analytics.

---

# 🗄 Database Design

The application uses **SQLite** as its backend database.

### Students Table

- Student ID
- Name
- Branch
- CGPA
- Email
- Phone Number

### Companies Table

- Company ID
- Company Name
- Package
- Eligibility Criteria
- Location

### Placements Table

- Placement ID
- Student ID
- Company ID
- Placement Status
- Offered Package

---

# 🔄 System Workflow

```text
User Login
      │
      ▼
Dashboard
      │
      ▼
Student Management
      │
      ▼
Company Management
      │
      ▼
Placement Management
      │
      ▼
Reports & Analytics
      │
      ▼
SQLite Database
```

---

# 🚀 Installation

### Clone the Repository

```bash
git clone https://github.com/palaksharma0/Student-Placement-Tracker.git
```

### Navigate to the Project Directory

```bash
cd Student-Placement-Tracker
```

### Create Virtual Environment

```bash
python -m venv venv
```

### Activate Virtual Environment

**Windows**

```bash
venv\Scripts\activate
```

**Linux / macOS**

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Application

```bash
streamlit run app.py
```

---

# 📈 Future Enhancements

- Resume Upload
- Email Notifications
- Interview Scheduling
- Admin Dashboard
- Multi-user Authentication
- AI-Based Placement Prediction
- Excel & PDF Report Export
- Cloud Database Integration
- Mobile Application Support

---

# 👥 Team Members

| Member | Responsibility |
|---------|----------------|
| Member 1 | Login Module & Project Integration |
| Member 2 | Student Management Module |
| Member 3 | Company & Placement Management Module |
| Member 4 | Dashboard, Reports & Documentation |

---

# 📌 Conclusion

The **Student Placement Tracker** is a comprehensive web-based application developed to simplify and automate the placement management process for educational institutions. By centralizing student records, company information, placement activities, and reporting into a single platform, the system improves operational efficiency, reduces manual effort, and enhances data accuracy.

Developed using **Python, Streamlit, SQLite, Pandas, and Plotly**, the application provides an intuitive user interface, secure data management, and interactive visualizations that support informed decision-making. Its modular architecture ensures scalability, maintainability, and flexibility, allowing future enhancements such as AI-powered analytics, cloud integration, and automated placement workflows.

Overall, this project demonstrates the practical application of modern software development technologies to solve real-world placement management challenges while delivering a reliable, efficient, and user-friendly solution.

---

# 📜 License

This project is licensed under the **MIT License**.
