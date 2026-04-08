High Performance API Design

A high-performance Node.js web server powered by uWebSockets.js under
the hood. This project is designed to provide a simple and efficient API
for building fast HTTP and WebSocket applications.

[Step-by-Step Guide to Design High-Performance APIs in NodeJS.](https://www.sevensquaretech.com/high-performance-api-design-nodejs-with-code/)
---

🚀 Features

- ⚡ Ultra-fast performance using uWebSockets.js
- 🌐 HTTP & HTTPS server support
- 🔌 WebSocket support
- 📡 Server-Sent Events (SSE)
- 📁 File uploads (multipart support)
- 🍪 Cookie parsing & signing
- 📦 Lightweight and minimal dependencies
- 🧩 Easy-to-use routing system
- 📊 Streaming support

---

📦 Installation

    npm install

---

▶️ Usage

Start the server:

    node index.js

---

📁 Project Structure

    .
    ├── index.js
    ├── types/
    │   └── index.d.ts
    ├── tests/
    │   └── index.js
    ├── package.json

---

🧰 Scripts

Command Description

---

npm test Run test suite

---

📚 Dependencies

- busboy
- cookie
- cookie-signature
- mime-types
- negotiator
- range-parser
- type-is
- typed-emitter

---

🛠 Dev Dependencies

- typescript
- @types/node
- @types/express
- @types/busboy
