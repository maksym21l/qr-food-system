# API Specification — QR Food System

**Version:** 1.1
**Base URL:** `https://api.qr-food-system.com/api`
**Format:** JSON

All endpoints except login require the header `Authorization: Bearer <token>`.

---

## HTTP Status Codes Used

| Code | Meaning |
|------|---------|
| 200  | OK — request successful |
| 201  | Created — new record created |
| 400  | Bad Request — wrong or missing data |
| 401  | Unauthorized — missing/invalid token or wrong credentials |
| 403  | Forbidden — role has no access, or student is inactive |
| 404  | Not Found — resource does not exist |
| 410  | Gone — QR code expired or already used |
| 422  | Unprocessable — business rule violated (e.g. insufficient funds) |

---

## Endpoints Overview

| Method | Endpoint | Who | Description |
|--------|----------|-----|-------------|
| POST | /auth/login | Staff | Login with email and password |
| POST | /auth/student-login | Student | Login with student code |
| POST | /auth/logout | All | End session |
| POST | /qr-sessions | Cook | Generate temporary QR code |
| POST | /qr-sessions/{qr_token}/scan | Student | Scan cook's QR code |
| GET | /qr-sessions/{session_id} | Cook | Check if a student scanned the QR |
| GET | /products | Cook | List available meals |
| POST | /orders | Cook | Create order and deduct balance |
| GET | /students/me | Student | Profile and balance |
| GET | /students/me/transactions | Student | Transaction history |
| GET | /reports/monthly | Accountant | Monthly report |
| GET | /reports/monthly/export | Accountant | Monthly report as CSV |
| POST / PUT | /admin/products | Administrator | Add / edit meals and prices |
| POST / PATCH | /admin/users | Administrator | Create / deactivate accounts |

---

## 1. Authentication

### POST /api/auth/login

Staff (cook, accountant, administrator) logs into the web interface.

**Request:**
```json
{
  "email": "olena@university.edu.ua",
  "password": "password123"
}
```

**Response 200:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "user_id": "1",
  "role": "cook"
}
```

**Response 400** — missing email or password
**Response 401** — wrong email or password

### POST /api/auth/student-login

Student logs into the mobile app with the student code.

**Request:**
```json
{
  "student_code": "ST-2021-0457"
}
```

**Response 200:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "student_id": "1"
}
```

**Response 401** — student code not found
**Response 403** — student is inactive (BR-05)

---

## 2. QR Identification

### POST /api/qr-sessions

Cook generates a temporary QR code for the next student.

**Response 201:**
```json
{
  "session_id": "S-1042",
  "qr_token": "QR-550e8400",
  "expires_at": "2025-10-14T12:32:00Z"
}
```

### POST /api/qr-sessions/{qr_token}/scan

Student scans the cook's QR code in the mobile app. The student is taken from the token.

**Response 200:**
```json
{
  "session_id": "S-1042",
  "status": "linked"
}
```

**Response 404** — invalid QR code
**Response 410** — QR code expired or already used (BR-07)
**Response 403** — student is inactive (BR-05)

### GET /api/qr-sessions/{session_id}

Cook's screen checks whether the student has scanned the QR.

**Response 200:**
```json
{
  "session_id": "S-1042",
  "status": "linked",
  "student": {
    "student_id": "1",
    "first_name": "Ivan",
    "last_name": "Petrenko",
    "group_name": "CS-21",
    "balance": 145.50
  }
}
```

While nobody has scanned the QR, `status` is `"waiting"` and `student` is `null`.

---

## 3. Products

### GET /api/products

Returns the list of available meals in the cafeteria.

**Response 200:**
```json
{
  "products": [
    {
      "product_id": "1",
      "name": "Borscht",
      "price": 25.00,
      "category": "first_course"
    },
    {
      "product_id": "2",
      "name": "Cutlet with mashed potatoes",
      "price": 45.00,
      "category": "main_dish"
    }
  ]
}
```

If there are no meals, an empty list is returned.

---

## 4. Orders

### POST /api/orders

Creates an order for the student linked to the QR session and deducts money from the balance.

**Request:**
```json
{
  "session_id": "S-1042",
  "items": [
    { "product_id": "1", "quantity": 1 },
    { "product_id": "2", "quantity": 1 }
  ]
}
```

**Response 201:**
```json
{
  "order_id": "55",
  "student_id": "1",
  "total_price": 70.00,
  "status": "completed",
  "remaining_balance": 75.50
}
```

**Response 422** — insufficient funds (BR-01), nothing is deducted
**Response 404** — session or product not found

---

## 5. Student

### GET /api/students/me/transactions

Returns the student's transaction history, newest first.

**Response 200:**
```json
{
  "transactions": [
    {
      "transaction_id": "901",
      "type": "payment",
      "amount": -70.00,
      "items": ["Borscht", "Cutlet with mashed potatoes"],
      "created_at": "2025-10-14T12:31:10Z"
    },
    {
      "transaction_id": "870",
      "type": "credit",
      "amount": 600.00,
      "items": [],
      "created_at": "2025-10-01T06:00:00Z"
    }
  ]
}
```

---

## 6. Reports

### GET /api/reports/monthly

Returns the monthly report for the accountant.

**Example:** `GET /api/reports/monthly?month=10&year=2025`

**Response 200:**
```json
{
  "month": 10,
  "year": 2025,
  "total_transactions": 342,
  "total_revenue": 15480.00
}
```

**Response 404** — no data for this period

### GET /api/reports/monthly/export

Same parameters as above. Returns the report as a `text/csv` file.
