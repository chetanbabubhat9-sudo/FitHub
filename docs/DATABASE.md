# Database Documentation

FitHub uses **MongoDB** as its database with **Mongoose** as the ODM (Object Document Mapper).

---

## Table of Contents

- [Connection](#connection)
- [Models](#models)
  - [User Model](#user-model)
  - [Music Model](#music-model)
- [Relationships](#relationships)
- [Indexes](#indexes)

---

## Connection

**File:** `db/db.js`

```javascript
const mongoose = require("mongoose");

const connectDB = async () => {
    try {
        await mongoose.connect(process.env.MongoDB_URI);
        console.log("Connection successful to DB");
    } catch (error) {
        console.error("Database Connection failed", error);
        process.exit(1);
    }
};

module.exports = connectDB;
```

- The connection string is loaded from the `MongoDB_URI` environment variable.
- On failure, the process exits to prevent the server from running without a database.
- `connectDB()` is called in `app.js` after all middleware is registered.

**Default local URI:**
```
mongodb://localhost:27017/fithub
```

---

## Models

### User Model

**File:** `routes/users.js`  
**Mongoose Model Name:** `User`  
**Collection Name:** `users`

#### Schema Definition

| Field      | Type    | Required | Unique | Description                              |
|------------|---------|----------|--------|------------------------------------------|
| `email`    | String  | Yes      | Yes    | User's email address (stored lowercase)  |
| `username` | String  | Yes      | Yes    | Unique username used for login           |
| `password` | String  | Yes      | No     | Bcrypt-hashed password                   |
| `age`      | Number  | Yes      | No     | User's age in years                      |
| `gender`   | String  | Yes      | No     | `"male"` or `"female"`                   |
| `height`   | String  | Yes      | No     | Height in feet (e.g., `"5.8"`)           |
| `weight`   | Number  | Yes      | No     | Weight in kilograms                      |

> **Note:** The `username` and `password` fields are also managed internally by `passport-local-mongoose`, which adds additional authentication-related fields (salt, hash) to the document.

#### Password Hashing Hook

A `pre('save')` middleware runs before every save operation. If the `password` field has been modified, it hashes the password using `bcryptjs` with a salt rounds factor of `10`.

```javascript
userSchema.pre('save', function (next) {
    const user = this;
    if (!user.isModified('password')) return next();

    bcrypt.hash(user.password, 10, function (err, hashedPassword) {
        if (err) return next(err);
        user.password = hashedPassword;
        next();
    });
});
```

#### Passport Plugin

```javascript
userSchema.plugin(passportLocalMongoose);
```

This plugin adds:
- `.register(user, password)` — static method for registering users
- `.authenticate()` — static method for Passport local strategy
- `.serializeUser()` — Passport session serialization
- `.deserializeUser()` — Passport session deserialization

#### Example Document

```json
{
  "_id": "65f1a2b3c4d5e6f7a8b9c0d1",
  "email": "john@example.com",
  "username": "johndoe",
  "password": "$2b$10$hashedpasswordstring...",
  "age": 22,
  "gender": "male",
  "height": "5.9",
  "weight": 70,
  "__v": 0
}
```

---

### Music Model

**File:** `routes/music.js`  
**Mongoose Model Name:** `music`  
**Collection Name:** `musics`

#### Schema Definition

| Field     | Type     | Required | Description                                   |
|-----------|----------|----------|-----------------------------------------------|
| `picture` | String   | No       | Path or URL to the music cover image          |
| `user`    | ObjectId | No       | Reference to the `User` document (owner)      |
| `name`    | String   | No       | Name/title of the music track                 |

```javascript
const musicSchema = new mongoose.Schema({
    picture: String,
    user: {
        type: mongoose.Schema.Types.ObjectId,
        ref: "user",
    },
    name: String,
});
```

#### Example Document

```json
{
  "_id": "65f1a2b3c4d5e6f7a8b9c0d2",
  "picture": "/images/musicImage/cover.jpg",
  "user": "65f1a2b3c4d5e6f7a8b9c0d1",
  "name": "Calm Focus"
}
```

---

## Relationships

```
User  (1) ──────── (Many)  Music
       └── _id referenced in music.user
```

Each `Music` document optionally belongs to a `User` via the `user` field (ObjectId reference). This allows per-user music association.

---

## Indexes

MongoDB automatically creates indexes for:
- `User.email` — unique index (enforced by `unique: true` in schema)
- `User.username` — unique index (enforced by `unique: true` in schema + passport-local-mongoose)

These ensure no two users can have the same email or username, and provide fast lookup performance for authentication queries.
