# 🚴 UpDown Cycle

An online bicycle shopping platform where customers can explore bicycles, manage their carts, place orders, and make secure payments.

## 📌 Overview

**UpDown Cycle** is a full-featured bicycle e-commerce web application built using Node.js, Express.js, and MongoDB. It provides a seamless shopping experience for customers along with a dedicated admin panel for managing products, orders, users, categories, and sales.

The platform includes customer authentication, OTP verification, multiple payment options, order management, and sales reporting.

## ✨ Features

### 🛍️ Customer Features
- User registration and login.
- OTP-based mobile authentication.
- Browse and explore bicycles.
- Product details and product search.
- Shopping cart management.
- Wishlist management.
- Multiple address management.
- User profile management.
- Coupon application and discounts.
- Order placement and order history.
- Order cancellation and return requests.
- Invoice download.

### 💳 Payment Integration
- Cash on Delivery (COD).
- Razorpay payment integration.
- PayPal payment integration.
- Payment verification.

### ⚙️ Admin Features
- Admin authentication.
- Dashboard and sales overview.
- Product management (Add, Edit, Delete).
- Category management.
- Customer management (Block / Unblock).
- Order management and shipping status updates.
- Coupon creation and management.
- Main banner and category banner management.
- Sales analytics (Daily, Monthly, Yearly).
- Excel sales report generation.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Backend | Node.js, Express.js |
| Frontend | EJS, HTML, CSS, JavaScript |
| Database | MongoDB, Mongoose |
| Authentication | Express Session, bcrypt |
| OTP Verification | Twilio |
| Payment Gateway | Razorpay, PayPal |
| File Upload | Multer |
| Reporting | XLSX |
| Other Tools | dotenv, Nodemon |

## 📂 Project Structure

```text
UpDown-cycle/
│
├── bin/
├── config/
├── controller/
├── helpers/
├── public/
│   ├── admin/
│   ├── assets/
│   └── productimages/
│
├── routes/
│   ├── admin.js
│   └── users.js
│
├── views/
│   ├── admin/
│   └── users/
│
├── app.js
├── package.json
├── package-lock.json
└── .env
```

## 🚀 Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/Soorajsrj123/UpDown-cycle.git
```

### 2. Navigate to the project directory

```bash
cd UpDown-cycle
```

### 3. Install dependencies

```bash
npm install
```

### 4. Configure environment variables

Create a `.env` file in the root directory and configure the required credentials:

```env
NODE_ENV=development

TWILIO_ACCOUNT_ID=your_twilio_account_id
TWILIO_AUTH_TOKEN=your_twilio_auth_token
TWILIO_SERVICE_ID=your_twilio_service_id

PAYPAL_CLIENT_ID=your_paypal_client_id
PAYPAL_CLIENT_SECRET=your_paypal_client_secret
```

Configure the MongoDB connection and other application settings according to your local environment.

### 5. Start the application

For development:

```bash
npm run dev
```

For production:

```bash
npm start
```

The application runs on:

```text
http://localhost:3000
```

## 🔐 Security

- Password hashing using bcrypt.
- Session-based authentication.
- Protected customer and admin routes.
- Payment verification.
- Environment-based configuration for third-party credentials.

## 💡 Future Improvements

- Improve responsive design across all devices.
- Add additional bicycle filtering and sorting options.
- Enhance product recommendations.
- Improve application performance and security.

## 👨‍💻 Author

**Sooraj**

- GitHub: [@Soorajsrj123](https://github.com/Soorajsrj123)
- Project: [UpDown Cycle](https://github.com/Soorajsrj123/UpDown-cycle)

---
