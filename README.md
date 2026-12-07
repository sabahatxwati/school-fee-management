# School Fee Management System

A web-based school fee management system built with **Laravel 12** and **MySQL**, with
separate Admin and Student portals behind role-based access control.

The project was designed database-first: a conceptual schema with ten documented business
rules, an ERD extended to an EERD with disjoint specialisation, normalisation to Third
Normal Form, and only then a Laravel application built on top of the resulting schema.

> Semester project for the Database Management Systems lab, Department of Computer Systems
> Engineering, University of Engineering and Technology, Peshawar.

**Live demo:** previously deployed on Railway; the demo instance is no longer running
(free-tier limits). Follow [Getting started](#getting-started) to run it locally.

---

## Contents

- [Features](#features)
- [Tech stack](#tech-stack)
- [Database design](#database-design)
- [Business rules](#business-rules)
- [Normalisation](#normalisation)
- [Final 3NF schema](#final-3nf-schema)
- [Application architecture](#application-architecture)
- [Getting started](#getting-started)
- [Project documents](#project-documents)
- [Team](#team)

---

## Features

**Admin**
- Create, list and edit **fee structures** (per class, section and term)
- Create, list and edit **student** records
- Record **transactions** — payments and concession adjustments
- View generated **payment receipts**

**Student**
- Personal dashboard showing their own account: fees due, concessions applied, fines and
  outstanding balance
- Read-only access, restricted to their own records

**Platform**
- Authentication and registration via Laravel Breeze
- Role-based middleware (`AdminMiddleware`, `StudentMiddleware`) separating the two portals
- Validation in dedicated Form Request classes, so business rules are enforced before data
  reaches the database
- Foreign-key constraints enforcing referential integrity at the database level, not only in
  application code

## Tech stack

| Layer | Technology |
|---|---|
| Framework | Laravel 12 (PHP, MVC) |
| ORM | Eloquent |
| Database | MySQL |
| Authentication | Laravel Breeze |
| Frontend | Blade, Tailwind CSS, Vite |
| Hosting | Railway (Nixpacks build) |

## Database design

Nine entities, modelled from a written requirements analysis before any code was written.

| Entity | Description |
|---|---|
| `FEE_STRUCTURE` | Fee policy for a given class, section and term. Acts as a template applied to every student in that group. |
| `STUDENT` | An enrolled student: personal details and a link to their fee structure. |
| `STUDENT_ACCOUNT` | **Weak entity.** The student's financial ledger — what is owed, what concessions apply, what balance remains. Cannot exist without its student. |
| `TRANSACTION` | Every financial event posted against an account, payment or concession, with date and category. |
| `CONCESSION_ADJUSTMENT` | A discount or fee reduction attached to a transaction. |
| `PAYMENT_RECEIPT` | **Supertype.** Any payment made by a student. |
| `CASH_PAYMENT` | Subtype — over-the-counter payments (cashier window, receipt book reference). |
| `ONLINE_PAYMENT` | Subtype — bank transfers and portal payments (bank, IBAN, reference number). |
| `CREDIT_CARD_PAYMENT` | Subtype — card payments (gateway authorisation code, card brand). |

<!-- TODO: export your ERD from ERD_group26_.drawio as a PNG (expand the collapsed entity
     boxes first), commit it to docs/erd.png, and uncomment the two lines below.
     Do the same for the EERD showing the PAYMENT_RECEIPT specialisation. -->
<!-- ![Entity Relationship Diagram](docs/erd.png) -->
<!-- ![Enhanced Entity Relationship Diagram](docs/eerd.png) -->

## Business rules

The schema is derived from ten business rules, each of which is enforced somewhere concrete
in the system:

| # | Rule | Enforced by |
|---|---|---|
| BR1 | Every student belongs to exactly one fee structure; one structure serves many students, possibly none yet | `structure_id` FK, `NOT NULL` |
| BR2 | One student has exactly one account, and the account cannot exist without the student | Unique FK + cascading delete |
| BR3 | An account has many transactions; every transaction belongs to exactly one account | `account_id` FK, `NOT NULL` |
| BR4 | Every payment-type transaction generates exactly one receipt | Conditional logic in `TransactionController` |
| BR5 | A transaction may have at most one concession adjustment | Optional 1:1 FK |
| BR6 | Every receipt is exactly one of Cash, Online or Credit Card — **disjoint specialisation** | Subtype tables keyed on `ReceiptID` |
| BR7 | Class + Section + Term must be unique across fee structures | Composite `unique` rule in `StoreFeeStructureRequest` |
| BR8 | `Age`, `TotalFee`, `Net_Payable` and `Outstanding_Balance` are **derived**, never stored | Computed at query time |
| BR9 | A late fine is applied to a receipt when payment falls after the due date, and feeds into the outstanding balance | `LateFine_Levied` on receipt |
| BR10 | Concession type is restricted to `Sibling_Discount`, `Merit_Scholarship` or `Need_Based_Grant` | Domain constraint |

## Normalisation

| Form | What changed |
|---|---|
| **1NF** | Atomic values throughout, no repeating groups, every row identified by a primary key. |
| **2NF** | All tables use single-column primary keys, so no partial dependencies exist. Calculated attributes (`TotalFee`, `Net_Payable`, `Outstanding_Balance`) removed. |
| **3NF** | Transitive dependencies removed — notably `Age`, which depends on `DateOfBirth` rather than on the key. |

The result satisfies 3NF: every non-key attribute depends directly on its primary key, with
no transitive dependencies.

## Final 3NF schema

```
FEE_STRUCTURE         (StructureID, Class_Name, Section, Term, TutionFee, ExamFee, MiscFee)
STUDENT               (StudentID, Rollno, FirstName, LastName, DateOfBirth, AdmissionDate,
                       StructureID*)
STUDENT_ACCOUNT       (AccountID, TotalFee_Due, TotalConcession_Applied, Levied_Fines,
                       TotalPayment_Collected, StudentID*)
TRANSACTION           (TransactionID, TransactionType, TransactionDate, Amount, Category,
                       AccountID*)
CONCESSION_ADJUSTMENT (ConcessionID, ConcessionType, Percentage, AuthorizationRef,
                       TransactionID*)
PAYMENT_RECEIPT       (ReceiptID, ReceiptNumber, PaymentMode, LateFine_Levied,
                       TransactionID*)
  CASH_PAYMENT        (ReceiptID*, WindowNumber, BookReference, CashierName)
  ONLINE_PAYMENT      (ReceiptID*, BankName, IBAN, BankReferenceNumber)
  CREDIT_CARD_PAYMENT (ReceiptID*, AuthorizationCode, CardBrand, CardLastFour)
```

`*` denotes a foreign key.

## Application architecture

Each entity from the conceptual schema maps onto a complete MVC slice:

| Entity | Controller | Views |
|---|---|---|
| FeeStructure | `FeeStructureController` | create, index, edit |
| Student | `StudentController` | create, index, edit |
| Transaction | `TransactionController` | index |
| PaymentReceipt | `ReceiptController` | show |
| Student dashboard | `StudentDashboardController` | dashboard |

- **Migrations** mirror the 3NF schema one file per table, using `foreignId()->constrained()`
  so referential integrity is enforced by MySQL itself.
- **Models** express the relationships directly — `Student hasOne StudentAccount` (BR2),
  `StudentAccount hasMany Transaction` (BR3), `Transaction hasOne PaymentReceipt` (BR4) and
  `hasOne ConcessionAdjustment` (BR5), and `PaymentReceipt` relating to its three payment
  subtypes (BR6).
- **Form Requests** (`StoreStudentRequest`, `StoreFeeStructureRequest`,
  `StoreTransactionRequest`) validate input against the business rules before persistence.
- **Routes** use `Route::resource()` for RESTful CRUD, with role middleware applied per group.

## Getting started

**Requirements:** PHP 8.2+, Composer, Node.js 18+, MySQL 8+

```bash
git clone https://github.com/sabahatxwati/school-fee-management.git
cd school-fee-management

composer install
npm install

cp .env.example .env
php artisan key:generate
# edit .env: set DB_DATABASE, DB_USERNAME, DB_PASSWORD

php artisan migrate --seed

npm run dev
php artisan serve
```

The application runs at `http://localhost:8000`.

<!-- TODO: if your seeder creates a default admin login, put the credentials here so a
     reviewer can actually reach the admin portal. -->

## Project documents

<!-- TODO: create a docs/ folder, commit the PDFs, and uncomment the lines below. -->
<!-- - [Conceptual schema — entities, business rules, ERD/EERD](docs/lab07-conceptual-schema.pdf) -->
<!-- - [Normalised relational schema — 1NF to 3NF](docs/lab08-relational-schema.pdf) -->
<!-- - [Physical schema and SQL queries](docs/lab09-physical-schema.pdf) -->
<!-- - [Implementation report — CRUD, models, controllers, routes](docs/implementation-report.pdf) -->

## Team

Group 26, Database Management Systems lab, UET Peshawar.

- **Kashaf Zahid** (23pwcse2259)
- **Sabahat Tufail** (23pwcse2236) — [GitHub](https://github.com/Sabahat-Tufail) · [LinkedIn](https://www.linkedin.com/in/sabahat-tufail-271967306)
- **Ahlam Orakzai** (23pwcse2333)

<!-- TODO: add one line each on who owned what, if you want individual contribution visible. -->
