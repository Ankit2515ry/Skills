# Node.js & Express Backend — Complete Production Notes

> **Category:** `JavaScript` (Backend)  
> **Scope:** Client-Server Architecture, Node.js/NPM & CommonJS vs. ESM, Express & Middlewares, `asyncHandler` & `ApiError`, HTTP Methods/Headers/Status Codes, MongoDB & Mongoose Models, `bcrypt` + JWT Auth (Cookies vs. Bearer Headers), Multer + Cloudinary Uploads, Aggregation Pipelines, and Modular Architecture.

---

## 1. Quick Overview (What & Why)
* **What it is:** A JavaScript backend uses a JS runtime (**Node.js**, Deno, or Bun) with a web framework (**Express.js**) and a database (**MongoDB** with **Mongoose** ODM, or PostgreSQL/MySQL) to expose REST APIs.
* **Request Lifecycle:**
  ```text
  Client → CORS → Body/Cookie Parsers → Auth Middleware → asyncHandler(Controller) → Model/DB → Response (or Global Error Middleware)
  ```

---

## 2. Node.js, NPM, Modules & Project Setup

### 2.1 CommonJS vs. ES Modules
| Feature | CommonJS (Default) | ES Modules (`"type": "module"` in `package.json`) |
| :--- | :--- | :--- |
| **Import / Export** | `const x = require('./x')` / `module.exports = x` | `import x from './x.js'` / `export default x` |
| **File Extension** | Optional (`.js`) | **Mandatory** (`./app.js`) |

### 2.2 Industry-Standard Folder Structure
```text
backend/
├── public/                 # Temporary local files / static assets
├── src/
│   ├── controllers/        # Business logic (req -> res)
│   ├── db/                 # DB connection (index.js)
│   ├── middlewares/        # Auth (verifyJWT), multer, global error handler
│   ├── models/             # Mongoose schemas & models
│   ├── routes/             # Express routers (/api/v1/...)
│   ├── utils/              # asyncHandler.js, apiError.js, cloudinary.js
│   ├── app.js              # Express app + global middlewares (NO app.listen here)
│   ├── constants.js        # Fixed enums, DB_NAME (no magic strings)
│   └── index.js            # Entry point: load .env, connectDB(), app.listen()
├── .env                    # Secrets (NEVER push to Git)
├── .env.sample             # Template of required env keys (safe to push)
├── .gitignore              # node_modules/, .env, dist/, logs/
├── .prettierrc             # Code formatting rules
└── package.json            # "dev": "nodemon -r dotenv/config src/index.js"
```

### 2.3 Connecting to MongoDB Safely
* Always wrap DB connection in `async/await` + `try/catch` (network latency/failures are unpredictable) and **wait for DB before `app.listen()`**.
* Load `.env` as early as possible (or via `nodemon -r dotenv/config src/index.js`).

---

## 3. Express App, Middlewares & Error Handling

### 3.1 Global Middleware Setup (`src/app.js`)
```js
import express from 'express';
import cors from 'cors';
import cookieParser from 'cookie-parser';

const app = express();

app.use(cors({ origin: process.env.CORS_ORIGIN, credentials: true })); // Allow cookies
app.use(express.json({ limit: '16kb' }));                              // Parse JSON body
app.use(express.urlencoded({ extended: true, limit: '16kb' }));        // Parse form data
app.use(express.static('public'));                                     // Serve static files
app.use(cookieParser());                                               // Read req.cookies
```
* **`next()`:** Acts as a green flag to pass control to the next middleware/controller. If you don't call `next()` or send a response, the request hangs!
* **CORS & Dev Proxy:** In development, Vite (`vite.config.js` `server.proxy`) or CRA (`"proxy"` in `package.json`) forwards `/api` requests to `localhost:5000` to avoid CORS. In production, configure `cors({ origin })`.

### 3.2 `asyncHandler` & Custom `ApiError`
Express v4 does **not** catch rejected promises inside `async` route handlers automatically. Wrap every controller in `asyncHandler`:
```js
// utils/asyncHandler.js
const asyncHandler = (fn) => (req, res, next) =>
  Promise.resolve(fn(req, res, next)).catch(next);

// utils/apiError.js
class ApiError extends Error {
  constructor(statusCode, message = 'Something went wrong') {
    super(message);
    this.statusCode = statusCode;
    Error.captureStackTrace(this, this.constructor);
  }
}
```
* **Global Error Middleware (4 parameters!):** Must be registered **LAST** in `app.js`:
  ```js
  app.use((err, req, res, next) => {
    res.status(err.statusCode || 500).json({
      success: false,
      message: err.message,
      stack: process.env.NODE_ENV === 'development' ? err.stack : undefined,
    });
  });
  ```

---

## 4. HTTP Crash Course (Methods, Headers & Status Codes)

| Method | Purpose | Status Code | Meaning |
| :--- | :--- | :--- | :--- |
| **`GET`** | Retrieve resource | **`200` / `201`** | OK / Created |
| **`POST`** | Create resource | **`400`** | Bad Request (validation failed) |
| **`PUT`** | Replace entire resource | **`401` / `403`** | Unauthorized (no/bad token) / Forbidden (no permission) |
| **`PATCH`** | Partial update (e.g., `/update-avatar`) | **`404` / `409`** | Not Found / Conflict (user already exists) |
| **`DELETE`** | Remove resource | **`500` / `504`** | Internal Server Error / Gateway Timeout |

* **Key Headers:** `Accept: application/json`, `Content-Type`, `Authorization: Bearer <token>`, `Cookie`, `Cache-Control`, `Access-Control-Allow-Origin`. *(Avoid deprecated `X-` prefix).*
* **HTTPS:** HTTP + SSL/TLS — encrypts traffic against MITM attacks (mandatory for `secure: true` cookies).

---

## 5. MongoDB, Mongoose Models & Aggregation Pipelines

### 5.1 Schema Design Best Practices
* MongoDB auto-creates `_id` and pluralizes/lowercases model names (`'User'` → `users`).
* **Relationships:** Store `mongoose.Schema.Types.ObjectId` with `ref: 'User'` (enable `.populate()`). For many-to-many (e.g., `Subscription`: `subscriber` → `User`, `channel` → `User`), use a **separate collection** instead of growing arrays inside `User`.
* **`enum`:** Restrict allowed values (`enum: ['pending', 'shipped', 'delivered']`).
* **Passwords:** Always store as `String` (never `Number`), set `select: false` so queries don't leak it, and hash with `bcrypt` (`saltRounds = 10`) inside a `pre('save')` hook.
* **Images/Videos:** **Never** store binary `Buffer`s in MongoDB — upload to **Cloudinary / AWS S3** and store only the `url` string.

### 5.2 MongoDB Aggregation Pipeline
Runs inside MongoDB (much faster than fetching all rows and using `.reduce()` in JS). **Always returns an Array** (`result[0]`):
```js
const channel = await User.aggregate([
  { $match: { username: username.trim() } }, // Filter
  {
    $lookup: {                               // Left outer join (can include nested pipeline!)
      from: 'subscriptions',
      localField: '_id',
      foreignField: 'channel',
      as: 'subscribers',
    },
  },
  {
    $addFields: {
      subscriberCount: { $size: '$subscribers' },
      isSubscribed: {
        $cond: {
          if: { $in: [new mongoose.Types.ObjectId(req.user?._id), '$subscribers.subscriber'] },
          then: true,
          else: false,
        },
      },
    },
  },
  { $project: { fullname: 1, avatar: 1, subscriberCount: 1, isSubscribed: 1 } }, // 1 = include, 0 = exclude
]);
```
> **Gotcha:** `req.user._id` from JWT is a **string**, while MongoDB `_id` is an **ObjectId**. Always wrap with `new mongoose.Types.ObjectId(req.user._id)` inside `$match` / `$in` aggregations! Use `$first: '$ownerDetails'` to unwrap single-item `$lookup` arrays.

---

## 6. Authentication (JWT + Cookies + Bearer Headers)

* **Access Token:** Short-lived (`1d`), sent on every API request.
* **Refresh Token:** Long-lived (`10d`), stored in **both DB and `httpOnly` cookie**, used at `POST /api/v1/users/refresh-token` to issue a new Access Token (and rotated on use to prevent reuse attacks).
* **Hybrid Auth Middleware (supports Web Cookies + Mobile `Authorization` Headers):**
  ```js
  const token =
    req.cookies?.accessToken ||
    req.header('Authorization')?.replace('Bearer ', '');
  if (!token) throw new ApiError(401, 'Unauthorized');
  req.user = jwt.verify(token, process.env.ACCESS_TOKEN_SECRET);
  next();
  ```
* **Logout:** Clear `accessToken` & `refreshToken` cookies and `$unset` / set `refreshToken: undefined` in MongoDB.

---

## 7. File Uploads (Multer + Cloudinary Two-Step Pattern)

1. **Multer (`multer.middleware.js`):** Parses `multipart/form-data` (`upload.single('avatar')`, `upload.array()`, `upload.fields([...])`) and saves temporarily to `public/temp/`.
2. **Cloudinary (`cloudinary.js`):** Uploads local file to Cloudinary (`cloudinary.uploader.upload(localPath)`), gets back `secure_url`, and **deletes the temp file** with `fs.unlinkSync(localPath)` (even if upload fails!).
3. Access uploaded path safely with optional chaining: `req.files?.avatar?.[0]?.path`.

---

## 8. Quick Revision Cheat Sheet

| Question / Pattern | Rule of Thumb |
| :--- | :--- |
| **Update Profile vs Avatar vs Password** | Always keep as **separate** endpoints (`PATCH /update-profile`, `PATCH /update-avatar`, `POST /change-password`) |
| **Hide sensitive fields** | `.select('-password -refreshToken')` on queries + `select: false` on schema |
| **`user.save({ validateBeforeSave: false })`** | Use when updating only `refreshToken` so required-field validators don't re-trigger |
| **Pagination on feeds** | Use `mongoose-aggregate-paginate-v2` with `Video.aggregatePaginate(pipeline, { page, limit })` |
| **Cookies vs `localStorage`** | `httpOnly: true, secure: true` cookies for web (XSS-safe); `Authorization: Bearer` + Secure Storage for mobile |
