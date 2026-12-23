<div align="center">

# 🚆 TrainConnect

### Train Schedule & Reservation Management System

A mobile application for train scheduling, ticket reservations, and booking management.

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)

**Software Engineering I & II · 2025–2026**

[Overview](#overview) • [Features](#features) • [Architecture](#system-architecture) • [Testing](#testing-and-automation) • [Team](#project-team)

</div>

---

## 📖 Overview

**TrainConnect** is a train reservation and management system developed collaboratively throughout the Software Engineering I and II courses at Imam Mohammad Ibn Saud Islamic University (IMSIU).

The project integrates mobile application development, database management, software design, and automated testing to support train administrators and booking staff.

## ✨ Key Features

| Module | Description |
| :--- | :--- |
| Authentication | Role-based login for administrators and staff |
| Train Management | Train schedules, routes, capacity, and ticket prices |
| Ticket Booking | Reservation creation and seat availability validation |
| Reservation Management | Reviewing and cancelling reservations |
| Seat Tracking | Updating seat availability after booking |
| Dashboard | Administrative dashboard prototype |
| Software Testing | Automated functional and non-functional tests |

## 🛠️ Tech Stack

| Technology | Purpose |
| :--- | :--- |
| Flutter | Mobile application development |
| Dart | Programming language |
| SQLite & sqflite | Local database management |
| Flutter Test | Automated software testing |
| Git & GitHub | Version control and collaboration |
| GitHub Actions | Build and test automation |

## 🏗️ System Architecture

The system follows a modular application structure that separates the user interface from database operations.

```text
         User
           │
           ▼
     Flutter UI
           │
           ▼
  Application Logic
           │
           ▼
       DBHelper
           │
           ▼
    SQLite Database
```

## 📐 Software Engineering

The project applies software engineering principles across the software development lifecycle.

- Requirements Analysis
- System Modeling and Design
- UML Diagrams
- Database Design
- Agile & Scrum Methodology
- System Implementation
- Functional and Non-Functional Testing
- Continuous Integration
- Technical Documentation

## 🗄️ Database Design

The conceptual database design includes the following entities:

| Entity | Purpose |
| :--- | :--- |
| Users | User accounts and roles |
| Train | Train information and schedules |
| Passenger | Passenger information |
| Reservation | Booking records and reservation status |

## 📂 Repository Structure

```text
TrainConnect/
│
├── flutter_app/
│   ├── lib/
│   │   ├── database/
│   │   ├── screens/
│   │   └── main.dart
│   └── test/
│
├── database/
│   └── schema.sql
│
├── Doc/
├── .github/workflows/
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Flutter SDK
- Dart SDK
- Android Emulator or Android Device
- Git

### Running the Application

```bash
cd flutter_app
flutter pub get
flutter run
```

## 🧪 Testing and Automation

TrainConnect includes automated tests covering:

- Reservation cancellation
- Input validation
- Database operations
- Usability
- Reliability
- Consistency
- Performance

To run the cancellation test suite:

```bash
cd flutter_app
flutter test test/cancel_reservation_test.dart
```

GitHub Actions workflows support automated testing, test report generation, and Android APK builds.

## 📑 Documentation

| Resource | Link |
| :--- | :--- |
| Project Documentation | [View Documentation](./Doc) |
| Database Schema | [View Schema](./database/schema.sql) |
| Source Code | [View Source](./flutter_app/lib) |
| Automated Tests | [View Tests](./flutter_app/test) |
| GitHub Actions Workflows | [View Workflows](./.github/workflows) |

## 👥 Project Team

| Name | Role |
| :--- | :--- |
| Leen Abdullah Alotaibi | Team Leader , Developer |
| Luluwa Suliman Alhudaithi | Developer |
| Ghada Alomar | Developer |
| Layan Abdullah Alotaibi | Developer |
| Shouq Alabdulsalam | Developer |
| Rand Fahad Aloushan | Developer |

## 🎓 Academic Information

| | |
| :--- | :--- |
| University | Imam Mohammad Ibn Saud Islamic University |
| College | College of Computer and Information Sciences |
| Department | Computer Science |
| Courses | Software Engineering I & II |
| Academic Years | 2025–2026 |
| Project Type | Collaborative Academic Project |

## 🤝 Acknowledgments

We would like to thank our instructors and the College of Computer and Information Sciences at IMSIU for their guidance and support throughout the development of this project.

---

<div align="center">

### TrainConnect

Designed and developed collaboratively by Computer Science students at IMSIU.

**Copyright © 2025–2026 TrainConnect Project Team.**

All rights reserved.

</div>
