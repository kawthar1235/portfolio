# Portfolio Project

A full-stack personal portfolio with React frontend and Node.js/Express backend.

## Tech Stack

**Frontend:** React, Vite, React Router, Axios  
**Backend:** Node.js, Express, MongoDB (Mongoose)  
**Auth:** JWT  
**Email:** Nodemailer  

## Getting Started

### 1. Clone & install

```bash
# Install frontend deps
cd client && npm install

# Install backend deps
cd ../server && npm install
```

### 2. Environment variables

**client/.env**
```
VITE_API_URL=http://localhost:5000/api
```

**server/.env**
```
PORT=5000
MONGO_URI=mongodb://localhost:27017/portfolio
JWT_SECRET=your_jwt_secret_here
EMAIL_USER=your@email.com
EMAIL_PASS=your_email_password
EMAIL_TO=your@email.com
```

### 3. Run

```bash
# Terminal 1 — backend
cd server && npm run dev

# Terminal 2 — frontend
cd client && npm run dev
```

Frontend runs on http://localhost:5173  
Backend runs on http://localhost:5000

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/projects | Get all projects |
| GET | /api/projects/:id | Get single project |
| POST | /api/projects | Create project (admin) |
| PUT | /api/projects/:id | Update project (admin) |
| DELETE | /api/projects/:id | Delete project (admin) |
| POST | /api/contact | Send contact message |
| POST | /api/admin/login | Admin login |
| GET | /api/admin/messages | Get all messages (admin) |
