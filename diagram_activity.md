# Діаграма діяльності EduFlow: UC3 «Записатися на курс»

```mermaid
flowchart TD
    subgraph StudentLane["Студент"]
        Start((●)) --> OpenCourse[Відкрити сторінку курсу та натиснути Записатися]
        Err401View[Отримати 401 і перейти на сторінку входу] --> EndErr1(((◉)))
        Err404View[Отримати повідомлення Курс не знайдено] --> EndErr2(((◉)))
        ErrEmptyView[Отримати повідомлення Курс ще не опубліковано] --> EndErr3(((◉)))
        ErrDupView[Отримати повідомлення Ви вже записані на цей курс] --> EndErr4(((◉)))
        SuccessView[Побачити курс у розділі Мої курси] --> EndOk(((◉)))
    end

    subgraph BackendLane["EduFlow Backend"]
        OpenCourse --> CheckSession{Сесія дійсна? R2}
        CheckSession -- Ні --> Err401View
        CheckSession -- Так --> QueryCourse[Запитати дані курсу та кількість модулів]
        QueryCourse --> CourseExists{Курс існує? R3}
        CourseExists -- Ні --> Err404View
        CourseExists -- Так --> HasModules{Кількість модулів >= 1? R4}
        HasModules -- Ні --> ErrEmptyView
        HasModules -- Так --> CheckDup{Є активний Enrollment? R6}
        CheckDup -- Так --> ErrDupView
        CheckDup -- Ні --> ForkTx[=== Fork: Атомарний запис ===]
        ForkTx --> InsertEnroll[Створити Enrollment status=active R5]
        ForkTx --> InsertOutbox[Додати задачу в EmailOutbox R7]
        InsertEnroll --> JoinTx[=== Join: Commit транзакції ===]
        InsertOutbox --> JoinTx
        JoinTx --> EmitSignal>"Send Signal: EmailQueued"]
        EmitSignal --> SuccessView
    end

    subgraph DBLane["PostgreSQL DB"]
        QueryCourse -.-> ReadDB[(Читання Course, Module, Enrollment)]
        ReadDB -.-> CourseExists
        InsertEnroll -.-> WriteEnroll[(INSERT Enrollment)]
        InsertOutbox -.-> WriteOutbox[(INSERT EmailOutbox)]
        WriteEnroll -.-> JoinTx
        WriteOutbox -.-> JoinTx
    end

    subgraph WorkerLane["Email Worker (Асинхронна черга)"]
        EmitSignal -.-> AcceptSignal[/"Accept Event: EmailQueued"/]
        AcceptSignal --> TrySend[Спроба надіслати лист через SMTP]
        TrySend --> SentOk{Лист доставлено? R8}
        SentOk -- Так --> MarkSent[(Оновити EmailOutbox: sent)] --> EndWorker1(((◉)))
        SentOk -- Ні --> CheckRetry{Спроб < 6? R8}
        CheckRetry -- Так --> Wait10m[Очікувати 10 хв] --> TrySend
        CheckRetry -- Ні --> MarkFailed[(Оновити EmailOutbox: failed)] --> EndWorker2(((◉)))
    end