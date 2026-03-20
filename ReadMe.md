## Lab 8 – Full Stack CRUD App (Handlebars + EJS + JWT)

## Live Deployment

* EJS App: https://lab8-x4lv.onrender.com/login
* Handlebars App: https://your-hbs-app.onrender.com

---

## Project Overview

This project is a full-stack web application built using Node.js, Express, MongoDB, and server-side templating (Handlebars & EJS).
It demonstrates authentication, protected routes, and full CRUD operations with JWT and refresh tokens.

---

## Technologies Used

* Node.js
* Express.js
* MongoDB (Atlas)
* MongoDB (Compass)
* JSON Web Tokens (JWT)
* EJS & Handlebars
* bcryptjs
* cookie-parser
* express-session & connect-flash

---

## Deployment (Render)

## Steps:

1. Pushed project to personal GitHub repository
2. Created a **Web Service** on Render
3. Connected GitHub repository
4. Set:

   * Build Command: `npm install`
   * Start Command: `npm start`
5. Added environment variables:

   * `MONGO_URI`
   * `JWT_ACCESS_SECRET`
   * `JWT_REFRESH_SECRET`
   * `SESSION_SECRET`
   * `NODE_ENV=production`
6. Updated app to use:

   ```js
   const PORT = process.env.PORT || 3000;
   ```
7. Deployed and tested all features successfully
![Deployed](image-5.png)

---

## Authentication Features

* User registration with hashed passwords
* Login with JWT access token (short-lived)
* Refresh token for automatic session renewal
* Protected routes using middleware
* Secure cookies for storing tokens

---

## CRUD Functionality (Tasks)

## Create Task

* User enters a task in the dashboard input field
* Task is saved to MongoDB
* Linked to the logged-in user

## Read Tasks

* All tasks belonging to the logged-in user are displayed on the dashboard


## Delete Task

* User can delete any of their tasks
* Task is removed from the database

![CRUD EJS](image-6.png)
![CRUD HBS](image-7.png)

---

## Additional Features Implemented

## 1. Task Editing
![Upadte Task](image.png)
* Users can update tasks directly from the dashboard
* Completes full CRUD functionality

## 2. Flash Messages

* Success and error messages displayed for:

  * Login
  ![Login](image-3.png)
  * Registration
  ![Registration](image-2.png)
  * Logout
  ![Logout](image-1.png)
* Improves user feedback

## 3. Custom CSS Styling
![Custom CSS](image-4.png)

* Modern UI with:

  * Styled forms and buttons
  * Centered login/register pages
  * Card-based layout
  * Navigation bar
* Applied globally across all pages

---

## Testing

All features were tested in the deployed environment:

* Registration and login work correctly
* JWT authentication and refresh tokens function properly
* CRUD operations (Create, Read, Update, Delete) work as expected
* Pages render correctly with both EJS and Handlebars
* Flash messages display correctly
* UI styling is consistent across all pages

---

## Project Structure
project/
│
├── config/
│   └── db.js
├── models/
│   ├── User.js
│   └── Task.js
├── controllers/
│   ├── authController.js
│   └── taskController.js
├── routes/
│   ├── authRoutes.js
│   ├── taskRoutes.js
│   └── pageRoutes.js
├── middleware/
│   └── authMiddleware.js
├── views-hbs/views-ejs/
│   ├── partials/
│   │   ├── header.ejs/hbs
│   │   ├── nav.ejs/hbs
│   │   └── footer.ejs/hbs
│   ├── pages/
│   │   ├── login.ejs/hbs
│   │   ├── register.ejs/hbs
│   │   ├── dashboard.ejs/hbs
│   │   ├── about.ejs/hbs
│   │   └── contact.ejs/hbs
│   └── layout.ejs/hbs
├── app.js
├── package.json
└── .env


