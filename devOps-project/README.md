# 🛒 E-Commerce Store - DevOps Project

## 📖 Project Description

This project is a web-based e-commerce application developed using Node.js and Express. It allows users to browse products, search by name, filter by category, manage a shopping cart, and place orders. Product and order data are stored in MongoDB.

---

## 🚀 Technologies Used

- Node.js
- Express.js
- MongoDB
- Mongoose
- Docker
- Docker Compose
- Helmet
- Express Rate Limit

---

## 📂 Project Features

- Display all products
- Search products by name
- Filter products by category
- Shopping cart management
- Place customer orders
- Store orders in MongoDB
- Automatic product seeding

---

## 🔒 Security Features

The project includes several security improvements:

### Application Security

- Helmet middleware to set secure HTTP headers.
- Express Rate Limit to protect against DoS and brute-force attacks.

### Network Security

- Docker Bridge Network isolates application services.
- MongoDB is not exposed to the host network.
- Only the Node.js application is accessible through port **8081**.

### Container Security

- Uses a non-root user inside the container.
- Lightweight Node Alpine image.
- Read-only container filesystem.
- No-new-privileges enabled.
- Health Check configured for container monitoring.

---

## 🐳 Running the Project

### Build and start the project

```bash
docker compose up --build
```

### Stop the project

```bash
docker compose down
```

---

## 🌐 Access the Application

Open your browser and visit:

```
http://localhost:8081
```

---
## 📌 DevOps Improvements

The following DevOps practices were applied:

- Dockerized application.
- Docker Compose orchestration.
- Environment variables (.env).
- Persistent MongoDB volume.
- Private Docker bridge network.
- Application firewall using Helmet.
- Request rate limiting.
- Network isolation for MongoDB.
- Container security enhancements.

---
## 👨‍💻 Authors

DevOps Project Team
