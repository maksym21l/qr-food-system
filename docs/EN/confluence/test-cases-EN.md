# Test Cases — QR Food System

---

## Authentication

### TC-AUTH-01 — Login with valid credentials

| Field | Description |
|-------|-------------|
| **ID** | TC-AUTH-01 |
| **Name** | Login with valid credentials |
| **Precondition** | User is registered in the system |

**Steps:**
1. Open login page
2. Enter valid email and password
3. Click "Login"

**Expected Result:** User is logged in and redirected to dashboard

---

### TC-AUTH-02 — Login with invalid credentials

| Field | Description |
|-------|-------------|
| **ID** | TC-AUTH-02 |
| **Name** | Login with invalid credentials |
| **Precondition** | User is on the login page |

**Steps:**
1. Open login page
2. Enter wrong email or password
3. Click "Login"

**Expected Result:** Error message is displayed. User stays on login page

---

### TC-AUTH-03 — Logout

| Field | Description |
|-------|-------------|
| **ID** | TC-AUTH-03 |
| **Name** | Logout from the system |
| **Precondition** | User is logged in |

**Steps:**
1. Click "Logout" button

**Expected Result:** Session is ended. User is redirected to login page

---

### TC-AUTH-04 — Student login with student code

| Field | Description |
|-------|-------------|
| **ID** | TC-AUTH-04 |
| **Name** | Student logs in to the mobile app with student code |
| **Precondition** | Student is registered and active |

**Steps:**
1. Open the mobile app
2. Enter a valid student code
3. Tap "Login"

**Expected Result:** Student is logged in and sees the home screen with balance. With an invalid code an error message is shown

---

## QR Code

### TC-QR-01 — Scan valid QR code

| Field | Description |
|-------|-------------|
| **ID** | TC-QR-01 |
| **Name** | Scan valid student QR code |
| **Precondition** | Cook is logged in. Student is logged in to the mobile app |

**Steps:**
1. Cook generates QR-code
2. Student scans QR-code
3. System identifies student

**Expected Result:** Student profile is displayed — name, group, balance

---

### TC-QR-02 — Scan invalid QR code

| Field | Description |
|-------|-------------|
| **ID** | TC-QR-02 |
| **Name** | Scan invalid or unreadable QR code |
| **Precondition** | Cook is logged in |

**Steps:**
1. Cook generates QR-code
2. Student scans invalid QR-code
3. System cannot identify student

**Expected Result:** Error message is displayed — "Invalid QR code". System returns to scan screen

---

### TC-QR-03 — Inactive student scans QR code

| Field | Description |
|-------|-------------|
| **ID** | TC-QR-03 |
| **Name** | Inactive student cannot pay |
| **Precondition** | Cook is logged in. Student is marked as inactive by the administrator |

**Steps:**
1. Cook generates QR-code
2. Inactive student scans QR-code

**Expected Result:** Error message is displayed — "Account is inactive". Student profile is not shown to the cook. No order can be created (BR-05)

---

## Transactions

### TC-TR-01 — Successful order and payment

| Field | Description |
|-------|-------------|
| **ID** | TC-TR-01 |
| **Name** | Create order with sufficient balance |
| **Precondition** | Cook is logged in. Student balance is sufficient |

**Steps:**
1. Cook generates QR-code
2. Student scans QR-code
3. Student profile appears
4. Cook asks student what they want to order
5. Cook selects meals and quantity on the website
6. System calculates total price
7. Cook clicks "Confirm order"
8. System checks student balance
9. System deducts money from balance
10. Cook gives food to student

**Expected Result:** Order is created. Balance is updated. Success message is displayed

---

### TC-TR-02 — Order with insufficient balance

| Field | Description |
|-------|-------------|
| **ID** | TC-TR-02 |
| **Name** | Create order when student has not enough money |
| **Precondition** | Cook is logged in. Student balance is less than order total |

**Steps:**
1. Cook generates QR-code
2. Student scans QR-code
3. Student profile appears
4. Cook selects meals
5. Cook clicks "Confirm order"
6. System checks student balance
7. Balance is not enough

**Expected Result:** Error message is displayed — "Insufficient funds". Order is not created. Balance is not changed

---

### TC-TR-03 — Balance update after payment

| Field | Description |
|-------|-------------|
| **ID** | TC-TR-03 |
| **Name** | Balance decreases after successful order |
| **Precondition** | Student has balance 100.00 UAH. Order total is 70.00 UAH |

**Steps:**
1. Cook creates and confirms order for 70.00 UAH
2. System processes payment
3. Cook or student checks balance

**Expected Result:** Balance shows 30.00 UAH

---

## Reports

### TC-REP-01 — Generate monthly report

| Field | Description |
|-------|-------------|
| **ID** | TC-REP-01 |
| **Name** | Accountant generates monthly report |
| **Precondition** | Accountant is logged in. Transactions exist for selected month |

**Steps:**
1. Accountant opens reports page
2. Selects month and year
3. Clicks "Generate report"

**Expected Result:** Report is displayed with total transactions and total revenue

---

### TC-REP-02 — Export report to CSV

| Field | Description |
|-------|-------------|
| **ID** | TC-REP-02 |
| **Name** | Accountant exports report to CSV |
| **Precondition** | Accountant is logged in. Report for selected month exists |

**Steps:**
1. Accountant opens report for selected month
2. Clicks "Export to CSV"

**Expected Result:** CSV file is downloaded successfully. File contains correct data
