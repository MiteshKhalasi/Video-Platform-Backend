# 📦 Video Platform Backend (chai-backend Clone)

<p align="left">
  <img src="https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white" />
  <img src="https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white" />
  <img src="https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white" />
  <img src="https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white" />
  <img src="https://img.shields.io/badge/Mongoose-800000?style=for-the-badge" />
  <img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" />
</p>

A fully functional backend for a **YouTube-like video sharing platform**, built using **Node.js, Express.js, and MongoDB**.  
This project covers industry-grade features including authentication, video uploads, likes, comments, subscriptions, and a clean MVC architecture.

---

## 🚀 Features

- **User Authentication & Authorization**
  - Register / Login
  - JWT access + refresh tokens  
  - Secure password hashing (bcrypt)

- **Video Management**
  - Upload videos  
  - Fetch all / single video  
  - Like / dislike videos  
  - Update & delete videos  

- **Comment System**
  - Add, delete, and reply to comments  
  - Like comments  

- **Subscriptions**
  - Subscribe / unsubscribe channels  
  - View subscribed channels  

- **User Profile**
  - Update profile  
  - Manage user information  

- **Backend Architecture**
  - MVC folder structure  
  - Global error handling  
  - Async handlers  
  - Environment configuration  

---

## 🛠️ Tech Stack

- **Node.js**
- **Express.js**
- **MongoDB + Mongoose**
- **JWT**
- **bcrypt**
- **Multer (if used for uploads)**
- **dotenv**

---

## 📁 Folder Structure

```
Backend_Project/
│── node_modules/
│── public/
│── src/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middlewares/
│   ├── utils/
│── .env
│── .env.sample
│── .gitignore
│── package.json
│── package-lock.json
│── README.md
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the repository  
```sh
git clone https://github.com/MiteshKhalasi/Video-Platform-Backend
```

### 2️⃣ Install dependencies  
```sh
npm install
```

### 3️⃣ Create `.env` file  
```
MONGO_URI=your_mongo_url
ACCESS_TOKEN_SECRET=your_secret
REFRESH_TOKEN_SECRET=your_secret
PORT=8000
```

### 4️⃣ Start the server  
```sh
npm run dev
```
or  
```sh
nodemon
```

---

## 📌 API Endpoints Overview

| Feature | Methods | Endpoint |
|--------|---------|----------|
| Register | POST | /api/auth/register |
| Login | POST | /api/auth/login |
| Upload Video | POST | /api/videos/upload |
| Get Videos | GET | /api/videos |
| Get Single Video | GET | /api/videos/:id |
| Like Video | POST | /api/videos/like/:id |
| Comments | POST | /api/comments/:videoId |
| Subscribe | POST | /api/subscribe/:channelId |

*(Modify routes based on your project)*

---

## 🙌 Acknowledgements  
Inspired by the **chai-backend** project by *Hitesh Choudhary*.  
Built as a learning project to understand real-world backend architecture.

---

## 📜 License  
This project is available under the **MIT License**.
"# Video-Platform-Backend" 
