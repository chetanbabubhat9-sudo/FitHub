# API Reference

All routes are defined in `routes/index.js`. The application uses **server-side rendering** (EJS templates) — most routes return rendered HTML pages, not JSON.

---

## Table of Contents

- [Public Routes](#public-routes)
- [Authentication Routes](#authentication-routes)
- [Dashboard Routes (Protected)](#dashboard-routes-protected)
- [Authentication Middleware](#authentication-middleware)

---

## Public Routes

These routes are accessible without being logged in.

### `GET /`

Renders the landing (home) page.

- **View:** `views/index.ejs`
- **Auth Required:** No

---

### `GET /aboutus`

Renders the About Us page introducing the project and authors.

- **View:** `views/about-us.ejs`
- **Auth Required:** No

---

### `GET /login`

Renders the login form.

- **View:** `views/login.ejs`
- **Auth Required:** No

---

### `GET /register`

Renders the registration form.

- **View:** `views/register.ejs`
- **Auth Required:** No

---

### `GET /blogs`

Renders the blogs / articles page.

- **View:** `views/blogs.ejs`
- **Auth Required:** No

---

## Authentication Routes

### `POST /register`

Registers a new user account.

- **Auth Required:** No
- **Body Parameters:**

| Field      | Type   | Required | Description                     |
|------------|--------|----------|---------------------------------|
| `username` | String | Yes      | Unique username                 |
| `email`    | String | Yes      | User's email address            |
| `age`      | Number | Yes      | User's age                      |
| `gender`   | String | Yes      | `"male"` or `"female"`          |
| `height`   | String | Yes      | Height (in feet, e.g. `"5.8"`)  |
| `weight`   | Number | Yes      | Weight in kg                    |
| `password` | String | Yes      | Plaintext password (hashed before save) |

- **On Success:** Authenticates the user locally and redirects to `GET /dashboard/profile`
- **On Failure:** Returns a 500 error

**Flow:**
1. Creates a new `User` document from the form data
2. Calls `userModel.register(userData, password)` (passport-local-mongoose handles password hashing)
3. Authenticates the session with `passport.authenticate("local")`
4. Redirects to the profile dashboard

---

### `POST /login`

Authenticates an existing user.

- **Auth Required:** No
- **Body Parameters:**

| Field      | Type   | Required | Description       |
|------------|--------|----------|-------------------|
| `username` | String | Yes      | Registered username |
| `password` | String | Yes      | Account password  |

- **On Success:** Redirects to `GET /dashboard/profile`
- **On Failure:** Redirects back to `GET /login`

---

### `GET /logout`

Logs out the current user and destroys the session.

- **Auth Required:** Yes (no-op if not logged in)
- **On Success:** Redirects to `GET /`

---

## Dashboard Routes (Protected)

All dashboard routes require the user to be authenticated. Unauthenticated requests are redirected to `GET /login` by the `isLoggedIn` middleware.

Each route fetches the current user's data from MongoDB using `req.session.passport.user` (the stored username) and passes it to the EJS template as `{ user }`.

---

### `GET /dashboard/profile`

Renders the user's personal profile page.

- **View:** `views/profile.ejs`
- **Auth Required:** Yes
- **Template Data:** `user` — full User document
- **Notable behavior:** The page includes `bmi.js` which reads `user.weight` and `user.height` from the DOM and displays the calculated BMI with a health category and color indicator.

---

### `GET /dashboard/workout`

Renders the workout selection page where users choose a difficulty level.

- **View:** `views/workout.ejs`
- **Auth Required:** Yes
- **Template Data:** `user`

---

### `GET /dashboard/workout/beginner`

Renders the beginner-level workout plan.

- **View:** `views/beginner.ejs`
- **Auth Required:** Yes
- **Template Data:** `user`

---

### `GET /dashboard/workout/intermediate`

Renders the intermediate-level workout plan.

- **View:** `views/intermediate.ejs`
- **Auth Required:** Yes
- **Template Data:** `user`

---

### `GET /dashboard/workout/advance`

Renders the advanced-level workout plan.

- **View:** `views/advance.ejs`
- **Auth Required:** Yes
- **Template Data:** `user`

---

### `GET /dashboard/diet-info`

Renders the diet and nutrition information page.

- **View:** `views/diet-info.ejs`
- **Auth Required:** Yes
- **Template Data:** `user`

---

### `GET /dashboard/meditation`

Renders the meditation and mindfulness page.

- **View:** `views/meditation.ejs`
- **Auth Required:** Yes
- **Template Data:** `user`

---

### `GET /dashboard/progress-tracker`

Renders the progress tracking page.

- **View:** `views/progress-tracker.ejs`
- **Auth Required:** Yes
- **Template Data:** `user`

---

## Authentication Middleware

### `isLoggedIn(req, res, next)`

Defined at the bottom of `routes/index.js`. Checks if the current request has an authenticated session using Passport's `req.isAuthenticated()`.

```javascript
function isLoggedIn(req, res, next) {
  if (req.isAuthenticated()) return next();
  res.redirect("/login");
}
```

- If authenticated → calls `next()` to proceed to the route handler
- If not authenticated → redirects to `/login`

Applied to all `/dashboard/*` routes.
