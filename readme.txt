# Tee Rex 🦖👕  
A full-stack e-commerce web application for online T-shirt shopping.

---

## 📌 Overview
Tee Rex is a modern e-commerce platform that allows users to browse products, manage carts, place orders, and complete secure payments. The project is built with a strong focus on **backend architecture, RESTful API design, scalability, and real-world integrations** such as payment gateways and cloud storage.

---

## 🚀 Features
- User authentication and authorization (JWT-based)
- Product listing and detailed product views
- Cart management (add, update, remove items)
- Secure checkout and order processing
- Razorpay payment gateway integration
- Cloudinary integration for image storage
- Modular and scalable backend architecture
- Server-side rendered UI using EJS

---

## 🛠️ Tech Stack

### Backend
- Node.js
- Express.js
- MongoDB (Mongoose)
- JWT Authentication
- Razorpay Payment Gateway
- Cloudinary (Image Hosting)

### Frontend
- EJS (Server-Side Rendering)
- HTML
- CSS
- JavaScript

---

## 📂 Project Structure
```
tee-rex-ecommerce/
│
├── models/        # MongoDB schemas
├── routes/        # Express route handlers
├── middleware.js  # Authentication & validation middleware
├── utils/         # Utility/helper functions
├── views/         # EJS templates
├── public/        # Static assets (CSS, JS, images)
├── seeds/         # Seed data for products
├── cloudinary/    # Cloudinary configuration
├── app.js         # Application entry point
└── package.json   # Dependencies and scripts
```

---

## 🔐 Authentication & Security
- JWT-based user authentication
- Middleware-driven request validation
- Centralized error handling
- Secure payment processing using Razorpay APIs

---

## ⚙️ Installation & Setup

### Prerequisites
- Node.js
- MongoDB
- Razorpay account
- Cloudinary account

### Steps
```bash
git clone https://github.com/k12vinay/tee-rex-ecommerce.git
cd tee-rex-ecommerce
npm install
```

Create a `.env` file in the root directory:
```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
RAZORPAY_KEY=your_razorpay_key
RAZORPAY_SECRET=your_razorpay_secret
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

Run the application:
```bash
npm start
```

---

## 📈 Impact & Learnings
- Designed and implemented multiple RESTful APIs for core e-commerce workflows
- Built scalable backend architecture using MVC principles
- Integrated real-world services like Razorpay and Cloudinary
- Strengthened understanding of authentication, security, and backend optimization
- Gained hands-on experience in building production-ready backend systems

---

## 🔮 Future Enhancements
- Admin dashboard for product and order management
- Order history and invoice generation
- Wishlist and product recommendation system
- Deployment using Docker and cloud platforms

---

## 👨‍💻 Author
**Vinay Kumar**  
Final-Year Engineering Student | Backend & Full-Stack Developer  
GitHub: https://github.com/k12vinay
