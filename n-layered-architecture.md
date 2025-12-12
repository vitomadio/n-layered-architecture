# N-Layered Architecture in Node.js/Express.js

This document outlines the standard 3-tier architecture with an underlying Data Access Object (DAO) layer for a robust Express.js application, clearly defining the separation between **Business Logic** and **Data Persistence Logic**.

The architecture follows the unidirectional dependency: **Route → Controller → Service → DAO**.

---

## 🏗️ Layered Architecture Breakdown

| Layer | Primary Responsibility | Type of Logic | Key Actions |
| :--- | :--- | :--- | :--- |
| **Routes** | **HTTP Endpoint Definition** (Presentation) | **Transport Logic** | Defines paths (`/users`), verbs (GET, POST), and maps requests to a Controller function. **Contains zero business logic.** |
| **Controller** | **Request Handling** (Interface) | **Input/Output Logic** | **Gets data** from `req` (body, params, query). Calls the Service layer. Sends the **HTTP response** (`res.status(200).json(...)`). |
| **Service** | **Business Rules & Coordination** | **BUSINESS LOGIC** | Contains all the "secret sauce": validation, business calculations, coordination of multiple data calls, error handling. **Only calls DAO.** |
| **DAO / Repository** | **Data Persistence** (Data Access) | **CODING LOGIC** (Database) | Direct interaction with the ORM (Mongoose, Sequelize) or raw SQL. **CRUD** (Create, Read, Update, Delete) operations. **Returns raw data.** |

### Key Principle: Separation of Concerns

The **Service Layer**, which contains the core business logic, is completely ignorant of Express (`req`, `res`). This makes it highly reusable, easily unit-testable, and protected from HTTP layer changes.

---

## 🛠️ Example Implementation: User Registration

This example traces a `POST /users` request to register a new user.

### Project Structure

```

/src
├── controllers
│   └── user.controller.js  \<-- Handles req/res
├── services
│   └── user.service.js     \<-- Contains Business Logic
├── dao
│   └── user.dao.js         \<-- Contains DB Logic (DAO)
├── routes
│   └── user.routes.js      \<-- Defines URL path
└── server.js               \<-- App entry point

````

### File Contents

#### File: src/dao/user.dao.js (CODING LOGIC)
```javascript
const UserModel = require('../models/user'); // Placeholder for your ORM Model

/**
 * Data Access Object (DAO) for User entity. 
 * Handles direct interaction with the database model.
 */

/**
 * Finds a user by their email address.
 * @param {string} email 
 * @returns {Promise<Object | null>} User model instance or null
 */
exports.findByEmail = async (email) => {
    // Only raw DB query logic here (e.g., Mongoose/Sequelize findOne)
    // return UserModel.findOne({ email });
    console.log(`DAO: Finding user with email: ${email}`);
    return null; // Mocking for the example
};

/**
 * Creates a new user record in the database.
 * @param {Object} userData 
 * @returns {Promise<Object>} Newly created user model instance
 */
exports.create = async (userData) => {
    // Only raw DB creation logic here.
    // const newUser = await UserModel.create(userData);
    console.log("DAO: Creating new user:", userData);
    
    // Mock the new user object with a generated ID
    return { 
        id: Math.floor(Math.random() * 100000), 
        email: userData.email, 
        role: userData.role, 
        status: userData.status 
    };
};
```

#### File: src/services/user.service.js (BUSINESS LOGIC)
```javascript
const userDAO = require('../dao/user.dao');

/**
 * Service Layer for User operations. 
 * Contains all business rules and orchestration logic.
 */

/**
 * Registers a new user following business rules.
 * @param {Object} userData 
 * @returns {Promise<Object>} Clean object of the newly registered user
 */
exports.registerUser = async (userData) => {
    // 1. BUSINESS LOGIC: Check for duplicate email
    const existingUser = await userDAO.findByEmail(userData.email);
    if (existingUser) {
        // Throw a specific error identifier for the Controller to catch
        throw new Error('EmailAlreadyInUse'); 
    }

    // 2. BUSINESS LOGIC: Simple data transformation (e.g., set default role)
    const dataToCreate = {
        email: userData.email, // Only allow specific fields
        password: userData.password,
        role: 'standard', // Business Rule: New users are 'standard'
        status: 'pending_verification' // Business Rule: Must be verified
    };
    
    // 3. Coordination: Call the DAO (Data Access) layer
    const newUser = await userDAO.create(dataToCreate);

    // 4. BUSINESS LOGIC: Post-creation processing (e.g., send welcome email)
    // await EmailService.sendWelcome(newUser.email); 
    console.log(`Service: User ${newUser.id} registered and welcome email mocked.`);

    // Return the newly created user (clean data)
    return newUser;
};
```

#### File: src/controllers/user.controller.js (INPUT/OUTPUT LOGIC)
```javascript
const userService = require('../services/user.service');

/**
 * Controller Layer for User HTTP requests. 
 * Handles request parsing and response sending.
 */

exports.createUser = async (req, res) => {
    try {
        // 1. Input/Output Logic: Extract data from the HTTP request body
        const { email, password } = req.body;
        
        // Basic input validation check (more complex validation should be in the service layer)
        if (!email || !password) {
            return res.status(400).json({ message: 'Email and password are required.' });
        }

        const userData = { email, password };

        // 2. Call the Service Layer (Business Logic)
        const newUser = await userService.registerUser(userData);

        // 3. Input/Output Logic: Send the HTTP success response
        return res.status(201).json({
            message: "User created successfully",
            id: newUser.id
        });

    } catch (error) {
        // 4. Input/Output Logic: Map internal business errors to HTTP status codes
        console.error("Controller Error:", error.message);

        if (error.message === 'EmailAlreadyInUse') {
            return res.status(409).json({ message: 'User with this email already exists.' });
        }
        
        // General server error
        return res.status(500).json({ message: 'Internal Server Error' });
    }
};
```

#### File: src/routes/user.routes.js (TRANSPORT LOGIC) 

```javascript
const express = require('express');
const userController = require('../controllers/user.controller');

const router = express.Router();

/**
 * Routing Layer for User API endpoints.
 * Maps HTTP methods and paths to Controller functions.
 */

// POST /api/users
router.post('/', userController.createUser);

module.exports = router;
```

#### File: server.js (APP ENTRY POINT) 

```javascript
const express = require('express');
const bodyParser = require('body-parser');
const userRoutes = require('./routes/user.routes');

const app = express();
const PORT = 3000;

// Middleware setup
app.use(bodyParser.json());

// Application Routing (The entry point for all /api/users routes)
app.use('/api/users', userRoutes);

// Basic route for health check
app.get('/', (req, res) => {
    res.status(200).send('Application Server Running');
});

// Start the server
app.listen(PORT, () => {
    console.log(`Server is running on port ${PORT}`);
    console.log("Access http://localhost:3000/api/users (POST) to test the flow.");
});

```
