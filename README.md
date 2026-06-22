# HospitalDB — Medical Appointment Database

A relational database system designed to manage medical appointments for a hospital, including patient records, doctor profiles, and appointment scheduling.

Built as a learning exercise to practice SQL database design, normalization, and T-SQL scripting with Microsoft SQL Server.

---

## Features

- Store and manage **patient** personal information
- Store and manage **doctor** profiles with their medical specialization
- Schedule and track **appointments** between patients and doctors
- Appointment **status tracking** (Active / Cancelled)
- Idempotent scripts: safe to run multiple times without duplicating data

---

## Database Schema

| Table       | Description                                      |
|-------------|--------------------------------------------------|
| `Field`     | Medical specializations (e.g. General, Dentist)  |
| `Doctor`    | Doctor profiles linked to a specialization       |
| `Patient`   | Patient personal and contact information         |
| `Status`    | Appointment status catalog (Active, Cancelled)   |
| `Appointment` | Links patients and doctors with date and status |

### Entity-Relationship Diagram

> See `Diagrama_Entidades.html` for the full ER diagram.

Key relationships:
- A `Doctor` belongs to one `Field` (specialization)
- An `Appointment` references one `Patient`, one `Doctor`, and one `Status`

---

## Concepts Applied

- **Relational Database Design:** Entity-relationship modeling (UML/ERD)
- **Normalization:** Schema designed to Third Normal Form (3NF)
- **Constraints:** Primary keys, foreign keys, and unique constraints to enforce data integrity
- **Idempotent Scripts:** All `INSERT` and `CREATE` statements use `IF NOT EXISTS` checks
- **T-SQL:** Microsoft SQL Server dialect with variable declarations and conditional logic

---

## Project Structure

```
HospitalDB/
├── HospitalDBInit.sql         # Creates database, tables, and seed catalog data
├── HospitalDBTestData.sql     # Populates tables with sample patients, doctors, and appointments
└── Diagrama_Entidades.html    # Entity-relationship diagram
```

---

## How to Run

**Requirements:** Microsoft SQL Server (2019 or later) or SQL Server Express

1. Open **SQL Server Management Studio (SSMS)** or **Azure Data Studio**
2. Run `HospitalDBInit.sql` to create the database and tables
3. Run `HospitalDBTestData.sql` to load sample data

> Both scripts are idempotent and can be re-run safely without creating duplicates.

---

## Sample Queries

```sql
-- List all active appointments with patient and doctor names
SELECT
    a.Date,
    CONCAT(p.FirstName, ' ', p.LastName) AS Patient,
    CONCAT(d.FirstName, ' ', d.LastName) AS Doctor,
    f.Name AS Specialization,
    s.Name AS Status
FROM Appointment a
JOIN Patient p ON a.PatientId = p.Id
JOIN Doctor d ON a.DoctorId = d.Id
JOIN Field f ON d.FieldId = f.Id
JOIN Status s ON a.StatusId = s.Id
WHERE s.Name = 'Activa'
ORDER BY a.Date;
```

---

## Technologies

- **Database:** Microsoft SQL Server
- **Language:** T-SQL
- **Design:** Entity-Relationship Modeling (3NF)

---

## What I Learned

- Designing a normalized relational schema from real-world requirements
- Enforcing data integrity through primary keys, foreign keys, and unique constraints
- Writing idempotent SQL scripts suitable for deployment and re-execution
- Using T-SQL variables and conditional logic for robust data seeding
