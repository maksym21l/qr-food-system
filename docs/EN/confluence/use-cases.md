# Use Case Specification

---

# UC-01 — Cafeteria Order Processing via Student QR Identification

| Field | Description |
|---|---|
| Use Case ID | UC-01 |
| Use Case Name | Cafeteria Order Processing via QR |
| Primary Actor | Cook |
| Secondary Actors | Student |
| Scope | QR Food System |
| Level | User Goal |

---

# 🎯 Goal

Identify the student, create a meal order, deduct funds from the student balance, and store the transaction in the system.

---

# Preconditions

- Cook is authenticated in the system
- Menu is available for ordering
- Student is registered in the system and active
- Student is logged in to the mobile app (with student code)

---

# Trigger

The cook generates a QR-code in the web interface.
The student scans the QR-code using the mobile app,
after which the system opens the student profile
on the cook's screen.

---

# Main Success Scenario

1. Cook generates QR-code in the web interface
2. Student scans QR-code using mobile app
3. System finds student profile
4. Student information is displayed to the cook:
   - full name
   - group
   - balance
5. Student tells desired meals to the cook
6. Cook selects meals and quantity in the web interface
7. System automatically calculates total order amount
8. Cook confirms the order
9. System validates student balance
10. System deducts funds from student account
11. System creates transaction
12. System stores transaction in database
13. System displays successful payment message
14. Student sees the updated balance in the mobile app
15. Cook serves lunch to the student

---

# Postconditions

## Success Postconditions

- Transaction is stored in the system
- Student balance is updated
- Order data is available for reporting

## Failure Postconditions

- Transaction is not created
- Balance is not changed
- Operation is marked as failed or canceled

---

# Alternative Flows

## A1 — Student Not Found

1. System cannot find student
2. Message is displayed:

```text
Student not found
```

3. Process ends

---

## A2 — Insufficient Funds

1. System validates balance
2. Balance is insufficient
3. Message is displayed:

```text
Insufficient funds
```

4. Cook can:
   - modify the order
   - cancel the operation

---

## A3 — Order Cancellation

1. Cook cancels operation before confirmation
2. Order is not created
3. No funds are deducted

---

## A4 — Invalid QR-code

1. QR-code is invalid, expired or already used (BR-07)
2. Message is displayed:

```text
Invalid QR-code
```

3. System returns user to QR scanning step

---

## A5 — Inactive Student

1. Student scans the QR-code
2. System finds that the student is marked as inactive (BR-05)
3. Message is displayed:

```text
Account is inactive
```

4. Student profile is not shown to the cook, process ends

---

# Exception Flows

## E1 — Payment Processing Error

1. Payment processing error occurs
2. Transaction is not created
3. Balance is not changed
4. Error message is displayed

---

## E2 — System Unavailable

1. System becomes unavailable
2. Message is displayed:

```text
System temporarily unavailable
```

3. Process ends