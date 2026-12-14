# Компонентна архітектура EduFlow (чернетка)

```mermaid
flowchart TB
    WebUI[Web UI] --> Backend[EduFlow Monolith Backend]
    Backend --> DB[(PostgreSQL)]
    Backend --> Google[Google OAuth 2.0]
    Backend --> SMTP[SMTP Server]