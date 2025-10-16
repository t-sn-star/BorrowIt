# BORROWIT - Backend

A Node.js + Express + MongoDB backend for a community borrowing app (BORROWIT).

Features
- JWT authentication (register/login)
- Password hashing with bcrypt
- Role-based access (user/admin)
- Item CRUD, borrow/return flow
- Kind points awarded to lenders

Getting started

1. Copy `.env.example` to `.env` and set values (MONGO_URI, JWT_SECRET)

2. Install dependencies (PowerShell on Windows):

```powershell
cd "c:\Users\thanu\OneDrive\Desktop\BorrowIt"
npm install
```

3. Run in development:

```powershell
npm run dev
```

API Endpoints (quick)

- POST /api/auth/register { name, email, password } -> { token, user }
- POST /api/auth/login { email, password } -> { token, user }
- GET /api/users/me -> profile (Authorization: Bearer <token>)

Items
- GET /api/items
- GET /api/items/:id
- POST /api/items (protected) { name, category, description, condition }
- PUT /api/items/:id (protected owner/admin)
- DELETE /api/items/:id (protected owner/admin)
- POST /api/items/:id/borrow (protected)
- POST /api/items/:id/return (protected borrower/admin)

Notes
- This backend is modular and API-focused; it is ready to connect to a React frontend.
- For testing with curl or Postman, include the Authorization header for protected routes:
  Authorization: Bearer <token>

