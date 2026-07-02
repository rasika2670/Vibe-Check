# 💬 Vibe-Check

A lightweight, real-time chat application powered by Node.js, WebSockets, and Redis. It uses Redis Pub/Sub as a message broker to synchronize messages seamlessly across multiple instances or clients.

## 🚀 Features

- **Real-Time Messaging:** Instant message delivery using WebSockets (`ws`).
- **Pub/Sub Message Broker:** Uses Redis to sync and broadcast messages across different server processes.
- **Easy Setup:** Dockerized Redis instance for quick local development.

---

## 🛠️ Tech Stack

- **Backend:** Node.js (ES Modules)
- **Frontend:** Plain HTML5 & JavaScript
- **WebSockets:** `ws` package
- **Redis Client:** `ioredis`
- **Cache/Broker:** Redis (Docker)

---

## 💻 Getting Started

### Prerequisites

Make sure you have the following installed:
- [Node.js](https://nodejs.org/) (v18+ recommended)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)

### Installation & Run

1. **Install Dependencies**
   ```bash
   npm install
   ```

2. **Start the Redis Broker**
   Make sure Docker Desktop is running, then start the Redis container:
   ```bash
   docker compose up -d
   ```

3. **Start the Server**
   ```bash
   npm start
   ```
   *Or with automatic reload (if nodemon is installed):*
   ```bash
   npm run dev
   ```

4. **Open in Browser**
   Open your browser and navigate to `http://localhost:9000`. You can open multiple tabs/windows to see the real-time synchronization in action!

---

## 📁 Project Structure

- `server.js` — Main HTTP and WebSocket server.
- `connection.js` — Redis client connection setup (Publish and Subscribe clients).
- `index.html` — Simple chat UI client.
- `docker-compose.yml` — Redis service definition.
