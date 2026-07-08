# Notes API - Week 2

## Project Overview
This project is a RESTful Notes API built using Node.js, Express.js, and MongoDB. It performs complete CRUD (Create, Read, Update, Delete) operations on notes.

## Features
- Create a new note
- Get all notes
- Update an existing note
- Delete a note
- MongoDB database integration
- REST API architecture

## Technologies Used
- Node.js
- Express.js
- MongoDB
- Mongoose
- Thunder Client (API Testing)
- VS Code

## API Endpoints

### Create Note
POST /api/notes

### Get All Notes
GET /api/notes

### Update Note
PUT /api/notes/:id

### Delete Note
DELETE /api/notes/:id

## Installation

```bash
npm install
```

## Run the Project

```bash
node server.js
```

Server runs on:

```
http://localhost:5000
```

## Project Structure

```
node-app-backend/
│
├── controllers/
│   └── noteControllers.js
├── models/
│   └── Note.js
├── routes/
│   └── noteRoutes.js
├── .env
├── server.js
├── package.json
└── README.md
```

## Author

**Srinitha K**

Week 2 Internship Project
