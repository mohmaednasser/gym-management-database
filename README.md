# Gym Management System Database

A complete relational database design for a gym management system, built end to end: requirements analysis, conceptual ERD, relational mapping, and a full SQL Server DDL implementation.

## 1. The Problem

A gym needs one database to run its daily operations — members and memberships, employees and shifts, sales and inventory, equipment, lockers, competitions, and finance — instead of scattered records that do not connect to each other.

## 2. Defining Everything

### The Data / What the System Covers

- **Customers** and their attendance
- **Employees**, roles, shifts, and attendance
- **Memberships**: types, packages, offers, discounts, and renewals
- **Sales**: products, suppliers, product sales, and inventory transactions
- **Equipment** and maintenance records
- **Facility**: lockers and locker assignments
- **Competitions** and customer participation
- **Finance**: payments, expenses, salary changes, and payroll

### Business Requirements

The full software requirements specification is in `docs/gym_srs.docx` — it defines what the database must cover before any design or code was written.

### Tools & Technologies

- **SQL Server** — Database implementation
- **T-SQL** — DDL: schemas, tables, constraints, and relationships
- **draw.io** — ERD and relational mapping diagrams
- **ERD / Relational Mapping** — Conceptual and logical database design

## 3. The Solution

### Step 1. Requirements

Full software requirements specification (`docs/gym_srs.docx`).

### Step 2. Conceptual Design

ER diagram with entities, relationships, keys, cardinality, and participation constraints.

![ERD](images/erd.jpg)

### Step 3. Logical Design

Relational mapping of the ERD into tables with primary and foreign keys.

![Relational Mapping](images/mapping.jpg)

### Step 4. Physical Design

T-SQL DDL script creating the database on SQL Server.

**32 tables organised into 9 schemas:**

| Schema | Tables |
|---|---|
| `HR` | EMPLOYEES, ROLES, ATTENDANCE_EMPLOYEE, SALARY_CHANGE, PAYROLLS, DEDUCTION, BONUS |
| `Membership` | MEMBERSHIP_TYPE, MEMBERSHIP, MEMBERSHIP_PACKAGES, OFFERS, DISCOUNTS, RENEWAL, CUSTOMERS, ATTENDANCE_CUSTOMER |
| `Operations` | SHIFTS, EMPLOYEE_SHIFT, SHIFT_CLOSING |
| `Inventory` | PRODUCTS, SUPPLIERS, SUPPLIER_PRODUCT, INVENTORY_TRANSACTION |
| `Sales` | PRODUCT_SALES, SALES_PRODUCT |
| `Equipment` | Equipment, Maintenance |
| `Facility` | LOCKER, LOCKER_ASSIGNMENT |
| `Competition` | COMPETITIONS, CUSTOMER_COMPETITION |
| `Finance` | PAYMENTS, EXPENSES |

## 4. Key Results / Insights

- A complete, documented database design — from requirements to a runnable DDL script
- 32 tables across 9 schemas covering the gym's full operations
- ERD and relational mapping that show exactly how the tables connect

## 5. Repository Structure

| Path | Description |
|---|---|
| `database/gym_ddl.sql` | Full DDL script: schemas, tables, constraints, and relationships |
| `design/drawio/` | Editable draw.io source files for the ERD and mapping diagrams |
| `docs/gym_srs.docx` | Software requirements specification |
| `images/erd.jpg` | Exported ER diagram |
| `images/mapping.jpg` | Exported relational mapping diagram |

## 6. How to Run

1. Create the database in SQL Server:

```sql
CREATE DATABASE GYM;
GO
```

2. Run `database/gym_ddl.sql`. It creates the schemas, all tables, primary keys, foreign keys, and constraints.

---

## Author

**Mohamed Helal** — Data Analyst, Cairo, Egypt

- Portfolio: https://mohmaednasser.github.io/
- LinkedIn: https://www.linkedin.com/in/mohamed-helal-data
- Email: nasserhelal34@gmail.com
