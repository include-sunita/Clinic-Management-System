# 🏥 Clinic Management System

A web-based **Clinic Management System** developed using **Java, Spring Boot, and MySQL** to simplify and manage day-to-day clinic operations. The application provides a centralized platform for handling patient records, appointments, doctor and staff information, consultations, prescriptions, laboratory tests, and billing.

It also implements secure authentication and role-based access control to ensure that users can access only the features permitted for their roles.

## 🚀 Technologies Used

| Category | Technologies |
|---|---|
| Backend | Java, Spring Boot |
| Frontend | HTML, Thymeleaf, CSS, JavaScript |
| Database | MySQL |
| Security | Spring Security, BCrypt |
| Build Tool | Maven |

## ✨ Key Features

### 1. Patient Management
- Register and manage patient records.
- Maintain personal and contact information.
- View and access individual patient profiles.

### 2. Appointment Management
- Schedule and manage patient appointments.
- Manage doctor availability and appointments.
- Detect overlapping appointment time slots.
- Update appointment status.

### 3. Doctor and Staff Management
- Maintain doctor and staff records.
- Manage different staff roles.
- Provide role-specific access to system functionalities.

### 4. Consultation Management
- Create and maintain patient consultation records.
- Access consultation details for patient visits.

### 5. Medical History Management
- Store and retrieve patient medical history.
- Allow patients to view their medical history.

### 6. Prescription Management
- Create and manage patient prescriptions.
- Maintain prescription details and associated medicine items.

### 7. Medicine Management
- Maintain medicine records.
- Support pharmacy-related operations.

### 8. Laboratory Test Management
- Manage laboratory test information.
- Maintain patient laboratory test records.

### 9. Billing and Payment Management
- Generate and manage patient bills.
- Track payment status.
- Manage consultation fees and other billing charges.

### 10. Authentication and Authorization
- Implement secure login and logout functionality.
- Apply role-based access control using Spring Security.
- Provide separate access permissions for doctors, reception staff, pharmacists, general staff, and patients.

## 🏗️ Project Architecture

The application follows a layered architecture to separate responsibilities and improve code organization.

- **Controller Layer:** Handles incoming HTTP requests and application navigation.
- **Service Layer:** Contains business logic and processes application operations.
- **DAO Layer:** Handles database interactions.
- **Model Layer:** Represents application entities and data structures.
- **Configuration Layer:** Contains application and security configurations.

## 📁 Project Structure

```text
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
```

## ⚙️ Installation and Setup

### Prerequisites

Make sure the following tools are installed:

- Java JDK 17
- MySQL
- Maven (if not using the Maven wrapper)
- An IDE such as IntelliJ IDEA or Eclipse

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/Clinic-Management-System.git
```

### Step 2: Open the Project

Open the cloned project in your preferred IDE.

### Step 3: Create the Database

Start MySQL and execute the following command:

```sql
CREATE DATABASE private_clinic_db;
```

### Step 4: Configure Database Credentials

Update the MySQL username, password, and database connection details in:

```text
src/main/resources/application.properties
```

### Step 5: Run the Application

On Windows, execute:

```bash
mvnw.cmd spring-boot:run
```

Alternatively, you can run the application from your IDE.

### Step 6: Access the Application

Once the application starts successfully, open your browser and visit:

```text
http://localhost:8080
```

## 🔐 Security

The application uses **Spring Security** to manage authentication and authorization.

Key security features include:

- Secure user login and logout.
- Role-based authorization for different user categories.
- BCrypt password encoding for secure password storage.
- Restricted access to functionalities based on assigned user roles.

## 🎯 Learning Outcomes

Through this project, we explored and implemented:

- Backend application development using Java and Spring Boot.
- Database design and integration using MySQL.
- MVC-based application structure and layered architecture.
- Server-side rendering using Thymeleaf.
- Authentication and role-based authorization using Spring Security.
- Integration of frontend, backend, and database components.

---


