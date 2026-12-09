# Діаграма діяльності EduFlow (чернетка)

```mermaid
flowchart TD
    Start((●)) --> Click[Студент натискає Записатися]
    Click --> CheckCourse{Курс існує?}
    CheckCourse -- Ні --> Err404[Помилка 404] --> End1(((◉)))
    CheckCourse -- Так --> Save[Створити запис Enrollment]
    Save --> SendEmail[Надіслати лист через SMTP]
    SendEmail --> Show[Показати курс у Мої курси]
    Show --> End2(((◉)))