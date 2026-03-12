# 📚 Library Management System API

A RESTful API built with Node.js, Express, and MongoDB for managing library books.

## 🛠️ Tech Stack
- Node.js
- Express.js
- MongoDB + Mongoose
- dotenv

---

## ⚙️ Setup Instructions

### 1. Install Dependencies
```bash
npm install
```

### 2. Configure Environment Variables
Create a `.env` file in the root folder (already included):
```
PORT=5000
MONGO_URI=your_mongodb_connection_string
```

### 3. Run Locally
```bash
npm start
```
Or with auto-reload:
```bash
npm run dev
```

---

## 📡 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /books | Add a new book |
| GET | /books | Get all books |
| GET | /books/:id | Get book by ID |
| PUT | /books/:id | Update book details |
| DELETE | /books/:id | Delete a book |
| GET | /books/search?title=xyz | Search by title |
| GET | /books/search?author=xyz | Search by author |

---

## 📝 Sample Book JSON (for POST/PUT)
```json
{
  "title": "The Great Gatsby",
  "author": "F. Scott Fitzgerald",
  "isbn": "978-0743273565",
  "genre": "Fiction",
  "publisher": "Scribner",
  "publicationYear": 1925,
  "totalCopies": 5,
  "shelfLocation": "A-12",
  "bookType": "Circulating",
  "status": "Available"
}
```

---

## 🚀 Deployment

- GitHub: Push to your GitHub repository
- Render: Connect GitHub repo on render.com, set environment variable `MONGO_URI`
