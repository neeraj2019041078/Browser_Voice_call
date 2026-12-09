# 📞 Browser Voice Call — WebRTC + Socket.IO

Peer-to-peer **voice calling in the browser** using **WebRTC**, with a lightweight **Node.js + Socket.IO signaling server** and a **React (Vite)** frontend.

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![WebRTC](https://img.shields.io/badge/WebRTC-333333?style=flat-square&logo=webrtc&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)

---

## ✨ Features

- 🏠 **Rooms** — users join a room by ID
- 📲 **Call flow** — start call → incoming-call notification → accept → connected → end call
- 🔁 **WebRTC signaling** over Socket.IO — relays `offer`, `answer` and `ice-candidate` messages between peers
- 🎧 **Direct audio** between browsers once the peer connection is established (the server never touches the media)

---

## 🔌 Signaling Events

| Event | Direction | Purpose |
|-------|-----------|---------|
| `join` | client → server | Join a room |
| `start-call` / `incoming-call` | caller → callee | Ring the other user |
| `accept-call` / `call-accepted` | callee → caller | Accept the call |
| `offer` / `answer` | peer ↔ peer | SDP exchange |
| `ice-candidate` | peer ↔ peer | ICE candidate exchange |
| `end-call` / `call-ended` | any → room | Hang up |

---

## 🚀 Run

```bash
# Signaling server (http://localhost:3001)
cd backend
npm install
node index.js

# Frontend
cd frontend
npm install
npm run dev
```

Open the app in two browser tabs, join the same room and start a call.

---

## 👨‍💻 Author

**Neeraj Verma** — [LinkedIn](https://www.linkedin.com/in/neeraj2000/) · [GitHub](https://github.com/neeraj2019041078)
