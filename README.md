# 📱 Anonymous Grading App

## 📌 Anonymous Grading Smartphone Application

An Android-based application that enables instructors to grade written exams anonymously using barcode technology. The system ensures fairness in grading by decoupling student identity from exam evaluation until grading is complete.

This project was developed as part of my Master’s in Computer Science at the University of Maryland, Baltimore County.

---

## 🚀 Project Overview

The Anonymous Grading App allows instructors to:

- Create and manage classes  
- Upload class rosters (CSV format)  
- Generate unique barcodes for each student per exam  
- Scan exam barcodes and grades using a smartphone camera  
- Map grades to students anonymously  
- Store and retrieve data securely via AWS backend services  

### 📚 Project Phases

- **Assignment 1:** UI/UX Development  
- **Assignment 2:** Core Android Functionality  
- **Assignment 3:** AWS Backend Integration (Authentication + Database)  

---

## 🏗️ System Architecture

### 📱 Frontend

- Android (Java/Kotlin)  
- XML UI Layouts  
- Camera Integration for barcode scanning  

### ☁️ Backend (Cloud)

- **AWS Amplify**  
- **Amazon Cognito** (Authentication)  
- **AWS AppSync** (GraphQL APIs)  
- **Amazon DynamoDB** (Data Storage)  

---

## ✨ Features

### 🔐 1. Instructor Authentication (AWS Cognito)

- Instructor Registration (Sign Up with email + password)  
- Email confirmation via verification code  
- Secure login (Sign In)  
- Amplify Auth integration  
- Session persistence  

---

### 📚 2. Class Management

- Add a new class  
- Provide:
  - Class name  
  - Instructor name  
- Upload class roster via CSV file  

- Parse and display:
  - Student Name  
  - UMBC ID  

- Store locally using **SharedPreferences** (Assignment 2)  
- Sync roster data to backend datastore (Assignment 3)  

---

### 📝 3. Exam Management

- Add exams (Midterm, Final, Quiz, etc.)  
- Generate unique barcodes for each student  

- Maintain:
  - Student Name ↔ Barcode Mapping  

- Display barcode-name mapping screen  

#### 🔎 Barcode Generation Logic

- Algorithm generates unique alphanumeric identifiers  
- Encoded into scannable barcode format  
- Associated with each student for a specific exam  

---

### 📷 4. Exam Scanning & Grade Mapping

- Scan printed exam barcode using phone camera  
- Detect barcode value  
- Extract grade (assumed formatted near barcode)  

#### 🔄 Mapping Logic


- Display graded student list  
- Persist results in backend datastore  

---

## 📱 UI Screens Implemented

### 1️⃣ Login & Registration Screen

- Instructor login  
- Signup page with:
  - Name  
  - Email  
  - Username  
  - Password  

---

### 2️⃣ Add Course Screen

- Create course  
- Upload CSV roster  
- Display parsed student list  

---

### 3️⃣ Add Exam Screen

- Name exam  
- Generate student barcodes  
- Display barcode list  

---

### 4️⃣ Barcode-Name Mapping Screen

- View generated barcodes  
- Student name association  

---

### 5️⃣ Exam Scanning Screen

- Camera preview  
- Real-time barcode scanning  
- Grade extraction  
- Student-grade list generation  

---

## 🗄️ Backend Data Models (GraphQL / Datastore)

### 👤 Instructor

- id  
- name  
- email  

### 📘 Course

- id  
- courseName  
- instructorID  

### 👨‍🎓 Student

- id  
- name  
- umbcID  
- courseID  

### 📝 Exam

- id  
- examName  
- courseID  

### 🔢 Barcode

- id  
- barcodeValue  
- studentID  
- examID  

### 📊 Grade

- id  
- studentID  
- examID  
- score  

---

## 🔄 Application Workflow

1. Instructor signs up / logs in  
2. Creates a course  
3. Uploads class roster  
4. Creates an exam  
5. App generates barcodes  
6. Barcodes printed and attached to exam sheets  
7. Instructor grades exams anonymously  
8. App scans barcode + grade  
9. Grade mapped to correct student  
10. Data stored securely in AWS backend  
