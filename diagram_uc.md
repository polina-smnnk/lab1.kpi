# Use Case діаграма EduFlow (PlantUML)

```plantuml
@startuml
left to right direction
skinparam packageStyle rectangle

actor "Користувач" as User
actor "Студент" as Student
actor "Викладач" as Instructor
actor "Identity Provider\n(Google OAuth 2.0)" as IdP <<система>>

Student --|> User
Instructor --|> User

rectangle "EduFlow" {
  usecase "UC1: Увійти в систему" as UC1
  usecase "UC2: Переглянути каталог курсів" as UC2
  usecase "UC3: Записатися на курс" as UC3
  usecase "UC4: Переглянути модулі курсу" as UC4
  usecase "UC5: Створити курс" as UC5
  usecase "UC6: Додати модуль до курсу" as UC6
}

User --> UC1
UC1 --> IdP
User --> UC2

Student --> UC3
Student --> UC4

Instructor --> UC5
Instructor --> UC6
@enduml
```