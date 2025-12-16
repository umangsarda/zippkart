# Zippkart 🛒

Zippkart is a production-ready, full-stack MERN e-commerce web application designed to model real-world online retail workflows. It implements secure JWT-based authentication with role-based access for admins and sellers, dynamic product search and filtering, and complete cart and checkout functionality.

The platform features real-time product ratings, reviews, and live chat powered by Socket.io, enabling instant feedback updates and improved user engagement. Administrative dashboards support efficient management of users, products, and orders, with analytics and reporting implemented using MongoDB aggregation pipelines.

Built with a modular REST API architecture and Redux-based state management, Zippkart emphasizes scalability, performance, and clean separation of concerns across the frontend and backend.

---

## 🚀 Features

### 👤 User & Authentication

- JWT-based authentication and authorization
- Role-based access control (Admin / Seller / User)
- Secure sign-in and registration workflows
- User profile management and order history

### 🛍️ Product & Catalog

- Product listing with pagination
- Dynamic search, filtering, sorting, and category-based browsing
- Seller-specific product management
- Product ratings and reviews with real-time updates

### 🛒 Cart & Checkout

- Persistent shopping cart
- Shipping address and payment method selection
- Order placement and order tracking
- Order history and detailed order views

### 💬 Real-Time Features

- Live chat functionality using Socket.io
- Real-time rating and review updates
- Admin and seller dashboards with live data insights

### 🛠️ Admin & Seller Dashboard

- Admin dashboard with sales and order analytics
- User, product, and order management
- Seller-specific product and order views
- Aggregation-based reporting using MongoDB

### 📦 Backend & Infrastructure

- RESTful APIs using Node.js and Express
- MongoDB with Mongoose for schema modeling and aggregation
- Secure image uploads using Multer
- Environment-based configuration using dotenv

---

## 🧰 Tech Stack

**Frontend**

- React.js
- Redux (state management)
- React Router
- Axios
- HTML5, CSS3 (Grid, Flexbox)

**Backend**

- Node.js
- Express.js
- MongoDB & Mongoose
- JWT Authentication
- Socket.io

**Other Tools**

- ESLint
- Nodemon
- Git & GitHub

---

## ⚙️ Run Locally

### 1. Clone repo

```
$ git clone https://github.com/umangsarda/zippkart.git
$ cd zippkart
```

### 2. Setup MongoDB

- Local MongoDB
  - Install from: https://www.mongodb.com/try/download/community
  - Create .env file in root folder
  - Set MONGODB_URL=mongodb://localhost/zippkart
- Atlas Cloud MongoDB
  - Create a database at https://cloud.mongodb.com
  - Create .env file in root folder
  - Set MONGODB_URL=mongodb+srv://your-db-connection

### 3. Run Backend

```
$ npm install
$ npm start
```

- Backend runs on: http://localhost:5001

### 4. Run Frontend

```
# open new terminal
$ cd frontend
$ npm install
$ npm start
```

- Frontend runs on: http://localhost:3000

### 5. Seed Users and Products

- Run this on chrome: http://localhost:5001/api/users/seed
- It returns admin email and password
- Run this on chrome: http://localhost:5001/api/products/seed
- It creates 6 sample products

### 6. Admin Login

- Run http://localhost:3000/signin
- Enter admin email and password and click signin
