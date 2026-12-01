# Діаграма варіантів використання (EduFlow)

```mermaid
flowchart LR
    U(["Користувач"])
    S(["Студент"])
    T(["Викладач"])
    IdP["«система»<br/>Identity Provider<br/>(Google OAuth 2.0)"]
    Mail["«система»<br/>Email-сервіс"]

    S -->|узагальнення| U
    T -->|узагальнення| U

    subgraph EduFlow
        UC1(["UC1 Увійти через OAuth"])
        UC2(["UC2 Переглянути каталог курсів"])
        UC3(["UC3 Записатися на курс"])
        UC4(["UC4 Переглянути модулі курсу"])
        UC5(["UC5 Створити курс"])
        UC6(["UC6 Керувати модулями курсу"])
        UC7(["UC7 Змінити порядок модулів"])
        UC8(["UC8 Переглянути студентів курсу"])
        UC9(["UC9 Перевірити сесію"])
        UC10(["UC10 Надіслати лист-підтвердження"])
    end

    U --> UC1
    U --> UC2
    S --> UC3
    S --> UC4
    T --> UC5
    T --> UC6
    T --> UC8

    UC1 --> IdP
    UC10 --> Mail

    UC3 -.->|"«include»"| UC9
    UC5 -.->|"«include»"| UC9
    UC6 -.->|"«include»"| UC9
    UC3 -.->|"«include»"| UC10
    UC3 -.->|"«extend»"| UC2
    UC7 -.->|"«extend»"| UC6
```