
# 💰 Expense Tracker – MERN Stack

A full-stack personal finance and collaborative expense management web application built using the MERN stack. Manage income, track expenses, monitor savings goals, visualize financial data, and manage shared expenses with real-time notifications.

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react)
![Node.js](https://img.shields.io/badge/Node.js-22-339933?logo=node.js)
![MongoDB](https://img.shields.io/badge/MongoDB-Database-47A248?logo=mongodb)
![Express](https://img.shields.io/badge/Express.js-4-000000?logo=express)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?logo=tailwindcss)
![Socket.IO](https://img.shields.io/badge/Socket.IO-4-010101?logo=socket.io)
![Redis](https://img.shields.io/badge/Redis-Cache-DC382D?logo=redis)
![License](https://img.shields.io/badge/License-ISC-blue)

---

## 📖 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Technology Stack](#-technology-stack)
- [System Architecture](#-system-architecture)
- [Project Structure](#-project-structure)
- [Installation](#-installation)
- [Environment Variables](#-environment-variables)
- [Running the Application](#-running-the-application)
- [API Documentation](#-api-documentation)
- [Testing](#-testing)
- [Deployment](#-deployment)
- [Security](#-security)
- [Contributing](#-contributing)
- [License](#-license)
- [Author](#-author)

---

## 📌 Overview

Expense Tracker is a modern financial management platform designed to help individuals manage their personal finances and collaborate with others to track shared expenses.

The application provides an interactive dashboard, secure authentication, transaction management, savings goals, shared expense management, settlement tracking, and real-time notifications.

It combines a responsive frontend with a RESTful backend architecture and MongoDB database.

---

## ✨ Features

### 🔐 Authentication and Authorization

- User registration and login
- JWT-based authentication
- Email verification
- Secure password hashing using bcrypt
- Protected API routes
- User profile management

### 📊 Financial Dashboard

- Income and expense overview
- Interactive financial charts
- Transaction summaries
- Financial activity visualization
- Savings goal tracking

### 💳 Transaction Management

- Add income and expenses
- Edit existing transactions
- Delete transactions
- View transaction history
- Manage personal financial records

### 🤝 Collaborative Expense Management

- Invite users to collaborate
- Accept or reject collaboration invitations
- Manage shared transactions
- View shared balance summaries
- Request expense settlements
- Accept or reject settlement requests
- Collaboration deletion approval workflow

Settlement functionality manages recorded shared balances and does not directly process bank payments.

### 🔔 Real-Time Notifications

- Real-time notifications using Socket.IO
- Collaboration invitation notifications
- Settlement notifications
- Mark notifications as read
- Delete individual or all notifications
- Background notification processing using BullMQ

### 🎨 User Interface

- Modern and responsive design
- Light and dark mode
- Mobile-friendly interface
- Interactive charts using Recharts
- Lucide React icons
- Reusable React components

### ⚡ Backend Performance

- Redis caching
- Background job processing
- RESTful API architecture
- Request validation
- Rate limiting
- Structured logging
- Application health monitoring
- Prometheus metrics
- Optional Sentry integration

---

## 🛠 Technology Stack

### Frontend

| Technology | Purpose |
|------------|---------|
| React.js | User interface |
| Vite | Development and build tool |
| Tailwind CSS | Styling |
| React Router | Client-side routing |
| Axios | API communication |
| Recharts | Financial data visualization |
| Lucide React | Icons |
| Socket.IO Client | Real-time communication |
| date-fns | Date formatting |

### Backend

| Technology | Purpose |
|------------|---------|
| Node.js | JavaScript runtime |
| Express.js | Backend framework |
| MongoDB | NoSQL database |
| Mongoose | Database object modeling |
| JWT | Authentication |
| bcryptjs | Password hashing |
| Socket.IO | Real-time notifications |
| Redis | Caching |
| BullMQ | Background job processing |
| Nodemailer | Email services |
| Zod | Request validation |
| Helmet | HTTP security headers |
| Pino | Structured logging |
| Prometheus | Application monitoring |
| Sentry | Error monitoring |

### Testing and Development

- Jest
- Supertest
- ESLint
- Nodemon
- Git and GitHub
- npm

---

## 🏗 System Architecture

```mermaid
flowchart TD
    A[User] --> B[React Frontend]
    B -->|REST API| C[Express Backend]
    C --> D[(MongoDB Database)]
    C --> E[(Redis Cache)]
    C -->|Socket.IO| B
    E --> F[BullMQ Worker]
    F --> G[Email Service]
    C --> G
```

---

## 📁 Project Structure

```text
expense-tracker-website/
│
├── backend/
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── helpers/
│   │   ├── metrics/
│   │   ├── middleware/
│   │   ├── models/
│   │   ├── queues/
│   │   ├── routes/
│   │   ├── schemas/
│   │   ├── services/
│   │   └── utils/
│   │
│   ├── scripts/
│   ├── tests/
│   ├── workers/
│   ├── server.js
│   └── package.json
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── context/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── styles/
│   │   ├── utils/
│   │   ├── App.jsx
│   │   └── main.jsx
│   │
│   ├── .env.example
│   ├── vite.config.js
│   └── package.json
│
├── .gitignore
└── README.md
```

---

## 🚀 Installation

### Prerequisites

Make sure the following software is installed:

- Node.js 22.12 or later
- npm
- Git
- MongoDB or MongoDB Atlas
- Redis (optional)
- SMTP account for email functionality

### Step 1: Clone the Repository

```bash
git clone <your-repository-url>
cd expense-tracker-website
```

### Step 2: Install Backend Dependencies

```bash
cd backend
npm install
```

### Step 3: Install Frontend Dependencies

```bash
cd ../frontend
npm install
```

---

## 🔑 Environment Variables

### Backend Configuration

Create a `.env` file inside the `backend` directory.

```env
PORT=5000
NODE_ENV=development

MONGO_URI=mongodb://127.0.0.1:27017/expense-tracker

JWT_SECRET=your_secure_jwt_secret

CLIENT_URL=http://localhost:5173
FRONTEND_URL=http://localhost:5173
BACKEND_URL=http://localhost:5000

SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_SECURE=false
SMTP_USER=your_smtp_username
SMTP_PASS=your_smtp_password
SMTP_FROM=your_email@example.com

# Optional Redis configuration
# REDIS_URL=redis://127.0.0.1:6379

# Optional error monitoring
# SENTRY_DSN=your_sentry_dsn

LOG_LEVEL=info
```

### Frontend Configuration

Create a `.env` file inside the `frontend` directory.

```env
VITE_API_URL=http://localhost:5000/api
```

> Never commit your actual `.env` files or confidential credentials to GitHub.

---

## ▶️ Running the Application

### Start the Backend

Open a terminal:

```bash
cd backend
npm start
```

For development mode:

```bash
npm run dev
```

### Start the Frontend

Open another terminal:

```bash
cd frontend
npm run dev
```

### Start the Notification Worker (Optional)

Configure Redis, MongoDB and SMTP before starting the worker.

```bash
cd backend
npm run worker
```

### Application URLs

| Service | URL |
|---------|-----|
| Frontend | http://localhost:5173 |
| Backend API | http://localhost:5000/api |
| Health Check | http://localhost:5000/health |
| Readiness Check | http://localhost:5000/ready |
| Metrics | http://localhost:5000/metrics |

---

## 📡 API Documentation

### Base URL

```text
http://localhost:5000/api
```

Protected endpoints require a JWT token.

```http
Authorization: Bearer <your-jwt-token>
```

### Authentication APIs

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/auth/register` | Register a new user |
| POST | `/auth/login` | Login user |
| GET | `/auth/verify-email` | Verify email address |
| GET | `/auth/verify-status` | Check verification status |
| POST | `/auth/auto-login` | Auto-login workflow |

### Transaction APIs

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/transactions` | Get all transactions |
| POST | `/transactions` | Create transaction |
| PUT | `/transactions/:id` | Update transaction |
| DELETE | `/transactions/:id` | Delete transaction |

### User APIs

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/users/profile` | Get user profile |
| PUT | `/users/profile` | Update user profile |
| GET | `/users/savings-goal` | Get savings goal |
| PUT | `/users/savings-goal` | Update savings goal |

### Collaboration APIs

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/collab/invite` | Invite user |
| POST | `/collab/:id/accept` | Accept invitation |
| POST | `/collab/:id/reject` | Reject invitation |
| GET | `/collab/my-groups` | Get collaborations |
| GET | `/collab/:id` | Get collaboration details |
| GET | `/collab/:id/transactions` | Get shared transactions |
| POST | `/collab/:id/transactions` | Add shared transaction |
| PUT | `/collab/:id/transactions/:transactionId` | Update shared transaction |
| DELETE | `/collab/:id/transactions/:transactionId` | Delete shared transaction |
| GET | `/collab/:id/balance-summary` | Get balance summary |

### Settlement APIs

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/collab/:id/settlement/pay` | Record settlement |
| POST | `/collab/:id/settlement/request` | Request settlement |
| POST | `/collab/:id/settlement/accept` | Accept settlement |
| POST | `/collab/:id/settlement/reject` | Reject settlement |

### Collaboration Deletion APIs

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/collab/:id/request-deletion` | Request deletion |
| POST | `/collab/:id/accept-deletion` | Approve deletion |
| POST | `/collab/:id/reject-deletion` | Reject deletion |

### Notification APIs

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/notifications` | Get notifications |
| PATCH | `/notifications/read-all` | Mark all as read |
| PATCH | `/notifications/:id/read` | Mark notification as read |
| DELETE | `/notifications/delete-all` | Delete all notifications |
| DELETE | `/notifications/:id` | Delete notification |
| POST | `/notifications/queue-test` | Test notification queue |

---

## 🧪 Testing

### Backend Testing

```bash
cd backend
npm test
```

The backend includes tests for:

- Authentication
- Request validation
- Redis caching
- Queue processing

Use a separate test database when running backend tests.

### Frontend Linting

```bash
cd frontend
npm run lint
```

### Production Build

```bash
cd frontend
npm run build
```

### Preview Production Build

```bash
npm run preview
```

---

## 🌐 Deployment

### Frontend Deployment

Recommended platforms:

- Vercel
- Netlify

Configuration:

| Setting | Value |
|---------|-------|
| Root Directory | `frontend` |
| Build Command | `npm run build` |
| Output Directory | `dist` |

Set the frontend environment variable:

```env
VITE_API_URL=https://your-backend-url/api
```

Configure SPA routing to redirect client-side routes to `index.html`.

### Backend Deployment

Recommended platforms:

- Render
- Railway

Configuration:

| Setting | Value |
|---------|-------|
| Root Directory | `backend` |
| Build Command | `npm ci` |
| Start Command | `npm start` |

Configure all required production environment variables and use a hosting service that supports persistent WebSocket connections.

### Database Deployment

MongoDB Atlas can be used as a cloud database.

### Redis Deployment

A compatible managed Redis service can be used for caching and background jobs.

When using BullMQ, deploy the notification worker separately.

---

## 🔒 Security

The application includes several security mechanisms:

- JWT authentication
- Password hashing
- Helmet security headers
- CORS configuration
- API rate limiting
- Request validation
- Protected routes
- Email verification

### Recommended `.gitignore`

```gitignore
# Dependencies
node_modules/

# Environment variables
.env
.env.*
!.env.example

# Production build
dist/
build/

# Logs
*.log

# Editor files
.vscode/
.idea/

# Operating system files
.DS_Store
Thumbs.db
```

If the backend environment file is already tracked, remove it from the Git index:

```bash
git rm --cached backend/.env
```

Rotate any credentials previously exposed in Git history.

For production, use HTTPS, strong JWT secrets, restricted CORS origins and protected monitoring endpoints. Review the notification queue test endpoint before public deployment.

---

## 🔮 Future Enhancements

Potential improvements for future versions:

- Export transactions to PDF and Excel
- AI-powered financial insights
- Monthly budget planning
- Recurring expense management
- Multi-currency support
- Advanced financial reports
- Receipt scanning
- Two-factor authentication
- Progressive Web App support
- Mobile application integration

---

## 🤝 Contributing

Contributions, suggestions and improvements are welcome.

1. Fork the repository.
2. Create a new feature branch.

```bash
git checkout -b feature/new-feature
```

3. Commit your changes.

```bash
git commit -m "Add new feature"
```

4. Push your changes.

```bash
git push origin feature/new-feature
```

5. Open a pull request.

---

## 📄 License

The existing project specifies the ISC License.

Add the corresponding LICENSE file to the repository to provide the complete license terms.

---

## 👨‍💻 Author

**Rohil Lad**

Full-Stack Development | MERN Stack | Web Development

---

## 🙏 Acknowledgements

- React.js
- Node.js
- Express.js
- MongoDB
- Tailwind CSS
- Socket.IO
- Redis
- Recharts
- Lucide React
- Open-source developer community

---

## ⭐ Support

If you find this project useful, please consider giving this repository a star.

Your support and contributions are appreciated!

---

**Built with ❤️ using the MERN Stack by Rohil Lad.**
