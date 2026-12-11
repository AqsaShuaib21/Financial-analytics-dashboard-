# 💰 Financial Analytics Dashboard

A full-stack MERN application that enables users to securely manage personal finances by tracking income and expenses, monitoring account balance, and maintaining transaction records through an intuitive dashboard.

---

## 🚀 Features

### Authentication & Security
- User Registration
- User Login
- JWT Authentication
- Protected Routes
- Password Hashing with bcryptjs
- Secure Logout Functionality

### Transaction Management
- Add Transactions
- View Transaction History
- Edit Existing Transactions
- Delete Transactions
- User-Specific Financial Records
- MongoDB Data Persistence

### Financial Analytics
- Total Income Calculation
- Total Expense Calculation
- Net Balance Calculation
- Real-Time Dashboard Updates
- Dynamic Transaction Tracking

### Frontend Features
- Responsive Dashboard Layout
- Form Validation
- Axios API Integration
- Route Navigation using React Router
- Lucide React Icons

---

## 🛠 Tech Stack

### Frontend
- React.js
- React Router DOM
- Axios
- Lucide React
- CSS

### Backend
- Node.js
- Express.js

### Database
- MongoDB Atlas
- Mongoose

### Authentication
- JWT (JSON Web Token)
- bcryptjs

---

## 📂 Project Structure

```text
financial-analytics/
│
├── client/
│   ├── src/
│   │   ├── pages/
│   │   │   ├── Login.jsx
│   │   │   └── Dashboard.jsx
│   │   ├── services/
│   │   │   └── api.js
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│
├── server/
│   ├── models/
│   │   ├── User.js
│   │   └── transaction.js
│   │
│   ├── routes/
│   │   ├── authRoutes.js
│   │   └── transactionRoutes.js
│   │
│   ├── middleware/
│   │   └── authMiddleware.js
│   │
│   ├── .env
│   └── server.js
│
└── README.md
```

---

## ⚙️ Installation

### Clone Repository

```bash
git clone https://github.com/your-username/financial-analytics-dashboard.git
```

### Backend Setup

```bash
cd server
npm install
npm start
```

### Frontend Setup

```bash
cd client
npm install
npm run dev
```

---

## 🔐 Environment Variables

Create a `.env` file inside the server folder:

```env
PORT=5000

MONGO_URI=your_mongodb_atlas_connection_string

JWT_SECRET=your_secret_key
```

---

## 🔄 Application Workflow

### User Registration

1. User enters name, email, and password.
2. Password is hashed using bcrypt.
3. User data is stored in MongoDB Atlas.
4. JWT token is generated and returned.

### User Login

1. User enters email and password.
2. Credentials are validated.
3. JWT token is generated.
4. Token is stored in localStorage.
5. User is redirected to the dashboard.

### Transaction Management

1. Authenticated user creates a transaction.
2. Data is sent to the Express API.
3. Transaction is stored in MongoDB.
4. Transaction is linked to the logged-in user.
5. Dashboard updates automatically.

### Analytics Calculations

The application dynamically calculates:

```text
Total Income
Total Expenses
Net Balance
```

using JavaScript array methods such as:

```javascript
filter()
reduce()
map()
```

---

## 📸 Application Screenshots

### Login Page

- Secure authentication interface
- Email and password validation
- Clean user-friendly design

*A potentially unsafe link has been removed*

### Registration Page

- New user account creation
- Name, Email and Password fields
- JWT-based onboarding

*A potentially unsafe link has been removed*

### Dashboard

- Income Tracking
- Expense Tracking
- Net Balance Overview
- Transaction Management
- Edit and Delete Operations

*A potentially unsafe link has been removed*

---

## 🎯 Key Concepts Demonstrated

- MERN Stack Development
- REST API Design
- JWT Authentication
- Password Hashing
- Protected Routes
- MongoDB Integration
- CRUD Operations
- State Management
- Axios Interceptors
- Client-Server Communication

---



## 👩‍💻 Author

**Aqsa Shuaib**

Aspiring Full Stack MERN Developer focused on building secure, scalable, and user-friendly web applications.
## screenshots
<img width="491" height="475" alt="analytics3" src="https://github.com/user-attachments/assets/2662be29-9df2-4840-99bb-14554a2971f2" />
<br/>
<img width="491" height="475" alt="analytics3" src="https://github.com/user-attachments/assets/0b00c39e-65a4-41fc-bafa-4a21a68ae595" />
<br/>
<img width="858" height="898" alt="analytics 2" src="https://github.com/user-attachments/assets/7a5b3708-99a6-4d7b-8012-0cde985e0c82" />
<br/>





