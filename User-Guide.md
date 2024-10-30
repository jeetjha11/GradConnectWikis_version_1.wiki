# User Guide for Student-Recruiter(GradConnect) Connection Platform

## Project Overview

This guide will help you set up and run the  Student-Recruiter Connection Platform, a MERN stack application with a Node.js backend and React frontend.

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Environment Variables Setup](#environment-variables-setup)
3. [Installation](#installation)
4. [Running the Project](#running-the-project)
5. [Project Structure](#project-structure)
6. [Available Commands](#available-commands)
7. [Troubleshooting](#troubleshooting)

---

### 1. Prerequisites

Ensure the following software is installed on your machine:

- **Node.js** (v14.x or later)
- **npm** (v6.x or later) or **Yarn** (v1.x or later)
- **MongoDB** (installed locally or using a cloud provider like MongoDB Atlas)

### 2. Environment Variables Setup

Create a `.env` file in the root directories of both the backend and frontend, and add the necessary environment variables.

#### Backend (.env)

```plaintext
PORT=5000  //changable 
MONGO_URI=your_mongo_db_connection_string
JWT_SECRET=your_jwt_secret_key
NODE_ENV=development```

####  Frontend (.env)
- REACT_APP_BACKEND_URL=http://localhost:5000
- REACT_APP_API_KEY=your_frontend_specific_api_key_if_any

### 3.Installation

- git clone https://github.com/your-repo/byteXL-platform.git
- cd  byteXL-platform

- cd backend
- npm install

- cd ../frontend
- npm install


- npm start


- npm start



```- GradConnect-platform/
```│
```├── backend/            # Node.js and Express backend
```│   ├── config/         # Configuration files (e.g., database, JWT)
```│   ├── controllers/    # Controller logic for handling routes
```│   ├── models/         # Mongoose models for MongoDB collections
```│   ├── routes/         # API routes
```│   └── server.js       # Entry point for the backend server
```│
```└── frontend/           # React frontend
```    ├── src/
```    │   ├── src/        # Reusable components
```    │   ├── pages/      # Pages for different views
```    │   ├── utils/      # Utility functions
```    │   └── App.js      # Main app component
```    └── public/         # Public assets and files





