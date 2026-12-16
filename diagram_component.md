# Компонентна архітектура EduFlow

Візуальний рендер, згенерований із `diagram_component.puml`:

![Компонентна діаграма EduFlow](./diagram_component.svg)

## Текстовий опис моделі (PlantUML)

```plantuml
@startuml
top to bottom direction
skinparam componentStyle uml2

interface "IOAuth2Provider" as IOAuth2
interface "IMailSender" as IMail

rectangle "Система EduFlow" as EduFlowSystem {

  package "Клієнтський рівень" {
    component "EduFlow Web SPA" as WebSPA {
      portout "HTTPS" as SpaHttpsOut
    }
  }

  package "Шар API та транспорту" {
    component "REST API & Auth Middleware" as RestGateway {
      portin "HTTP/REST" as ApiHttpIn
    }
  }

  package "Шар прикладних сервісів" {
    component "AuthService" as AuthService {
      portout "OIDC" as OidcPort
    }
    component "CatalogService" as CatalogService
    component "CourseAuthoringService" as CourseService
    component "EnrollmentService" as EnrollService
    component "EmailWorker" as EmailWorker {
      portout "SMTP" as SmtpPort
    }
  }

  package "Шар доступу до даних (Repository)" {
    component "UserRepository" as UserRepo
    component "CourseRepository" as CourseRepo
    component "ModuleRepository" as ModuleRepo
    component "EnrollmentRepository" as EnrollRepo
    component "OutboxRepository" as OutboxRepo
    component "SessionStore" as SessionRepo
  }

  database "PostgreSQL" as DB {
    portin "SQL" as PgSqlIn
  }
}

component "Identity Provider\n(Google OAuth 2.0)" as GoogleIdP <<external system>>
component "SMTP / Email Gateway" as SMTPGateway <<external system>>

SpaHttpsOut --> ApiHttpIn : HTTPS / JSON

RestGateway ..> AuthService : <<uses>>
RestGateway ..> CatalogService : <<uses>>
RestGateway ..> CourseService : <<uses>>
RestGateway ..> EnrollService : <<uses>>
RestGateway ..> SessionRepo : <<uses>>

EnrollService ..> EmailWorker : <<async signal>>\nEmailQueued

AuthService ..> UserRepo : <<uses>>
AuthService ..> SessionRepo : <<uses>>

CatalogService ..> CourseRepo : <<uses>>

CourseService ..> CourseRepo : <<uses>>
CourseService ..> ModuleRepo : <<uses>>

EnrollService ..> CourseRepo : <<uses>>
EnrollService ..> ModuleRepo : <<uses>>
EnrollService ..> EnrollRepo : <<uses>>
EnrollService ..> OutboxRepo : <<uses>>

EmailWorker ..> OutboxRepo : <<uses>>

UserRepo --> PgSqlIn
CourseRepo --> PgSqlIn
ModuleRepo --> PgSqlIn
EnrollRepo --> PgSqlIn
OutboxRepo --> PgSqlIn
SessionRepo --> PgSqlIn

GoogleIdP -- IOAuth2
OidcPort --( IOAuth2

SMTPGateway -- IMail
SmtpPort --( IMail
@enduml
```
