# Project Structure

A complete breakdown of every file and folder in the FitHub project.

---

## Top-Level Layout

```
fithub/
├── app.js                  # Express app configuration & middleware setup
├── package.json            # Project metadata and dependencies
├── .env                    # Environment variables (not committed to Git)
├── .gitignore              # Files/folders excluded from version control
├── README.md               # Project overview
│
├── bin/
│   └── www                 # HTTP server entry point (sets port, starts server)
│
├── db/
│   └── db.js               # MongoDB connection logic using Mongoose
│
├── routes/
│   ├── index.js            # All application routes (GET/POST handlers)
│   ├── users.js            # Mongoose User model + passport-local-mongoose plugin
│   ├── multer.js           # Multer file upload configuration
│   └── music.js            # Mongoose Music model schema
│
├── views/                  # EJS templates (server-rendered HTML pages)
│   ├── index.ejs           # Landing / home page
│   ├── login.ejs           # Login page
│   ├── register.ejs        # Registration page
│   ├── about-us.ejs        # About Us page
│   ├── blogs.ejs           # Blogs / articles page
│   ├── profile.ejs         # User profile dashboard page
│   ├── workout.ejs         # Workout selection page
│   ├── beginner.ejs        # Beginner workout plan
│   ├── intermediate.ejs    # Intermediate workout plan
│   ├── advance.ejs         # Advanced workout plan
│   ├── workoutdummy.ejs    # Workout template/prototype view
│   ├── diet-info.ejs       # Diet information page
│   ├── diet-infodummy.ejs  # Diet info template/prototype view
│   ├── meditation.ejs      # Meditation page
│   ├── progress-tracker.ejs# Progress tracking page
│   ├── upload.ejs          # File upload interface
│   └── partials/
│       ├── header.ejs          # Public site header (nav for unauthenticated)
│       ├── footer.ejs          # Public site footer
│       ├── dashboard-header.ejs# Dashboard header (nav for authenticated users)
│       └── dashboard-footer.ejs# Dashboard footer
│
├── public/                 # Statically served files (CSS, JS, images, music)
│   ├── stylesheets/        # Per-page CSS files
│   │   ├── style.css           # Global/shared styles
│   │   ├── index.css           # Landing page styles
│   │   ├── header.css          # Header styles
│   │   ├── footer.css          # Footer styles
│   │   ├── login.css           # Login page styles
│   │   ├── register.css        # Register page styles
│   │   ├── dashboard.css       # Dashboard layout styles
│   │   ├── workout.css         # Workout page styles
│   │   ├── workoutdummy.css    # Workout template styles
│   │   ├── diet-info.css       # Diet info styles
│   │   ├── diet-info copy.css  # Diet info alternate styles
│   │   ├── meditation.css      # Meditation page styles
│   │   ├── blogs.css           # Blog page styles
│   │   └── about-us.css        # About Us page styles
│   │
│   ├── javascripts/        # Client-side JavaScript
│   │   ├── bmi.js              # BMI calculation logic (runs on profile page)
│   │   ├── dashboard.js        # Dashboard UI interactions (sidebar toggle, avatar)
│   │   └── script.js           # General/shared scripts
│   │
│   ├── images/             # Static image assets
│   │   ├── dashboardImages/    # Dashboard-specific images (male/female avatars, etc.)
│   │   ├── deitInfoImages/     # Diet information images
│   │   ├── musicImage/         # Music section images
│   │   ├── socials/            # Social media icons
│   │   └── workoutImages/      # Workout illustration images
│   │
│   └── music/              # Music files for the meditation/music section
│
└── docs/                   # Project documentation (this folder)
    ├── README.md
    ├── SETUP.md
    ├── PROJECT_STRUCTURE.md
    ├── API.md
    ├── DATABASE.md
    ├── FEATURES.md
    └── CONTRIBUTING.md
```

---

## Key File Details

### `app.js`
The central Express application file. Responsibilities:
- Loads environment variables via `dotenv`
- Configures EJS as the view engine
- Sets up `express-session` with a secret key
- Initializes and configures Passport.js for authentication
- Registers middleware: logger, JSON/URL-encoded body parsers, cookie parser, static files
- Mounts the two routers at `/` and `/users`
- Connects to MongoDB by calling `connectDB()`
- Defines 404 and generic error handlers

### `bin/www`
The Node.js HTTP server bootstrap. Sets the listening port (default: `3000`), creates the HTTP server from `app.js`, and handles startup errors.

### `db/db.js`
Exports an async `connectDB()` function that connects Mongoose to MongoDB using `process.env.MongoDB_URI`. Logs success or exits the process on failure.

### `routes/index.js`
Defines all GET and POST routes for the application. Acts as the controller layer — validates authentication via the `isLoggedIn` middleware before serving any dashboard routes, then fetches user data from MongoDB and passes it to EJS templates.

### `routes/users.js`
Defines the `User` Mongoose model. The schema includes: `email`, `username`, `password`, `age`, `gender`, `height`, `weight`. Uses `passport-local-mongoose` plugin for authentication helpers (`.authenticate()`, `.serializeUser()`, `.deserializeUser()`). Has a `pre('save')` hook to hash passwords with `bcryptjs`.

### `routes/multer.js`
Configures Multer for disk-based file uploads. Files are saved to `public/images/uploads/` with UUID-based filenames to avoid collisions.

### `routes/music.js`
Defines the `Music` Mongoose model with fields: `picture` (String), `user` (ObjectId ref to User), `name` (String).

### `public/javascripts/bmi.js`
Runs on the profile page after DOM load. Reads `weight` and `height` values from the page, converts height from feet to meters, computes BMI, displays the value, and categorizes it (Underweight / Normal / Overweight / Obese) with color-coded output.

### `public/javascripts/dashboard.js`
Handles dashboard UI interactions: toggles the sidebar dropdown menu on mobile, and swaps the human avatar image between male and female based on the user's gender stored in the DOM.
