# 🚨 Alerting System Backend

A **Node.js + Express** backend API that manages alerts, notifications, and user preferences for an alerting system.
Includes **role-based routes**, **MongoDB database integration**, and **Swagger API documentation**.

---

## 📁 Project Structure

```
alerting-system/
├── models/
│   ├── Alert.js
│   ├── NotificationDelivery.js
│   ├── User.js
│   └── UserAlertPreference.js
├── routes/
│   ├── admin/
│   │   └── alerts.js
│   └── user/
│       └── alerts.js
├── config/
│   └── db.js
├── seed.js
├── server.js
├── .env
├── package.json
└── README.md
```

---

## ⚙️ Tech Stack

* **Backend:** Node.js, Express.js
* **Database:** MongoDB (using Mongoose ODM)
* **Documentation:** Swagger (swagger-jsdoc, swagger-ui-express)
* **Environment Management:** dotenv
* **Tools:** Nodemon for development

---

## 🔧 Setup Instructions

### 1. Clone the repository

```bash
git clone https://github.com/yourusername/alerting-system.git
cd alerting-system
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file in the root directory:

```bash
MONGO_URI=mongodb://localhost:27017/alerting
PORT=5000
```

### 4. Seed initial data (optional)

If you have a `seed.js` file to populate alerts or users:

```bash
node seed.js
```

You should see:

```
✅ MongoDB connected
✅ Seed data created
```

### 5. Start the server

For normal run:

```bash
node server.js
```

For development (auto-restart using Nodemon):

```bash
npm run dev
```

You should see:

```
✅ Server running on port 5000
✅ MongoDB connected
```

---

## 🌐 API Endpoints

### Base URL

```
http://localhost:5000
```

### User Routes

| Method | Endpoint                               | Description                             |
| ------ | -------------------------------------- | --------------------------------------- |
| GET    | `/user/alerts/:userId`                 | Get active alerts for a user            |
| GET    | `/user/alerts/:userId/snoozed`         | Get snoozed alerts for a user           |
| POST   | `/user/alerts/:userId/:alertId/read`   | Toggle read/unread status for an alert  |
| POST   | `/user/alerts/:userId/:alertId/snooze` | Snooze an alert for the rest of the day |

### Admin Routes

| Method | Endpoint            | Description        |
| ------ | ------------------- | ------------------ |
| POST   | `/admin/alerts`     | Create a new alert |
| PUT    | `/admin/alerts/:id` | Update an alert    |
| DELETE | `/admin/alerts/:id` | Delete an alert    |
| GET    | `/admin/alerts`     | Get all alerts     |

---

## 📘 Swagger API Docs

Once the server is running, open your browser and go to:

```
http://localhost:5000/api-docs
```

You’ll see a complete API documentation with all endpoints, request bodies, and responses.

---

## 🧠 Key Features

* Create, update, delete, and list alerts (Admin)
* Fetch and manage user alerts
* Snooze alerts until end of day
* Toggle alert read/unread status
* Supports organization-wide, team-specific, and user-specific visibility
* Integrated API documentation via Swagger

---

## 🧩 Common Issues

### ❌ `Connection was forcibly closed by a peer`

* Ensure MongoDB service is running locally.
* Check your `MONGO_URI` connection string.
* Make sure no other service is using the same port (5000).

### ❌ `ERR_EMPTY_RESPONSE`

* Ensure you are calling a valid endpoint, e.g.,
  `GET http://localhost:5000/user/alerts/<valid_user_id>`

---

## 🧪 Test Example

To check if the backend is running and connected to MongoDB, you can visit:

```
http://localhost:5000/
```

You should see:

```
Server is working!
```

---

## 👩‍💻 Author

**Suruchi Goel**
🎓 Computer Science & Engineering, PIET
💻 Skills: Node.js, Express.js, MongoDB, Swagger, Docker, JavaScript
📫 [LinkedIn](https://www.linkedin.com/in/suruchigoel)

---

## 📜 License

This project is licensed under the MIT License.
