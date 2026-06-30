# Project Context: Expense Manager Application

> Consolidated context file for AI coding assistants. Contains the full requirements, architecture, schema, API design, and task breakdown needed to implement this project. Treat this as the single source of truth.

---

## 1. Project Summary

**Project Name:** Yatra... *(N/A — separate project)* — this is the **Expense Manager Application**.

**What it is:** A web-based application for **individual users** to **manually track their daily personal expenses**. Strictly tracking-only — no budgeting, no recurring expenses, no bank integration, no multi-currency, no data export, no admin role.

**Primary user:** A single individual managing their own private expense data. No sharing, no multi-user collaboration, no admin oversight.

**Currency:** Fixed to **INR** only. No currency selection or conversion anywhere in the app.

**Platform:** Responsive web application (mobile-friendly UI), not a native mobile app.

---

## 2. Confirmed Technology Stack

| Layer | Technology |
|---|---|
| Front End | **Vanilla HTML, CSS, JavaScript** (no frameworks like React/Angular/Vue) |
| Back End | **Node.js + Express.js** |
| Database | **MongoDB** (Mongoose ODM recommended but not mandatory) |
| Auth | JWT (jsonwebtoken) + bcrypt for password hashing |
| Charting | Custom lightweight Canvas/SVG pie chart (no heavy charting library required) |

**Hard constraints (do not deviate):**
- No front-end framework — vanilla JS only.
- No relational database — MongoDB only.
- No multi-currency logic — INR only, hardcoded.
- No password reset / forgot password flow.
- No email verification on signup.
- No social login / OTP login — email + password only.
- No data export (CSV/PDF/Excel).
- No budgeting, spending limits, or alerts.
- No recurring expenses.
- No notifications/reminders.
- No admin role or cross-user data visibility.

---

## 3. Functional Scope

### In Scope
- User registration and login (email + password)
- Manual expense entry with: **Amount, Date, Category, Description (optional)**
- Fully user-defined (custom) categories — no predefined category list
- Edit/delete of any expense entry, **no time/age restriction**
- Expense list view: Category, Date, Amount, Description
- Filters: by Category, by Date Range, by Amount Range — combinable (logical AND)
- Pie chart of spending by Category, **dynamically reflecting active filters**

### Explicitly Out of Scope (do not build these)
- Budgeting / spending limits / alerts
- Recurring expenses
- Bank/SMS/email/OCR-based expense capture
- Multi-currency support
- Data export (CSV/PDF/Excel)
- Password reset, email verification
- Admin role, multi-user data sharing
- Native mobile apps
- Notifications/reminders

---

## 4. Business Rules

1. A user account is uniquely identified by email; no two accounts share an email.
2. A user may only access/modify their own data (categories, expenses). Strict per-user data isolation.
3. An expense must always belong to exactly one user and reference exactly one category owned by that same user.
4. Category names must be unique within a user's account, **case-insensitive**.
5. Category name cannot be blank/whitespace-only.
6. Categories are user-specific; none are predefined or shared.
7. Expense `amount` must be a positive number greater than zero.
8. Expense `date` must be a valid date (future dates permitted unless told otherwise).
9. Expense must reference a valid category owned by the same user.
10. `description` is optional, max length ~250 characters.
11. Expenses can be edited/deleted at any time — no lock period based on age.
12. All amounts are INR; no conversion or alternate currency display.
13. Combined filters (Category + Date Range + Amount Range) use logical **AND**.
14. The pie chart must always be derived from the same data set as the currently filtered expense list.
15. If a filter combination yields zero results, both list and chart must show an explicit empty state — never stale/default data.

---

## 5. System Architecture

Three-tier architecture:

```
[ Vanilla HTML/CSS/JS Client ]
        |  HTTPS / JSON (fetch)
        v
[ Node.js + Express REST API ]
   - Auth Controller
   - Category Controller
   - Expense Controller
   - Summary/Aggregation Controller
   - JWT Auth Middleware
        |  Mongoose ODM
        v
[ MongoDB ]
   - users
   - categories
   - expenses
```

**Auth flow:**
1. User submits email/password → `POST /api/auth/login`
2. Server validates, signs JWT (contains user ID), returns token
3. Client stores token, attaches as `Authorization: Bearer <token>` on every request
4. Express middleware verifies JWT, attaches `req.user.id`
5. All DB queries for categories/expenses are scoped to `req.user.id`

**Filtered list + chart flow:**
1. User applies filters (category/date range/amount range)
2. Client calls `GET /api/expenses?...filters` and `GET /api/expenses/summary?...filters` in parallel, same filter params
3. Server applies identical filter logic to both, scoped to authenticated user
4. Client renders filtered list + redraws pie chart from summary response

**Deployment note:** For MVP, Express can serve both the API and the static front-end assets from a single Node process. MongoDB can be a managed service (e.g., Atlas) or self-hosted.

---

## 6. Folder Structure

```
expense-manager/
│
├── backend/
│   ├── src/
│   │   ├── config/
│   │   │   ├── db.js                 # MongoDB connection setup
│   │   │   └── env.js                # Environment variable loader
│   │   │
│   │   ├── models/
│   │   │   ├── User.js               # User schema
│   │   │   ├── Category.js           # Category schema
│   │   │   └── Expense.js            # Expense schema
│   │   │
│   │   ├── controllers/
│   │   │   ├── authController.js     # Signup, login, logout logic
│   │   │   ├── categoryController.js # Category CRUD logic
│   │   │   └── expenseController.js  # Expense CRUD, filters, summary logic
│   │   │
│   │   ├── routes/
│   │   │   ├── authRoutes.js         # /api/auth/*
│   │   │   ├── categoryRoutes.js     # /api/categories/*
│   │   │   └── expenseRoutes.js      # /api/expenses/*
│   │   │
│   │   ├── middleware/
│   │   │   ├── authMiddleware.js     # JWT verification
│   │   │   ├── errorHandler.js       # Centralized error handling
│   │   │   └── validateRequest.js    # Request validation helpers
│   │   │
│   │   ├── utils/
│   │   │   ├── hashPassword.js       # bcrypt helpers
│   │   │   └── generateToken.js      # JWT helpers
│   │   │
│   │   └── app.js                    # Express app setup
│   │
│   ├── server.js                     # Entry point, starts the HTTP server
│   ├── package.json
│   └── .env                          # Environment variables (not committed)
│
├── frontend/
│   ├── index.html                    # Login/Signup landing page
│   ├── dashboard.html                # Main expense dashboard (list, filters, chart)
│   │
│   ├── css/
│   │   ├── base.css                  # Resets, typography, variables
│   │   ├── auth.css                  # Login/Signup page styles
│   │   └── dashboard.css             # Dashboard, list, filter, chart styles
│   │
│   ├── js/
│   │   ├── api.js                    # Centralized fetch() wrapper for API calls
│   │   ├── auth.js                   # Signup/login/logout logic
│   │   ├── categories.js             # Category creation/listing logic
│   │   ├── expenses.js               # Expense CRUD logic
│   │   ├── filters.js                # Filter UI state and query building
│   │   ├── chart.js                  # Pie chart rendering logic
│   │   └── main.js                   # Page bootstrap/init logic
│   │
│   └── assets/                       # Icons, images (if any)
│
├── docs/
│   └── project_context.md            # This file
│
└── README.md
```

---

## 7. Database Schema (MongoDB)

### 7.1 `users` Collection

| Field | Type | Constraints |
|---|---|---|
| `_id` | ObjectId | Primary key, auto-generated |
| `email` | String | Required, unique, lowercase, valid email format |
| `passwordHash` | String | Required, bcrypt-hashed, never returned in API responses |
| `createdAt` | Date | Auto-set on creation |
| `updatedAt` | Date | Auto-updated on modification |

Index: `{ email: 1 }` unique.

### 7.2 `categories` Collection

| Field | Type | Constraints |
|---|---|---|
| `_id` | ObjectId | Primary key, auto-generated |
| `userId` | ObjectId | Required, references `users._id`, indexed |
| `name` | String | Required, trimmed; unique per `userId`, case-insensitive |
| `createdAt` | Date | Auto-set on creation |

Index: `{ userId: 1, name: 1 }` unique, case-insensitive collation.

### 7.3 `expenses` Collection

| Field | Type | Constraints |
|---|---|---|
| `_id` | ObjectId | Primary key, auto-generated |
| `userId` | ObjectId | Required, references `users._id`, indexed |
| `categoryId` | ObjectId | Required, references `categories._id`; must belong to same `userId` |
| `amount` | Number | Required, must be > 0 |
| `date` | Date | Required, valid calendar date |
| `description` | String | Optional, max length 250 characters |
| `createdAt` | Date | Auto-set on creation |
| `updatedAt` | Date | Auto-updated on modification |

Indexes:
- `{ userId: 1, date: -1 }` — default sorted listing
- `{ userId: 1, categoryId: 1 }` — category filtering & pie chart aggregation
- `{ userId: 1, amount: 1 }` — amount range filtering

### 7.4 Relationships
- One user → many categories (1:N)
- One user → many expenses (1:N)
- One category → many expenses (1:N); an expense's category must belong to the same user as the expense

---

## 8. REST API Design

All endpoints except signup/login require `Authorization: Bearer <jwt>`. All responses JSON. All amounts in INR (no currency field needed).

### 8.1 Auth

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| POST | `/api/auth/signup` | Register with email + password | No |
| POST | `/api/auth/login` | Authenticate, returns JWT | No |
| POST | `/api/auth/logout` | (Optional) invalidate session | Yes |

### 8.2 Categories

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| POST | `/api/categories` | Create a custom category | Yes |
| GET | `/api/categories` | List authenticated user's categories | Yes |

### 8.3 Expenses

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| POST | `/api/expenses` | Create an expense | Yes |
| GET | `/api/expenses` | List expenses; supports filter query params | Yes |
| GET | `/api/expenses/:id` | Get single expense (must be owned by user) | Yes |
| PUT | `/api/expenses/:id` | Update an expense (no age restriction) | Yes |
| DELETE | `/api/expenses/:id` | Delete an expense (no age restriction) | Yes |
| GET | `/api/expenses/summary` | Category-wise aggregated totals (pie chart data); same filter params as above | Yes |

### 8.4 Filter Query Parameters (for `GET /api/expenses` and `GET /api/expenses/summary`)

| Param | Type | Description |
|---|---|---|
| `categoryId` | String / Array | Filter by one or more category IDs |
| `startDate` | ISO Date | Inclusive lower bound on expense date |
| `endDate` | ISO Date | Inclusive upper bound on expense date |
| `minAmount` | Number | Inclusive lower bound on amount |
| `maxAmount` | Number | Inclusive upper bound on amount |

Example: `GET /api/expenses?categoryId=64f1...&startDate=2026-06-01&endDate=2026-06-30&minAmount=100&maxAmount=5000`

### 8.5 Sample Payloads

**POST /api/auth/signup**
```json
// Request
{ "email": "user@example.com", "password": "SecurePass123" }

// Response 201
{ "message": "Account created successfully", "userId": "64f1a2b3c4d5e6f7a8b9c0d1" }
```

**POST /api/auth/login**
```json
// Request
{ "email": "user@example.com", "password": "SecurePass123" }

// Response 200
{
  "token": "<jwt-token>",
  "user": { "id": "64f1a2b3c4d5e6f7a8b9c0d1", "email": "user@example.com" }
}
```

**POST /api/expenses**
```json
// Request
{
  "amount": 1250,
  "date": "2026-06-28",
  "categoryId": "64f1b9c1c4d5e6f7a8b9c0d2",
  "description": "Grocery shopping"
}

// Response 201
{
  "id": "64f1c0d1c4d5e6f7a8b9c0d3",
  "amount": 1250,
  "date": "2026-06-28",
  "categoryId": "64f1b9c1c4d5e6f7a8b9c0d2",
  "description": "Grocery shopping",
  "createdAt": "2026-06-28T10:15:00.000Z",
  "updatedAt": "2026-06-28T10:15:00.000Z"
}
```

**GET /api/expenses/summary**
```json
// Response 200
{
  "totalAmount": 8500,
  "breakdown": [
    { "categoryId": "64f1b9...", "categoryName": "Food", "amount": 3200, "percentage": 37.6 },
    { "categoryId": "64f1c2...", "categoryName": "Travel", "amount": 2300, "percentage": 27.1 },
    { "categoryId": "64f1d4...", "categoryName": "Utilities", "amount": 3000, "percentage": 35.3 }
  ]
}
```

### 8.6 Standard Error Format

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Amount must be a positive number greater than zero."
  }
}
```

| HTTP Status | Usage |
|---|---|
| 200 | Successful GET/PUT/DELETE |
| 201 | Successful resource creation (POST) |
| 400 | Validation error |
| 401 | Missing/invalid auth token |
| 403 | Authenticated but not authorized for this resource |
| 404 | Resource not found |
| 409 | Conflict (duplicate email, duplicate category name) |
| 500 | Unexpected server error |

---

## 9. Non-Functional Requirements

- **Usability:** Responsive UI (desktop/tablet/mobile), single-page experience, clear inline validation errors.
- **Security:** Passwords hashed with bcrypt, HTTPS in production, every protected endpoint authenticated + scoped to owner, basic input sanitization against injection.
- **Performance:** Filter changes reflected in list/chart within ~2 seconds under normal load; should comfortably handle a few thousand expenses per user.
- **Reliability:** All CRUD operations reliably persisted before confirming success; destructive actions (delete) require explicit confirmation.
- **Maintainability:** Clear separation between frontend/backend/data layers; RESTful, predictable API conventions.
- **Compatibility:** Latest stable versions of Chrome, Firefox, Edge, Safari (desktop + mobile).

---

## 10. Epics → User Stories (with Priority & Dependencies)

### EPIC-1: User Authentication
- **US-1.1** (High, no deps): Sign up with email/password.
- **US-1.2** (High, depends on US-1.1): Log in with email/password.
- **US-1.3** (Medium, depends on US-1.2): Log out.
- **US-1.4** (High, depends on US-1.1, US-1.2): All API requests authenticated & scoped to user.

### EPIC-2: Category Management
- **US-2.1** (High, depends on EPIC-1): Create a custom category.
- **US-2.2** (High, depends on US-2.1): View list of categories.

### EPIC-3: Expense Management (CRUD)
- **US-3.1** (High, depends on US-2.1, US-1.2): Add new expense.
- **US-3.2** (High, depends on US-3.1): Edit expense (no age limit).
- **US-3.3** (High, depends on US-3.1): Delete expense (no age limit, with confirmation).

### EPIC-4: Expense Listing
- **US-4.1** (High, depends on US-3.1): View list of expenses (category, date, amount, description; sorted by date desc).

### EPIC-5: Filtering
- **US-5.1** (High, depends on US-4.1, US-2.1): Filter by category.
- **US-5.2** (High, depends on US-4.1): Filter by date range (inclusive, validated).
- **US-5.3** (Medium, depends on US-4.1): Filter by amount range (inclusive, validated).
- **US-5.4** (Medium, depends on US-5.1–5.3): Combine all filters (logical AND).
- **US-5.5** (Medium, depends on US-5.1–5.3): Clear all filters.

### EPIC-6: Data Visualization
- **US-6.1** (High, depends on US-4.1, US-2.1, US-3.1): Pie chart of spending by category.
- **US-6.2** (High, depends on US-6.1, US-5.1–5.3): Pie chart updates with active filters.
- **US-6.3** (Low, depends on US-6.1, US-6.2): Empty-state message when no chart data.

**Suggested build sequence:**
1. Sprint 1: EPIC-1 + EPIC-2
2. Sprint 2: EPIC-3 + EPIC-4
3. Sprint 3: EPIC-5 + EPIC-6

---

## 11. Engineering Task Checklist (per Story)

> Use this as an implementation checklist. Each story's tasks are split into Backend / Frontend / Database / Testing / Documentation.

### US-1.1 — Sign up
- **Backend:** `POST /api/auth/signup`; validate email format + password length (min 8); reject duplicate email; bcrypt-hash password; persist user.
- **Frontend:** Sign-up form; client-side validation; call API; show errors; redirect to login on success.
- **Database:** `users` schema; unique index on `email`.
- **Testing:** Validation unit tests; password-hash test; duplicate-email integration test; UI validation test.
- **Documentation:** Document signup endpoint; add notes to README.

### US-1.2 — Log in
- **Backend:** `POST /api/auth/login`; bcrypt compare; issue JWT; generic error on failure.
- **Frontend:** Login form; call API; store token; generic error display; redirect to dashboard.
- **Database:** Reuses `users` collection.
- **Testing:** Valid/invalid credential tests; end-to-end login test.
- **Documentation:** Document login endpoint.

### US-1.3 — Log out
- **Backend:** (Optional) token invalidation/blacklist.
- **Frontend:** Logout control; clear token; redirect to login.
- **Testing:** Logout clears session, blocks protected pages.
- **Documentation:** Document logout behavior.

### US-1.4 — Auth/authorization on all endpoints
- **Backend:** JWT auth middleware; scope all queries to `req.user.id`; 401/403 on violations.
- **Frontend:** Attach token to every request; redirect to login on 401.
- **Database:** Ensure `userId` indexed on `categories` and `expenses`.
- **Testing:** Unauthenticated rejection test; cross-user isolation test.
- **Documentation:** Document auth middleware/authorization model.

### US-2.1 — Create category
- **Backend:** `POST /api/categories`; trim + non-blank validation; case-insensitive duplicate check per user; persist with `userId`.
- **Frontend:** Add-category UI; call API; show errors; refresh category list.
- **Database:** `categories` schema; compound unique index `{userId, name}`.
- **Testing:** Blank-name rejection; duplicate detection; cross-user name reuse allowed.
- **Documentation:** Document create-category endpoint.

### US-2.2 — View categories
- **Backend:** `GET /api/categories` scoped to user.
- **Frontend:** Render category list; empty-state.
- **Testing:** Returns only own categories; empty-state test.
- **Documentation:** Document list endpoint.

### US-3.1 — Add expense
- **Backend:** `POST /api/expenses`; validate amount > 0, valid date, valid owned category, description length ≤250; persist.
- **Frontend:** Add-expense form; category dropdown; validation; call API; show result.
- **Database:** `expenses` schema; index `{userId, date}`.
- **Testing:** Invalid amount/date/category tests; successful creation test.
- **Documentation:** Document create-expense endpoint.

### US-3.2 — Edit expense
- **Backend:** `PUT /api/expenses/:id`; ownership check; same validations; update `updatedAt`.
- **Frontend:** Edit form/modal pre-filled; call API; refresh views.
- **Testing:** Edit old entry succeeds; cross-user edit rejected; invalid values rejected.
- **Documentation:** Document update endpoint.

### US-3.3 — Delete expense
- **Backend:** `DELETE /api/expenses/:id`; ownership check; permanent removal.
- **Frontend:** Delete control + confirmation dialog; refresh list/chart on success.
- **Testing:** Delete removes from list/filters/chart; cancel leaves unchanged; cross-user delete rejected.
- **Documentation:** Document delete endpoint.

### US-4.1 — View expense list
- **Backend:** `GET /api/expenses`; default sort by `date desc`; include total count/sum.
- **Frontend:** List/table UI; empty-state; summary display.
- **Testing:** Scoped-to-user test; sort-order test; empty-state test.
- **Documentation:** Document list endpoint response shape.

### US-5.1–5.3 — Filters (category / date range / amount range)
- **Backend:** Extend `GET /api/expenses` with `categoryId`, `startDate`/`endDate`, `minAmount`/`maxAmount` query params; validate range ordering.
- **Frontend:** Filter UI controls per type; re-fetch on change; validation errors for bad ranges.
- **Database:** Confirm indexes support filter queries efficiently.
- **Testing:** Each filter type tested independently for correct inclusive bounds and validation.
- **Documentation:** Document each filter's query parameters.

### US-5.4 — Combined filters
- **Backend:** Combine all active filters with logical AND in a single query.
- **Frontend:** Allow simultaneous filter selection; consolidate filter state.
- **Testing:** Combined and partial filter combination tests.
- **Documentation:** Document AND semantics.

### US-5.5 — Clear filters
- **Frontend:** Reset control; clears filter state; re-fetches unfiltered list/chart.
- **Testing:** Clear-filters restores full list/chart.
- **Documentation:** Document clear-filters UX.

### US-6.1 — Pie chart
- **Backend:** `GET /api/expenses/summary`; aggregation pipeline (`$match` + `$group` by `categoryId`).
- **Frontend:** Canvas/SVG pie chart rendering; labeled segments; distinguishable colors.
- **Testing:** Aggregation correctness; rendered proportions correctness.
- **Documentation:** Document summary endpoint schema.

### US-6.2 — Chart respects filters
- **Backend:** Extend summary endpoint with same filter params as expense list.
- **Frontend:** Re-fetch/re-render chart on filter change.
- **Testing:** Chart data matches filtered list for same filter set; reset restores full chart.
- **Documentation:** Document filter-aware summary behavior.

### US-6.3 — Empty chart state
- **Backend:** Return explicit empty result (not error) when no data matches.
- **Frontend:** Empty-state placeholder in chart area; no stale data shown.
- **Testing:** Empty filtered result triggers correct empty-state UI.
- **Documentation:** Document empty-state behavior.

---

## 12. Future Scope (Do NOT build now — for awareness only)

- Forgot password / password reset, email verification, social/OTP login
- Recurring expenses, receipt OCR, bank/SMS/email import
- Budgeting, spending limits, alerts/notifications
- Multi-currency support
- Data export (CSV/PDF/Excel)
- Additional charts (trend lines, monthly bar charts)
- Expense sharing/splitting between users
- Native mobile apps
- Admin role (system-level monitoring only, never user financial data)

---

## 13. Instructions for the AI Coding Assistant

When generating code for this project:

1. Strictly use the confirmed stack: **vanilla HTML/CSS/JS, Node.js + Express, MongoDB**. Do not introduce frontend frameworks, alternate databases, or ORMs not listed here without flagging it first.
2. Follow the folder structure in Section 6 exactly, unless there is a strong technical reason to deviate — and if so, state the reason.
3. Implement features in the suggested build sequence (Section 10): Auth + Categories → Expense CRUD + Listing → Filtering + Visualization.
4. Enforce every business rule in Section 4 at the backend (server-side validation is mandatory even if client-side validation also exists).
5. Match the REST API contract in Section 8 exactly (routes, methods, request/response shapes, status codes) so the frontend and backend stay in sync.
6. Do not implement anything listed in Section 12 (Future Scope) or in the "Out of Scope" list in Section 3 unless explicitly instructed otherwise in a future prompt.
7. Use the Engineering Task Checklist (Section 11) as the implementation plan/checklist per story.
