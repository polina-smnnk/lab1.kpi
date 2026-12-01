# Діаграми послідовності (UC3: «Записатися на курс»)

## Сценарій 1: Успішний запис студента на курс (Happy path — 201 Created)

```mermaid
sequenceDiagram
    actor Student as Студент
    participant UI as Web UI
    participant API as EnrollmentController
    participant Auth as AuthService
    participant CS as CourseService
    participant ES as EnrollmentService
    participant DB as БД EduFlow
    participant NS as NotificationService
    actor Mail as Email-сервіс

    Student ->> UI: натискає «Записатися»
    activate UI
    UI ->> API: POST /courses/{courseId}/enrollments (token)
    activate API

    API ->> Auth: validateSession(token)
    activate Auth
    Auth -->> API: userId
    deactivate Auth

    API ->> CS: getCourse(courseId)
    activate CS
    CS ->> DB: findCourseById(courseId)
    activate DB
    DB -->> CS: Course
    deactivate DB
    CS ->> DB: countModules(courseId)
    activate DB
    DB -->> CS: moduleCount (> 0)
    deactivate DB
    CS -->> API: CourseDto
    deactivate CS

    API ->> ES: enroll(userId, courseId)
    activate ES
    ES ->> DB: existsEnrollment(userId, courseId)
    activate DB
    DB -->> ES: false
    deactivate DB
    ES ->> DB: saveEnrollment(userId, courseId)
    activate DB
    DB -->> ES: ok
    deactivate DB

    ES -) NS: sendEnrollmentConfirmation(userId, courseId)
    activate NS
    ES -->> API: EnrollmentCreated
    deactivate ES

    API -->> UI: 201 Created
    deactivate API
    UI -->> Student: курс у «Мої курси»
    deactivate UI

    NS ->> DB: getUserEmail(userId), getCourseTitle(courseId)
    activate DB
    DB -->> NS: email, title
    deactivate DB

    loop До 6 спроб, пауза 10 хв (R8)
        NS ->> Mail: sendMail(email, subject, body)
        Mail -->> NS: 202 Accepted (messageId) / 5xx error
        opt Помилка 5xx або тайм-аут
            Note over NS: Очікування 10 хв перед повторною спробою
        end
    end
    deactivate NS
```

## Сценарій 2: Недійсна або прострочена сесія (Error path — 401 Unauthorized)

```mermaid
sequenceDiagram
    actor Student as Студент
    participant UI as Web UI
    participant API as EnrollmentController
    participant Auth as AuthService

    Student ->> UI: натискає «Записатися»
    activate UI
    UI ->> API: POST /courses/{courseId}/enrollments (token)
    activate API

    API ->> Auth: validateSession(token)
    activate Auth
    Auth -->> API: SessionInvalid
    deactivate Auth

    break Сесія недійсна або прострочена (R2, R3)
        API -->> UI: 401 Unauthorized
        UI -->> Student: перехід на вхід (UC1)
    end

    deactivate API
    deactivate UI
```

## Сценарій 3: Курс не знайдено (Error path — 404 Not Found)

```mermaid
sequenceDiagram
    actor Student as Студент
    participant UI as Web UI
    participant API as EnrollmentController
    participant Auth as AuthService
    participant CS as CourseService
    participant DB as БД EduFlow

    Student ->> UI: натискає «Записатися»
    activate UI
    UI ->> API: POST /courses/{courseId}/enrollments (token)
    activate API

    API ->> Auth: validateSession(token)
    activate Auth
    Auth -->> API: userId
    deactivate Auth

    API ->> CS: getCourse(courseId)
    activate CS
    CS ->> DB: findCourseById(courseId)
    activate DB
    DB -->> CS: null
    deactivate DB
    CS -->> API: CourseNotFound
    deactivate CS

    break Курс із вказаним courseId не знайдено
        API -->> UI: 404 Not Found
        UI -->> Student: повідомлення «Курс не знайдено»
    end

    deactivate API
    deactivate UI
```

## Сценарій 4: Курс ще не має жодного модуля (Alternate path — 422 Unprocessable Entity)

```mermaid
sequenceDiagram
    actor Student as Студент
    participant UI as Web UI
    participant API as EnrollmentController
    participant Auth as AuthService
    participant CS as CourseService
    participant DB as БД EduFlow

    Student ->> UI: натискає «Записатися»
    activate UI
    UI ->> API: POST /courses/{courseId}/enrollments (token)
    activate API

    API ->> Auth: validateSession(token)
    activate Auth
    Auth -->> API: userId
    deactivate Auth

    API ->> CS: getCourse(courseId)
    activate CS
    CS ->> DB: findCourseById(courseId)
    activate DB
    DB -->> CS: Course
    deactivate DB
    CS ->> DB: countModules(courseId)
    activate DB
    DB -->> CS: 0
    deactivate DB
    CS -->> API: CourseDto (moduleCount = 0)
    deactivate CS

    break У курсі відсутні модулі (умова R5)
        API -->> UI: 422 «Курс ще не має модулів»
        UI -->> Student: помилка запису на порожній курс
    end

    deactivate API
    deactivate UI
```

## Сценарій 5: Повторний запис на курс (Alternate path — 409 Conflict)

```mermaid
sequenceDiagram
    actor Student as Студент
    participant UI as Web UI
    participant API as EnrollmentController
    participant Auth as AuthService
    participant CS as CourseService
    participant ES as EnrollmentService
    participant DB as БД EduFlow

    Student ->> UI: натискає «Записатися»
    activate UI
    UI ->> API: POST /courses/{courseId}/enrollments (token)
    activate API

    API ->> Auth: validateSession(token)
    activate Auth
    Auth -->> API: userId
    deactivate Auth

    API ->> CS: getCourse(courseId)
    activate CS
    CS ->> DB: findCourseById(courseId)
    activate DB
    DB -->> CS: Course
    deactivate DB
    CS ->> DB: countModules(courseId)
    activate DB
    DB -->> CS: moduleCount (> 0)
    deactivate DB
    CS -->> API: CourseDto
    deactivate CS

    API ->> ES: enroll(userId, courseId)
    activate ES
    ES ->> DB: existsEnrollment(userId, courseId)
    activate DB
    DB -->> ES: true
    deactivate DB
    ES -->> API: AlreadyEnrolled
    deactivate ES

    break Студент уже записаний на цей курс (умова R6, сценарій S2)
        API -->> UI: 409 «Ви вже записані на цей курс»
        UI -->> Student: повідомлення про повторний запис
    end

    deactivate API
    deactivate UI
```