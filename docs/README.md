# FitHub — Documentation

> **Journey to your wellness** — A comprehensive fitness web application built by Second Year Engineering students of Pokhara University as a Mini Project.

---

## Table of Contents

- [Overview](#overview)
- [Authors](#authors)
- [Tech Stack](#tech-stack)
- [Quick Start](#quick-start)
- [Documentation Index](#documentation-index)
- [Screenshots](#screenshots)
- [License](#license)

---

## Overview

FitHub is a full-stack fitness web application that helps users track their health and wellness journey. It provides features like personalized workout plans, diet information, BMI tracking, a meditation section, progress tracking, and more — all behind a secure authentication system.

Users register with their personal stats (age, gender, height, weight), and the platform personalizes content accordingly, including BMI calculation and gender-specific avatars on the dashboard.

---

## Authors

| Name              | GitHub / Social                                      |
|-------------------|------------------------------------------------------|
| BBhuwan Joshi     | [@erraz07](https://www.instagram.com/erraz07/)       |
| Anish Acharya     | [@acharya8560](https://www.instagram.com/acharya8560/) |
| Anuj Bhattrai     | [@katodozi_d_leo](https://www.instagram.com/katodozi_d_leo/) |
| Chetan Babu Bhat  | [@__ar.bnn](https://www.instagram.com/__ar.bnn/)     |

---

## Tech Stack

| Layer       | Technology                          |
|-------------|-------------------------------------|
| Runtime     | Node.js                             |
| Framework   | Express.js v4                       |
| View Engine | EJS (Embedded JavaScript Templates) |
| Database    | MongoDB (via Mongoose v8)           |
| Auth        | Passport.js + passport-local-mongoose |
| Sessions    | express-session                     |
| Password    | bcryptjs (hashing)                  |
| File Upload | Multer + UUID                       |
| Styling     | Custom CSS (per-page stylesheets)   |
| Frontend JS | Vanilla JavaScript                  |

---

## Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/chetanbabubhat9-sudo/FitHub.git
cd FitHub

# 2. Install dependencies
npm install

# 3. Configure environment variables
cp .env.example .env
# Edit .env and set your MongoDB URI

# 4. Start the server
npm start
```

The app runs on **http://localhost:3000** by default.

---

## Documentation Index

| File                                           | Description                                  |
|------------------------------------------------|----------------------------------------------|
| [SETUP.md](./SETUP.md)                         | Full installation & environment guide        |
| [PROJECT_STRUCTURE.md](./PROJECT_STRUCTURE.md) | Folder layout and file-by-file explanation   |
| [API.md](./API.md)                             | All HTTP routes (GET & POST) with details    |
| [DATABASE.md](./DATABASE.md)                   | MongoDB schemas and data models              |
| [FEATURES.md](./FEATURES.md)                   | Feature breakdown and how each feature works |
| [CONTRIBUTING.md](./CONTRIBUTING.md)           | Guidelines for contributing to the project   |

---

## License

This project was created for academic purposes as part of the Mini Project requirement at Pokhara University. All rights reserved by the authors.
