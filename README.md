# AnonymousGradingApp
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
