# Chatify - Tech Stack Documentation

## 📋 Project Overview

Chatify is a real-time chat application built with modern web technologies. It features user authentication, real-time messaging, profile picture uploads, and a responsive UI.

## 🏗️ Architecture

- **Frontend**: Single-page application (SPA) built with React
- **Backend**: RESTful API server with real-time capabilities
- **Database**: NoSQL document database for flexible data storage
- **Real-time Communication**: WebSocket-based messaging
- **Deployment**: Local development with potential for cloud deployment

## 🛠️ Technology Stack

### Frontend (React + Vite)

| Technology | Version | Purpose |
|------------|---------|---------|
| **React** | 18.x | UI library for building interactive interfaces |
| **Vite** | 7.1.4 | Fast build tool and development server |
| **Tailwind CSS** | Latest | Utility-first CSS framework |
| **DaisyUI** | 4.12.24 | Component library built on Tailwind CSS |
| **Zustand** | Latest | Lightweight state management |
| **Axios** | Latest | HTTP client for API requests |
| **Socket.io-client** | Latest | Real-time bidirectional communication |
| **React Hot Toast** | Latest | Toast notifications |
| **React Router** | Latest | Client-side routing (if used) |

### Backend (Node.js + Express)

| Technology | Version | Purpose |
|------------|---------|---------|
| **Node.js** | 18.x+ | JavaScript runtime environment |
| **Express.js** | 4.x | Web application framework |
| **MongoDB** | Atlas | NoSQL database |
| **Mongoose** | Latest | ODM for MongoDB |
| **Socket.io** | Latest | Real-time bidirectional communication |
| **JWT (jsonwebtoken)** | Latest | Token-based authentication |
| **bcryptjs** | Latest | Password hashing |
| **Cloudinary** | Latest | Image hosting and manipulation |
| **Resend** | Latest | Email service for notifications |
| **Arcjet** | Latest | DDoS protection and rate limiting |
| **Nodemon** | 3.1.10 | Auto-restart during development |

### Development & Build Tools

| Technology | Purpose |
|------------|---------|
| **ESLint** | Code linting and formatting |
| **PostCSS** | CSS processing |
| **Autoprefixer** | CSS vendor prefixing |
| **dotenv** | Environment variable management |
| **Git** | Version control |

## 📁 Project Structure

```
chatify/
├── frontend/
│   ├── public/
│   │   ├── sounds/
│   │   └── vite.svg
│   ├── src/
│   │   ├── components/
│   │   │   ├── ActiveTabSwitch.jsx
│   │   │   ├── BorderAnimatedContainer.jsx
│   │   │   ├── ChatContainer.jsx
│   │   │   ├── ChatHeader.jsx
│   │   │   ├── ChatsList.jsx
│   │   │   ├── ContactList.jsx
│   │   │   ├── MessageInput.jsx
│   │   │   ├── MessagesLoadingSkeleton.jsx
│   │   │   ├── NoChatHistoryPlaceholder.jsx
│   │   │   ├── NoChatsFound.jsx
│   │   │   ├── NoConversationPlaceholder.jsx
│   │   │   ├── PageLoader.jsx
│   │   │   ├── ProfileHeader.jsx
│   │   │   ├── UsersLoadingSkeleton.jsx
│   │   │   └── ...
│   │   ├── hooks/
│   │   │   └── useKeyboardSound.js
│   │   ├── lib/
│   │   │   └── axios.js
│   │   ├── pages/
│   │   │   ├── ChatPage.jsx
│   │   │   ├── LoginPage.jsx
│   │   │   └── SignUpPage.jsx
│   │   ├── store/
│   │   │   ├── useAuthStore.js
│   │   │   └── useChatStore.js
│   │   ├── App.jsx
│   │   ├── index.css
│   │   └── main.jsx
│   ├── package.json
│   ├── vite.config.js
│   ├── tailwind.config.js
│   ├── postcss.config.js
│   └── eslint.config.js
├── backend/
│   ├── src/
│   │   ├── controllers/
│   │   │   ├── auth.controller.js
│   │   │   └── message.controller.js
│   │   ├── emails/
│   │   │   ├── emailHandlers.js
│   │   │   └── emailTemplates.js
│   │   ├── lib/
│   │   │   ├── arcjet.js
│   │   │   ├── cloudinary.js
│   │   │   ├── db.js
│   │   │   ├── env.js
│   │   │   ├── resend.js
│   │   │   ├── socket.js
│   │   │   └── utils.js
│   │   ├── middleware/
│   │   │   ├── arcjet.middleware.js
│   │   │   ├── auth.middleware.js
│   │   │   └── socket.auth.middleware.js
│   │   ├── models/
│   │   │   ├── Message.js
│   │   │   └── User.js
│   │   ├── routes/
│   │   │   ├── auth.route.js
│   │   │   └── message.route.js
│   │   └── server.js
│   ├── package.json
│   └── .env
├── README.MD
└── package.json
```

## 🔧 Key Features & Technologies

### Authentication & Security
- **JWT Tokens**: Secure user sessions
- **bcrypt**: Password hashing
- **Arcjet**: Rate limiting and DDoS protection
- **Protected Routes**: Middleware-based authentication

### Real-time Communication
- **Socket.io**: Bidirectional real-time messaging
- **WebSocket Protocol**: Low-latency communication
- **Room-based Messaging**: Private conversations

### File Upload & Media
- **Cloudinary**: Image hosting and optimization
- **Base64 Upload**: Client-side image processing
- **Profile Pictures**: User avatar management

### UI/UX
- **Responsive Design**: Mobile-first approach
- **Dark Theme**: Modern UI with DaisyUI components
- **Loading States**: Skeleton loaders and spinners
- **Toast Notifications**: User feedback system

### Database Design
- **User Model**: Authentication and profile data
- **Message Model**: Chat history and media
- **Indexes**: Optimized queries for performance

## 🚀 Getting Started

### Prerequisites
- Node.js 18.x+
- MongoDB Atlas account
- Cloudinary account (for image uploads)
- Resend account (for emails)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/verma-shyam/chat-app.git
   cd chatify
   ```

2. **Install dependencies**
   ```bash
   # Frontend
   cd frontend
   npm install

   # Backend
   cd ../backend
   npm install
   ```

3. **Environment Setup**
   - Copy `backend/.env.example` to `backend/.env`
   - Fill in your API keys and configuration

4. **Start Development Servers**
   ```bash
   # Terminal 1: Backend
   cd backend
   npm run dev

   # Terminal 2: Frontend
   cd frontend
   npm run dev
   ```

5. **Access the Application**
   - Frontend: http://localhost:5173
   - Backend API: http://localhost:3000

## 📦 Dependencies

### Frontend Dependencies
```json
{
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "zustand": "^4.4.7",
    "axios": "^1.6.2",
    "socket.io-client": "^4.7.4",
    "react-hot-toast": "^2.4.1"
  },
  "devDependencies": {
    "@vitejs/plugin-react": "^4.2.1",
    "vite": "^7.1.4",
    "tailwindcss": "^3.4.1",
    "daisyui": "^4.12.24",
    "eslint": "^8.57.0"
  }
}
```

### Backend Dependencies
```json
{
  "dependencies": {
    "express": "^4.18.2",
    "mongoose": "^8.0.3",
    "socket.io": "^4.7.4",
    "jsonwebtoken": "^9.0.2",
    "bcryptjs": "^2.4.3",
    "cloudinary": "^1.41.0",
    "resend": "^3.2.0",
    "@arcjet/node": "^1.0.0-alpha.20",
    "dotenv": "^16.3.1",
    "cookie-parser": "^1.4.6",
    "cors": "^2.8.5"
  },
  "devDependencies": {
    "nodemon": "^3.1.10"
  }
}
```

## 🔐 Environment Variables

### Required Variables
```env
PORT=3000
MONGO_URI=mongodb+srv://...
NODE_ENV=development
JWT_SECRET=your_jwt_secret
CLIENT_URL=http://localhost:5173
```

### Optional Variables (for full functionality)
```env
RESEND_API_KEY=your_resend_key
EMAIL_FROM=your_email@example.com
EMAIL_FROM_NAME=Chatify
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
ARCJET_KEY=your_arcjet_key
```

## 🌐 API Endpoints

### Authentication
- `POST /api/auth/signup` - User registration
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - User logout
- `PUT /api/auth/update-profile` - Update profile picture

### Messages
- `GET /api/messages/contacts` - Get all users
- `GET /api/messages/chats` - Get chat partners
- `GET /api/messages/:id` - Get messages with user
- `POST /api/messages/send/:id` - Send message

## 🔄 Development Workflow

1. **Frontend Development**
   - Hot reload with Vite
   - ESLint for code quality
   - Tailwind for styling

2. **Backend Development**
   - Nodemon for auto-restart
   - MongoDB Atlas for data
   - Socket.io for real-time features

3. **Version Control**
   - Git for source control
   - Feature branches
   - Pull requests for code review

## 🚀 Deployment

### Frontend Deployment
- Build with `npm run build`
- Deploy to Vercel, Netlify, or similar
- Static hosting with CDN

### Backend Deployment
- Deploy to Heroku, Railway, or VPS
- Environment variables configuration
- MongoDB Atlas connection
- Reverse proxy setup

## 📈 Performance Optimizations

- **Lazy Loading**: Components loaded on demand
- **Image Optimization**: Cloudinary transformations
- **Database Indexing**: Optimized queries
- **Caching**: Client-side state management
- **Code Splitting**: Vite's automatic chunking

## 🐛 Troubleshooting

### Common Issues
- **MongoDB Connection**: Check `MONGO_URI` in `.env`
- **Port Conflicts**: Ensure ports 3000 and 5173 are free
- **API Keys**: Verify all required keys are set
- **CORS Issues**: Check `CLIENT_URL` configuration

### Debug Mode
- Frontend: Browser dev tools
- Backend: Console logs with `NODE_ENV=development`

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

**Last Updated**: April 1, 2026
**Version**: 1.0.0
**Author**: Chatify Team