# 🔐 Spring Boot Spring Security Login Application

A modern and secure login application developed using **Spring Boot, Spring Security, Thymeleaf, HTML, CSS and JavaScript**.

This project demonstrates user authentication, password hashing, protected web pages and logout functionality with an attractive and responsive login interface.

---

## 📸 Application Screenshots

### 1. Login Page

<img width="959" height="470" alt="image" src="https://github.com/user-attachments/assets/2e27e0cc-a4fe-4f30-a304-2c6d996e8f7f" />

<img width="959" height="476" alt="image" src="https://github.com/user-attachments/assets/e3785a6c-5eed-48c8-877a-ea85cea222d7" />


*Modern login interface with gradient background, username and password fields.*

### 2. Home Page
<img width="959" height="473" alt="image" src="https://github.com/user-attachments/assets/9dbba171-5d3d-4688-a3fc-11a6ad54fcd8" />


*Welcome page displayed after successful authentication.*

### 3. Invalid Login

<img width="959" height="473" alt="image" src="https://github.com/user-attachments/assets/72027ed3-ffb6-4db4-a09f-c85f5c5ac254" />


*Error message displayed when incorrect login credentials are entered.*

---

## ✨ Features

- Secure user authentication using Spring Security
- Attractive custom login page
- Responsive user interface
- Username and password validation
- Show / Hide password option
- BCrypt password hashing
- Protected home page
- Logout functionality
- CSRF protection

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Java 17 | Programming |
| Spring Boot | Backend framework |
| Spring Security | Application security |
| Spring Web | Web development |
| Thymeleaf | Template engine |
| HTML5 | Page structure |
| CSS3 | Styling |
| JavaScript | Interactive features |
| Maven | Dependency management |

## 📂 Project Structure

```text
spring-boot-spring-security-login/
│
├── src/
│   └── main/
│       ├── java/com/example/securitydemo/
│       │   ├── SecuritydemoApplication.java
│       │   ├── config/
│       │   │   └── SecurityConfig.java
│       │   └── controller/
│       │       └── HomeController.java
│       │
│       └── resources/
│           ├── templates/
│           │   ├── login.html
│           │   └── home.html
│           └── application.properties
│
├── screenshots/
│   ├── login-page.png
│   ├── home-page.png
│   └── login-error.png
│
├── .gitignore
├── pom.xml
└── README.md
```

## ⚙️ Installation and Setup

### Step 1: Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/spring-boot-spring-security-login.git
```

### Step 2: Open the project

Open the project using IntelliJ IDEA, Eclipse or VS Code.

### Step 3: Build the project

```bash
mvn clean install
```

### Step 4: Run the application

```bash
mvn spring-boot:run
```

### Step 5: Open in browser

```text
http://localhost:8080/login
```

## 🔑 Demo Login Credentials

| Field | Value |
|---|---|
| Username | student |
| Password | 12345 |

*Note: This application uses an in-memory user account for demonstration purposes.*

## 🔒 Security Implementation

- `SecurityFilterChain` – Configures application security rules.
- `UserDetailsService`
