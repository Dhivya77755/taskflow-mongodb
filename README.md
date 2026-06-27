# 🚀 TaskFlow MongoDB API

A RESTful API built using **Node.js**, **Express.js**, **MongoDB Atlas**, and **Mongoose** for managing tasks. This project was developed as **Task 4** of the **Full Stack Web Development Internship** at **Soft Nexis Technology**.

---

# 📌 Features

* Create a Task
* View All Tasks
* View a Task by ID
* Update a Task
* Delete a Task
* MongoDB Atlas Database
* Mongoose ODM
* Express.js REST API
* Input Validation Middleware
* JSON Request & Response

---

# 🛠 Technologies Used

* Node.js
* Express.js
* MongoDB Atlas
* Mongoose
* JavaScript (ES6)
* Dotenv
* Helmet
* Morgan
* CORS

---

# 📂 Project Structure

```text
taskflow-mongodb/
│
├── src/
│   ├── controllers/
│   │      taskController.js
│   ├── db/
│   │      connect.js
│   ├── middleware/
│   │      security.js
│   ├── models/
│   │      Task.js
│   └── routes/
│          taskRoutes.js
│
├── .env
├── .gitignore
├── package.json
├── package-lock.json
├── README.md
└── server.js
```

---

# ⚙ Installation

Clone the repository

```bash
git clone https://github.com/Dhivya77755/taskflow-mongodb.git
```

Move to the project folder

```bash
cd taskflow-mongodb
```

Install dependencies

```bash
npm install
```

Create a `.env` file

```env
PORT=5000

MONGO_URI=YOUR_MONGODB_CONNECTION_STRING
```

Start the server

```bash
npm start
```

---

# 🌐 Server

```text
http://localhost:5000
```

---

# 📡 API Endpoints

### Home

```http
GET /
```

### Get All Tasks

```http
GET /api/tasks
```

### Get Task by ID

```http
GET /api/tasks/:id
```

### Create Task

```http
POST /api/tasks
```

Example Request

```json
{
  "title": "Complete MongoDB Task",
  "completed": false
}
```

### Update Task

```http
PUT /api/tasks/:id
```

Example Request

```json
{
  "title": "Updated Task",
  "completed": true
}
```

### Delete Task

```http
DELETE /api/tasks/:id
```

---

# ✅ Sample Response

```json
[
  {
    "_id": "6652f9a7d8d1d3d4f1a12345",
    "title": "Complete MongoDB Task",
    "completed": false,
    "createdAt": "2026-06-26T10:30:00.000Z",
    "updatedAt": "2026-06-26T10:30:00.000Z"
  }
]
```

---

# 👩‍💻 Author

**Dhivya**

MCA Student

Full Stack Web Development Intern

Soft Nexis Technology

---

# 📄 License

This project is developed for educational and internship purposes.
