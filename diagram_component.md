# Компонентна архітектура EduFlow

```mermaid
flowchart TB
    subgraph ClientSide["Клієнтський рівень"]
        WebClient["«component»\nEduFlow Web SPA"]
    end

    subgraph EduFlowSystem["«system» EduFlow Backend"]
        subgraph APILayer["Шар API та транспорту"]
            RestGateway["«component»\nREST API & Auth Middleware"]
        end

        IAuth((("«interface»\nIAuthService")))
        ICatalog((("«interface»\nICatalogService")))
        ICourseMgmt((("«interface»\nICourseAuthoringService")))
        IEnroll((("«interface»\nIEnrollmentService")))

        subgraph ServiceLayer["Шар прикладних сервісів"]
            AuthService["«component»\nAuthService"]
            CatalogService["«component»\nCatalogService"]
            CourseService["«component»\nCourseAuthoringService"]
            EnrollService["«component»\nEnrollmentService"]
            EmailWorker["«component»\nEmailWorker"]
        end

        IUserRepo((("«interface»\nIUserRepository")))
        ICourseRepo((("«interface»\nICourseRepository")))
        IModuleRepo((("«interface»\nIModuleRepository")))
        IEnrollRepo((("«interface»\nIEnrollmentRepository")))
        IOutboxRepo((("«interface»\nIOutboxRepository")))
        ISessionStore((("«interface»\nISessionStore")))

        subgraph DataLayer["Шар доступу до даних (Repository)"]
            UserRepo["«component»\nUserRepository"]
            CourseRepo["«component»\nCourseRepository"]
            ModuleRepo["«component»\nModuleRepository"]
            EnrollRepo["«component»\nEnrollmentRepository"]
            OutboxRepo["«component»\nOutboxRepository"]
            SessionRepo["«component»\nSessionStore"]
        end

        DB[("«database»\nPostgreSQL")]
    end

    IOAuth2((("«interface»\nIOAuth2Provider")))
    IMail((("«interface»\nIMailSender")))

    subgraph ExternalSystems["Зовнішні сервіси (поза межею системи)"]
        GoogleIdP["«external system»\nIdentity Provider (Google OAuth 2.0)"]
        SMTPGateway["«external system»\nSMTP / Email Gateway"]
    end

    WebClient -- "HTTPS / JSON" --> RestGateway

    RestGateway -. "uses" .-> IAuth
    RestGateway -. "uses" .-> ICatalog
    RestGateway -. "uses" .-> ICourseMgmt
    RestGateway -. "uses" .-> IEnroll
    RestGateway -. "uses" .-> ISessionStore

    IAuth --- AuthService
    ICatalog --- CatalogService
    ICourseMgmt --- CourseService
    IEnroll --- EnrollService

    AuthService -. "uses" .-> IUserRepo
    AuthService -. "uses" .-> ISessionStore
    AuthService -. "uses" .-> IOAuth2

    CatalogService -. "uses" .-> ICourseRepo

    CourseService -. "uses" .-> ICourseRepo
    CourseService -. "uses" .-> IModuleRepo

    EnrollService -. "uses" .-> ICourseRepo
    EnrollService -. "uses" .-> IModuleRepo
    EnrollService -. "uses" .-> IEnrollRepo
    EnrollService -. "uses" .-> IOutboxRepo

    EmailWorker -. "uses" .-> IOutboxRepo
    EmailWorker -. "uses" .-> IMail

    IUserRepo --- UserRepo
    ICourseRepo --- CourseRepo
    IModuleRepo --- ModuleRepo
    IEnrollRepo --- EnrollRepo
    IOutboxRepo --- OutboxRepo
    ISessionStore --- SessionRepo

    UserRepo --> DB
    CourseRepo --> DB
    ModuleRepo --> DB
    EnrollRepo --> DB
    OutboxRepo --> DB
    SessionRepo --> DB

    IOAuth2 --- GoogleIdP
    IMail --- SMTPGateway