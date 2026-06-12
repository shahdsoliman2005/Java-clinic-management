# Java-clinic-management
# 🏥 Clinic Management System

A desktop-based **Java Swing** application for managing multi-specialty clinic operations. Built with NetBeans IDE, this system streamlines the day-to-day management of patients, employees, appointments, and leave requests across multiple clinic departments.

---

## 📋 Features

### 🔐 Authentication
- **Login** – Secure login using email and password
- **Sign Up** – New user registration with personal details (name, email, gender, date of birth, password)
- **Reset Password** – Allows users to reset their password by username verification

### 🏠 Dashboard (Menu)
A central navigation hub that organizes clinic operations by department:
- **Internal Medicine Clinic**
- **Dental Clinic**
- **Neurology Clinic**

Each department provides quick access to:
- Employee management
- Patient management
- Leave request handling

Also includes a global **Booking** button for appointment scheduling.

### 👨‍⚕️ Employee Management
- Add, view, and manage employee records
- Fields: Name, Phone Number, Email, Date of Birth, Gender, and additional contact info
- Data displayed in a sortable/searchable table
- Supports date selection via calendar widget

### 🧑‍🤒 Patient Management
- Register and manage patient records
- Fields: Name, Address, Phone Numbers, Gender, Admission Date, Discharge Date, and patient status (inpatient/outpatient)
- Tabular view of all registered patients

### 📅 Appointment Booking
- Schedule appointments by name, phone number, clinic type (via dropdown), date, and payment amount
- View and manage all upcoming appointments in a table

### 🏖️ Leave Request Management
- Submit and track employee leave requests
- Fields: Employee ID, Name, Leave Start Date, End Date, Replacement Staff, and Approval Status (Yes/No)
- Full leave records displayed in a table

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|------------|
| Language | Java |
| UI Framework | Java Swing (JFrame, JPanel, JTable) |
| IDE | NetBeans |
| Build Tool | Apache Ant (`build.xml`) |
| Date Picker | JCalendar (`com.toedter.calendar`) |

---

## 🚀 Getting Started

### Prerequisites
- Java JDK 8 or higher
- NetBeans IDE (recommended)
- JCalendar library (`jcalendar-1.4.jar` or similar)

### Running the Project

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/clinic-management.git
   ```

2. Open the project in **NetBeans IDE**:
   - Go to `File` → `Open Project`
   - Select the `loginAndsignup` folder

3. Make sure the **JCalendar** library is added to the project's classpath.

4. Run the project — the **Login** screen will appear as the entry point.

---

## 📁 Project Structure

```
loginAndsignup/
├── src/loginandsignup/
│   ├── LoginAndsignup.java     # Entry point
│   ├── login.java              # Login screen
│   ├── SignUp.java             # Registration screen
│   ├── Reset.java              # Password reset
│   ├── Menu.java               # Main dashboard
│   ├── Employee.java           # Employee management
│   ├── Patient.java            # Patient management
│   ├── Appointment.java        # Appointment booking
│   └── Leave.java              # Leave request management
├── nbproject/                  # NetBeans project config
├── build.xml                   # Ant build file
└── manifest.mf
```

---

## 📌 Notes

- This is a desktop GUI application — no web server or database configuration is required to run.
- All UI forms were designed using the NetBeans GUI Form Editor (`.form` files).
- The application uses a teal (`#006666`) color theme throughout all screens.

---

## 📄 License

This project is for educational purposes. Feel free to fork and build upon it.
