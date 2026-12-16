# DEFENSE — Завдання 5: Компонентна архітектура (Component Diagram)

## Намір і критерії (1–2 речення)
Проєктування компонентної архітектури системи EduFlow у нотації UML Component Diagram (`diagram_component.puml` зі згенерованим SVG-рендером `diagram_component.svg`), що охоплює клієнтський SPA, шари бекенду, PostgreSQL та зовнішні сервіси. Критерії: справжня UML-нотація компонентів із пакетами, портами й контрактами ball-and-socket лише для замінних зовнішніх провайдерів, відсутність циклів між модулями та повне узгодження з артефактами Завдань 1–4.

## Топ-3 розбіжності (spec ↔ артефакт) + коміт-виправлення

| № | Розбіжність (spec ↔ артефакт) | Як виправлено | Коміт |
| :-: | :--- | :--- | :--- |
| 1 | На компонентній діаграмі був відсутній асинхронний сигнал `EmailQueued` від `EnrollmentService` до `EmailWorker`, визначений у процесі `UC3` Завдання 4 (`diagram_activity.md`), а `EduFlow Web SPA` перебував поза межею системи | Додано залежність `<<async signal>> EmailQueued` між `EnrollmentService` і `EmailWorker` та внесено `EduFlow Web SPA` у межу `Система EduFlow` (`diagram_component.puml`, `diagram_component.svg`, `adr/005-...md`) | фінальний коміт PR #5 (`task5-architecture`) |
| 2 | Учасники Sequence-діаграм Завдання 3 (`EnrollmentController`, `CourseService`, `NotificationService`) не збігалися з назвами компонентів, а матриця трасування помилково містила відсутні в `diagram_seq.md` потоки | Зафіксовано мапінг еволюції учасників Завдання 3 у компоненти Завдання 5 в `adr/005-...md`, оновлено стовпчик Sequence у `spec.md` та виправлено пояснення у розділі «Перевірка» | фінальний коміт PR #5 (`task5-architecture`) |
| 3 | Діаграма не показувала протокольні порти (`HTTP`, `SQL`, `OIDC`, `SMTP`), потрібні для перевірки вимог `NFR-03`, `UC1` і `R7`, та використовувала lollipop для внутрішніх репозиторіїв | Переведено модель на PlantUML component із портами `portin`/`portout`, замінено внутрішні зв'язки на пунктирні залежності `..>` і залишено ball-and-socket лише для `IOAuth2Provider` та `IMailSender` (`diagram_component.puml`, `adr/005-...md`) | фінальний коміт PR #5 (`task5-architecture`) |

## Ключове рішення — які альтернативи зважив і чому обрав цю (ADR)
У `adr/005-layered-modular-architecture-and-repository-pattern.md` обрано архітектуру **модульного моноліту з чітким шаруванням (`Клієнтський рівень → API → Services → Repositories`) та фоновим воркером** замість прямолінійного Transaction Script або розподілених мікросервісів. Внутрішні модулі пов'язані пунктирними залежностями без циклів (`EnrollmentService` читає `CourseRepository` і `ModuleRepository` напряму, не викликаючи `CourseAuthoringService`), локальні ACID-транзакції PostgreSQL гарантують цілісність `Enrollment` та `EmailOutbox` (`ADR 004`), а контракти ball-and-socket (`IOAuth2Provider`, `IMailSender`) ізолюють зовнішніх постачальників від ядра системи.

## Перевірка — узгодженість із усім ланцюгом моделей (як перевірив)
1. **Трасування до ER-моделі (Завдання 1):** Усі чотири сутності (`User`, `Course`, `Module`, `Enrollment`) інкапсульовано у відповідних репозиторіях шару доступу до даних, а інфраструктурні таблиці `EmailOutbox` та `Session` винесено в `OutboxRepository` і `SessionStore`.
2. **Трасування до вимог і сценаріїв (Завдання 2):** У матриці трасування Завдання 5 у `spec.md` кожен компонент прив'язаний до вимог `R1`–`R8`, прецедентів `UC1`–`UC6` та обмежень `NFR-01`–`NFR-04` (визначених у Завданні 2), а непокриту вимогу `R9` зафіксовано як винесену поза обсяг.
3. **Трасування до діаграм послідовності (Завдання 3) та процесів (Завдання 4):** Узгоджено склад учасників п'яти діаграм `UC3` із `diagram_seq.md` з компонентами Завдання 5 (`Web UI` → `EduFlow Web SPA`, `EnrollmentController` → `REST API & Auth Middleware`, `CourseService` → `CourseAuthoringService` та прямі репозиторії для `EnrollmentService`, `NotificationService` → `OutboxRepository` + `EmailWorker`), а в матриці виправлено прив'язку вузла `ReadDB` до доріжки `PostgreSQL DB` із `diagram_activity.md`.

## Здача
- GitHub PR: https://github.com/polina-smnnk/lab1.kpi/pull/5
- Заповнений документ `DEFENSE_task5.md` у гілці `task5-architecture` та Google Doc у Classroom.
