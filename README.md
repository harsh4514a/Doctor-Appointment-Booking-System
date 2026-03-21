# 🏥 Doctor Appointment Booking System

- A full-stack web application that enables patients to book appointments with doctors seamlessly. Built using the MERN stack with a focus on scalable design, role-based access, and iterative feature development.
---

## 🚀 Features

### 👤 Patient
- Register & Login
- View doctors list
- Book appointments
- View appointment history
- Cancel appointments

### 👨‍⚕️ Doctor
- Manage profile
- Set availability & time slots
- View appointments

### 🛠 Admin
- Manage users & doctors
- Approve/reject doctors
- Monitor appointments

---

## 🧑‍💻 Tech Stack

**Frontend:**
- React.js
- HTML, CSS, JavaScript
- Axios
- Tailwind CSS

**Backend:**
- Node.js
- Express.js

**Database:**
- MongoDB (Mongoose)

**Tools:**
- JWT Authentication
- Git & GitHub

---

## ⚙️ Installation & Setup

### 1. Clone Repository
git clone https://github.com/your-username/doctor-appointment-system.git  
cd doctor-appointment-system  

### 2. Install Dependencies

Backend:
cd backend  
npm install  

Frontend:
cd frontend  
npm install  

---

### 3. Environment Variables

Create `.env` file in `backend/`:

MONGODB_URI = 'YOUR_MONGODB_URL'
CLOUDINARY_NAME = 'YOUR_CLOUDINARY_NAME'
CLOUDINARY_API_KEY = 'YOUR_CLOUDINARY_API_KEY'
CLOUDINARY_SECRET_KEY = 'YOUR_CLOUDINARY_SECRET_KEY'
ADMIN_EMAIL = 'ENTER_ADMIN_EMAI'
ADMIN_PASSWORD = 'ENTER_ADMIN_PASSWORD'
JWT_SECRET = "hellodoc"
RAZORPAY_KEY_ID=YOUR_RAZORPAY_KEY_ID
RAZORPAY_KEY_SECRET=YOUR_RAZORPAY_KEY_SECRET

---

### 4. Run Project

Start Backend:
cd backend  
npm start  

Start Frontend:
cd frontend  
npm start  

---


## 🔐 Authentication

- JWT-based authentication  
- Role-based access:
  - Patient  
  - Doctor  
  - Admin  

---

## 📸 Screenshots

_Add your project screenshots here_

---

## ⭐ If you like this project, give it a star!
