# 💬 EchoSync

**EchoSync** is a high-performance, real-time messaging platform with secure authentication, rich interactive chat features, and custom workspace capabilities. Powered by a modern full-stack TypeScript architecture, EchoSync delivers instant message delivery, live presence tracking, group chat configurations, media attachments, and built-in chat intelligence.

---

## 🚀 Key Features

*   **🔌 Real-Time Communications**: Dual-channel updates using Socket.io for instant messaging, room join/leave events, and user typing indicators.
*   **🟢 Active Presence Tracking**: Real-time monitoring and propagation of user online/offline status.
*   **💬 Versatile Conversations**: Support for both private direct messages (DMs) and multi-user group chats with instant updating of the last active message.
*   **🔐 Secure Authentication**: Multi-strategy authentication powered by Passport.js using secure cookies/JWTs.
*   **📁 Rich Media Uploads**: Integrated image/file attachments managed via Cloudinary.
*   **🤖 Intelligent Chatbot (Whop AI)**: Built-in conversational intelligence helper right inside the interface.
*   **🎨 Premium Modern Design**: Elegant glassmorphism UI styled with Tailwind CSS, Radix UI primitives, Shadcn components, custom scrollbars, and dynamic transitions.
*   **🌗 Light & Dark Modes**: Complete theme customization utilizing modern CSS variables in OKLCH space.

---

## 🛠️ Tech Stack Blueprint

### Frontend (Client)
*   **Core**: React 19, TypeScript, Vite
*   **Styling**: Tailwind CSS, Shadcn UI, Radix UI Primitives, Lucide Icons
*   **State & Logic**: React Router DOM (v7), Zustand (Global store), React Hook Form + Zod (Validation), Custom hooks (`useSocket`, `useAuth`, `useChat`)
*   **HTTP Client**: Axios with interceptor instances for credentials/cookies

### Backend (Server)
*   **Core**: Node.js, Express, TypeScript
*   **Real-time Layer**: Socket.io (WebSockets)
*   **Authentication**: Passport.js (JWT/Cookies)
*   **Validation**: Zod Schemas

### Database & Storage
*   **Database**: MongoDB (via Mongoose ODM)
*   **Asset Cloud Storage**: Cloudinary (Image & media hosting)

### Reference Implementations
*   **`websocket-example/`**: A standalone reference implementation showcasing standard raw WebSocket connectivity and client interaction.

---

## 📐 System Architecture & Flow

EchoSync divides backend processing into a real-time messaging layer and a stateless REST API pipeline.

### Real-Time Layer Flow
```
+-------------------+                    +-----------------------+
|   React Client    |                    |  Node/Express Server  |
+-------------------+                    +-----------------------+
          |                                          |
          |  1. Establish socket connection          |
          |=========================================>|  - Handshake
          |                                          |  - Authenticate Socket
          |                                          |  - Track online state
          |                                          |
          |  2. Emits presence ('user_connected')    |
          |----------------------------------------->|  - Update presence map
          |                                          |  - Broadcast 'user_presence'
          |                                          |
          |  3. Message Event ('send_message')       |
          |----------------------------------------->|  - Save to MongoDB
          |                                          |  - Emit 'new_message' to room
          |                                          |  - Update last_message
          |                                          |
          |  4. Receives 'new_message'               |
          |<=========================================|
          |                                          |
```

### API and Auth Pipeline Flow
```
+------------------+     HTTP Request (e.g. GET /chats)     +--------------------+
|   React Client   |=======================================>|    Express App     |
+------------------+                                        +--------------------+
                                                                      |
                                                                      v
                                                            +--------------------+
                                                            |  CORS & Security   |
                                                            +--------------------+
                                                                      |
                                                                      v
                                                            +--------------------+
                                                            | Passport JWT Auth  |
                                                            |   (Validate Token) |
                                                            +--------------------+
                                                                      |
                                                                      v
                                                            +--------------------+
                                                            |     Controller     |
                                                            | (e.g. Chat/Msg)    |
                                                            +--------------------+
                                                                      |
                                                                      v
                                                            +--------------------+
                                                            |   MongoDB Model    |
                                                            | (Mongoose Schema)  |
                                                            +--------------------+
```

---

## ⚙️ Step-by-Step Setup & Installation

### Prerequisites
*   Node.js (v18 or higher recommended)
*   npm or yarn
*   A running MongoDB instance (Local or Atlas cloud cluster)
*   A Cloudinary account for media upload features

---

### Environment Variables Configuration

Create `.env` files in their respective folders before launching the application.

#### Backend Env (`backend/.env`)
```env
NODE_ENV=development
PORT=8000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_signature_secret
JWT_EXPIRES_IN=15m
FRONTEND_ORIGIN=http://localhost:5173

# Cloudinary Integration API Credentials
CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
```

#### Client Env (`client/.env`)
```env
VITE_API_URL=http://localhost:8000
```

---

### Installation & Run Steps

#### 1. Setup the Backend Server
```bash
cd backend
npm install
npm run dev
```
*The server will start running on port `8000` (or the customized PORT defined in `.env`).*

#### 2. Setup the Frontend Client
```bash
cd client
npm install
npm run dev
```
*The client dev server will run on `http://localhost:5173`.*

#### 3. Standalone WebSocket Reference (Optional)
If you want to run the reference WebSocket connection:
```bash
cd websocket-example
npm install
npm run dev
```
*The standalone reference server will start, allowing raw WebSocket testing.*

---

## 🎨 Theme Customization (OKLCH Space)

EchoSync utilizes modern CSS custom properties defined in OKLCH format for seamless, perceptually uniform theme modifications (light & dark mode).

The theme variables can be configured within:
*   [client/src/index.css](file:///Users/tejaspagare/Downloads/MERN-RealTime-Messagers-Platform/client/src/index.css)
