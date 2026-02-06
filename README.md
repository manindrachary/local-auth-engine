# Local Auth Engine 

A simple React application that demonstrates **role-based authentication and authorization** using Context API.

##  Features

- User login with roles:
  - **Admin** – Full access
  - **Editor** – Edit + View access
  - **Viewer** – View-only access
- Role-based UI rendering
- Protected routes
- Centralized user state using React Context
- Clean and beginner-friendly structure

---

##  Roles & Permissions

| Role   | Admin Settings | Edit Content | View Content |
|--------|----------------|--------------|--------------|
| Admin  | ✅ Allowed     | ✅ Allowed   | ✅ Allowed   |
| Editor | ❌ Not Allowed | ✅ Allowed   | ✅ Allowed   |
| Viewer | ❌ Not Allowed | ❌ Not Allowed | ✅ Allowed |

---

##  Project Structure

local-auth-engine/
│
├── src/
│ ├── components/
│ │ ├── Login.jsx
│ │ ├── Dashboard.jsx
│ │ ├── ProtectedRoute.jsx
│ │ ├── ResourceList.jsx
│ │ └── ResourceItem.jsx
│ │
│ ├── context/
│ │ └── UserContext.jsx
│ │
│ ├── data/
│ │ └── resources.js
│ │
│ ├── App.js
│ └── index.js
│
├── public/
├── package.json
└── README.md

## Setup

1.  Install dependencies

    
    npm install react-router-dom

2. Run server

    npm run dev

Server will start at:

    http://localhost:3001

