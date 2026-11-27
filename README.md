# Apna Video Call: full-stack video conferencing

Multi-user video meetings in the browser, with peer-to-peer streaming over WebRTC and real-time signaling over Socket.IO.

**Live demo:** https://full-stack-video-conferencing-tkjz.vercel.app

> Built while following a full-stack video-calling course project, then deployed on Vercel.

## Features

- **Meetings by link:** create a meeting or join one with its code; each code is its own room.
- **Peer-to-peer video and audio:** WebRTC connections between every participant, with Socket.IO carrying the signaling messages.
- **Screen sharing** with `getDisplayMedia`.
- **Camera and mic toggles**, and an end-call button.
- **In-meeting chat**, with message history replayed to people who join late.
- **Lobby:** choose a display name and preview your camera before joining.
- **Accounts and history:** register and log in, and see the meetings you joined before.

## Tech stack

| Part | Stack |
|---|---|
| Frontend | React, React Router, Material UI, Axios |
| Backend | Node.js, Express, Socket.IO |
| Realtime | WebRTC (peer-to-peer media), Socket.IO (signaling and chat) |
| Database | MongoDB with Mongoose |
| Auth | bcrypt password hashing, random session tokens |
| Hosting | Vercel |

## How a call connects

1. A user opens a meeting URL; the client emits `join-call` with that path.
2. The server adds the socket to the room and broadcasts `user-joined` with the current participant list.
3. Each pair of clients exchanges WebRTC offers, answers and ICE candidates through the server's `signal` event.
4. Media then flows directly between browsers; chat messages go through the `chat-message` event.
5. On disconnect the server emits `user-left` so the others remove that video tile.

## API

| Method | Route | Purpose |
|---|---|---|
| `POST` | `/api/v1/users/register` | Create an account |
| `POST` | `/api/v1/users/login` | Log in and get a token |
| `POST` | `/api/v1/users/add_to_activity` | Save a meeting to the user's history |
| `GET` | `/api/v1/users/get_all_activity` | List the user's meeting history |

## Run locally

```bash
git clone https://github.com/pushprajk07/Full-Stack-Video-Conferencing.git
cd Full-Stack-Video-Conferencing

# backend: set MONGO_URI in backend/.env (runs on port 8000)
cd backend && npm install && npm run dev

# frontend (in a second terminal)
cd frontend && npm install && npm start
```
