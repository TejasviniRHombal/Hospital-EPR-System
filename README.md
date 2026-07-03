#  Hospital EPR System

A backend **Hospital Electronic Patient Record (EPR) System** built using **Node.js**, **Express.js**, and **MySQL**. This project demonstrates RESTful API development, modular routing, database connectivity, and retrieval of hospital information including doctors, patients, pharmacy inventory, and staff records.

---

##  Overview

The Hospital EPR System is a backend application designed to manage and retrieve hospital-related information through RESTful APIs. The application uses **Express.js** for routing and **MySQL** for database management. It also includes Postman-tested API endpoints and MySQL query outputs for verification.

---

## Features

- RESTful API development using Express.js
- Modular routing architecture
- MySQL database integration
- Retrieve doctor information
- Retrieve patient information
- Retrieve pharmacy inventory
- Retrieve hospital staff details
- API testing using Postman
- Organized project structure for scalability

---

## Tech Stack

| Technology | Purpose |
|------------|---------|
| Node.js | Backend Runtime |
| Express.js | Web Framework |
| JavaScript (ES6) | Programming Language |
| MySQL | Relational Database |
| mysql2 | MySQL Driver |
| Postman | API Testing |

---

## Project Structure

```text
Hospital-EPR-System/
│
├── appolo/
│   ├── doctors.js
│   ├── patients.js
│   ├── pharmacy.js
│   └── staff.js
│
├── OUTPUTS/
│   ├── CODE SCREENSHOTS.pdf
│   ├── mysql outputs.pdf
│   └── postman outputs.pdf
│
├── app.js
├── appoloEPR.js
├── README.md
```

---

## Database Configuration

Update the MySQL connection details in **appoloEPR.js**.

```javascript
const mysql = require("mysql2");

const connection = mysql.createConnection({
    host: "localhost",
    user: "root",
    password: "YOUR_PASSWORD",
    database: "hospital"
});
```

---

## Running the Application

### Start the Express Server

```bash
node app.js
```

The server will run at:

```
http://localhost:3000
```

### Retrieve Data from MySQL

```bash
node appoloEPR.js
```

---

##  API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/doctors` | Retrieve doctor details |
| GET | `/patients` | Retrieve patient details |
| GET | `/pharmacy` | Retrieve pharmacy inventory |
| GET | `/staff` | Retrieve hospital staff details |

---

##  MySQL Tables

The project retrieves data from the following tables:

- doctor1
- patients1
- pharmacy
- staff1

The retrieved records are displayed in the terminal using `console.table()`.

---

## API Testing

The REST APIs were tested using **Postman** to verify endpoint functionality and response accuracy.

The repository includes:

- MySQL Output Screenshots
- Postman Output Screenshots
- Code Screenshots

located in the **OUTPUTS** folder.

---

## Concepts Demonstrated

- Express.js Routing
- RESTful API Development
- Modular Project Structure
- Node.js Modules
- MySQL Database Connectivity
- SQL Data Retrieval
- JSON Responses
- API Testing with Postman
- Backend Development Best Practices

---

##  Future Enhancements

- Complete CRUD operations
- Appointment scheduling
- Patient registration and management
- Authentication and Authorization
- JWT-based Security
- Electronic Medical Records (EMR)
- Online Prescription Management
- Admin Dashboard
- Frontend Integration using React.js

---

##  Author

**Tejasvini R Hombal**
