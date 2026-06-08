# REST API with Node.js, Express & MongoDB

A simple REST API built with Express and Mongoose that performs full CRUD operations on a Users collection in MongoDB Atlas.

---

## Tech Stack

- **Node.js** — JavaScript runtime
- **Express** — Web framework for handling routes and HTTP requests
- **Mongoose** — ODM for modeling and querying MongoDB data
- **dotenv** — Loads environment variables from a `.env` file
- **MongoDB Atlas** — Cloud-hosted MongoDB database

---

## Folder Structure

```
rest API/
├── config/
│   └── .env          # Environment variables (PORT, MONGO_URI)
├── models/
│   └── User.js       # Mongoose schema and User model
├── server.js         # Express server and all API routes
├── package.json
└── README.md
```

---

## Getting Started

### 1. Install dependencies

```bash
npm install
```

### 2. Configure environment variables

Edit `config/.env` and set your MongoDB connection string:

```env
PORT=3000
MONGO_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/restapi_db
```

### 3. Start the server

```bash
npm start
```

You should see:
```
🚀 Server running on http://localhost:3000
✅ Connected to MongoDB
```

---

## User Schema

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `name` | String | Yes | Trimmed |
| `email` | String | Yes | Unique, lowercase |
| `age` | Number | No | Must be >= 0 |
| `createdAt` | Date | Auto | Added by Mongoose timestamps |
| `updatedAt` | Date | Auto | Added by Mongoose timestamps |

---

## API Routes

### GET /users
Returns all users from the database.

**Request:**
```
GET http://localhost:3000/users
```

**Response:**
```json
[
  {
    "_id": "6840fa12c3b9a1d4e5f67890",
    "name": "Alice",
    "email": "alice@example.com",
    "age": 25,
    "createdAt": "2026-06-02T10:00:00.000Z",
    "updatedAt": "2026-06-02T10:00:00.000Z"
  }
]
```

---

### POST /users
Adds a new user to the database.

**Request:**
```
POST http://localhost:3000/users
Content-Type: application/json
```
```json
{
  "name": "Alice",
  "email": "alice@example.com",
  "age": 25
}
```

**Response:** `201 Created` — the saved user object.

---

### PUT /users/:id
Updates an existing user by their MongoDB `_id`.

**Request:**
```
PUT http://localhost:3000/users/6840fa12c3b9a1d4e5f67890
Content-Type: application/json
```
```json
{
  "name": "Alice Updated",
  "age": 30
}
```

**Response:** `200 OK` — the updated user object.

---

### DELETE /users/:id
Removes a user from the database by their MongoDB `_id`.

**Request:**
```
DELETE http://localhost:3000/users/6840fa12c3b9a1d4e5f67890
```

**Response:**
```json
{
  "message": "User deleted successfully",
  "user": { ... }
}
```

---

## Testing with Postman

1. Start the server with `npm start`
2. Open Postman
3. Test in this order: **POST → GET → PUT → DELETE**
4. Copy the `_id` from the POST response to use in PUT and DELETE requests

---

## Author

Jerrie Cruiz
