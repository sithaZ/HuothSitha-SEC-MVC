# Student Management System - JavaFX MVC

The Student Management System is a desktop application built for the **Software Engineering Concepts – Lab 03** assignment. It demonstrates a complete implementation of the **Model-View-Controller (MVC)** architecture using **JavaFX** for the UI and **SQLite** for persistent storage.

The system supports full CRUD operations, real-time statistics, data filtering, email domain search, failed-student detection, and theme switching (Light/Dark).

---


## 📘 Course Information

- **Course:** Software Engineering Concepts
- **Lab:** SE – Lab 03
- **Topic:** MVC Design Pattern
- **Student Learning Time:** 12 hours

---
---
🔗 Repository
GitHub: https://github.com/sithaZ/HuothSitha-SEC-MVC.git
---

## ✨ Features

### 🔹 Core Functionality

- **Strict MVC Architecture** for maintainability
- **Student CRUD Operations** (Add, Edit, Delete, View)
- **SQLite Database Persistence** (`students_v2.db`)
- **Real-time Statistics Dashboard**
  - Total Students
  - Average GPA
  - Honor Students
  - Honor Student Percentage

### 🔹 Extended Lab 03 Features

#### 1. Filter by Email Domain

- Users can filter students based on email provider.
- **Example Inputs:** `@gmail.com`, `@cisco.edu`
- The table updates instantly to show only matching emails.

#### 2. Failed Students Detection

- **Fail Threshold:** GPA < 2.0
- Clicking "Failed Students" filters and displays only failing students.
- Logic implemented inside the Student Model.

#### 3. Theme Switching

- Supports **Light Mode** (default) and **Dark Mode**
- Instant UI switch via CSS without restarting the app
- Controlled by a toggle button in the UI

#### 4. Automatic Group Member Initialization

- On first run, if the database is empty, it auto-creates sample records for group members.

---

## 🧱 MVC Architecture Breakdown

### 🟦 Model Layer (`com.example.studentmanager.model`)

**Student.java**
- POJO entity representing a student
- **Properties:** ID, Name, Email, GPA, Age, Major, etc.
- **Business logic:**
  - `hasFailed()`
  - `isHonorStudent()`
  - `getAcademicStatus()`

**StudentDAO.java**
- Handles DB operations (INSERT, UPDATE, DELETE, SELECT)
- Maps ResultSets to Student objects
- Creates database and tables automatically if missing

### 🟩 View Layer (`src/main/resources`)

**StudentManagement.fxml**
- Defines the main app layout (table, filters, buttons)

**StudentForm.fxml**
- Layout for Add/Edit form dialog

**application.css**
- Contains both Light and Dark themes

### 🟥 Controller Layer (`com.example.studentmanager.controller`)

**StudentController.java**
- Controls main UI logic: searching, filtering, theme switching, CRUD actions

**StudentFormController.java**
- Handles Add/Edit form logic and validation

---

## 📂 Project Structure

```
student-management-javafx/
├── pom.xml                             # Maven configuration
├── README.md                           # Project documentation
├── students_v2.db                      # SQLite database (auto-created)
└── src/
    └── main/
        ├── java/
        │   └── com/example/
        │       ├── App.java                     # Entry point
        │       └── studentmanager/
        │           ├── controller/
        │           │   ├── StudentController.java
        │           │   └── StudentFormController.java
        │           └── model/
        │               ├── Student.java
        │               └── StudentDAO.java
        └── resources/
            ├── StudentManagement.fxml
            ├── StudentForm.fxml
            ├── css/application.css
            └── images/icon.png
```

---

## 🛠️ Installation & Setup

### 1. Unzip the Project

Extract the provided project folder into your preferred directory.

### 2. Open in IDE

Use **IntelliJ**, **Eclipse**, or **VS Code**, and import it as a Maven project.

### 3. Clean & Compile

```bash
mvn clean compile
```

---

## ▶️ How to Run

**Run via Maven:**
```bash
mvn javafx:run
```

**Run via IDE:**
- Open `App.java` → Right-click → Run 'App.main()'

---

## 🗄️ Database Configuration

- **Engine:** SQLite
- **File:** `students_v2.db`
- **Location:** Project root folder

### First Run – Auto Initialization

On first launch, the app will:
1. Create the `students_v2.db` file (if missing)
2. Create required tables
3. Insert default group members:

| Name        | Major                |
|-------------|----------------------|
| Rith Virak  | Software Engineering |
| Leap Sok    | Computer Science     |
| Dara Chan   | Data Science         |

---

## 🧰 Troubleshooting

### ❗ Database Locked

- **Occurs if** another program is using the database.
- **Fix:** Close DB Browser or any running instance and restart the app.

### ❗ "Failed to Save Student"

- **Cause:** Using `RETURN_GENERATED_KEYS` with SQLite.
- **Fix:** Ensure your `StudentDAO.addStudent()` uses:
  ```java
  SELECT last_insert_rowid();
  ```

### 📦 Maven Dependencies Fix

If IDE shows unresolved imports:
```bash
mvn dependency:resolve
```

---

## 📄 License

This project is developed for educational purposes as part of the Software Engineering Concepts course.

---

## 👥 Contributor

- Huoth Sitha
