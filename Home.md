<div align="center">
  <img src="https://raw.githubusercontent.com/syedmukheeth/PeerNet/master/frontend/src/assets/logo.png" width="120" alt="PeerNet Logo" />
  <h1>Welcome to the PeerNet Wiki</h1>
  <p><strong>Connect · Share · Discover</strong></p>
</div>

---

## 🌟 What is PeerNet?
PeerNet is a modern, full-stack social media platform inspired by Instagram. It is designed to provide users with a fast, real-time, and mobile-responsive experience for connecting with peers, sharing moments, and viewing short-form content.

### ✨ Key Features
- **Real-Time Messaging:** Instant chat with indicators for typing and read receipts, powered by Socket.io and Redis.
- **Dscrolls (Reels):** A dedicated, infinite-scroll view for short form video content with a pixel-perfect, mobile-first UI.
- **Posts & Feed:** Support for image and video carousels, likes, comments, and saves.
- **Instant Notifications:** Robust multi-channel delivery (Redis pub/sub + WebSockets + Polling fallback) ensures you never miss a like, follow, or message.
- **Responsive Design:** Optimized layouts targeting both desktop users and a seamless, app-like mobile experience.

---

## 🏗️ Architecture Overview

PeerNet relies on a microservices-inspired architecture to ensure scalability and separation of concerns.

- **Frontend:** React + Vite, styled with custom CSS and Framer Motion for animations. Hosted on Vercel.
- **Main Backend Engine:** Node.js/Express, MongoDB (Mongoose), handling authentication, posts, feed generation, and user profiles. Located in `/backend`.
- **Chat Microservice:** A dedicated Node.js/Socket.io service handling high-throughput real-time messaging and typing events. Located in `/chat-service`.
- **Redis Pub/Sub:** Used as the bridge between the Main Backend (publishing events like "new like") and the Chat Service (emitting WebSocket events to connected clients).

---

## 🚀 Getting Started

If you are a developer looking to run PeerNet locally, follow these steps:

### Prerequisites
- Node.js (v18+)
- MongoDB instance (local or Atlas)
- Redis instance

### Local Setup
1. **Clone the repository:**
   ```bash
   git clone https://github.com/syedmukheeth/PeerNet.git
   ```
2. **Setup environment variables:**
   Duplicate the `.env.example` in the root and configure your local MongoDB, Redis, JWT secrets, and Cloudinary keys.
3. **Start the services:**
   You will need 3 separate terminal tabs:
   - **Frontend:** `cd frontend && npm i && npm run dev`
   - **Main Backend:** `cd backend && npm i && npm run dev`
   - **Chat Service:** `cd chat-service && npm i && npm run dev`

---

## 📖 Wiki Navigation

Use the sidebar to explore more detailed documentation:
- **API Reference** 
- **Database Schema**
- **Deployment Guide (Render & Vercel)**
- **Socket Event Documentation**

---
*Built with ❤️ by Syed Mukheeth*
