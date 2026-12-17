# Історія промптів та аудит ШІ (Завдання 5 — Component Diagram)

## Промпт 1: Генерація первинної компонентної діаграми EduFlow
> Побудуй UML Component Diagram у нотації Mermaid для платформи EduFlow (вебклієнт, бекенд, база даних PostgreSQL, авторизація через Google OAuth 2.0 та відправка листів через SMTP).

### Повна відповідь ШІ (чернетка):
> ```mermaid
> flowchart TB
>     WebUI[Web UI] --> Backend[EduFlow Monolith Backend]
>     Backend --> DB[(PostgreSQL)]
>     Backend --> Google[Google OAuth 2.0]
>     Backend --> SMTP[SMTP Server]
> ```

### Виявлені недоліки чернетки ШІ (що виправляємо у Коміті 2):
1. **Монолітний блок `Backend` без шарів та інтерфейсів:** Не виділено API/Transport шар, прикладні бізнес-сервіси та шар доступу до даних (Repository), відсутні `provided`/`required` інтерфейси, а також є ризик циклічної залежності між сервісом запису на курс і сервісом керування курсами при перевірці існування курсу та кількості модулів (`R3`, `R4`).
2. **Неузгодженість сховищ із концептуальною ER-моделлю Завдання 1:** У схемі БД не відокремлено репозиторії основних доменних сутностей (`User`, `Course`, `Module`, `Enrollment`) від інфраструктурних сховищ сесій (`R2`, `NFR-03`) та черги `EmailOutbox` (`R7`, `R8`, `ADR 004`).
3. **Відсутність межі системи (`System Boundary`):** Зовнішні провайдери `Google OAuth 2.0` та `SMTP Server` розміщено на одному рівні з внутрішніми модулями без виділення меж `EduFlowSystem` та абстрактних адаптерів.


## Промпт 2: Перевірка відсутності циклів та узгодженості інтерфейсів із Завданнями 1–4
> Я розділив EduFlow Backend на три шари (REST API & Auth Middleware, Application Services із фоновим EmailWorker, Data Access Repositories), виніс Google OAuth 2.0 та SMTP за межу системи через інтерфейси IOAuth2Provider і IMailSender, а в EnrollmentService підключив ICourseRepository та IModuleRepository замість виклику CourseAuthoringService. Перевір діаграму на цикли залежностей та покриття всіх вимог Завдань 1–4.

### Відповідь ШІ (уточнювальні запитання):
1. Чи має `CatalogService` залежати від `IModuleRepository`, якщо в `NFR-01` каталог відображає список курсів (до 20 на сторінку, відсортованих за `title`)?
2. Як розподілено відповідальність за перевірку сесії `R2` (`NFR-03`) між `REST API & Auth Middleware` та `AuthService`?

### Мої власні рішення після перевірки:
1. Для сторінки каталогу (`UC2`, `NFR-01`) достатньо даних із `ICourseRepository`, що мінімізує зайві JOIN-запити і допомагає вкластися в `≤ 1 с`; модулі завантажуються при відкритті конкретного курсу або перевірці в `EnrollService`.
2. `REST API & Auth Middleware` перевіряє валідність cookie-сесії через `ISessionStore` на всіх захищених маршрутах (`R2`), тоді як `AuthService` відповідає за OAuth-обмін із `IOAuth2Provider`, створення профілю через `IUserRepository` (`R1`) та генерацію нової сесії (`NFR-03`).
---

## Промпт 3: Перенесення компонентної діаграми у PlantUML та оновлення PR #5

> Переведи компонентну діаграму системи EduFlow із Mermaid у повноцінну нотацію PlantUML Component Diagram із портами, контрактами lollipop/socket для зовнішніх сервісів та SVG-рендером, узгодь артефакти Завдання 5 із Завданнями 1–4 і підготуй зміни для фіксації в одному коміті у PR #5.

### Первинна чернетка PlantUML від Gemini:
```plantuml
@startuml
top to bottom direction
skinparam componentStyle uml2
skinparam linetype ortho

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

' Клієнт -> API через порти
SpaHttpsOut --> ApiHttpIn : HTTPS / JSON

' API -> Сервіси та сесії (пунктирні залежності)
RestGateway ..> AuthService : <<uses>>
RestGateway ..> CatalogService : <<uses>>
RestGateway ..> CourseService : <<uses>>
RestGateway ..> EnrollService : <<uses>>
RestGateway ..> SessionRepo : <<uses>>

' Асинхронний сигнал процесу Завдання 4
EnrollService ..> EmailWorker : <<async signal>>\nEmailQueued

' Сервіси -> Репозиторії (пунктирні залежності, без циклів)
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

' Репозиторії -> PostgreSQL через порт SQL
UserRepo --> PgSqlIn
CourseRepo --> PgSqlIn
ModuleRepo --> PgSqlIn
EnrollRepo --> PgSqlIn
OutboxRepo --> PgSqlIn
SessionRepo --> PgSqlIn

' Замінні зовнішні контракти (lollipop & socket) через порти
GoogleIdP --() IOAuth2
OidcPort --( IOAuth2

SMTPGateway --() IMail
SmtpPort --( IMail
@enduml
```

### Фінальний текст `diagram_component.puml`, зафіксований у репозиторії (`a98715e`):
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

### Внесені зміни між чернеткою та фінальною версією в репозиторії:
1. Прибрано директиву `skinparam linetype ortho` для коректного автоматичного компонування пакетів і портів.
2. Замінено зв'язки `GoogleIdP --() IOAuth2` та `SMTPGateway --() IMail` на `GoogleIdP -- IOAuth2` і `SMTPGateway -- IMail` (PlantUML відображає наданий інтерфейс lollipop через `--` у парі з `interface`).
3. Вилучено службові коментарі з вихідного тексту діаграми (`' ...`).
4. Для генерації `diagram_component.svg` використано штатний 6-бітний кодувальник PlantUML замість стандартного `base64`.
5. Зіставлення учасників `diagram_seq.md` і вузла `ReadDB` у `spec.md` зафіксовано під час злиття `ebe8c45`, а документування фізичної таблиці `Session` (поза концептуальною ER-моделлю Завдання 1) винесено в окремий коміт оновлення `ADR 005` та `spec.md`.