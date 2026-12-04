🏥 Clinic Management System

A web-based Clinic Management System developed using Java, Spring Boot, and MySQL to manage daily clinic operations, patient records, appointments, consultations, prescriptions, and billing.

🚀 Technologies Used

Backend: Java, Spring Boot

Frontend: HTML, Thymeleaf, CSS, JavaScript

Database: MySQL

Security: Spring Security

Build Tool: Maven

✨ Features

1. Patient Management

Add and manage patient records.

Maintain patient information.

Access patient profiles.

2. Appointment Management

Schedule patient appointments.

Manage doctor appointments.

Detect overlapping appointment time slots.

Update appointment status.

3. Doctor and Staff Management

Manage doctor and staff records.

Support different staff roles and permissions.

4. Consultation Management

Maintain consultation records.

Manage patient consultations.

5. Medical History

Store and access patient medical history.

Allow patients to view their medical history.

6. Prescription Management

Create and manage prescriptions.

Maintain prescription details and medicine items.

7. Medicine Management

Manage medicine records.

Support pharmacy-related operations.

8. Laboratory Test Management

Manage laboratory tests.

Handle patient lab test records.

9. Billing Management

Generate and manage patient bills.

Track payment status.

Manage consultation and other billing charges.

10. Authentication and Authorization

Secure login and logout functionality.

Role-based access control.

Separate access permissions for doctors, reception staff, pharmacists, general staff, and patients.

📁 Project Structure

Clinic-Management-System/
│
├── src/
│   ├── main/
│   │   ├── java/com/example/demo/
│   │   │   ├── config/
│   │   │   ├── controller/
│   │   │   ├── dao/
│   │   │   ├── model/
│   │   │   └── service/
│   │   │
│   │   └── resources/
│   │       ├── static/
│   │       ├── templates/
│   │       ├── application.properties
│   │       ├── schema.sql
│   │       └── data.sql
│   │
│   └── test/
│
├── pom.xml
├── mvnw
└── mvnw.cmd

⚙️ Installation and Setup

Prerequisites

Java JDK 17

MySQL

Maven

Steps to Run

Clone the repository:

git clone https://github.com/YOUR_USERNAME/Clinic-Management-System.git

Open the project in your IDE.

Create a MySQL database named:

CREATE DATABASE private_clinic_db;

Configure your MySQL username and password in application.properties.

Run the application using Maven:

Windows:

mvnw.cmd spring-boot:run

Open your browser and visit:

http://localhost:8080

🔐 Security

The application uses Spring Security for authentication and role-based authorization, with BCrypt password encoding.
