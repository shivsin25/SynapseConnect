
# SynapseConnect

**Architected & Developed by Shivendra Singh**

SynapseConnect is a high-performance, real-time communication platform engineered for seamless connectivity and scalability. Leveraging an event-driven architecture, it facilitates instantaneous data transmission and state synchronization using WebSockets, ensuring low-latency interactions for end-users.

## 🚀 Technical Architecture

The core of SynapseConnect is built upon a robust full-stack environment designed for speed and reliability:

### Frontend Layer
- **Core Framework**: [React 18](https://reactjs.org/) - Utilizing the Virtual DOM and fiber architecture for optimal rendering performance.
- **Build System**: [Vite](https://vitejs.dev/) - Utilizing native ES modules for lightning-fast HMR (Hot Module Replacement) and optimized production builds.
- **State Management**: [Zustand](https://github.com/pmndrs/zustand) - A small, fast, and scalable bearbones state-management solution using simplified flux principles.
- **Styling Engine**: [TailwindCSS](https://tailwindcss.com/) - Utility-first CSS framework for rapid UI development and highly optimized production bundles.
- **UI Components**: [DaisyUI](https://daisyui.com/) - Component classes for Tailwind CSS.
- **Iconography**: [Lucide React](https://lucide.dev/) - Lightweight, consistent icon set.

### Backend Layer
- **Runtime Environment**: [Node.js](https://nodejs.org/) - Asynchronous event-driven JavaScript runtime.
- **API Framework**: [Express.js](https://expressjs.com/) - Minimalist web framework for handling RESTful API routes and middleware pipelines.
- **Real-Time Engine**: [Socket.IO](https://socket.io/) - Enabling bidirectional, event-based communication between clients and server.
- **Database**: [MongoDB](https://www.mongodb.com/) - NoSQL database for flexible schema design and scalable document storage, interfaced via Mongoose ODM.
- **Security**:
  - **JWT (JSON Web Tokens)**: Stateless authentication mechanism.
  - **Bcrypt.js**: Salting and hashing for secure password storage.

---

## ⚡ Key Features

- **Bidirectional Event Stream**: Real-time messaging capability powered by persistent WebSocket connections.
- **Optimistic UI Updates**: Instant feedback loops for message delivery states.
- **Authentication & Authorization**: Secure user sessions with token-based verification and protected routes.
- **Presence System**: Real-time online/offline status tracking of connected users.
- **Theme Engine**: Dynamic theme switching capability supporting 32+ distinct visual modes.
- **Responsive Layout**: Fluid design adapting to all viewports (Mobile, Tablet, Desktop).

---

## 🛠️ Installation & Deployment

### Prerequisites
- Node.js (v18+ recommended)
- MongoDB instance (Local or Atlas Cluster)
- NPM or Yarn package manager

### 1. clone the repository
```bash
git clone https://github.com/ShivendraSingh/SynapseConnect.git
cd SynapseConnect
```

### 2. Backend Configuration
Navigate to the backend service and install dependencies:
```bash
cd backend
npm install
```
Create a `.env` file in the `backend` directory with the following variables:
```env
PORT=5001
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_strong_jwt_secret
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
NODE_ENV=development
```
Start the backend server:
```bash
npm run dev
```

### 3. Frontend Configuration
Open a new terminal, navigate to the frontend directory, and install dependencies:
```bash
cd frontend
npm install
```
Start the development server:
```bash
npm run dev
```

### 4. Build for Production
To generate optimized static assets for production deployment:
```bash
npm run build
```

---

## 👨‍💻 Author

**Shivendra Singh**  
*Full Stack Software Engineer*

---

Copyright © 2024 Shivendra Singh. All rights reserved.
