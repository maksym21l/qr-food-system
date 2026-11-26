# Functional Requirements — QR Food System

---

## Authentication

### FR-01 — Staff Login
The system must allow the cook, accountant and administrator to log in to the web interface using email and password.

### FR-02 — Student Login
The system must allow the student to log in to the mobile app using their student code. If the code is invalid or the student is inactive, the system displays an error message.

### FR-03 — Logout
The system must allow any user to log out. After logout the session is ended and the user is redirected to the login page.

---

## QR Identification

### FR-04 — Generate Payment QR Code
The system must allow the cook to generate a temporary QR code in the web interface for the next student in the queue. The QR code is single-use and expires after 2 minutes (BR-07).

### FR-05 — Scan QR Code and Identify Student
The system must allow the logged-in student to scan the cook's QR code with the mobile app. After a successful scan the system links the student to the cook's session and displays the student's full name, group and current balance on the cook's screen. If the QR code is invalid or expired, or the student is inactive (BR-05), an error message is displayed.

---

## Student Account

### FR-06 — View Balance
The system must show the student their current balance in the mobile app. The balance must update after every transaction.

### FR-07 — View Transaction History
The system must show the student a list of their past transactions — date, amount, type (payment or scholarship credit) and meal names.

### FR-08 — Scholarship Credit
Once a month the system must credit each active student's balance with the meal part of the scholarship received from the university scholarship system. Each credit is stored as a transaction of type "credit" (BR-06).

---

## Menu

### FR-09 — View Menu
The system must display to the cook a list of available meals with name, price and category.

### FR-10 — Select Products
The cook must be able to select meals and quantity from the menu when creating an order. The system automatically calculates the order total.

---

## Transactions

### FR-11 — Create Transaction
When the cook confirms an order, the system must check the student balance. If the balance is sufficient — the transaction is created and money is deducted. If the balance is not sufficient — an error message is displayed and the order is not created.

### FR-12 — Validate Balance
Before processing payment the system must check that the student balance is greater than or equal to the order total (BR-01).

### FR-13 — Update Balance
After successful payment the system must subtract the order amount from the student balance and save the new balance in the same database transaction as the payment record.

---

## Reports

### FR-14 — Generate Monthly Report
The system must allow the accountant to generate a report for a selected month and year. The report must show the total number of transactions and total revenue.

### FR-15 — Export Report
The system must allow the accountant to export the monthly report as a CSV file.

---

## Administration

### FR-16 — Manage Products and Prices
The system must allow the administrator to add, edit and deactivate meals and change their prices. Price changes apply only to new orders.

### FR-17 — Manage User Accounts
The system must allow the administrator to create, edit and deactivate accounts of cooks and accountants, and to mark students as active or inactive.
