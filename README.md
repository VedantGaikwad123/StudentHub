# 🎓 StudentHub

A full-stack **Student Management System** built with **FastAPI** (Python) and a modern dark-themed HTML/CSS/JS frontend. Manage student records with full CRUD support — all backed by a **PostgreSQL** database.

---

## ✨ Features

- 📋 **View all students** in a searchable, sortable table
- ➕ **Add** new student records (Name, Age, Domain/Course)
- ✏️ **Edit** existing student records (full PUT update)
- 🩹 **Partial update** any field independently (PATCH)
- 🗑️ **Delete** records with a confirmation modal
- 📊 **Live stats** — Total students, Average age, Unique domains
- 🔴🟢 **API status indicator** in the header
- ⚡ Skeleton loading states & toast notifications
- 🌙 Premium dark UI with glassmorphism & micro-animations

---

## 🛠️ Tech Stack

| Layer      | Technology                        |
|------------|-----------------------------------|
| Backend    | Python · FastAPI · Uvicorn        |
| Database   | PostgreSQL · psycopg2             |
| Frontend   | Vanilla HTML · CSS · JavaScript   |
| Fonts      | Google Fonts — Inter              |

---

## 📁 Project Structure

```
StudentHub/
├── main.py          # FastAPI backend — all API routes
├── index.html       # Frontend dashboard (single-page)
├── requirement.txt  # Python dependencies
├── .gitignore       # Git ignore rules
└── README.md        # You are here
```

---

## 🚀 Getting Started

### Prerequisites

- Python 3.9+
- PostgreSQL running locally (default port `5432`)
- A database named `postgres` with a table `students`

### 1. Clone the repository

```bash
git clone https://github.com/VedantGaikwad123/StudentHub.git
cd StudentHub
```

### 2. Create & activate a virtual environment

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirement.txt
```

> You may also need `psycopg2`: `pip install psycopg2-binary`

### 4. Set up the PostgreSQL database

Connect to PostgreSQL and run:

```sql
CREATE TABLE IF NOT EXISTS students (
    id     SERIAL PRIMARY KEY,
    name   VARCHAR(100) NOT NULL,
    age    INTEGER      NOT NULL,
    course VARCHAR(100) NOT NULL
);
```

> **Note:** Update the database credentials in `main.py` (host, port, database, user, password) to match your local setup.

### 5. Start the backend server

```bash
# Basic start
uvicorn main:app

# With auto-reload (recommended for development)
uvicorn main:app --reload
```

The API will be available at `http://localhost:8000`.

### 6. Open the frontend

Simply open `index.html` in your browser — it connects to `http://localhost:8000` automatically.

---

## 📡 API Endpoints

| Method   | Endpoint               | Description                    |
|----------|------------------------|--------------------------------|
| `GET`    | `/students`            | Fetch all students             |
| `GET`    | `/students/{id}`       | Fetch a single student by ID   |
| `POST`   | `/students`            | Create a new student           |
| `PUT`    | `/students/{id}`       | Fully update a student         |
| `PATCH`  | `/students/{id}`       | Partially update a student     |
| `DELETE` | `/students/{id}`       | Delete a student               |

### Interactive Docs

FastAPI auto-generates interactive API docs:
- **Swagger UI** → `http://localhost:8000/docs`
- **ReDoc** → `http://localhost:8000/redoc`

---

## 📸 UI Preview

The dashboard features:
- A sticky glassmorphism header with live API status
- Animated stat cards (total students, avg age, domains)
- A searchable student table with edit/delete actions
- A side panel for adding/editing students and applying partial patches
- Smooth toast notifications and a modal confirmation for deletions

---

## ⚙️ Configuration

Update the database connection block in `main.py`:

```python
connection = psycopg2.connect(
    host     = "localhost",
    port     = 5432,
    database = "postgres",
    user     = "postgres",
    password = "your_password"   # ← change this
)
```

> ⚠️ **Security Note:** Never commit real credentials to version control. Use environment variables or a `.env` file in production.

---

## 📦 Dependencies

```
fastapi
uvicorn
psycopg2 / psycopg2-binary
```

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Commit your changes: `git commit -m "Add my feature"`
4. Push to the branch: `git push origin feature/my-feature`
5. Open a Pull Request

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).

---

<div align="center">
  Made with ❤️ by <strong>Vedant Gaikwad</strong>
</div>
