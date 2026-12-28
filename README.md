# Automatic Billing System

## Project Overview

The Automatic Billing System is a web-based application developed as part of my **CODTECH Internship**. It is designed to simplify and automate the billing process by allowing users to manage products, calculate prices, generate bills, and maintain billing records.

The system reduces manual calculations, saves time, and improves billing accuracy through an easy-to-use interface.

## Features

- Product Management
- Add, Update, and Delete Products
- Automatic Bill Calculation
- Quantity and Price Calculation
- Tax Calculation
- Generate Customer Bills
- Display Total Amount
- Billing History
- User-Friendly Interface
- Responsive Design

## Technologies Used

### Frontend
- HTML
- CSS
- JavaScript

### Backend
- Node.js
- Express.js

### Database
- MongoDB
- Mongoose

## Project Structure

```text
automatic-billing-system/
│
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── server.js
│   └── package.json
│
├── frontend/
│   ├── index.html
│   ├── css/
│   ├── js/
│   └── assets/
│
├── .gitignore
└── README.md
```

*Note: The folder structure may vary depending on the project implementation.*

## Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_LINK
```

### 2. Navigate to the Project Folder

```bash
cd automatic-billing-system
```

### 3. Install Backend Dependencies

```bash
cd backend
npm install
```

### 4. Configure Environment Variables

Create a `.env` file inside the backend folder.

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
```

### 5. Start the Backend Server

```bash
npm run dev
```

### 6. Run the Frontend

Open the frontend using Live Server or the development command configured in your project.

## Application Workflow

1. Add product details and prices.
2. Select products for billing.
3. Enter the required product quantities.
4. Automatically calculate subtotal and tax.
5. Generate the final customer bill.
6. Save and view billing records.

## Key Functionalities

- **Product Management:** Manage product information and prices.
- **Automatic Calculation:** Calculate product totals and final amounts automatically.
- **Tax Calculation:** Calculate applicable taxes.
- **Bill Generation:** Generate bills based on selected products and quantities.
- **Billing Records:** Maintain previous billing information.

## Learning Outcomes

Through this project, I gained practical experience in:

- Full Stack Web Development.
- Frontend and Backend Integration.
- JavaScript Programming.
- REST API Development.
- Database Management.
- CRUD Operations.
- Automatic Billing and Calculation Logic.
- Git and GitHub.

## Internship Information

**Organization:** CODTECH IT SOLUTIONS

**Project Title:** Automatic Billing System

**Domain:** Full Stack Web Development

**Internship:** CODTECH Internship

## Author

**Maheswaran S**


## Conclusion

The Automatic Billing System provides an efficient solution for managing products and generating bills automatically. This project helped me improve my programming skills and gain practical experience in developing full stack web applications.
