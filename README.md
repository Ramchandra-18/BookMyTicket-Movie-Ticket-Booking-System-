# 🎬 BookMyTicket – Movie Ticket Booking System

A full-stack Movie Ticket Booking System developed using Java and Spring Boot that allows users to browse movies, select showtimes, choose seats, book tickets, and make secure online payments.

---

## 🚀 Features

- 🎥 Browse latest movies and theater details
- 🕒 Select show timings and available seats
- 💺 Real-time seat booking system
- 🔐 Secure authentication and authorization
- 📧 OTP-based email verification using JavaMailSender
- 💳 Online payment integration with Razorpay
- ☁️ Cloudinary integration for movie poster/image storage
- 🎫 QR Code generation for ticket verification
- 📱 Responsive and user-friendly UI
- 🗄️ MySQL database integration

---

## 🛠️ Tech Stack

### Backend
- Java
- Spring Boot
- Spring MVC
- Spring Data JPA
- Hibernate ORM

### Frontend
- Thymeleaf
- HTML5
- CSS3
- Bootstrap

### Database
- MySQL

### Third-Party Integrations
- Razorpay Payment Gateway
- Cloudinary
- JavaMailSender
- QR Code Generator

---

## 📂 Project Structure

```bash
BookMyTicket/
│── src/main/java/
│   ├── controller/
│   ├── service/
│   ├── repository/
│   ├── entity/
│   ├── dto/
│   └── config/
│
│── src/main/resources/
│   ├── templates/
│   ├── static/
│   └── application.properties
│
│── pom.xml
│── README.md




## ⚙️ Installation & Setup

Follow the steps below to run the project locally.

---

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/Ramchandra-18/BookMyTicket-Movie-Ticket-Booking-System-.git
```

---

### 2️⃣ Navigate to the Project Directory

```bash
cd BookMyTicket-Movie-Ticket-Booking-System-
```

---

### 3️⃣ Configure MySQL Database

Create a MySQL database named:

```sql
CREATE DATABASE bookmyticket;
```

Update the `application.properties` file:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/bookmyticket
spring.datasource.username=root
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

---

### 4️⃣ Configure Razorpay Payment Gateway

Add your Razorpay API credentials in `application.properties`:

```properties
razorpay.key=YOUR_RAZORPAY_KEY
razorpay.secret=YOUR_RAZORPAY_SECRET
```

---

### 5️⃣ Configure Cloudinary

Add your Cloudinary credentials:

```properties
cloudinary.cloud_name=YOUR_CLOUD_NAME
cloudinary.api_key=YOUR_API_KEY
cloudinary.api_secret=YOUR_API_SECRET
```

---

### 6️⃣ Configure Email Service

Configure JavaMailSender for OTP Email Verification:

```properties
spring.mail.host=smtp.gmail.com
spring.mail.port=587
spring.mail.username=YOUR_EMAIL@gmail.com
spring.mail.password=YOUR_APP_PASSWORD

spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true
```

> ⚠️ Use a Gmail App Password instead of your normal Gmail password.

---

### 7️⃣ Install Dependencies

```bash
mvn clean install
```

---

### 8️⃣ Run the Application

```bash
mvn spring-boot:run
```

---

### 9️⃣ Open in Browser

```bash
http://localhost:8080
```

---

## ✅ Prerequisites

Before running the project, make sure you have installed:

- Java 17+
- Maven
- MySQL Server
- Git
- IDE (IntelliJ IDEA / Eclipse / VS Code)

---



