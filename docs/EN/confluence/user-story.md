# User Stories & Acceptance Criteria

---

# Authentication & Account

## US-01 Staff Login & Logout

### User Story
As a cook, accountant or administrator,
I want to log in and log out of the web interface,
so that only authorized staff can work with student data.

### Acceptance Criteria
- Staff member can log in with valid email and password
- User is redirected to their dashboard after successful login
- Error message is displayed if email or password is invalid
- User can log out from the system
- Session is terminated after logout

---

## US-02 Student Login Using Student Code

### User Story
As a student,
I want to log in to the mobile app using only my student code,
so that I can quickly access my account.

### Acceptance Criteria
- Login screen contains a student code field
- System validates the student code
- Student is logged in if the code is valid and the student is active
- Error message is shown if the code is invalid
- Inactive student cannot log in and sees an error message

---

## US-03 View Balance

### User Story
As a student,
I want to see my balance,
so that I know how much money I have left for meals.

### Acceptance Criteria
- Student can see the balance on the home screen after login
- Balance is displayed in UAH
- Balance updates after each payment and each monthly scholarship credit
- Unauthorized users cannot see the balance

---

# Menu & Orders

## US-04 Meal Selection

### User Story
As a cook,
I want to select meals and quantities from the menu,
so that I can create the student's order quickly.

### Acceptance Criteria
- Cook sees the list of available meals with name, price and category
- Cook can select a meal and set its quantity
- System calculates the order total automatically
- Cook can remove a meal from the order before confirmation
- Typical order (1–2 meals) can be completed in 3 clicks or less (NFR-05)

---

## US-05 Confirm Order and Record Meal

### User Story
As a cook,
I want to confirm the order after the student is identified,
so that the payment is processed and the meal is recorded without paper.

### Acceptance Criteria
- Cook can confirm the order only after the student is identified via QR
- System checks the balance before payment (BR-01)
- If the balance is sufficient, money is deducted and a success message is shown
- If the balance is insufficient, "Insufficient funds" is shown and nothing is deducted
- The order appears in the student's transaction history

---

# Payments & Transactions

## US-06 QR-Code Payment

### User Story
As a student,
I want to pay by scanning the QR code on the cook's screen,
so that I can pay quickly without cash.

### Acceptance Criteria
- Cook generates a temporary QR code in the web interface
- Student scans the QR code with the mobile app
- System identifies the student and shows their profile to the cook
- QR code is single-use and expires after 2 minutes (BR-07)
- Invalid or expired QR code shows an error message

---

## US-07 Transaction History

### User Story
As a student,
I want to see my purchase history,
so that I can track my transactions.

### Acceptance Criteria
- Student can open the transaction history page
- Each transaction contains date, amount, type and meal information
- Transactions are sorted by date, newest first
- Student can only view personal transactions

---

# Accountant Features

## US-08 Monthly Report

### User Story
As an accountant,
I want to generate monthly reports,
so that I can analyze cafeteria transactions.

### Acceptance Criteria
- Accountant can select month and year
- System generates the report for the selected month
- Report shows total number of transactions and total revenue
- If there is no data for the period, a "No data" message is shown

---

## US-09 Export Report to CSV

### User Story
As an accountant,
I want to export reports to CSV,
so that I can use them in other systems.

### Acceptance Criteria
- Accountant can export the generated report to CSV
- CSV file downloads successfully
- CSV data matches the data shown in the system
- File opens in Excel / Google Sheets without errors

---

# Administration

## US-10 Manage Products and Prices

### User Story
As an administrator,
I want to manage meals and their prices,
so that the menu in the system is always up to date.

### Acceptance Criteria
- Administrator can add a new meal with name, price and category
- Administrator can edit the price of a meal
- Administrator can deactivate a meal so it is hidden from the menu
- Price changes apply only to new orders

---

## US-11 Manage User Accounts

### User Story
As an administrator,
I want to manage user accounts,
so that only current staff and active students can use the system.

### Acceptance Criteria
- Administrator can create accounts for cooks and accountants
- Administrator can deactivate a staff account
- Administrator can mark a student as active or inactive
- Deactivated users cannot log in

---

> **Moved to future versions:** export to Excel, filtering transactions by date (see Vision & Scope).
