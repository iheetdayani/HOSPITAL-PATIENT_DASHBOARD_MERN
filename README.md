# 🏥 Hospital Patient Management Dashboard

A MERN Stack project designed to manage hospital patient records and calculate patient billing automatically. The dashboard displays patient information, room charges, doctor fees, medicine bills, discounts, GST, and final bills.

## 🚀 Features

- Fetch and display all patient records from MongoDB.
- Calculate room charges based on room type.
- Calculate doctor fees and medicine bills.
- Automatically calculate subtotal.
- Apply patient-specific discounts.
- Calculate 5% GST after discount.
- Generate the final patient bill.
- Calculate total hospital revenue using JavaScript `reduce()`.
- Display patient details in a React dashboard.

## 🛠️ Tech Stack

**Frontend**
- React.js
- JavaScript
- Axios
- Bootstrap (if used in your UI)

**Backend**
- Node.js
- Express.js
- MongoDB
- Mongoose

## 🧮 Billing Calculation Logic

### 1. Room Charges

| Room Type | Daily Rate |
|---|---:|
| General | ₹1,000 |
| Private | ₹2,500 |
| ICU | ₹5,000 |

`Room Charge = Days × Room Rate`

### 2. Subtotal

`Subtotal = Room Charge + Doctor Fees + Medicine Bill`

### 3. Discount

`Discount = Subtotal × Discount Percentage / 100`

### 4. Taxable Amount

`Taxable Amount = Subtotal - Discount`

### 5. GST

`GST = Taxable Amount × 5 / 100`

### 6. Final Bill

`Final Bill = Subtotal - Discount + GST`

### 7. Total Hospital Revenue

JavaScript's `reduce()` method is used to calculate the combined final bills of all patients.

## 📂 Project Structure

```text
Hospital-Patient-Dashboard/
│
├── backend/
│   ├── Controllers/
│   ├── Models/
│   ├── Routes/
│   └── server.js
│
└── frontend/
    ├── src/
    │   ├── Components/
    │   ├── Services/
    │   │   └── HospitalService.js
    │   ├── App.jsx
    │   └── main.jsx
    └── package.json
```

*Folder names may differ depending on your actual project structure.*

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd Hospital-Patient-Dashboard
```

### 2. Backend Setup

```bash
cd backend
npm install
```

Configure your MongoDB connection and environment variables.

Start the backend:

```bash
npm start
```

### 3. Frontend Setup

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

## 🔗 API Endpoint

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/Hospitals` | Create a patient |
| GET | `/api/Hospitals` | Fetch all patients |
| GET | `/api/Hospitals/:id` | Fetch patient by ID |

## 📚 JavaScript Concepts Practiced

- Functions and conditional statements
- Array methods: `map()` and `reduce()`
- State management using `useState()`
- API integration using Axios
- Data fetching using `useEffect()`
- Dynamic calculations and rendering

## 🎯 Learning Outcomes

Through this project, I practiced building a full-stack MERN application, integrating REST APIs, fetching MongoDB records, managing React state, and implementing real-world billing calculations using JavaScript.

## 👨‍💻 Author

**Heet Dayani**

MCA Student | MERN Stack Developer

Skills: React.js, Node.js, Express.js, MongoDB, JavaScript, Python, SQL

---

⭐ If you find this project useful, consider giving this repository a star!
