# Features

A detailed walkthrough of every feature in FitHub.

---

## Table of Contents

1. [User Authentication](#1-user-authentication)
2. [User Registration with Health Data](#2-user-registration-with-health-data)
3. [Personalized Dashboard](#3-personalized-dashboard)
4. [BMI Calculator](#4-bmi-calculator)
5. [Workout Plans](#5-workout-plans)
6. [Diet Information](#6-diet-information)
7. [Meditation Section](#7-meditation-section)
8. [Progress Tracker](#8-progress-tracker)
9. [Blogs](#9-blogs)
10. [Music Section](#10-music-section)
11. [File Uploads](#11-file-uploads)
12. [Responsive Navigation](#12-responsive-navigation)

---

## 1. User Authentication

**Routes:** `POST /login`, `POST /register`, `GET /logout`  
**Stack:** Passport.js + passport-local-mongoose + express-session

FitHub uses session-based authentication. Once a user logs in, their username is stored in the session (`req.session.passport.user`). All dashboard routes are protected by the `isLoggedIn` middleware that checks `req.isAuthenticated()`.

- Passwords are **never stored in plaintext** — bcryptjs hashes them with salt rounds of 10 before storing in MongoDB.
- Sessions persist across requests using `express-session` with a server-side secret.
- Logging out destroys the session and redirects to the home page.

---

## 2. User Registration with Health Data

**Route:** `POST /register`  
**View:** `views/register.ejs`

During registration, users provide not just credentials but also personal health metrics:

| Field    | Usage                                                  |
|----------|--------------------------------------------------------|
| Username | Unique identifier for login and session                |
| Email    | Stored for identification, must be unique              |
| Age      | Stored in profile, potentially used for personalization|
| Gender   | Determines avatar image shown on dashboard             |
| Height   | Used as input for BMI calculation (in feet)            |
| Weight   | Used as input for BMI calculation (in kg)              |

After successful registration, the user is automatically logged in and redirected to their profile dashboard.

---

## 3. Personalized Dashboard

**Route:** `GET /dashboard/profile`  
**View:** `views/profile.ejs`  
**Scripts:** `public/javascripts/bmi.js`, `public/javascripts/dashboard.js`

The dashboard is the central hub after login. It displays:
- The user's name, age, gender, height, and weight
- A gender-specific human avatar (male/female SVG/PNG) loaded dynamically by `dashboard.js`
- The user's BMI score and health category (computed client-side by `bmi.js`)
- Navigation links to all other dashboard sections:
  - Workout
  - Diet Info
  - Meditation
  - Progress Tracker

The sidebar navigation can be toggled on mobile, with the hamburger icon transforming into a close icon when open.

---

## 4. BMI Calculator

**File:** `public/javascripts/bmi.js`  
**Runs on:** Profile page

Automatically calculates and displays the user's Body Mass Index using their registered height and weight.

### Formula

$$BMI = \frac{weight_{kg}}{height_m^2}$$

Where `height_m = height_{feet} / 3.28`

### Categories

| BMI Range      | Category    | Color  |
|----------------|-------------|--------|
| < 18.5         | Underweight | Yellow |
| 18.5 – 24.9    | Normal      | Green  |
| 25.0 – 39.9    | Overweight  | Orange |
| ≥ 40.0         | Obese       | Red    |

The BMI number and category label are both color-coded for quick visual feedback.

---

## 5. Workout Plans

**Routes:**
- `GET /dashboard/workout` — Workout selection page
- `GET /dashboard/workout/beginner` — Beginner plan
- `GET /dashboard/workout/intermediate` — Intermediate plan
- `GET /dashboard/workout/advance` — Advanced plan

**Views:** `workout.ejs`, `beginner.ejs`, `intermediate.ejs`, `advance.ejs`

Users can choose from three difficulty levels. Each level has a dedicated page with workout routines, exercise illustrations (from `public/images/workoutImages/`), and instructions tailored to that fitness level.

- **Beginner** — Basic exercises for those new to fitness
- **Intermediate** — More intensive exercises for users with some experience
- **Advanced** — High-intensity workouts for experienced users

---

## 6. Diet Information

**Route:** `GET /dashboard/diet-info`  
**View:** `views/diet-info.ejs`

Provides nutritional guidance and diet plans. Displays food category information with images (from `public/images/deitInfoImages/`). The page is styled with `diet-info.css` for a visually rich layout.

---

## 7. Meditation Section

**Route:** `GET /dashboard/meditation`  
**View:** `views/meditation.ejs`

A dedicated section for mental wellness. Features relaxation content and potentially integrates music playback from the `public/music/` directory for a calming experience.

---

## 8. Progress Tracker

**Route:** `GET /dashboard/progress-tracker`  
**View:** `views/progress-tracker.ejs`

Allows users to track their fitness journey and progress over time. The page is personalized with the logged-in user's data.

---

## 9. Blogs

**Route:** `GET /blogs`  
**View:** `views/blogs.ejs`

A publicly accessible blogs/articles page with fitness-related content. No login required.

---

## 10. Music Section

**Model:** `Music` (defined in `routes/music.js`)  
**Assets:** `public/music/`

The application includes a music model for associating music tracks with users. Music cover images are stored under `public/images/musicImage/`. This is used primarily in the meditation section to provide ambient audio.

---

## 11. File Uploads

**File:** `routes/multer.js`  
**Upload Directory:** `public/images/uploads/`

The application supports file/image uploads using `multer`. Files are saved with UUID-generated filenames to prevent naming collisions. The upload interface is available at `views/upload.ejs`.

**Configuration:**
- Storage: Local disk (`public/images/uploads/`)
- Filename: `<uuid>.<original_extension>`

---

## 12. Responsive Navigation

**Files:** `views/partials/header.ejs`, `views/partials/dashboard-header.ejs`, `public/javascripts/dashboard.js`

The application has two navigation systems:

### Public Header (`header.ejs`)
Used on public pages (home, about, login, register, blogs). Contains links to public sections.

### Dashboard Header (`dashboard-header.ejs`)
Used on all authenticated dashboard pages. Features:
- A sidebar/dropdown menu toggled by a hamburger icon
- Mobile-friendly layout with a dedicated mobile logo area
- The icon changes from a menu icon to a close icon when open (handled by `dashboard.js`)

Both headers include a footer counterpart (`footer.ejs`, `dashboard-footer.ejs`).
