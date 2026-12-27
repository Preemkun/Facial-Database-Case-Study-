# 🔐 Facial Database (Case Study)

*A database for managing users, face images and room access, built as a foundation for a future facial recognition system.*

**Course:** Database Programming in Practice, KMITL · **Team:** 2 members · **Duration:** about 3 weeks (March 2025)

> Original face images and personal information are not shared. All examples below are simulated.

## Problem

Accessing rooms with key cards or passwords causes several problems:

- Cards can be shared, or several people can enter with one card, so it is hard to tell who entered.
- A lost card locks its owner out.
- Typing a password at a door is slow and inconvenient.

Face-based access could help, but it first needs well-structured data.

## Background and Goal

Our first idea was a complete facial recognition system. We found that recognition depends on well-organized data, and that the full system was too large for the timeframe. We narrowed the scope to the data layer:

- Keep each person's details, face image and permissions linked correctly
- Avoid duplicate records
- Let an administrator add and view users without writing SQL
- Leave room for recognition and door control to be added later

## What It Does

- Stores user details and prevents duplicate email addresses and phone numbers
- Stores face image paths linked to each user
- Assigns a user type (student, teacher, teaching assistant, secretary, boss)
- Grants room access to each user
- Provides a Streamlit admin site to add users and view their information

This version stores and displays data. It does **not** perform face recognition or control doors.

## Database Design

```mermaid
erDiagram
    UserType |o--o{ Users : classifies
    Users ||--o{ Faces : has
    Users ||--o{ Allow : receives
    Device ||--o{ Allow : grants
    Users {
        INTEGER user_id PK
        TEXT name
        TEXT email UK
        TEXT phone UK
        TEXT user_type_id FK
        TIMESTAMP created_at
    }
    UserType {
        TEXT type_id PK
        TEXT typename
    }
    Faces {
        INTEGER face_id PK
        INTEGER user_id FK
        TEXT image_path
    }
    Device {
        TEXT device_id PK
        TEXT location
    }
    Allow {
        INTEGER allow_id PK
        INTEGER user_id FK
        TEXT device_id FK
    }
```

### Tables

| Table | Stores | Key rules |
|---|---|---|
| `Users` | Name, email, phone, user type, registration time | Email and phone are unique |
| `UserType` | The five user types | A user points to one type |
| `Faces` | Path of each face image | One user can have several records |
| `Device` | Access points and their room names | Each has a unique ID |
| `Allow` | Which user may enter through which device | Links users and devices (many-to-many) |

### Design Decisions

- **Separate tables** so that a person's details are stored once, however many rooms they can enter.
- **A junction table (`Allow`)** because one person can enter several rooms and one room has several people.
- **Image paths instead of image files** in the database, to keep it small and simple.
- **Foreign keys** so a permission cannot point to a user or device that does not exist.
- **Cascading deletes** so that removing a user also removes their face records and permissions from the database.
- **Parameterized queries** to protect against SQL injection.

Permissions are granted per person. The user type does not grant rooms automatically.

## How It Works

```mermaid
flowchart LR
    A[Admin fills in the form] --> B[Add user]
    B --> C[Save face image]
    C --> D[Store image path]
    D --> E[Grant room access]
    E --> F[View on All Users page]
```

## Data Collection and Privacy

We asked people in our department for their consent before taking their photos and collecting their information. Face images are biometric data, so none of the original images or personal details appear in this case study.

## Demo Video

> The clip uses simulated data only.

<!-- Drag your video file onto the empty line below, then delete this comment -->

https://github.com/user-attachments/assets/c8c55075-438f-4fa4-b41a-14f805cf03f9


## Example Query

```sql
SELECT Users.name, Device.location
FROM Users
JOIN Allow  ON Users.user_id = Allow.user_id
JOIN Device ON Allow.device_id = Device.device_id;
```

### SQL Features Used

| Feature | Used for |
|---|---|
| `JOIN` | Showing users with their face records and permitted rooms |
| `LEFT JOIN` | Listing every user, including those without a type |
| `COUNT()` | Counting face records |
| `ROW_NUMBER()` | Numbering devices in order of room name |

## My Contribution

- Asked people in our department for consent to take their photos and collect their data
- Co-designed the SQLite database for users, face records, user types and room access
- Wrote SQL queries using JOINs, aggregation and window functions
- Migrated the database from DuckDB to SQLite to support the required SQL operations

The Streamlit interface was built by my teammate.

## Challenges

| Challenge | How we handled it |
|---|---|
| The scope was unclear and too large for the timeframe | Consulted our professor and focused on the database |
| We did not know how to collect facial data | Researched and asked for advice |
| Several commands did not work in DuckDB | Switched to SQLite |
| User types and room access did not work as expected | Joined the related tables in our queries |

## Results

We delivered a five-table database and a two-page admin site that link each user to a type, a face image and permitted rooms. The project was evaluated by how its functions behaved; no accuracy or performance metrics were measured.

## What We Learned

- Define a realistic scope early.
- Choose a database that fits the job.
- Test how tables connect before building the interface on top of them.
- Plan consent and privacy as part of collecting data.

## Limitations and Future Work

- Add face recognition and liveness detection
- Add admin login and better protection for biometric data
- Validate input, including a required face image
- Record access logs and attendance
- Integrate with door locks and other security systems

**Tech:** Python · SQLite · SQL · Streamlit
