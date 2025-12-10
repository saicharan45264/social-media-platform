# Social Media Platform  
### Full-stack social media application with authentication, real-time chat, posts, comments, and profile management.

This project is a full-stack social media platform built using **FastAPI (backend)** and **React (frontend)**, featuring secure authentication, real-time messaging, and user-generated content. It demonstrates backend engineering, API design, frontend UI flow, and full-stack integration.

---

## 🚀 Features

### 🔐 Authentication
- JWT-based login & signup  
- Password hashing  
- Optional Two-Factor Authentication (2FA)

### 💬 Real-time Chat
- WebSocket-based messaging  
- Room-based conversations  
- Event-driven updates  
- Instant typing & message delivery

### 📝 Social Feed  
- Create posts  
- Comment on posts  
- View profiles  
- User-specific content  
- Protected routes

### ⚙️ Backend Architecture
- Modular folder structure  
- REST APIs for all major actions  
- Middleware for token verification  
- Controllers for request handling  
- Database integration (MongoDB/MySQL depending on your setup)

### 🎨 Frontend UI (React)
- Login / Signup pages  
- Feed UI  
- Chat UI  
- Profile pages  
- State-managed components

---

## 📁 Project Structure

```text
social-media-platform/
│
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── utils/
│   ├── package.json
│   ├── package-lock.json
│   └── server.js
│
└── frontend/
    ├── public/
    ├── src/
    ├── package.json
    └── package-lock.json


🛠️ Tech Stack

Frontend
	•	React.js
	•	HTML, CSS
	•	Fetch API / Axios
	•	Component-based architecture


Backend
	•	FastAPI
	•	Python
	•	JWT authentication
	•	WebSockets
	•	Middleware & modular routing

Database
	•	MySQL / MongoDB (based on your implementation)


🚀 How to Run the Project

<!-- 1️⃣ Clone the repository -->

git clone https://github.com/YOUR_USERNAME/social-media-platform.git
cd social-media-platform


▶️ Backend Setup

<!-- Install dependencies -->

cd backend
npm install


<!-- Run backend server -->

npm start


<!-- Backend will run on: -->

http://localhost:5000



▶️ Frontend Setup

<!-- Install dependencies -->

cd ../frontend
npm install


<!-- Start the React app -->

npm start


<!-- Frontend runs on: -->

http://localhost:3000



🎯 Purpose of This Project

This project demonstrates:
	•	Full-stack development ability
	•	Backend API design
	•	Real-time event handling
	•	Authentication & authorization
	•	Clean code architecture
	•	Frontend framework competency


👨‍💻 Author

Boddeti Prem Sai Charan