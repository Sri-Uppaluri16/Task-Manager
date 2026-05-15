# 🗂️ Loop — Task Manager App

Loop is a modern task management application that lets users create, track, and organize tasks with a clean UI and real-time feel. It supports authentication, task CRUD operations, filtering, and multiple views (Board + List).

---

## ✨ Features

### 🔐 Authentication

* Simple login system using demo users:

  * `alex@loop.dev` / `password`
  * `casey@loop.dev` / `password`
* Session persistence using `localStorage`
* Stay logged in even after refreshing

---

### 📝 Task Management (CRUD)

* ➕ Create tasks with:

  * Title
  * Description
  * Priority
  * Status
  * Due date
  * Assignee
  * Tags (multi-select)
* ✏️ Edit tasks anytime
* ❌ Delete tasks with confirmation + toast feedback

---

### 📊 Task Organization

* Move tasks between statuses:

  * To Do → In Progress → Done
* Live status updates
* Completed tasks appear with visual strike-through

---

### 📋 Views

* 🧩 **Kanban Board View** (3 columns)
* 📃 **List View** (flat layout)
* Switch between views instantly

---

### 🔍 Smart Filtering

* Search tasks by title
* Filter by:

  * Status
  * Priority
* Combined filters work in real-time

---

### 📈 Dashboard Stats

* Total task count
* Completed tasks count
* Live progress bar showing completion %

---

### 🟢 Live Indicator

* Green pulse indicator shows real-time updates
* Uses `localStorage polling` every 3 seconds
* (In production → replace with WebSockets or Supabase Realtime)

---

## 🧠 Architecture Notes (Production Ready Design)

If this were a full-stack application:

### Backend

* Node.js / Express OR Next.js API routes
* JWT-based authentication system

### Database

* PostgreSQL
* Tables:

  * users
  * tasks
  * tags

### Real-Time Updates

* Socket.io OR Supabase Realtime

### Authentication Security

* bcrypt password hashing
* httpOnly cookies
* refresh token rotation

---

## 📁 Project Structure (Conceptual)

```
components/
  TaskBoard
  TaskCard
  TaskForm
  FilterBar
  StatsBar

pages/
  Dashboard
  Login

services/
  authService
  taskService
```

---

## 🚀 Getting Started

```bash
git clone https://github.com/Sri-Uppaluri16/Task-Manager.git
cd Task-Manager
```

Then open `loop_task_manager.html` in your browser or use Live Server in VS Code.

---

## 💡 Future Improvements

* Backend integration (Node / Firebase)
* Drag & drop Kanban support
* Team collaboration
* Notifications system
* Cloud sync

---

## 📌 License

This project is open-source and free to use for learning and development.

---


