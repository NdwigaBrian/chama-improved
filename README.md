Chama Management System

A web-based Chama Management System developed to support user management and contribution calculations. The project combines an Angular frontend with a Node.js and Express backend, using MongoDB for data storage.

Project Overview

The Chama Management System is a software development project designed to provide a digital platform for managing Chama-related activities.

The application includes user registration, login, a dashboard and an administration interface. It also implements backend logic for calculating member contributions across different cycles and rounds.

Technologies Used

Frontend

- Angular 18
- TypeScript
- HTML5
- CSS3
- RxJS

Backend

- Node.js
- Express.js
- TypeScript
- MongoDB
- Mongoose (included as a dependency)
- REST API development

Other Technologies

- JSON Web Token (JWT) dependency
- bcryptjs dependency
- Git and GitHub

Key Features

- User registration interface.
- User login and authentication interface.
- Dashboard interface.
- Administration interface.
- REST API endpoints for backend operations.
- MongoDB database connectivity.
- Automated contribution calculations.
- Input validation for contribution cycles and rounds.

Contribution Calculation

The backend implements contribution calculation logic supporting two cycles and four rounds.

The API calculates individual contributions and returns the total contribution for the selected cycle and round.

Example request:

{
  "cycle": 1,
  "round": 2
}

Example response:

{
  "contributions": [4, 2, 2, 2],
  "total": 10
}

Backend API Endpoints

Method| Endpoint| Description
GET| "/"| Server home route
GET| "/users"| Retrieve registered users
POST| "/users/create"| Create a user
POST| "/auth/login"| User login
POST| "/api/getContributions"| Calculate contributions

Project Structure

chama-improved/
│
├── Backend/
│   └── src/
│       └── server.ts
│
├── chamasystem/
│   └── src/
│       └── app/
│           └── components/
│               ├── login/
│               ├── register/
│               ├── dashboard/
│               └── admin/
│
├── kja.html
├── terms.html
└── README.md

Installation and Setup

Prerequisites

- Node.js
- npm
- MongoDB
- Git

1. Clone the repository

git clone https://github.com/NdwigaBrian/chama-improved.git

cd chama-improved

2. Set up the backend

cd Backend
npm install

Create a ".env" file in the Backend directory:

MONGO_URI=mongodb://localhost:27017
PORT=3000

Start the backend using the development script configured in the project:

npm run dev

3. Set up the frontend

Open another terminal:

cd chamasystem
npm install

Start the Angular application:

npm start

The Angular development server commonly runs at:

"http://localhost:4200"

Learning Outcomes

Through this project, I gained practical experience in:

- Developing backend applications using Node.js and Express.js.
- Designing and implementing RESTful APIs.
- Working with MongoDB databases.
- Building frontend applications using Angular and TypeScript.
- Implementing user authentication workflows.
- Handling HTTP requests and responses.
- Structuring a full-stack web application.

Author

Brian Mutugi Ndwiga

Computer Science Graduate | Aspiring Backend Developer

GitHub: https://github.com/NdwigaBrian

Repository

https://github.com/NdwigaBrian/chama-improved
