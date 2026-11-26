# API Специфікація — QR Food System

**Версія:** 1.1
**Базова URL:** `https://api.qr-food-system.com/api`
**Формат:** JSON

Усі endpoints, крім входу, вимагають заголовок `Authorization: Bearer <token>`.

---

## HTTP Статус-коди

| Код  | Значення |
|------|----------|
| 200  | OK — запит успішний |
| 201  | Created — новий запис створено |
| 400  | Bad Request — невірні або відсутні дані |
| 401  | Unauthorized — немає/невірний токен або невірні дані входу |
| 403  | Forbidden — роль не має доступу або студент неактивний |
| 404  | Not Found — ресурс не знайдено |
| 410  | Gone — QR-код прострочений або вже використаний |
| 422  | Unprocessable — порушено бізнес-правило (наприклад, недостатньо коштів) |

---

## Огляд endpoints

| Метод | Endpoint | Хто | Опис |
|-------|----------|-----|------|
| POST | /auth/login | Персонал | Вхід за email і паролем |
| POST | /auth/student-login | Студент | Вхід за студентським кодом |
| POST | /auth/logout | Усі | Завершення сесії |
| POST | /qr-sessions | Кухар | Генерація тимчасового QR-коду |
| POST | /qr-sessions/{qr_token}/scan | Студент | Сканування QR-коду кухаря |
| GET | /qr-sessions/{session_id} | Кухар | Перевірка, чи студент відсканував QR |
| GET | /products | Кухар | Список доступних страв |
| POST | /orders | Кухар | Створення замовлення і списання коштів |
| GET | /students/me | Студент | Профіль і баланс |
| GET | /students/me/transactions | Студент | Історія транзакцій |
| GET | /reports/monthly | Бухгалтер | Місячний звіт |
| GET | /reports/monthly/export | Бухгалтер | Місячний звіт у CSV |
| POST / PUT | /admin/products | Адміністратор | Додавання / редагування страв і цін |
| POST / PATCH | /admin/users | Адміністратор | Створення / деактивація акаунтів |

---

## 1. Автентифікація

### POST /api/auth/login

Вхід персоналу (кухар, бухгалтер, адміністратор) у веб-інтерфейс.

**Запит (Request):**
```json
{
  "email": "olena@university.edu.ua",
  "password": "password123"
}
```

**Відповідь (Response) 200:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "user_id": "1",
  "role": "cook"
}
```

**Response 400** — відсутній email або пароль
**Response 401** — невірний email або пароль

### POST /api/auth/student-login

Вхід студента в мобільний додаток за студентським кодом.

**Запит (Request):**
```json
{
  "student_code": "ST-2021-0457"
}
```

**Відповідь (Response) 200:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "student_id": "1"
}
```

**Response 401** — студентський код не знайдено
**Response 403** — студент неактивний (BR-05)

---

## 2. QR-ідентифікація

### POST /api/qr-sessions

Кухар генерує тимчасовий QR-код для наступного студента.

**Відповідь (Response) 201:**
```json
{
  "session_id": "S-1042",
  "qr_token": "QR-550e8400",
  "expires_at": "2025-10-14T12:32:00Z"
}
```

### POST /api/qr-sessions/{qr_token}/scan

Студент сканує QR-код кухаря в мобільному додатку. Студент визначається за токеном.

**Відповідь (Response) 200:**
```json
{
  "session_id": "S-1042",
  "status": "linked"
}
```

**Response 404** — невалідний QR-код
**Response 410** — QR-код прострочений або вже використаний (BR-07)
**Response 403** — студент неактивний (BR-05)

### GET /api/qr-sessions/{session_id}

Екран кухаря перевіряє, чи студент уже відсканував QR.

**Відповідь (Response) 200:**
```json
{
  "session_id": "S-1042",
  "status": "linked",
  "student": {
    "student_id": "1",
    "first_name": "Іван",
    "last_name": "Петренко",
    "group_name": "CS-21",
    "balance": 145.50
  }
}
```

Поки QR ніхто не відсканував, `status` = `"waiting"`, а `student` = `null`.

---

## 3. Продукти

### GET /api/products

Повертає список доступних страв у їдальні.

**Відповідь (Response) 200:**
```json
{
  "products": [
    {
      "product_id": "1",
      "name": "Борщ",
      "price": 25.00,
      "category": "перша страва"
    },
    {
      "product_id": "2",
      "name": "Котлета з пюре",
      "price": 45.00,
      "category": "друга страва"
    }
  ]
}
```

Якщо страв немає — повертається порожній список.

---

## 4. Замовлення

### POST /api/orders

Створює замовлення для студента, прив'язаного до QR-сесії, та списує кошти з балансу.

**Запит (Request):**
```json
{
  "session_id": "S-1042",
  "items": [
    { "product_id": "1", "quantity": 1 },
    { "product_id": "2", "quantity": 1 }
  ]
}
```

**Відповідь (Response) 201:**
```json
{
  "order_id": "55",
  "student_id": "1",
  "total_price": 70.00,
  "status": "completed",
  "remaining_balance": 75.50
}
```

**Response 422** — недостатньо коштів (BR-01), нічого не списується
**Response 404** — сесію або продукт не знайдено

---

## 5. Студент

### GET /api/students/me/transactions

Повертає історію транзакцій студента, нові зверху.

**Відповідь (Response) 200:**
```json
{
  "transactions": [
    {
      "transaction_id": "901",
      "type": "payment",
      "amount": -70.00,
      "items": ["Борщ", "Котлета з пюре"],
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

## 6. Звіти

### GET /api/reports/monthly

Повертає місячний звіт для бухгалтера.

**Приклад:** `GET /api/reports/monthly?month=10&year=2025`

**Відповідь (Response) 200:**
```json
{
  "month": 10,
  "year": 2025,
  "total_transactions": 342,
  "total_revenue": 15480.00
}
```

**Response 404** — даних за цей період немає

### GET /api/reports/monthly/export

Ті самі параметри. Повертає звіт як файл `text/csv`.
