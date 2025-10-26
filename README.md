# 📝 Google Docs Clone (MERN Stack + Quill + ShareDB)

A real-time collaborative document editor inspired by Google Docs, built using the **MERN stack**, **Quill.js**, **ShareDB**, and **WebSockets**.  
Multiple users can edit the same document simultaneously with real-time synchronization.

## 🚀 Features

✅ Real-time collaborative editing using **ShareDB + WebSockets**  
✅ Rich text formatting powered by **Quill.js**  
✅ Create and manage multiple documents  
✅ Auto-sync between multiple browser tabs  
✅ Simple and clean React frontend  
✅ Node.js + Express backend with ShareDB integration  

## 🏗️ Tech Stack

### Frontend
- React.js (Vite)
- Quill.js (Rich Text Editor)
- Axios (for API requests)
- Reconnecting-WebSocket (for live connection)

### Backend
- Node.js
- Express.js
- ShareDB (Operational Transform Engine)
- WebSocket (ws)
- rich-text (Quill compatible OT type)
- CORS

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/google-docs-clone.git
cd google-docs-clone
```

### 2️⃣ Backend Setup

```bash
cd backend
npm install
node server.js
```

Server runs on 👉 **http://localhost:4000**

### 3️⃣ Frontend Setup

```bash
cd ../client
npm install
npm run dev
```

Frontend runs on 👉 **http://localhost:5173**

## 🧠 Project Structure

```
google-docs-clone/
│
├── backend/
│   ├── server.js        # Express + ShareDB server
│   └── package.json
│
├── client/
│   ├── src/
│   │   ├── pages/
│   │   │   └── EditorPage.jsx   # Quill editor page
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   └── package.json
│
└── README.md
```

## 💡 How It Works

1. **Frontend** connects to the **backend WebSocket server** using `ReconnectingWebSocket`.
2. **ShareDB** manages the real-time operational transformations.
3. **Quill** is linked to ShareDB’s document updates.
4. Multiple users editing the same document instantly see synchronized changes.

## 🧩 Future Improvements

- User authentication (JWT + MongoDB)
- Document saving & loading from a database
- Access control (owner, viewer, editor roles)
- Version history and autosave
- Dark mode & improved UI

## 🧑‍💻 Developer

**Ayush Kamble**  
💼 Diploma in Computer Engineering  
💻 Aspiring Full Stack Developer | MERN | Java Full Stack | Cloud & DevOps  
📧 [Your Email Here]  
🌐 [Your Portfolio or LinkedIn Here]

## 📄 License

This project is open-source and available under the **MIT License**.
