# Project Management API

A secure REST API built with Node.js, Express, and MongoDB that supports multi-tenant project management with JWT authentication.

---

## What This App Does

- Users can register and login under a company (tenant)
- Each user can create, view, update, and delete their own projects
- Users can only modify projects they own
- All routes are protected with JWT tokens

---

## Tech Stack

- **Node.js** — runtime
- **Express** — web framework
- **MongoDB + Mongoose** — database
- **JWT** — authentication
- **bcryptjs** — password hashing
- **express-validator** — input validation

---

## How to Run Locally

### Step 1 — Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/project-management-api.git
cd project-management-api
```

### Step 2 — Install dependencies
```bash
npm install
```

### Step 3 — Create a .env file in the root folder
```env
PORT=5000
JWT_SECRET=supersecretjwtkey123456789
MONGO_URI=your_mongodb_connection_string_here
```

### Step 4 — Run the server
```bash
npm run dev
```

Server will start at `http://localhost:5000`

---

## API Endpoints

### Auth Routes

| Method | Endpoint | Description |
|--------|------------------|----------------------|
| POST | /api/auth/register | Register a new user |
| POST | /api/auth/login | Login and get token |

### Project Routes (All require Authorization header)

| Method | Endpoint | Description |
|--------|--------------------------|--------------------------|
| POST | /api/projects | Create a new project |
| GET | /api/projects | Get all projects |
| GET | /api/projects/:id | Get a single project |
| PUT | /api/projects/:id | Update your project |
| DELETE | /api/projects/:id | Delete your project |

---

## How to Use the API

### 1. Register a user
```json
POST /api/auth/register
{
  "name": "Ashish Kumar",
  "email": "ashish@gmail.com",
  "password": "123456",
  "tenantId": "company-abc"
}
```

### 2. Login and copy the token
```json
POST /api/auth/login
{
  "email": "ashish@gmail.com",
  "password": "123456"
}
```

### 3. Use token in all project requests

Add this to your request headers:
```
Authorization: Bearer YOUR_TOKEN_HERE
```

### 4. Create a project
```json
POST /api/projects
{
  "title": "My Project",
  "description": "Project description",
  "status": "pending"
}
```

Status options: `pending` `in-progress` `completed`

---

## Security Features

- Passwords are hashed using bcryptjs
- JWT tokens expire after 7 days
- Users can only update or delete their own projects
- Input validation rejects malformed requests
- Multi-tenant isolation — users only see projects from their company

---

## Author

Built by Ashish Kumar
