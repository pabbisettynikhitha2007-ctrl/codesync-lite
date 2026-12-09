# ⚡ CodeSync Lite — Real-Time Collaborative Coding Platform

A real-time collaborative code interview platform where interviewers and candidates can work together in a shared coding environment.

Create an interview room, share the link, collaborate on code in real time, execute programs, communicate through video, and save structured interview feedback — all in one place.

\<p align="center">   \<a href="[https://codesync-lite-nine.vercel.app](https://codesync-lite-nine.vercel.app)">\<strong>🌐 Live Demo\</strong>\</a> \</p>

> ⏳ **Deployment Note:** The backend runs on Render's free tier. The first request after a period of inactivity may take 30–60 seconds while the server wakes up.



\


---

## 📑 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [How It Works](#-how-it-works)
- [Technology Stack](#-technology-stack)
- [Getting Started](#-getting-started)
- [API Reference](#-api-reference)
- [Real-Time Communication](#-socketio-events)
- [Project Structure](#-project-structure)
- [Deployment](#-deployment)
- [Known Limitations](#-known-limitations)
- [Future Improvements](#-future-improvements)
- [Team](#-team)

---

## 🌐 Overview

Traditional technical interviews often require multiple tools for coding, communication, and feedback collection.

CodeSync Lite brings these activities together in a single collaborative platform.

An interviewer can create a room and invite a candidate through a shareable link. Both participants can edit code, switch programming languages, execute programs, and communicate through an integrated video call.

After the interview, the interviewer can submit structured feedback, which is stored for future reference.

---

## ✨ Key Features

### 1. 💻 Real-Time Collaborative Code Editor

A shared coding environment powered by **Socket.IO** and **Monaco Editor**.

- Both participants can edit code in the same room.
- Code changes are synchronised between participants.
- Programming language changes are shared instantly.
- Monaco Editor provides a familiar VS Code-like editing experience.

### 2. ▶️ Multi-Language Code Execution

Execute code directly from the browser using the Judge0 CE API.

Supported programming languages:

- JavaScript
- Python
- Java
- C++

Participants can run their code and view the execution output without leaving the interview room.

### 3. 🎥 Integrated Video Calling

CodeSync Lite includes an embedded **Jitsi Meet** video call.

- Participants can communicate while coding.
- Video calling is available directly inside the interview room.
- No separate video conferencing setup is required.

### 4. 🔗 Shareable Interview Rooms

Create a room and share its unique link with the candidate.

- Generate rooms through the home page.
- Join using the room ID.
- Collaborate through a shared Socket.IO connection.
- Support multiple participants in a room.

### 5. 📝 Structured Interview Feedback

Interviewers can submit feedback after completing an interview.

Feedback covers three evaluation criteria:

| Criteria        | Description                                                             |
| --------------- | ----------------------------------------------------------------------- |
| Problem Solving | Evaluates the candidate's approach to solving problems.                 |
| Communication   | Evaluates how effectively the candidate explains their thought process. |
| Code Quality    | Evaluates the structure and quality of the submitted code.              |

Additional comments can also be recorded. Feedback is stored in MongoDB for later review.

### 6. 📊 Past Interview Sessions

The Sessions page provides access to previously submitted interview feedback.

Interviewers can revisit earlier evaluations and review candidate performance.

---

## 🔄 How It Works

The platform follows a simple interview workflow:

\<pre>
Create Interview Room
&#x20;       ↓
Generate Shareable Room Link
&#x20;       ↓
Candidate Joins the Room
&#x20;       ↓
Establish Socket.IO Connection
&#x20;       ↓
Collaborative Coding + Video Call
&#x20;       ↓
Execute Code Using Judge0
&#x20;       ↓
Submit Interview Feedback
&#x20;       ↓
Store Feedback in MongoDB
&#x20;       ↓
Review Past Sessions
\</pre>

### Real-Time Collaboration Flow

1. A user creates a room through `POST /api/rooms`.
2. Participants open `/room/:roomId` and join using the `join-room` Socket.IO event.
3. Code edits are emitted through `code-change`.
4. The server broadcasts the updated code using `code-update`.
5. Language changes are synchronised using `language-change` and `language-update`.
6. Code execution requests are sent to `/api/execute`, which forwards them to Judge0.
7. After the interview, feedback is submitted through `/api/feedback` and stored in MongoDB.

---

## 🧰 Technology Stack

| Layer                   | Technology                          |
| ----------------------- | ----------------------------------- |
| Frontend                | React 19, Vite                      |
| Routing                 | React Router v7                     |
| Code Editor             | Monaco Editor                       |
| Real-Time Communication | Socket.IO v4                        |
| Video Calling           | Jitsi Meet                          |
| Backend                 | Node.js, Express v5                 |
| Database                | MongoDB Atlas, Mongoose             |
| Code Execution          | Judge0 CE API                       |
| Deployment              | Vercel (Frontend), Render (Backend) |

---

## 🚀 Getting Started

### 📋 Prerequisites

Make sure you have the following installed:

- Node.js 18+
- npm
- A MongoDB Atlas cluster (free tier works)
- A Judge0 RapidAPI key (optional)

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/ridhimimani123-pixel/codesync-lite.git
cd codesync-lite
```

### 2️⃣ Install Dependencies

Install backend dependencies:

```bash
cd server
npm install
```

Install frontend dependencies:

```bash
cd ../client
npm install
```

### 3️⃣ Configure Environment Variables

Create `server/.env` using `server/.env.example` as a reference.

```env
MONGO_URI=mongodb+srv://<user>:<pass>@cluster.mongodb.net/codesync
PORT=5000
CLIENT_URL=http://localhost:5173
JUDGE0_URL=https://ce.judge0.com
JUDGE0_KEY=
```

`JUDGE0_KEY` is optional when using the public Judge0 endpoint.

Create `client/.env` for local development if required:

```env
VITE_API_URL=http://localhost:5000
```

### 4️⃣ Run the Application

Start the backend in the first terminal:

```bash
cd server
npm run dev
```

The backend runs on:

`http://localhost:5000`

Start the frontend in a second terminal:

```bash
cd client
npm run dev
```

The frontend runs on:

`http://localhost:5173`

### 5️⃣ Test Real-Time Collaboration

Open the frontend in two browser tabs:

[http://localhost:5173](http://localhost:5173)

Create an interview room in one tab and join it from the other using the room link. You can now test collaborative editing and language synchronisation.

---

## 🔌 API Reference

### Room APIs

| Method | Endpoint             | Request Body | Description                                 |
| ------ | -------------------- | ------------ | ------------------------------------------- |
| `POST` | `/api/rooms`         | `{ name }`   | Creates a new room and returns its room ID. |
| `GET`  | `/api/rooms/:roomId` | None         | Retrieves room information.                 |

### Feedback APIs

| Method | Endpoint        | Request Body                                                                      | Description                         |
| ------ | --------------- | --------------------------------------------------------------------------------- | ----------------------------------- |
| `POST` | `/api/feedback` | `{ roomId, candidateName, problemSolving, communication, codeQuality, comments }` | Saves interview feedback.           |
| `GET`  | `/api/feedback` | None                                                                              | Retrieves saved interview feedback. |

### Code Execution API

| Method | Endpoint       | Request Body         | Description                                          |
| ------ | -------------- | -------------------- | ---------------------------------------------------- |
| `POST` | `/api/execute` | `{ code, language }` | Executes code through Judge0 and returns the output. |

**Supported languages:** `javascript`, `python`, `java`, `cpp`.

---

## 🔄 Socket.IO Events

CodeSync Lite uses Socket.IO events to coordinate participants and synchronise changes within interview rooms.

| Direction       | Event             | Payload                |
| --------------- | ----------------- | ---------------------- |
| Client → Server | `join-room`       | `{ roomId, username }` |
| Client → Server | `code-change`     | `{ roomId, code }`     |
| Client → Server | `language-change` | `{ roomId, lang }`     |
| Client → Server | `leave-room`      | `{ roomId, username }` |
| Server → Client | `room-users`      | `[{ id, username }]`   |
| Server → Client | `code-update`     | `{ code }`             |
| Server → Client | `language-update` | `{ lang }`             |
| Server → Client | `user-joined`     | `{ id, username }`     |
| Server → Client | `user-left`       | `{ id, username }`     |

---

## 📂 Project Structure

```text
codesync-lite/
│
├── client/                         # React + Vite frontend
│   └── src/
│       ├── components/
│       │   ├── CodeEditor.jsx      # Monaco code editor
│       │   ├── VideoCall.jsx       # Jitsi video integration
│       │   └── FeedbackForm.jsx    # Interview feedback form
│       │
│       ├── pages/
│       │   ├── Home.jsx            # Create / join rooms
│       │   ├── Room.jsx            # Collaborative interview room
│       │   └── Sessions.jsx        # Previous interview feedback
│       │
│       ├── socket.js               # Socket.IO client
│       └── config.js               # API configuration
│
└── server/                         # Express backend
    ├── index.js                    # Application entry point
    ├── socket.js                   # Socket.IO event handlers
    │
    ├── models/
    │   ├── Room.js                 # Room schema
    │   └── Feedback.js             # Feedback schema
    │
    └── routes/
        ├── rooms.js                # Room endpoints
        ├── feedback.js             # Feedback endpoints
        └── execute.js              # Judge0 integration
```

---

## ☁️ Deployment

CodeSync Lite uses Vercel for the frontend and Render for the backend.

### Backend — Render

1. Visit [Render](https://render.com) and create a new Web Service.
2. Connect the repository.
3. Configure the following:

| Setting        | Value           |
| -------------- | --------------- |
| Root Directory | `server`        |
| Build Command  | `npm install`   |
| Start Command  | `node index.js` |

4. Add the required environment variables:

```env
MONGO_URI=<your-mongodb-connection-string>
CLIENT_URL=https://codesync-lite-nine.vercel.app
JUDGE0_URL=https://ce.judge0.com
JUDGE0_KEY=<optional-judge0-key>
```

5. Deploy the backend and copy its public URL.

### Frontend — Vercel

1. Visit [Vercel](https://vercel.com) and create a new project.
2. Import the repository.
3. Configure the following:

| Setting        | Value    |
| -------------- | -------- |
| Root Directory | `client` |
| Framework      | Vite     |

4. Add the backend URL as an environment variable:

```env
VITE_API_URL=<your-render-backend-url>
```

5. Deploy the frontend.

> **Important:** Ensure that `CLIENT_URL` on Render exactly matches your deployed Vercel frontend URL, without a trailing slash. Redeploy the backend after changing it to avoid CORS issues.

---

## ⚠️ Known Limitations

- **Cold starts:** Render's free-tier hosting can cause delays when the backend wakes up after inactivity.
- **Concurrent editing:** Synchronisation currently follows a last-write-wins approach. Simultaneous edits in the same location can overwrite one another.
- **Code execution:** Execution depends on the public Judge0 API and its availability and rate limits.
- **Conflict resolution:** The current implementation does not use operational transformation or CRDT-based conflict resolution.

---

## 🔮 Future Improvements

Potential enhancements include:

- Conflict-free collaborative editing using a CRDT library such as Yjs.
- Interviewer authentication and access control.
- Support for additional programming languages and test cases.
- Persistent code history for each interview room.

---

## 👥 Team

| Team Member         | Role                      | Key Contributions                                                     |
| ------------------- | ------------------------- | --------------------------------------------------------------------- |
| Riya Mehta          | Frontend / UI             | `App.jsx`, `pages/`                                                   |
| Ramya S             | Real-Time Synchronisation | `server/socket.js`, `client/socket.js`, `CodeEditor.jsx`              |
| Ridhi Mimani        | Backend / Database        | `server/index.js`, `models/`, `routes/rooms.js`, `routes/feedback.js` |
| Pabbisetty Nikhitha | Integrations / Deployment | `routes/execute.js`, `VideoCall.jsx`, `FeedbackForm.jsx`, README      |

---

\<p align="center">
&#x20; \<strong>⚡ CodeSync Lite — Code Together. Think Together. Build Together.\</strong>
\</p>
