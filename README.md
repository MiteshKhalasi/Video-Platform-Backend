# 📦 Video Platform Backend

<p align="left">
  <img src="https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white" />
  <img src="https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white" />
  <img src="https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white" />
  <img src="https://img.shields.io/badge/Mongoose-800000?style=for-the-badge" />
  <img src="https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white" />
  <img src="https://img.shields.io/badge/bcrypt-003B57?style=for-the-badge" />
</p>

A full-stack-ready backend for a **YouTube-like video sharing platform**, built using **Node.js, Express.js, MongoDB, and Mongoose**.

This project implements core backend functionality such as user authentication, video management, likes, comments, subscriptions, and secure API handling using a clean and scalable architecture.

---

## 🚀 Features

### 🔐 Authentication & Authorization

* User registration and login
* JWT-based authentication
* Access and refresh tokens
* Secure password hashing using bcrypt
* Protected API routes
* User authorization middleware

### 🎥 Video Management

* Upload videos
* Fetch all videos
* Fetch individual videos
* Update video details
* Delete videos
* Like and dislike videos
* Video-related user interactions

### 💬 Comment System

* Add comments to videos
* Delete comments
* Reply to comments
* Like comments
* Manage comment ownership

### 🔔 Subscription System

* Subscribe to channels
* Unsubscribe from channels
* View subscribed channels
* Manage channel relationships

### 👤 User Management

* User registration
* User login
* Update user profile
* Manage user information
* Protected user operations

### 🏗️ Backend Architecture

* MVC architecture
* RESTful API design
* Reusable controllers and middleware
* Centralized error handling
* Async request handling
* Environment-based configuration
* MongoDB database integration

---

## 🛠️ Tech Stack

| Technology     | Purpose                          |
| -------------- | -------------------------------- |
| **Node.js**    | JavaScript runtime               |
| **Express.js** | Backend web framework            |
| **MongoDB**    | NoSQL database                   |
| **Mongoose**   | MongoDB object modeling          |
| **JWT**        | Authentication and authorization |
| **bcrypt**     | Password hashing                 |
| **Multer**     | File upload handling             |
| **dotenv**     | Environment variable management  |

---

## 📁 Project Structure

```text
Video-Platform-Backend/
│
├── public/
│
├── src/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middlewares/
│   ├── utils/
│   ├── db/
│   └── app.js
│
├── .env.sample
├── .gitignore
├── package.json
├── package-lock.json
└── README.md
```

> The exact folder structure may vary depending on the current implementation.

---

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/MiteshKhalasi/Video-Platform-Backend.git
```

### 2. Navigate to the project

```bash
cd Video-Platform-Backend
```

### 3. Install dependencies

```bash
npm install
```

### 4. Configure environment variables

Create a `.env` file in the root directory.

Example:

```env
PORT=8000

MONGO_URI=your_mongodb_connection_string

ACCESS_TOKEN_SECRET=your_access_token_secret
ACCESS_TOKEN_EXPIRY=1d

REFRESH_TOKEN_SECRET=your_refresh_token_secret
REFRESH_TOKEN_EXPIRY=10d
```

> Never commit your `.env` file or secret keys to GitHub.

### 5. Start the development server

```bash
npm run dev
```

The backend will start on:

```text
http://localhost:8000
```

---

## 📜 Available Scripts

| Command       | Description                               |
| ------------- | ----------------------------------------- |
| `npm run dev` | Start the development server with Nodemon |
| `npm start`   | Start the server in production mode       |

> Make sure these commands match the scripts defined in your `package.json`.

---

## 📡 API Endpoints

### Authentication

| Method | Endpoint             | Description         |
| ------ | -------------------- | ------------------- |
| `POST` | `/api/auth/register` | Register a new user |
| `POST` | `/api/auth/login`    | Login user          |
| `POST` | `/api/auth/logout`   | Logout user         |

### Videos

| Method   | Endpoint               | Description        |
| -------- | ---------------------- | ------------------ |
| `POST`   | `/api/videos/upload`   | Upload a video     |
| `GET`    | `/api/videos`          | Get all videos     |
| `GET`    | `/api/videos/:id`      | Get a single video |
| `PATCH`  | `/api/videos/:id`      | Update video       |
| `DELETE` | `/api/videos/:id`      | Delete video       |
| `POST`   | `/api/videos/like/:id` | Like a video       |

### Comments

| Method   | Endpoint                 | Description        |
| -------- | ------------------------ | ------------------ |
| `POST`   | `/api/comments/:videoId` | Add a comment      |
| `GET`    | `/api/comments/:videoId` | Get video comments |
| `DELETE` | `/api/comments/:id`      | Delete a comment   |
| `POST`   | `/api/comments/:id/like` | Like a comment     |

### Subscriptions

| Method   | Endpoint                    | Description                |
| -------- | --------------------------- | -------------------------- |
| `POST`   | `/api/subscribe/:channelId` | Subscribe to a channel     |
| `DELETE` | `/api/subscribe/:channelId` | Unsubscribe from a channel |
| `GET`    | `/api/subscribe`            | Get subscribed channels    |

> Update these endpoints to match the actual routes implemented in the project.

---

## 🔄 Application Architecture

The backend follows an MVC-style architecture:

```text
                     ┌──────────────────┐
                     │     Client       │
                     │  Web / Mobile    │
                     └────────┬─────────┘
                              │
                              │ HTTP Requests
                              ▼
                     ┌──────────────────┐
                     │     Routes       │
                     └────────┬─────────┘
                              │
                              ▼
                     ┌──────────────────┐
                     │    Middleware    │
                     │ Auth / Validation│
                     └────────┬─────────┘
                              │
                              ▼
                     ┌──────────────────┐
                     │   Controllers    │
                     │ Business Logic   │
                     └────────┬─────────┘
                              │
                              ▼
                     ┌──────────────────┐
                     │     Models       │
                     │    Mongoose      │
                     └────────┬─────────┘
                              │
                              ▼
                     ┌──────────────────┐
                     │     MongoDB      │
                     │    Database      │
                     └──────────────────┘
```

---

## 🔐 Authentication Flow

The application uses JWT-based authentication.

```text
User
 │
 ▼
Login / Register
 │
 ▼
Backend Authentication
 │
 ▼
JWT Access Token
 │
 ▼
Protected API Request
 │
 ▼
Authentication Middleware
 │
 ▼
Controller
```

Access and refresh tokens are used to maintain authenticated sessions securely.

Passwords are hashed using **bcrypt** before being stored in the database.

---

## 🗄️ Database

MongoDB is used as the primary database, with Mongoose providing schema definitions and database interaction.

The application stores resources such as:

* Users
* Videos
* Comments
* Likes
* Subscriptions

---

## 📤 File Uploads

The backend supports file upload functionality using **Multer**.

Multer handles incoming multipart/form-data requests and processes uploaded files before they are stored or processed by the application.

---

## 🧪 API Testing

The APIs can be tested using tools such as:

* Postman
* Thunder Client
* Insomnia

Example:

```text
POST /api/auth/login
GET  /api/videos
POST /api/videos/upload
POST /api/comments/:videoId
POST /api/subscribe/:channelId
```

---

## 🔒 Security

The project follows several backend security practices:

* Password hashing with bcrypt
* JWT-based authentication
* Protected routes
* Environment variables for secrets
* Centralized error handling
* User authorization checks
* `.env` excluded from Git

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch

```bash
git checkout -b feature/your-feature
```

3. Make your changes
4. Commit your changes

```bash
git add .
git commit -m "Add your feature"
```

5. Push the branch

```bash
git push origin feature/your-feature
```

6. Open a Pull Request

---

## 🙌 Acknowledgements

Inspired by the **chai-backend** project by **Hitesh Choudhary**.

This project was built as a learning project to understand:

* Node.js backend development
* Express.js
* MongoDB and Mongoose
* JWT authentication
* REST API development
* MVC architecture
* Backend security
* Real-world backend project structure

---

## 👨‍💻 Author

**Mitesh Khalasi**

Full-stack developer and learner building projects to explore modern web development and backend architecture.

* GitHub: [@MiteshKhalasi](https://github.com/MiteshKhalasi)

---

⭐ If you find this project useful, consider giving the repository a star!
