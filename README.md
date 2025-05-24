#  LeafLog — A Plant Care Tracker Web App

This repository contains the backend server for the Plant Care Tracker application. It provides resTful APIs for user authentication, plant management, and secure data handling, powered by Node.js, Expres, and MongoDB.



##  Project Purpose

This server supports the Plant Care Tracker client by:

- Handling user registration, login, and authentication with JWT tokens.
- Managing CRUD operations for plant records.
- securing private routes and data with authentication middleware.
- Connecting to MongoDB to store users and plants data.
- Validating and sanitizing incoming requests for safety and consistency.



##  Features

- User authentication with JWT (JsON Web Tokens)
- Pasword hashing with bcryptjs for security
- resTful API endpoints for Plants and Users management
- CORs enabled for cros-origin requests from the client app
- Environment variables to store sensitive info like DB URI and JWT secret
- Validation and error handling middleware
- Nodemon support for development hot-reloading



##  NPM Packages Used

- expres
- mongoose
- cors
- dotenv
- bcryptjs
- jsonwebtoken
- nodemon (dev dependency)
- body-parser (optional)





