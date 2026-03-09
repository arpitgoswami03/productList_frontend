# Product Management System Frontend

Product Management System is a web application that provides a user interface for viewing and managing products. It connects with the **Product Management System Backend** to display product data and perform operations such as adding, updating, and deleting products.

This project demonstrates how a frontend application interacts with a backend REST API to manage product information.

---

## Features

- View list of products
- Add new products
- Update product details
- Delete products
- View product information
- Integration with backend APIs

---

## Tech Stack

- **Frontend:** HTML, CSS, JavaScript
- **Framework/Library:** React
- **API Communication:** Fetch API / Axios
- **Backend:** Spring Boot REST API

> Frontend applications typically interact with backend services through REST APIs to fetch and update data dynamically.

---

## Project Structure

```text
ProductList_Frontend
│
├── src
│   ├── components
│   │   ├── Home.jsx
│   │   ├── AddProduct.jsx
│   │   └── Navbar.jsx
│   │
│   ├── App.jsx
│   └── main.jsx
│   └── index.css
│   └── axios.jsx
│
├── public
└── package.json
```

---

## Getting Started

### 1️. Clone the repository

```bash
git clone https://github.com/rarestpreet/Product-Management-System_Frontend.git
```

### 2️. Install dependencies

```bash
npm install
```

### 3️. Start the application

```bash
npm run dev
```

The application will run at:

- `http://localhost:5173`

---

## Backend API

This frontend connects to the backend API.

- **Backend repository:** `https://github.com/rarestpreet/ProductList_Backend`

Make sure the backend is running at:
- `http://localhost:8080`

---

## Learning Objectives

This project helps developers understand:

- Building frontend interfaces
- Connecting frontend with REST APIs
- Managing CRUD operations from UI
- Implementing basic product management systems

---

## Future Improvements

- Product search and filtering
- Pagination for large product lists
- UI improvements using Material UI or Tailwind
- Authentication and role-based access

---

## Contributing

Contributions are welcome!

1. Fork the repository
2. Create a new branch
3. Commit your changes
4. Open a pull request
