# Діаграми послідовності (UC3: «Записатися на курс»)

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
    UI ->> API: POST /courses/{courseId}/enrollments
    API ->> Auth: validateSession(token)
    Auth -->> API: userId | SessionInvalid
    alt сесія недійсна
        API -->> UI: 401 Unauthorized
        UI -->> Student: перехід на вхід (UC1)
    else сесія дійсна
        API ->> CS: getCourse(courseId)
        CS ->> DB: findCourseById(courseId)
        DB -->> CS: Course | null
        CS ->> DB: countModules(courseId)
        DB -->> CS: moduleCount
        CS -->> API: CourseDto
        alt курс не знайдено
            API -->> UI: 404 Not Found
        else moduleCount == 0
            API -->> UI: 422 «Курс ще не має модулів»
        else курс доступний
            API ->> ES: enroll(userId, courseId)
            ES ->> DB: existsEnrollment(userId, courseId)
            DB -->> ES: true | false
            alt уже записаний
                ES -->> API: AlreadyEnrolled
                API -->> UI: 409 «Ви вже записані на цей курс»
            else новий запис
                ES ->> DB: saveEnrollment(userId, courseId)
                DB -->> ES: ok
                ES ->> NS: sendEnrollmentConfirmation(userId, courseId)
                ES -->> API: EnrollmentCreated
                API -->> UI: 201 Created
                UI -->> Student: курс у «Мої курси»
            end
        end
    end
```