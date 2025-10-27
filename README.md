# 🧠 AI Resume Builder

> An intelligent **AI-powered Resume Builder** built using the **MERN Stack (MongoDB, Express.js, React.js, Node.js)**.  
> Create, enhance, and download professional resumes with AI assistance, custom templates, and color themes.

---

## 🏷️ Badges

<p align="center">
  <img src="https://img.shields.io/badge/MERN_Stack-4DB33D?style=for-the-badge&logo=mongodb&logoColor=white" />
  <img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/Node.js-68A063?style=for-the-badge&logo=node.js&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenAI%20API-412991?style=for-the-badge&logo=openai&logoColor=white" />
  <img src="https://img.shields.io/badge/TailwindCSS-38B2AC?style=for-the-badge&logo=tailwindcss&logoColor=white" />
</p>

---

## 📸 Screenshots

### 🧭 User Interface

#### 🏠 Home Page
<p align="center">
  <img src="screenshots/homepage.png" width="700" alt="Home Page">
</p>

#### 🆕 Signup Page
<p align="center">
  <img src="screenshots/signup.png" width="700" alt="Signup Page">
</p>

#### 🔐 Login Page
<p align="center">
  <img src="screenshots/login.png" width="700" alt="Login Page">
</p>

#### 📋 Dashboard (My Resumes)
<p align="center">
  <img src="screenshots/dashboard.png" width="700" alt="Dashboard Resume List">
</p>


#### 👤 Personal Information
<p align="center">
  <img src="screenshots/personal-info.png" width="700" alt="Personal Information Page">
</p>

#### 🧠 Professional Summary (AI Enhance)
<p align="center">
  <img src="screenshots/summary.png" width="700" alt="Professional Summary Page">
</p>

#### 💼 Experience Section
<p align="center">
  <img src="screenshots/experience.png" width="700" alt="Experience Page">
</p>

#### 🎓 Education Section
<p align="center">
  <img src="screenshots/education.png" width="700" alt="Education Page">
</p>

#### 💡 Projects Section
<p align="center">
  <img src="screenshots/projects.png" width="700" alt="Projects Page">
</p>

#### 🧰 Skills Section
<p align="center">
  <img src="screenshots/skills.png" width="700" alt="Skills Page">
</p>

#### 🧩 Template Selection
<p align="center">
  <img src="screenshots/template-accent.png" width="700" alt="Template Selection Page">
</p>

#### 🎨 Color Accent Picker
<p align="center">
  <img src="screenshots/color-picker.png" width="700" alt="Color Picker Page">
</p>

---

## 🧾 About the Project

**AI Resume Builder** is a smart web app designed to help users create and enhance resumes efficiently using **AI-powered text generation**.  
Users can customize templates, change accent colors, auto-enhance content, and download a professional PDF instantly.

### 🔍 Key Highlights:
- Real-time resume preview
- AI-assisted summary & job description enhancement
- Fully customizable color accents and templates
- Profile photo background remover
- Instant PDF export

---

## 🧠 Tech Stack

| Layer                     | Technologies |
|--------                   |---------------|
| **Frontend**              | React.js (Vite), TailwindCSS, Axios, Redux Toolkit |
| **Backend**               | Node.js, Express.js |
| **Database**              | MongoDB Atlas |
| **Authentication**        | JWT (JSON Web Token) |
| **AI Integration**        | OpenAI GPT API |
| **Deployment**            | Vercel (Frontend), Render / Railway (Backend) |

---

## ✨ Features

### 👤 For Users:
- Register and login securely  
- Create, edit, and manage multiple resumes  
- Auto-save data to MongoDB  
- Live resume preview  

### 🧠 AI Features:
- AI-enhanced **Professional Summary**  
- Smart AI suggestions for **Experience Descriptions**  

### 🎨 Customization:
- Switch between **resume templates**  
- Select custom **color accents**  
- Upload profile image with **background removal**

### 🧾 Export:
- One-click PDF download  
- Clean layout and modern typography  

---

# ⚙️ How to Run Locally

Follow these steps to set up and run the **AI Resume Builder (MERN Stack)** project on your local machine.

---

## 1️⃣ Clone the Repository

```bash
git clone https://github.com/prasadgurushetty/ai-resume-builder.git
cd ai-resume-builder


2️⃣ Setup Backend
cd backend
npm install

in .env
PORT=3000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
OPENAI_API_KEY=sk-xxxxxx
OPENAI_BASE_URL=https://api.openai.com/v1
OPENAI_MODEL=gpt-4o-mini


3️⃣ Setup Frontend
cd ../client
npm install
npm run dev

