# Task Manager - Full Stack MERN Application

A complete task management application built with the MERN stack (MongoDB, Express, React, Node.js) featuring user authentication, CRUD operations, and task filtering.

## 🚀 Features

- **User Authentication**
  - User registration with validation
  - Login with JWT token-based authentication
  - Protected routes

- **Task Management**
  - ✅ Create new tasks
  - ✏️ Edit existing tasks
  - 🗑️ Delete tasks
  - ✔️ Mark tasks as completed/pending
  - 🔍 Filter tasks (All, Pending, Completed)

- **Modern UI**
  - Responsive design with Tailwind CSS
  - Clean and intuitive interface
  - Real-time updates
  - Beautiful animations and transitions

## 📋 Prerequisites

Before you begin, ensure you have the following installed:
- Node.js (v14 or higher)
- MongoDB (running locally or MongoDB Atlas account)
- npm or yarn package manager

## 🛠️ Installation & Setup

### 1. Clone or Download the Project

```bash
cd task-manager-app
```

### 2. Backend Setup

```bash
# Navigate to backend directory
cd backend

# Install dependencies
npm install

# Create .env file
cp .env.example .env

# Edit .env file with your configurations
# PORT=5000
# MONGODB_URI=mongodb://localhost:27017/taskmanager
# JWT_SECRET=your_super_secret_jwt_key_change_this_in_production
# NODE_ENV=development
```

**Important:** Make sure MongoDB is running on your system:
```bash
# Start MongoDB (if installed locally)
mongod

# Or use MongoDB Atlas (cloud) - update MONGODB_URI in .env
```

### 3. Frontend Setup

```bash
# Navigate to frontend directory (from root)
cd ../frontend

# Install dependencies
npm install
```

## 🏃‍♂️ Running the Application

### Start Backend Server

```bash
# From backend directory
cd backend
npm run dev

# Server will run on http://localhost:5000
```

### Start Frontend Development Server

```bash
# From frontend directory (in a new terminal)
cd frontend
npm run dev

# Application will run on http://localhost:3000
```

## 📁 Project Structure

```
task-manager-app/
├── backend/
│   ├── config/
│   │   └── db.js                 # Database connection
│   ├── controllers/
│   │   ├── authController.js     # Authentication logic
│   │   └── taskController.js     # Task CRUD logic
│   ├── middleware/
│   │   └── auth.js               # JWT authentication middleware
│   ├── models/
│   │   ├── User.js               # User schema
│   │   └── Task.js               # Task schema
│   ├── routes/
│   │   ├── authRoutes.js         # Auth routes
│   │   └── taskRoutes.js         # Task routes
│   ├── .env.example              # Environment variables template
│   ├── server.js                 # Main server file
│   └── package.json
│
└── frontend/
    ├── src/
    │   ├── components/
    │   │   ├── PrivateRoute.jsx  # Protected route component
    │   │   ├── TaskForm.jsx      # Task creation/edit form
    │   │   ├── TaskItem.jsx      # Individual task card
    │   │   └── TaskList.jsx      # Task list container
    │   ├── context/
    │   │   └── AuthContext.jsx   # Authentication context
    │   ├── pages/
    │   │   ├── Login.jsx         # Login page
    │   │   ├── Register.jsx      # Registration page
    │   │   └── Dashboard.jsx     # Main dashboard
    │   ├── App.jsx               # Main app component
    │   ├── main.jsx              # Entry point
    │   └── index.css             # Global styles
    ├── index.html
    ├── vite.config.js
    ├── tailwind.config.js
    └── package.json
```

## 🔌 API Endpoints

### Authentication Routes

```
POST   /api/auth/register    # Register new user
POST   /api/auth/login       # Login user
GET    /api/auth/me          # Get current user (protected)
```

### Task Routes (All Protected)

```
GET    /api/tasks            # Get all tasks (supports ?filter=completed|pending)
POST   /api/tasks            # Create new task
GET    /api/tasks/:id        # Get single task
PUT    /api/tasks/:id        # Update task
DELETE /api/tasks/:id        # Delete task
```

## 💡 Usage Guide

### 1. Register a New Account
- Navigate to http://localhost:3000/register
- Enter your name, email, and password (min 6 characters)
- Click "Sign up"

### 2. Login
- Go to http://localhost:3000/login
- Enter your credentials
- Click "Sign in"

### 3. Managing Tasks

**Create a Task:**
- Click the "Add Task" button
- Enter task title (required)
- Optionally add a description
- Click "Add Task"

**Edit a Task:**
- Click the edit icon (pencil) on any task
- Modify the title or description
- Click "Update Task"

**Complete a Task:**
- Click the checkbox next to the task
- Task will be marked as completed with a strikethrough

**Delete a Task:**
- Click the delete icon (trash) on any task
- Confirm deletion

**Filter Tasks:**
- Click "All Tasks" to see everything
- Click "Pending" to see incomplete tasks
- Click "Completed" to see finished tasks

## 🔒 Security Features

- Passwords are hashed using bcrypt
- JWT tokens for authentication
- Protected API routes
- Input validation
- MongoDB injection prevention

## 🎨 Technologies Used

### Backend
- Node.js
- Express.js
- MongoDB with Mongoose
- JWT for authentication
- bcryptjs for password hashing

### Frontend
- React 18
- Vite (build tool)
- React Router DOM (routing)
- Axios (HTTP requests)
- Tailwind CSS (styling)

## 🐛 Troubleshooting

**MongoDB Connection Error:**
```
Make sure MongoDB is running:
- Local: Run `mongod` in terminal
- Atlas: Check your connection string in .env
```

**Port Already in Use:**
```
Backend: Change PORT in .env file
Frontend: Change port in vite.config.js
```

**CORS Issues:**
```
Backend already configured with CORS
Ensure frontend proxy is set correctly in vite.config.js
```

## 📝 Learning Points

This project covers:
- ✅ RESTful API design
- ✅ JWT authentication
- ✅ React hooks (useState, useEffect, useContext)
- ✅ React Context API for state management
- ✅ React Router for navigation
- ✅ MongoDB schema design
- ✅ Express middleware
- ✅ Async/await patterns
- ✅ Error handling
- ✅ Form validation
- ✅ Responsive design with Tailwind CSS

## 🚀 Future Enhancements

Ideas to extend this project:
- Add due dates for tasks
- Task categories/tags
- Task priority levels
- Search functionality
- User profile settings
- Email notifications
- Task sharing between users
- Dark mode
- Drag and drop reordering

## 📄 License

This project is open source and available for learning purposes.

