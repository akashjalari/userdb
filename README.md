# UserDB — Beginner Full Stack Learning Project

A simple full-stack app to learn how to manually connect a PostgreSQL database  
using Node.js + Express + Prisma ORM.

---

## Folder Structure

```
userdb-project/
├── frontend/
│   ├── index.html     ← The webpage (UI)
│   ├── style.css      ← All styling
│   └── app.js         ← JavaScript that talks to the backend
│
├── backend/
│   ├── server.js      ← Express server with API routes
│   ├── package.json   ← Lists all npm packages needed
│   ├── .env           ← YOUR DATABASE URL GOES HERE (never push to GitHub!)
│   ├── .gitignore     ← Tells Git to ignore node_modules and .env
│   └── prisma/
│       └── schema.prisma  ← Defines your database table structure
│
└── README.md          ← This file
```

---

## How The App Works (Big Picture)

```
[Browser / Frontend]
      |
      | User fills form → clicks "Save User"
      | app.js sends:  POST http://localhost:3000/users
      ↓
[Express Backend — server.js]
      |
      | Receives the request
      | Validates the data
      | Calls prisma.user.create(...)
      ↓
[Prisma ORM]
      |
      | Converts your JS code into SQL
      | Runs: INSERT INTO "User" (name, age, ...) VALUES (...)
      ↓
[PostgreSQL Database — Neon or local]
      |
      | Saves the user row
      | Returns the new user
      ↑
[Prisma → Express → Frontend]
      |
      | app.js receives the response
      | Shows "User saved!" message
      | Refreshes the user list
```

---

## STEP-BY-STEP SETUP GUIDE

### STEP 1 — Open the backend folder in VS Code

```bash
cd userdb-project/backend
code .
```

---

### STEP 2 — Install all dependencies

This reads package.json and installs Express, Prisma, CORS, and Nodemon.

```bash
npm install
```

You will see a `node_modules/` folder appear. This contains all the packages.

**What each package does:**
| Package | Purpose |
|---|---|
| `express` | Creates the web server and API routes |
| `@prisma/client` | The auto-generated code that talks to your DB |
| `prisma` | The CLI tool (run migrations, generate client) |
| `cors` | Allows frontend on a different port to call the backend |
| `nodemon` | Restarts the server automatically when you save files |

---

### STEP 3 — Connect Your Database (IMPORTANT!)

**This is the manual step you need to do yourself.**

#### Option A: Use Neon (Free cloud PostgreSQL — Recommended)

1. Go to **https://neon.tech** and sign up for free
2. Click **"New Project"** → give it any name (e.g., `userdb`)
3. After creation, go to **"Connection Details"** (or "Dashboard")
4. Find the **"Connection string"** — it looks like:
   ```
   postgresql://username:password@ep-something.us-east-2.aws.neon.tech/neondb?sslmode=require
   ```
5. Copy that entire string

#### Option B: Local PostgreSQL

If you have PostgreSQL installed locally, your URL looks like:
```
postgresql://postgres:yourpassword@localhost:5432/userdb
```

#### Now paste it into your .env file:

Open `backend/.env` and replace the empty string:

```env
# BEFORE (empty):
DATABASE_URL=""

# AFTER (your real URL):
DATABASE_URL="postgresql://username:password@host/dbname?sslmode=require"
```

Save the file.

---

### STEP 4 — Initialize Prisma

Tell Prisma where to look for your schema (you only do this once, it's already set up in this project, but good to know):

```bash
# This was already done — no need to run this
# npx prisma init
```

---

### STEP 5 — Run Prisma Migration

This creates the actual table in your database based on the schema.

```bash
npx prisma migrate dev --name init
```

**What this command does, step by step:**
1. Reads your `DATABASE_URL` from `.env`
2. Connects to your PostgreSQL database
3. Reads `prisma/schema.prisma` to understand your data model
4. Generates a SQL file like:
   ```sql
   CREATE TABLE "User" (
     "id" SERIAL NOT NULL,
     "name" TEXT NOT NULL,
     "age" INTEGER NOT NULL,
     "phoneNumber" TEXT NOT NULL,
     "createdAt" TIMESTAMP(3) NOT NULL DEFAULT CURRENT_TIMESTAMP,
     CONSTRAINT "User_pkey" PRIMARY KEY ("id")
   );
   ```
5. Runs that SQL on your database
6. Creates a `prisma/migrations/` folder to track history
7. Runs `prisma generate` automatically

**Expected output:**
```
Environment variables loaded from .env
Prisma schema loaded from prisma/schema.prisma
Datasource "db": PostgreSQL database, schema "public"

✔ Generated Prisma Client
```

---

### STEP 6 — Generate Prisma Client

This generates the JavaScript code that lets you use `prisma.user.create()` etc.

```bash
npx prisma generate
```

**When to run this:**
- After running `migrate dev` (it runs automatically)
- Any time you change `schema.prisma`
- After a fresh `npm install`

---

### STEP 7 — Start the Backend Server

```bash
npm run dev
```

This runs `nodemon server.js`.  
**Nodemon** watches your files — when you save `server.js`, it restarts automatically.

**Expected output:**
```
[nodemon] starting `node server.js`
========================================
  UserDB server running on port 3000
  Open: http://localhost:3000
========================================
```

Test it by opening: **http://localhost:3000**  
You should see a JSON message: `"UserDB backend is running!"`

---

### STEP 8 — Open the Frontend

Open `frontend/index.html` in your browser.

**Option A:** Just double-click `index.html` in your file explorer  
**Option B:** Use the VS Code **Live Server** extension:
  - Install "Live Server" from the VS Code Extensions panel
  - Right-click `index.html` → **"Open with Live Server"**

---

### STEP 9 — Test the App

1. Fill in Name, Age, and Phone Number
2. Click **"Save User"**
3. You should see a success message
4. Click **"Refresh List"** to see the saved user

---

### STEP 10 — View Data in Your Database

#### Option A: Prisma Studio (Visual GUI — Easiest)

```bash
npx prisma studio
```

This opens a browser tab at `http://localhost:5555`  
You can see all your tables and rows in a nice interface.

#### Option B: Neon Dashboard

1. Log in to **https://neon.tech**
2. Open your project
3. Click **"Tables"** or **"SQL Editor"**
4. Run: `SELECT * FROM "User";`

#### Option C: Terminal (psql)

```bash
psql "your-database-url-here"
SELECT * FROM "User";
```

---

## Testing APIs Without the Frontend

You can test the backend directly using these tools:

### Option A: curl (Terminal)

```bash
# Create a user
curl -X POST http://localhost:3000/users \
  -H "Content-Type: application/json" \
  -d '{"name": "Ravi", "age": 28, "phoneNumber": "9876543210"}'

# Get all users
curl http://localhost:3000/users
```

### Option B: Thunder Client (VS Code Extension)

1. Install **"Thunder Client"** from Extensions
2. Click the Thunder Client icon in the sidebar
3. Create a new request:
   - Method: `POST`
   - URL: `http://localhost:3000/users`
   - Body → JSON:
     ```json
     {
       "name": "Anjali",
       "age": 22,
       "phoneNumber": "9123456789"
     }
     ```
4. Click **Send**

### Option C: Postman

Same as Thunder Client but a separate app. Download at https://postman.com

---

## Common Errors & Fixes

| Error | Cause | Fix |
|---|---|---|
| `Cannot connect to backend` | Server not running | Run `npm run dev` |
| `Error: Environment variable not found: DATABASE_URL` | .env is empty | Paste your DB URL in .env |
| `P1001: Can't reach database server` | Wrong URL or DB is paused | Check URL, wake up Neon DB |
| `Cannot find module '@prisma/client'` | Client not generated | Run `npx prisma generate` |
| `Table does not exist` | Migration not run | Run `npx prisma migrate dev --name init` |
| `CORS error in browser` | cors not working | Make sure `app.use(cors())` is in server.js |

---

## Key Concepts Explained

### What is an API?
An API (Application Programming Interface) is a way for two programs to talk to each other.  
In this app, the frontend and backend talk via HTTP API requests:
- `POST /users` = "Please save this user"
- `GET /users` = "Please give me all users"

### What is Express?
Express is a Node.js framework that makes it easy to create a web server.  
Without Express, you'd need to write complex low-level Node.js code.  
With Express, you just write: `app.post("/users", ...)` and you're done.

### What is Prisma?
Prisma is an ORM (Object-Relational Mapper). It:
- Reads your `schema.prisma` file to understand your data structure
- Generates JavaScript code that matches your schema
- Converts JS method calls into SQL queries automatically
- Means you never have to write raw SQL (unless you want to)

### What is a Migration?
A migration is a snapshot of database changes over time.  
When you change your schema (add a field, rename a column), you create a new migration.  
Prisma stores these in `prisma/migrations/` so your database changes are tracked.

### What does `async/await` mean?
Database operations take time (they go over the network).  
`async/await` lets us wait for them without freezing the server.  
`await prisma.user.findMany()` means "wait here until the database responds, then continue."

---

## Scripts Reference

| Command | What it does |
|---|---|
| `npm install` | Installs all packages |
| `npm run dev` | Starts server with nodemon (auto-restarts) |
| `npm start` | Starts server without nodemon |
| `npx prisma migrate dev --name init` | Creates DB tables from schema |
| `npx prisma generate` | Generates Prisma Client JS code |
| `npx prisma studio` | Opens visual DB browser at port 5555 |
| `npx prisma db push` | Pushes schema changes without migration history |

---

Happy coding! Start with Step 1 and go one step at a time.  
If something breaks, check the terminal for error messages — they usually tell you exactly what went wrong.
