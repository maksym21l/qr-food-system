# 🍽 QR Food System — BA Portfolio Project

[🇺🇦 Ukrainian Version](README-UA.md)

A business analysis portfolio project for automating student meal payments at a university cafeteria using QR codes.

---

## 📌 Problem Statement

The university cafeteria processes meal payments manually. Group leaders record meals on paper, payments are cash-only, and monthly reports are created by hand. This leads to low student engagement — currently only **10–15 students** use the cafeteria daily despite capacity for many more.

---

## 🎯 Project Goal

Design and document a QR-based meal payment system that addresses these pain points:

- Fast student identification via QR code
- Digital balance deduction — no cash needed
- Transaction history for students
- Automated monthly reports for the accountant
- Admin panel for managing products and prices

**Key success metric:** grow daily cafeteria users from 10–15 to 50+.

---

## ⚙️ Features in Scope (MVP)

| # | Feature | Status |
|---|---------|--------|
| 1 | Student mobile app — profile, balance, transaction history | ✅ Documented |
| 2 | QR code generation (cook) and scanning (student app) | ✅ Documented |
| 3 | Cook web interface — order creation and confirmation | ✅ Documented |
| 4 | Balance validation before payment | ✅ Documented |
| 5 | Automatic balance deduction after confirmation | ✅ Documented |
| 6 | Monthly report generation for accountant | ✅ Documented |
| 7 | CSV export of reports | ✅ Documented |
| 8 | Admin panel for products and pricing | ✅ Documented |

**Out of scope (planned for next version):** online balance top-up, push notifications, student self-service ordering without cook involvement, Excel export, transaction filtering by date.

---

## 👥 System Actors

| Actor | Interface | Role |
|-------|-----------|------|
| Student | Mobile app | Logs in with student code, scans the cook's QR code, views balance and history |
| Cook | Web interface | Generates QR, creates and confirms orders |
| Accountant | Web interface | Generates and exports monthly reports |
| Administrator | Web interface | Manages products, prices and user accounts |

---

## 🔄 How It Works

1. Student opens the mobile app and navigates to the payment screen
2. Cook opens the web interface and generates a QR code for the current session
3. Student scans the QR code with the mobile app
4. System identifies the student and displays their profile and balance to the cook
5. Student tells the cook what they want to order
6. Cook selects meals and confirms the order
7. System checks the balance — if sufficient, deducts the amount
8. Cook gives the food to the student
9. Student sees the updated balance in the mobile app

---

## 📂 Documentation

| Document | Description |
|----------|-------------|
| [Vision & Scope](docs/EN/confluence/vision-and-scope-EN.md) | What is and is not in scope for MVP |
| [Business Requirements](docs/EN/confluence/business-requirements-EN.md) | Business goals with measurable objectives |
| [Business Rules](docs/EN/confluence/business-rules-EN.md) | 7 business rules with rationale |
| [Functional Requirements](docs/EN/confluence/functional-requirements-EN.md) | 17 functional requirements (FR-01–FR-17) |
| [Non-Functional Requirements](docs/EN/confluence/non-functional-requirements-EN.md) | 5 NFRs with numeric targets and rationale |
| [Stakeholders](docs/EN/confluence/stakeholders-EN.md) | Stakeholder table with interests and influence |
| [System Overview](docs/EN/confluence/system-overview-EN.md) | Step-by-step system flow |
| [Use Cases](docs/EN/confluence/use-cases.md) | UC-01 with alternative and exception flows |
| [User Stories](docs/EN/confluence/user-story.md) | 11 user stories with acceptance criteria |
| [Test Cases](docs/EN/confluence/test-cases-EN.md) | 12 test cases with steps and expected results |
| [API Specification](docs/EN/confluence/api-specification-EN.md) | Key API endpoints with request/response examples |

---

## 📐 Diagrams

| Diagram | Type | Tool |
|---------|------|------|
| Meal ordering and payment flow | Activity Diagram (UML) | Draw.io |
| System actors and interactions | Use Case Diagram (UML) | Draw.io |
| Business process flow | BPMN 2.0 | bpmn.io |
| Data model | ERD | Draw.io |
| Screen flow | Wireframes | Balsamiq |

Diagram files are located in [`docs/EN/diagrams`](docs/EN/diagrams).

---

## 📋 Jira Workflow

| Artifact | Details |
|----------|---------|
| Epics | 4 epics: Auth & Account, Menu & Orders, Payment & Transactions, Accountant |
| User Stories | Tasks linked to epics with acceptance criteria |
| Sprint Board | Columns: To Do → In Progress → Done |
| Backlog | Prioritized with sprint goals |

Jira screenshots are located in [`docs/EN/jira`](docs/EN/jira).

---

## ⚠️ Challenges & Decisions

**Challenge 1 — Who scans the QR code: student or cook?**
Initially I designed the system so the cook scans the student's QR code. But after building the wireframes I realized the mobile app has a Scan button on the student side — meaning the student initiates the payment. The final decision: the cook generates a QR code on the web interface, and the student scans it with the mobile app. This is more intuitive — the student controls their own payment, and it works even if the cook's scanner is unavailable.

**Challenge 2 — Storing balance in the Student table**
I decided to store balance directly in the `Student` table for simplicity. The tradeoff is that balance must always be updated atomically with the transaction record to prevent inconsistency. In a production system this would be handled with database transactions to prevent race conditions.

**Challenge 3 — Scope of the MVP**
Online balance top-up was initially considered for the MVP. After analyzing the process I moved it out of scope because it requires payment gateway integration — a separate technical concern. The MVP focuses on the payment flow at the cafeteria, not the funding flow. In the MVP the balance is funded only from the student's scholarship, credited monthly by the university scholarship system (BR-06).

---

## 📚 Lessons Learned

- The process flow changed significantly during the project — starting with "cook scans" and ending with "student scans". This taught me that wireframes and documentation must stay in sync, and that process decisions affect the entire artifact set.
- Writing NFRs with rationale forces you to think about real user impact. "3 clicks" is not an arbitrary number — it directly affects queue speed and how many students can be served during a short lunch break.
- Test cases are easier to write after use cases are done — the alternative flows in UC-01 directly map to the test cases for insufficient balance and invalid QR.

---

## 🛠 Tools & Technologies

- **Jira** — backlog, sprint board, epics, user stories
- **Balsamiq** — wireframe design
- **Draw.io** — UML Activity, Use Case, ERD diagrams
- **bpmn.io** — BPMN 2.0 business process modeling
- **PostgreSQL** — database schema design (ERD)
- **Markdown** — documentation
- **Git & GitHub** — version control

---

## 👨‍💻 Author

**Maksym** — Junior Business Analyst
This is an educational portfolio project created to practice business analysis skills in a realistic product context.
