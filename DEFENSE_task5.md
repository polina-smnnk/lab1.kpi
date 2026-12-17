# DEFENSE — Завдання 5: Компонентна архітектура (Component Diagram)

## Намір і критерії (1–2 речення)
Я спроєктувала компонентну архітектуру системи EduFlow у нотації PlantUML (`diagram_component.puml` і рендер `diagram_component.svg`), розподіливши систему на клієнтський рівень, шар API, прикладні сервіси, репозиторії, базу даних і зовнішні інтеграції без циклічних залежностей. Основні критерії — коректна UML-нотація з пакетами, портами й контрактами ball-and-socket лише для замінних зовнішніх постачальників, а також узгодженість із моделями Завдань 1–4.

## Топ-3 розбіжності (spec ↔ артефакт) + коміт-виправлення

| № | Розбіжність (spec ↔ артефакт) | Як виправлено | Коміт |
| :-: | :--- | :--- | :--- |
| 1 | Діаграма була виконана в Mermaid `flowchart TB` без портів і lollipop/socket, `EduFlow Web SPA` розміщувався поза межею системи, а асинхронний сигнал `EmailQueued` із Завдання 4 не було відображено | Перевела модель у PlantUML (`componentStyle uml2`), вніс SPA і `PostgreSQL` у межу `Система EduFlow`, додала порти `HTTPS`, `HTTP/REST`, `SQL`, `OIDC`, `SMTP`, ball-and-socket лише для `IOAuth2Provider`/`IMailSender`, залежність `<<async signal>> EmailQueued` і SVG-рендер (`diagram_component.puml`, `diagram_component.svg`, `adr/005-...md`) | `a98715e` |
| 2 | Стовпчики `Sequence` і `Activity` у матриці `spec.md` містили невідповідні учасники й потоки відносно `diagram_seq.md` та помилково відносили `QueryCourse` до доріжки `PostgreSQL DB` | Узгодила матрицю з фактичним складом `diagram_seq.md` (`Web UI`, `EnrollmentController`, `CourseService`, `NotificationService`, `БД`, `Email-сервіс`) і вказала вузол `ReadDB` у доріжці `PostgreSQL DB` *(зміну зафіксовано під час розв'язання конфлікту злиття)* | `ebe8c45` |
| 3 | У `ADR 004` окремо задокументовано фізичну таблицю `EmailOutbox` поза концептуальною ER-моделлю, тоді як таблиця `Session` (`SessionStore` → `PostgreSQL`, `NFR-03`) була присутня в архітектурі без пояснення полів і статусу відносно Завдання 1 | Окремим комітом додала опис інфраструктурної таблиці `Session` (`id`/`token_hash`, `user_id`, `created_at`, `expires_at`, TTL `24 год`) та її ізоляції в `SessionStore` у `adr/005-...md` і `spec.md` без зміни концептуальної `diagram.md` | `2495245` |

## Ключове рішення — які альтернативи зважив і чому обрав цю (ADR)
У `adr/005-layered-modular-architecture-and-repository-pattern.md` я зіставила три варіанти: монолітний Transaction Script, мікросервісну архітектуру та модульний моноліт із шаруванням (`Клієнтський рівень → API → Сервіси → Репозиторії`). Обрала модульний моноліт: за навантаження у 200 одночасних користувачів мікросервіси створюють надлишкову складність та ускладнюють підтримку локальної ACID-транзакції між `Enrollment` і `EmailOutbox`, тоді як Transaction Script призводить до змішування HTTP-логіки із SQL-запитами. Усередині системи модулі пов'язані пунктирними залежностями без циклів (`EnrollmentService` напряму звертається до `CourseRepository` і `ModuleRepository`), а `IOAuth2Provider` та `IMailSender` ізольовано через ball-and-socket для можливості заміни зовнішніх провайдерів без змін у ядрі.

## Перевірка — узгодженість із усім ланцюгом моделей (як перевірив)
1. **ER-модель (Завдання 1):** переконалась, що кожна з чотирьох доменних сутностей (`User`, `Course`, `Module`, `Enrollment`) має власний репозиторій, а інфраструктурні таблиці фізичної БД (`EmailOutbox` за `ADR 004` і `Session` за `ADR 005` / `NFR-03`) виокремлено в `OutboxRepository` та `SessionStore`.
2. **Вимоги та UC (Завдання 2):** перевірила, що до `spec.md` підтягнуто актуальні визначення `R1`–`R9` і `NFR-01`–`NFR-04` (злиття `ebe8c45`), усі компоненти прив'язані до відповідних вимог, а `R9` (`completed`) позначено як винесене поза обсяг.
3. **Sequence (Завдання 3) та Activity (Завдання 4):** звірила кожного учасника п'яти діаграм `UC3` у `diagram_seq.md` із компонентами (`Web UI` → `EduFlow Web SPA`, `EnrollmentController` → `REST API & Auth Middleware`, `CourseService` → `CourseAuthoringService`, `NotificationService` → `OutboxRepository` + `EmailWorker`), а за `diagram_activity.md` перевірила коректність доріжок (`ReadDB`, `WriteEnroll`, `WriteOutbox` у `PostgreSQL DB`) і маршруту сигналу `EmailQueued`.

## Здача
- GitHub PR: https://github.com/polina-smnnk/lab1.kpi/pull/5
- Файл `DEFENSE_task5.md` у гілці `task5-architecture` та Google Doc у Classroom.
