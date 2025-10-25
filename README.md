
# 📝 Notes App (MERN + TypeScript)

A modern fullstack **Notes App** built using the **MERN (MongoDB, Express, React, Node.js)** stack with **TypeScript**, featuring secure **JWT-based authentication** and a sleek, minimal **UI** powered by modern React libraries.

---

## 🚀 Features

- 🔐 **JWT Authentication** (Register, Login, Logout)
- 🧠 **Create, Read, Update, Delete** notes
- 🧭 **Protected Routes** for authenticated users
- 💾 **MongoDB + Mongoose** backend with TypeScript models
- ⚡ **Express REST API** with modular route and controller structure
- 🪶 **React + Vite/CRA + TypeScript** frontend
- 🎨 **Modern UI** using Shadcn UI / Tailwind CSS
- 📱 **Responsive design** (mobile + desktop)
- 🧩 **Reusable components** and clean folder structure
- 🌐 Optional: Dark mode toggle or search/filter for notes

---

## 🏗️ Tech Stack

### Frontend
- React + TypeScript  
- Tailwind CSS / Shadcn UI  
- Axios for API calls  
- React Router DOM for navigation  

### Backend
- Node.js + Express + TypeScript  
- MongoDB + Mongoose  
- JSON Web Tokens (JWT) for authentication  
- bcrypt for password hashing  
- dotenv for environment configuration  

---

## 📂 Folder Structure

```
notes-app/
│
├── client/                 # React frontend
│   ├── src/
│   │   ├── components/     # UI components
│   │   ├── pages/          # Pages (Login, Register, Dashboard)
│   │   ├── context/        # Auth context
│   │   ├── services/       # Axios API services
│   │   └── types/          # TypeScript interfaces
│
├── server/                 # Express backend
│   ├── src/
│   │   ├── models/         # Mongoose models
│   │   ├── routes/         # API routes
│   │   ├── controllers/    # Business logic
│   │   ├── middleware/     # Auth middleware
│   │   ├── utils/          # Helper functions
│   │   └── index.ts        # Entry point
│
└── README.md
```


## ⚙️ Installation

### 1. Clone the repository
```bash
git clone https://github.com/yourusername/notes-app.git
cd notes-app
````

### 2. Install dependencies

```bash
# Backend
cd server
npm install

# Frontend
cd ../client
npm install
```

### 3. Set up environment variables

Create a `.env` file in `/server`:

```
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
```

### 4. Run the app

```bash
# In one terminal (backend)
cd server
npm run dev

# In another terminal (frontend)
cd client
npm run dev
```

**App runs at:**

* Frontend → `http://localhost:5173`
* Backend → `http://localhost:5000`

---

## 🔑 API Endpoints

| Method | Endpoint             | Description         | Auth Required |
| ------ | -------------------- | ------------------- | ------------- |
| POST   | `/api/auth/register` | Register new user   | No            |
| POST   | `/api/auth/login`    | Login and get token | No            |
| GET    | `/api/notes`         | Get all notes       | Yes           |
| POST   | `/api/notes`         | Create new note     | Yes           |
| PUT    | `/api/notes/:id`     | Update note by ID   | Yes           |
| DELETE | `/api/notes/:id`     | Delete note by ID   | Yes           |

---

## 🧠 Future Enhancements

* 🌈 Rich text editor for notes
* 🕵️‍♂️ Search and filtering
* ☁️ Cloud storage or image attachments
* 🌓 Dark mode toggle
* 🧭 Pagination and infinite scroll

---

## 📸 Screenshots


---

## 🧑‍💻 Author

Shivan Kedar (https://github.com/imshivamk)
Fullstack Developer | MERN + TypeScript Enthusiast

