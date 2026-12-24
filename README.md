# 💼 Job Portal (MERN Stack)

A full-stack **Job Portal** web application built with the MERN stack that connects **Students / Job Seekers** with **Recruiters / Companies**.

---

## ✨ Features

### 👨‍🎓 For Students / Job Seekers
- **Authentication:** Signup, Login, and Logout using JWT & HTTP-only cookies
- **Job Search & Filters:** Search jobs by title/keyword and filter by Location, Industry, and Salary
- **Job Details & Apply:** View full job descriptions, total applicants, and apply with one click
- **Profile Management:** Update bio, skills, contact details, and upload a PDF resume (Cloudinary)
- **Application Tracking:** Track all applied jobs and their live status (`Pending`, `Accepted`, `Rejected`)

### 🏢 For Recruiters / Companies
- **Company Management:** Register and update company details & logo
- **Post & Manage Jobs:** Create new job listings and view/filter posted jobs
- **Applicant Tracking:** View applicants for each job, check their resumes, and update status (`Accepted` / `Rejected`)

---

## 🛠️ Tech Stack

- **Frontend:** React 18, Vite, Tailwind CSS, shadcn/ui (Radix UI), Redux Toolkit, Redux Persist, React Router DOM, Axios, Framer Motion, Sonner
- **Backend:** Node.js, Express.js, MongoDB, Mongoose, JWT (`jsonwebtoken`), bcryptjs, Cookie Parser, Multer, DataURI, Cloudinary

---

## 📁 Project Structure

```text
JopPortal-/
├── backend/       # Express server, MongoDB models, API routes & controllers
└── frontend/      # React + Vite frontend application
```

---

## 🚀 Run Locally

### 1. Clone the repository
```bash
git clone https://github.com/adityakumar076/JopPortal-.git
cd JopPortal-
```

### 2. Backend Setup
```bash
cd backend
npm install
```
Create a `.env` file inside `backend/` and add your credentials:
```env
PORT=8000
MONGO_URI=your_mongodb_connection_string
SECRET_KEY=your_jwt_secret
CLOUD_NAME=your_cloudinary_cloud_name
API_KEY=your_cloudinary_api_key
API_SECRET=your_cloudinary_api_secret
```
Run the backend server:
```bash
npm run dev
```

### 3. Frontend Setup
Open another terminal:
```bash
cd frontend
npm install
npm run dev
```
Open `http://*************` in your browser.

---

## 👨‍💻 Author

- **Aditya Kumar** — [@adityakumar076](https://github.com/adityakumar076)
