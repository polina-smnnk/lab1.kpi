# ER-модель EduFlow

```mermaid
erDiagram
    User {
        UUID id PK
        String email
        String full_name
        String role
        Timestamp created_at
    }

    Course {
        UUID id PK
        String title
        String description
        UUID author_id FK
    }

    Module {
        UUID id PK
        String title
        Int order_index
        UUID course_id FK
    }

    Enrollment {
        UUID id PK
        UUID user_id FK
        UUID course_id FK
        Timestamp enrolled_at
        String status
    }

    User ||--o{ Enrollment : "enrolls"
    Course ||--o{ Enrollment : "has_enrollments"
    Course ||--|{ Module : "contains"
    User ||--o{ Course : "created_by"