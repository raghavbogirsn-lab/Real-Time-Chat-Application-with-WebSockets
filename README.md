# Real-Time Chat Application with WebSockets

A full-stack real-time messaging application that uses WebSockets to deliver instant, bidirectional communication between users — no page refresh, no polling delay.

> 🚧 **Status:** Planning phase — architecture, features, and database design are finalized. Development has not started yet.

---

## 📖 Overview

Traditional web apps rely on HTTP request-response cycles, which aren't built for "live" experiences. This project solves that by using **WebSockets** to keep a persistent, two-way connection open between the client and server, enabling:

- Instant message delivery
- Live typing indicators
- Real-time online/offline presence
- Seamless group and one-on-one chat

---

## ✨ Features

### Core Features (MVP)
- 🔐 User authentication (Sign up / Login / Logout) with JWT
- 💬 One-on-one (private) real-time messaging
- 👥 Group / room-based chat with join & leave functionality
- ⚡ Live message delivery via WebSockets (Socket.IO)
- ⌨️ Typing indicators ("User is typing…")
- 🟢 Online / offline user status
- 🕒 Message timestamps and chat history
- 📱 Responsive UI (desktop & mobile)

### Future Enhancements
- ✅ Read receipts (delivered / seen)
- 📎 Media sharing (images, files, voice notes)
- 🔔 Push notifications
- 🔒 End-to-end encryption
- 😄 Message reactions, replies & threads
- 📹 Voice & video calling (WebRTC)
- 📊 Admin dashboard & analytics
- 🔍 Multi-device sync and message search

---

## 🛠️ Tech Stack

| Layer            | Technology                                  |
|-------------------|----------------------------------------------|
| Frontend          | React.js, Tailwind CSS                       |
| Real-Time Layer   | Socket.IO (built on WebSockets)              |
| Backend           | Node.js, Express.js                          |
| Database          | MongoDB (Mongoose)                           |
| Authentication    | JWT + bcrypt                                 |
| Deployment        | Vercel (frontend) · Render/Railway (backend) · MongoDB Atlas (database) |

---

## 🗺️ User Flow

```
Sign Up / Login → Dashboard (Chat List) → Open Room / DM
→ Connect via WebSocket → Send / Receive Messages in Real Time → Logout
```

---

## 🗄️ Database Entities

| Entity         | Purpose                                              |
|----------------|-------------------------------------------------------|
| Users          | Registered accounts, profile info, online status     |
| Rooms / Groups | Chat rooms, groups, or 1-on-1 conversations           |
| RoomMembers    | Maps users to the rooms they belong to                |
| Messages       | All sent messages, linked to room and sender          |
| MessageStatus  | Delivery/read status per recipient (future)            |
| Sessions       | Auth sessions / refresh tokens                         |

---

## 📂 Project Structure (Planned)

```
realtime-chat-app-websockets/
├── client/              # React frontend
│   ├── src/
│   │   ├── components/  # ChatWindow, Sidebar, MessageBubble, InputBox
│   │   ├── pages/        # Login, Signup, Dashboard
│   │   ├── context/      # Auth & Socket context providers
│   │   └── App.jsx
├── server/              # Node.js + Express backend
│   ├── models/           # User, Room, Message schemas
│   ├── routes/           # REST routes (auth, rooms, messages)
│   ├── sockets/          # Socket.IO event handlers
│   └── index.js
├── .env.example
├── .gitignore
└── README.md
```

---

## 🚀 Getting Started

> Setup instructions will be added once development begins.

```bash
# Clone the repository
git clone https://github.com/<your-username>/realtime-chat-app-websockets.git

# Install dependencies (client & server)
cd client && npm install
cd ../server && npm install

# Run development servers
npm run dev
```

---

## 🤝 Contributing

This project is currently in the planning stage. Contribution guidelines will be added once the initial codebase is pushed.

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

