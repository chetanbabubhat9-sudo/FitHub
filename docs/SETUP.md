# Setup & Installation Guide

This document walks you through setting up FitHub on your local machine from scratch.

---

## Table of Contents

- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Environment Variables](#environment-variables)
- [Running the Application](#running-the-application)
- [Common Issues](#common-issues)

---

## Prerequisites

Make sure the following are installed on your system before proceeding:

| Tool       | Version     | Download Link                          |
|------------|-------------|----------------------------------------|
| Node.js    | >= 16.x     | https://nodejs.org/                    |
| npm        | >= 8.x      | Bundled with Node.js                   |
| MongoDB    | >= 6.x      | https://www.mongodb.com/try/download/  |
| Git        | Any         | https://git-scm.com/                   |

You can verify your installations:

```bash
node -v
npm -v
mongod --version
git --version
```

---

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/chetanbabubhat9-sudo/FitHub.git
cd FitHub
```

### 2. Install Dependencies

```bash
npm install
```

This installs all packages listed in `package.json`:

| Package                  | Purpose                                        |
|--------------------------|------------------------------------------------|
| `express`                | Web framework                                  |
| `ejs`                    | Templating engine                              |
| `mongoose`               | MongoDB ODM                                    |
| `passport`               | Authentication middleware                      |
| `passport-local`         | Local username/password strategy               |
| `passport-local-mongoose`| Mongoose plugin for passport-local             |
| `express-session`        | Session management                             |
| `bcrypt` / `bcryptjs`    | Password hashing                               |
| `multer`                 | File/image upload handling                     |
| `uuid`                   | Unique filename generation for uploads         |
| `dotenv`                 | Environment variable loading                   |
| `cookie-parser`          | Cookie parsing middleware                      |
| `morgan`                 | HTTP request logger                            |
| `http-errors`            | HTTP error creation helpers                    |

---

## Environment Variables

Create a `.env` file in the project root:

```bash
cp .env.example .env
```

Or create it manually:

```
# .env

# MongoDB connection string
MongoDB_URI=mongodb://localhost:27017/fithub

# Session secret (change this to a strong random string in production)
SESSION_SECRET=your_secret_key_here
```

### Using MongoDB Atlas (Cloud)

If you prefer a cloud database, replace `MongoDB_URI` with your Atlas connection string:

```
MongoDB_URI=mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/fithub?retryWrites=true&w=majority
```

---

## Running the Application

### Development

```bash
npm start
```

This runs `node ./bin/www` and starts the server.

Open your browser and navigate to:

```
http://localhost:3000
```

### Using nodemon (auto-restart on file changes)

```bash
npm install -g nodemon
nodemon ./bin/www
```

---

## Folder for Uploads

Multer saves uploaded images to `public/images/uploads/`. This folder is not tracked by Git. Create it manually if it doesn't exist:

```bash
mkdir -p public/images/uploads
```

---

## Common Issues

### `MongooseServerSelectionError: connect ECONNREFUSED`

MongoDB is not running. Start it:

- **Windows:** Run `mongod` in a terminal, or start the MongoDB service from Services.
- **macOS/Linux:** `sudo systemctl start mongod` or `brew services start mongodb-community`

### Port already in use (`EADDRINUSE :::3000`)

Another process is using port 3000. Either kill it or change the port in `bin/www`:

```javascript
var port = normalizePort(process.env.PORT || '3000');
```

Set `PORT=3001` in your `.env` file to use a different port.

### `Cannot find module 'dotenv'`

Dependencies not installed. Run `npm install`.

### Session not persisting (keeps logging out)

Ensure `SESSION_SECRET` is set in `.env` and is consistent across restarts.
