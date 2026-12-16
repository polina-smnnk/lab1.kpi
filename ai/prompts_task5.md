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

## Промпт 3: Переведення компонентної діаграми у нотацію PlantUML Component Diagram
> Переведи компонентну модель EduFlow із Mermaid flowchart у повноцінну нотацію PlantUML component: оформи шари пакетами (package), внеси EduFlow Web SPA всередину межі системи EduFlow, додай порти (HTTP/REST, SQL, OIDC, SMTP), залиш lollipop/socket лише для замінних зовнішніх контрактів IOAuth2Provider та IMailSender, заміни внутрішні зв'язки на пунктирні залежності та покажи асинхронний сигнал EmailQueued до EmailWorker.

### Відповідь ШІ (чернетка PlantUML):
> Згенеровано PlantUML-опис `diagram_component.puml` і рендер `diagram_component.svg` із пакетами рівнів, портами `portin`/`portout`, елементом `database PostgreSQL`, зовнішніми системами `Google OAuth 2.0` і `SMTP / Email Gateway` через lollipop/socket та асинхронною залежністю `<<async signal>> EmailQueued` від `EnrollmentService` до `EmailWorker`.

### Моя звірка з ланцюгом Завдань 1–4 та ручне доопрацювання специфікації:
1. **Звірка з Завданням 4 (`diagram_activity.md`):** Додано сигнал `EmailQueued` між `EnrollmentService` та `EmailWorker`, внесено `EduFlow Web SPA` у межу системи та виправлено в матриці посилання на вузол `ReadDB` у доріжці `PostgreSQL DB`.
2. **Звірка з Завданням 3 (`diagram_seq.md`):** Узгоджено учасників п'яти діаграм `UC3` (`Web UI`, `EnrollmentController`, `AuthService`, `CourseService`, `EnrollmentService`, `БД`, `NotificationService`, `Email-сервіс`) із компонентами Завдання 5 та зафіксовано це у `ADR 005`, `spec.md` і `DEFENSE_task5.md`.
3. **Звірка з Завданням 2 (`spec.md`):** Додано протокольні порти (`HTTP/REST`, `SQL`, `OIDC`, `SMTP`) під вимоги безпеки та зовнішніх інтеграцій (`R1`, `R2`, `R7`, `NFR-02`, `NFR-03`).
