## 1 - будування use case діаграми
**Промт**
>Побудуй use case діаграму спираючись на мій spec.md (Use Case Diagram (PlantUML / Mermaid) з ≥2 типами акторів, include/extend, узагальненням.) зроби в мермейд

**Відповідь від AI**
```mermaid
flowchart LR
    Guest("Guest<br/>(Гість)")
    Customer("Customer<br/>(Клієнт)")
    Pay[["Payment API<br/>(зовнішня система)"]]
    NP[["Nova Poshta API<br/>(зовнішня система)"]]

    subgraph System["Онлайн-магазин техніки"]
        UC01(["UC-01 Переглянути каталог"])
        UC02(["UC-02 Відфільтрувати товари"])
        UC03(["UC-03 Оформити замовлення"])
        UC04(["UC-04 Перевірити наявність товару"])
        UC05(["UC-05 Обрати відділення Нової Пошти"])
        UC06(["UC-06 Оплатити замовлення"])
        UC07(["UC-07 Скасувати замовлення"])
        UC08(["UC-08 Переглянути історію та статус замовлень"])
        UC09(["UC-09 Зареєструвати ТТН"])
    end

    Customer ==>|"узагальнення (Customer успадковує Guest)"| Guest

    Guest --- UC01
    Guest --- UC02
    Customer --- UC03
    Customer --- UC06
    Customer --- UC07
    Customer --- UC08
    Pay --- UC06
    NP --- UC05
    NP --- UC09

    UC03 -. "«include»" .-> UC04
    UC05 -. "«extend» (доставка = Нова Пошта)" .-> UC03
    UC02 -. "«extend» (користувач задає фільтр)" .-> UC01
```

## 2 - фікс формолювання та статусів
**Промт**
>Можеш виправити розбіжності по статусу замовленя в spec.md readme.md та виправь формулювання в Req там помоему є теж розбіжність, якщо нема то повідомь про це

**Відповідь від AI**
spec.md — у розділі Order замінити рядок статусу
Було: 
>* `status` — поточний стан замовлення (нове, сплачене, доставлене)

Стало:
>* `status` — поточний стан замовлення (нове, сплачене, доставлене, скасоване)

README.md — синхронізувати той самий список
Було:
>* **Відстеження статусів:** контроль життєвого циклу замовлення (нове, сплачене, доставлене)

Стало: 
>* **Відстеження статусів:** контроль життєвого циклу замовлення (нове, сплачене, доставлене, скасоване)

Req-02 та Req-03
> Req-02 - WHILE замовлення перебуває в статусі «нове» й очікує відповіді від платіжної системи, система SHALL блокувати повторні запити на проведення платежів
> Req-03 - WHILE замовлення перебуває в статусі «нове», WHEN клієнт скасовує замовлення в особистому кабінеті, система SHALL змінити статус на «скасоване» і повернути кількість товару до складу

diagram.mmd чіпати не потрібно — поле status там типу string без переліку значень, воно вже універсальне.

## 3 - пояснення матрици трасування
**Промт**
>Поясни простими словами що таке матриця трасування, також поясни вимоги (Матриця трасування: зв'язки багато-до-багатьох (не 1:1); позначити непокриті вимоги/UC.)

**Відповідь від AI**
Смисл простими словами.
Що це взагалі таке
Що це взагалі таке

Матриця трасування — це таблиця-звірка: «яка вимога якими сценаріями/UC перевіряється, і навпаки». Рядки — ваші EARS-вимоги (Req-01...Req-06), стовпці — ваші UC та Gherkin-сценарії. На перетині ставиться позначка (або ●), якщо цей UC/сценарій реалізує/перевіряє цю вимогу.

Навіщо вона потрібна в реальній розробці: щоб відповісти на два питання —

«Ця вимога точно десь реалізована і протестована?» (порожній рядок = вимога висить у повітрі, її ніхто не робив).
«Цей екран/функція точно для чогось потрібна, чи є взагалі вимога, яка її обґрунтовує?» (порожній стовпець = функція без обґрунтування, незрозуміло навіщо вона).

Що конкретно просить завдання

З опису: «матриця трасування «вимога-id ↔ сценарій/UC» як таблиця в Markdown» + «зв'язки багато-до-багатьох (не 1:1); позначити непокриті вимоги/UC».

Це дві конкретні речі:

Зробити таблицю, де рядки — вимоги, стовпці — UC та/або Gherkin-сценарії, і позначити перетини.
Показати, що зв'язки не 1:1 — тобто не повинно бути так, що кожна вимога пов'язана строго з одним UC і навпаки. У вас у житті одна вимога (наприклад Req-04 — перевірка залишку) може перевірятись одразу кількома сценаріями (і happy path, і unhappy path), а один UC (наприклад «оформити замовлення») може реалізовувати одразу кілька вимог одночасно (і про ціну, і про залишок, і про доставку). Це і є «багато-до-багатьох».
Позначити непокриті — тобто чітко написати, які вимоги не мають жодного UC/сценарію (у вас це Req-06, навмисно), і які UC не мають жодної формальної вимоги (у вас це, наприклад, UC-01 «переглянути каталог» — формального Req під це немає).

## 4 - побудова матриці трасування
**Промт**
>Допоможи побудувати матрицю трасування по всім вимогам завдання

**Відповідь від AI**
Вставте цей блок у spec.md після розділу «Use Case Diagram»:
## Матриця трасування

| Вимога/UC | Трасується на | Коментар |
|---|---|---|
| Req-01 | UC-03; US-01 Сценарій 1 | покрита |
| Req-02 | UC-06 | UC є, Gherkin-сценарію немає |
| Req-03 | UC-07 | UC є, Gherkin-сценарію немає |
| Req-04 | UC-03; UC-04; US-01 Сценарій 1 (частково); US-01 Сценарій 2 | покрита кількома сценаріями |
| Req-05 | UC-03 (частково); UC-05; US-02 Сценарій 1 | покрита |
| Req-06 | — | **непокрита**: фоновий процес без UC (див. примітку в EARS) |
| UC-01 | — | немає формальної вимоги (відповідає меті «Зручна навігація каталогом») |
| UC-02 | — | немає формальної вимоги |
| UC-08 | — | немає формальної вимоги (відповідає меті «Відстеження життєвого циклу замовлення») |
| UC-09 | — | немає формальної вимоги |

**Чому багато-до-багатьох:** UC-03 реалізує відразу три вимоги (Req-01, Req-04, Req-05), а Req-04 своєю чергою перевіряється і в UC-03, і в UC-04, і в обох сценаріях US-01 — тобто зв'язок не 1:1 в обидва боки.

## 5 - допомога з додаванням аунтефікації та зручного пошуку (підказки після 3 символів і виправлення помилок у запиті)
**Промт**
>давай додамо аутенфікацію та зручний пошук про який я тобі розповідав та розкажи як це зробити

**Відповідь від AI**
Додаємо дві речі: **автентифікацію** (реєстрація та вхід) і **зручний пошук** (підказки після 3 символів і виправлення помилок у запиті). Зміни потрібні в п'яти місцях. Нумерацію я продовжив від наявних: вимоги з Req-07, UC з UC-10, історії з US-03.

## 1. `spec.md` — EARS-вимоги

Додайте після Req-06:

```markdown
* **Req-07 (Event-Driven):**
WHEN гість надсилає форму реєстрації з ПІБ, email, телефоном і паролем, система SHALL створити обліковий запис клієнта
* **Req-08 (Unwanted Behaviour):**
IF email, вказаний під час реєстрації, вже належить іншому обліковому запису, THEN система SHALL відхилити реєстрацію та повідомити, що цей email вже використовується
* **Req-09 (Event-Driven):**
WHEN користувач вводить email і пароль, що відповідають зареєстрованому обліковому запису, система SHALL авторизувати його як клієнта
* **Req-10 (Unwanted Behaviour):**
IF користувач 5 разів поспіль вводить неправильний пароль, THEN система SHALL заблокувати вхід до цього облікового запису на 15 хвилин
* **Req-11 (State-Driven):**
WHILE користувач не авторизований, система SHALL забороняти оформлення, оплату, скасування та перегляд історії замовлень і перенаправляти його на сторінку входу
* **Req-12 (Event-Driven):**
WHEN користувач вводить у рядок пошуку щонайменше 3 символи, система SHALL протягом 1 секунди показати до 10 підказок серед назв товарів, категорій і брендів, що містять введений текст без урахування регістру
* **Req-13 (Unwanted Behaviour):**
IF за пошуковим запитом не знайдено жодного збігу, THEN система SHALL знайти найближчу за написанням назву товару, категорії або бренду (відмінність не більше ніж у 2 символи), показати результати за нею та повідомити «Можливо, ви мали на увазі: …»
```

Чому саме так:
- Числа («3 символи», «1 секунда», «10 підказок», «2 символи», «5 спроб», «15 хвилин») роблять вимоги вимірюваними й тестованими. Саме цього вимагає критерій «однозначні й тестовані».
- **Req-11 — наскрізна вимога**, вона потрібна майже всім UC клієнта, тож у матриці трасування вона пройде через кілька стовпців.

## 2. `spec.md` — User story та Gherkin

Додайте після US-02:

```markdown
### US-03: швидкий пошук товару
**Як** відвідувач магазину,
**Я хочу** почати вводити назву товару й одразу бачити підказки, навіть якщо помилився в написанні,
**Щоб** швидко знайти потрібну техніку без точного знання назви

**Сценарій 1: підказки після введення трьох символів (Happy path)**
* **Given** у каталозі є товари «iPhone 15» та «iPhone 15 Pro»
* **When** користувач вводить у рядок пошуку «iph»
* **Then** система показує підказки «iPhone 15» та «iPhone 15 Pro»

**Сценарій 2: виправлення помилки в запиті (Unhappy path)**
* **Given** у каталозі є бренд «Samsung»
* **When** користувач вводить у рядок пошуку «samsng» і запускає пошук
* **Then** система показує повідомлення «Можливо, ви мали на увазі: Samsung»
* **And** відображає товари бренду «Samsung»

### US-04: вхід до облікового запису
**Як** зареєстрований клієнт,
**Я хочу** увійти за своїм email і паролем,
**Щоб** оформлювати замовлення та бачити їх історію

**Сценарій 1: блокування після неправильних спроб (Unhappy path)**
* **Given** клієнт має обліковий запис з email «user@mail.com»
* **And** він уже 4 рази поспіль ввів неправильний пароль
* **When** клієнт уп'яте вводить неправильний пароль
* **Then** система блокує вхід до облікового запису на 15 хвилин
* **And** повідомляє, коли можна буде спробувати знову
```

Для US-04 я дав лише unhappy path. У Gherkin повністю розписують 1–2 найкритичніші вимоги, а не все підряд. Успішний вхід тривіальний, а блокування — це те, що реально треба протестувати.

## 3. `spec.md` + `diagram.mmd` — модель даних

Для входу за паролем у `Customer` бракує поля. Без нього Req-09 не буде узгоджена з моделлю даних, а це саме те, що перевіряє пункт аудиту.

У `spec.md`, у `Customer`, після `email`:
```markdown
    * `password_hash` — хеш пароля для автентифікації (пароль у відкритому вигляді не зберігається)
```
І в рядку `email` допишіть: «…для зв'язку та авторизації, **унікальний**».

У `diagram.mmd`, у `CUSTOMER`, після `string email`:
```
    string password_hash
```

Для пошуку нових сутностей не потрібно: він працює по наявних полях `Product.title`, `Category.name` і `Brand.name`. Це варто сказати на захисті як доказ узгодженості з моделлю.

## 4. `use-case.mmd` — діаграма

Тут з'являється проблема. Якщо додати «Зареєструватися», то Customer, який наслідує Guest, міг би зареєструватися повторно, а це неправильно. Тому спільне виноситься в базового актора **User**, від якого наслідуються і Guest, і Customer.

Замініть файл повністю:
```
flowchart LR
    User("User<br/>(Будь-який користувач)")
    Guest("Guest<br/>(Гість)")
    Customer("Customer<br/>(Клієнт)")
    Pay[["Payment API<br/>(зовнішня система)"]]
    NP[["Nova Poshta API<br/>(зовнішня система)"]]

    subgraph System["Онлайн-магазин техніки"]
        UC01(["UC-01 Переглянути каталог"])
        UC02(["UC-02 Відфільтрувати товари"])
        UC10(["UC-10 Шукати товар"])
        UC11(["UC-11 Зареєструватися"])
        UC12(["UC-12 Увійти в обліковий запис"])
        UC03(["UC-03 Оформити замовлення"])
        UC04(["UC-04 Перевірити наявність товару"])
        UC05(["UC-05 Обрати відділення Нової Пошти"])
        UC06(["UC-06 Оплатити замовлення"])
        UC07(["UC-07 Скасувати замовлення"])
        UC08(["UC-08 Переглянути історію та статус замовлень"])
        UC09(["UC-09 Зареєструвати ТТН"])
    end

    Guest ==>|"узагальнення"| User
    Customer ==>|"узагальнення"| User

    User --- UC01
    User --- UC02
    User --- UC10
    Guest --- UC11
    Guest --- UC12
    Customer --- UC03
    Customer --- UC06
    Customer --- UC07
    Customer --- UC08
    Pay --- UC06
    NP --- UC05
    NP --- UC09

    UC03 -. "«include»" .-> UC04
    UC05 -. "«extend» (доставка = Нова Пошта)" .-> UC03
    UC02 -. "«extend» (користувач задає фільтр)" .-> UC01
```

Що змінилося:
- **User** робить те, що доступно всім: каталог, фільтр і новий пошук.
- **Guest** реєструється й входить: це вміє тільки неавторизований користувач.
- **Customer** робить усе, що пов'язано із замовленнями.
- «Оформити замовлення» **не** має `include` на «Увійти». Авторизація тут — передумова, а не крок процесу, тому `include` не малюється. Цю передумову описує Req-11.

Також оновіть розділ «Актори» у `spec.md`: додайте User і змініть опис Customer з «наслідує можливості гостя» на «наслідує можливості User».

## 5. `traceability.md` — нові рядки

Додайте в таблицю:
```
| Req-07 | UC-11 | покрита |
| Req-08 | UC-11 | UC є, Gherkin-сценарію немає |
| Req-09 | UC-12 | UC є, Gherkin-сценарію немає |
| Req-10 | UC-12; US-04 Сценарій 1 | покрита |
| Req-11 | UC-03; UC-06; UC-07; UC-08 | **наскрізна вимога**: без авторизації не працює жоден UC клієнта |
| Req-12 | UC-10; US-03 Сценарій 1 | покрита |
| Req-13 | UC-10; US-03 Сценарій 2 | покрита |
```

Абзац «Чому багато-до-багатьох» доповніть: «Req-11 є наскрізною — від неї залежать UC-03, UC-06, UC-07 і UC-08: якщо авторизація зламана, клієнт не може зробити жодної дії із замовленнями.»

## 6. sequence.mmd - побудова діаграми
**Промт**
> Зроби sequence діаграму в мермейді 

**Відповідь від AI**
# Sequence Diagram: UC-03 «Оформити замовлення»

```mermaid
sequenceDiagram
    autonumber
    actor C as Customer (Клієнт)
    participant UI as WebUI
    participant OS as OrderService
    participant DS as DeliveryService
    participant NP as Nova Poshta API
    participant CR as CartRepository
    participant PR as ProductRepository
    participant OR as OrderRepository

    C->>UI: натискає «Оформити замовлення»

    opt доставка Новою Поштою
        C->>UI: вводить місто
        UI->>DS: getBranches(city)
        DS->>NP: getWarehouses(city)
        NP-->>DS: warehouses[]
        DS-->>UI: branches[]
        C->>UI: обирає відділення
    end

    UI->>OS: createOrder(customerId, deliveryData)
    OS->>CR: getCartItems(customerId)
    CR-->>OS: cartItems[]

    loop для кожної позиції кошика
        OS->>PR: getProduct(productId)
        PR-->>OS: stockQuantity, currentPrice
    end

    alt кількість у кошику більша за залишок
        OS-->>UI: error INSUFFICIENT_STOCK
        UI-->>C: «Недостатня кількість товару»
    else товару достатньо
        OS->>OR: saveOrder(customerId, items, totalAmount, status="нове")
        OR-->>OS: orderId
        loop для кожної позиції кошика
            OS->>PR: decreaseStock(productId, quantity)
        end
        opt доставка Новою Поштою
            OS->>DS: saveDelivery(orderId, city, branchId)
        end
        OS->>CR: clearCart(customerId)
        OS-->>UI: orderId
        UI-->>C: «Замовлення оформлено»
    end
```

## 7. adr0003 
**Промт**
>Напиши Ключове рішення — які альтернативи зважив і чому обрав цю (ADR), я якраз заодно створю ADR

**Відповідь від AI**
adr/0003-atomic-stock-decrease.md

# ADR 0003: Атомарна перевірка та зменшення залишку товару

## Контекст
На sequence-діаграмі UC-03 система спочатку перевіряє залишок кожного товару, потім створює замовлення і лише після цього зменшує залишок.
Якщо два клієнти одночасно оформлюють останню одиницю товару, обидва проходять перевірку (залишок = 1) і обидва замовлення створюються, хоча товар один.

## Розглянуті альтернативи

**Варіант A — перевірка і зменшення окремими кроками (як було).**
* Плюси: найпростіша реалізація
* Мінуси: можливий продаж одного товару кільком клієнтам

**Варіант B — зменшувати залишок лише після оплати.**
* Плюси: товар не «займається» неоплаченими замовленнями
* Мінуси: поки клієнт платить, товар може закінчитися, і оплачене замовлення не буде чим виконати; суперечить Req-01 (залишок зменшується при оформленні)

**Варіант C — перевірка і зменшення залишку в одній транзакції під час оформлення.**
* Плюси: один товар неможливо продати двічі; узгоджується з Req-01
* Мінуси: товар резервується ще до оплати; неоплачені замовлення тримають товар, доки їх не скасують

## Рішення
Обрано варіант C: перевірка залишку, створення замовлення та зменшення `Product.stock_quantity` виконуються в одній транзакції. Якщо хоча б для однієї позиції залишку недостатньо, транзакція скасовується і замовлення не створюється (Req-04).

## Наслідки
* На sequence-діаграмі ці кроки виділено блоком `critical` («транзакція»)
* Товар повертається на склад при скасуванні замовлення (Req-03)
* У майбутньому може знадобитися автоматичне скасування неоплачених замовлень через певний час, щоб не тримати товар

## 8. sequence діаграми - розділення на сценарії
**Промт**
> Викладач оновив завдання прочитай та зроби діаграми як потібно по новим вимогам

**Відповідь від AI**
Diagrams/sequence-uc03-success.mmd, Diagrams/sequence-uc03-no-stock.mmd

> sequence-uc03-success.mmd

```mermaid
sequenceDiagram
    autonumber
    actor C as Customer (Клієнт)
    participant UI as WebUI
    participant OS as OrderService
    participant DS as DeliveryService
    participant NP as Nova Poshta API
    participant CR as CartRepository
    participant PR as ProductRepository
    participant OR as OrderRepository

    C->>UI: натискає «Оформити замовлення»

    opt доставка Новою Поштою
        C->>UI: вводить місто
        UI->>DS: getBranches(city)
        activate DS
        DS->>NP: getBranches(city)
        activate NP
        NP-->>DS: branches[]
        deactivate NP
        DS-->>UI: branches[]
        deactivate DS
        C->>UI: обирає відділення
    end

    UI->>OS: createOrder(customerId, deliveryData)
    activate OS
    OS->>CR: getCartItems(customerId)
    CR-->>OS: cartItems[]

    critical транзакція: перевірка та зменшення залишку
        loop для кожної позиції кошика
            OS->>PR: getProductForUpdate(productId)
            PR-->>OS: stockQuantity, currentPrice
        end
        OS->>OS: calculateTotal(items) — Σ quantity х currentPrice
        OS->>OR: saveOrder(customerId, items, totalAmount, deliveryMethod, status="нове")
        OR-->>OS: orderId
        loop для кожної позиції кошика
            OS->>PR: decreaseStock(productId, quantity)
        end
        OS->>OS: commit()
    end

    opt доставка Новою Поштою
        OS->>DS: saveDelivery(orderId, city, branchId)
    end
    OS->>CR: clearCart(customerId)
    OS-->>UI: orderId
    deactivate OS
    UI-->>C: «Замовлення оформлено»
```

> sequence-uc03-no-stock.mmd

```mermaid
sequenceDiagram
    autonumber
    actor C as Customer (Клієнт)
    participant UI as WebUI
    participant OS as OrderService
    participant CR as CartRepository
    participant PR as ProductRepository

    C->>UI: натискає «Оформити замовлення»
    UI->>OS: createOrder(customerId, deliveryData)
    activate OS
    OS->>CR: getCartItems(customerId)
    CR-->>OS: cartItems[]

    critical транзакція: перевірка залишку
        loop для кожної позиції кошика
            OS->>PR: getProductForUpdate(productId)
            PR-->>OS: stockQuantity, currentPrice
        end

        alt кількість у кошику більша за залишок
            OS->>OS: rollback()
            OS-->>UI: error INSUFFICIENT_STOCK
            UI-->>C: «Недостатня кількість товару»
        else товару достатньо
            Note over OS: далі оформлення замовлення — сценарій 1
        end
    end
    deactivate OS
```

## 9. Побудова Mermaid activity diagram
**Промт**
> Побудуй Mermaid activity діаграму для процесу UC-03 «Оформити замовлення» за теорією викладача яку я надіслав тобі в пдф файлі

**Відповідь від AI**

flowchart TB
subgraph CL["Клієнт"]
start@{ shape: sm-circ, label: "Початок" }
A1["Натиснути «Оформити замовлення»"]
D1{"Спосіб доставки?"}
A2["Ввести місто"]
A3["Обрати відділення"]
end

    subgraph SYS["Система (магазин)"]
        S1>"Надіслати запит getBranches(city)"]
        D2{"Відповідь отримана<br/>за 10 с?"}
        S2["Показати «Список відділень<br/>тимчасово недоступний»"]
        M1(( ))
        S3["Отримати позиції кошика"]
        S4["Перевірити залишок і ціну<br/>кожної позиції (транзакція)"]
        D3{"Залишку достатньо?"}
        S5["Скасувати транзакцію (rollback)"]
        S6["Показати «Недостатня кількість товару»"]
        endFail@{ shape: fr-circ, label: "Кінець: не оформлено" }
        S7["Розрахувати суму, створити замовлення<br/>«нове», зменшити залишки (commit)"]
        F1@{ shape: fork, label: " " }
        D4{"Доставка<br/>Новою Поштою?"}
        S8["Зберегти доставку<br/>(місто, відділення)"]
        M2(( ))
        S9["Очистити кошик"]
        J1@{ shape: fork, label: " " }
        S10["Показати «Замовлення оформлено»"]
        endOk@{ shape: fr-circ, label: "Кінець: оформлено" }
    end

    subgraph NP["Nova Poshta API"]
        N1["Повернути список відділень"]
    end

    start --> A1 --> D1
    D1 -- "Нова Пошта" --> A2 --> S1
    S1 -. "повідомлення: запит" .-> N1
    N1 -. "повідомлення: branches[]" .-> D2
    D2 -- "так" --> A3 --> M1
    D2 -- "ні (тайм-аут / помилка)" --> S2 --> D1
    D1 -- "самовивіз" --> M1
    M1 --> S3 --> S4 --> D3
    D3 -- "ні" --> S5 --> S6 --> endFail
    D3 -- "так" --> S7 --> F1
    F1 --> D4
    D4 -- "так" --> S8 --> M2
    D4 -- "ні" --> M2
    F1 --> S9
    M2 --> J1
    S9 --> J1
    J1 --> S10 --> endOk

## 10. spec.md — трасування «сценарій → шлях»
**Промт**
> Напиши в spec.md трасування «сценарій → шлях»: для кожного Gherkin сценарію US 01 і US 02 покажи, яким шляхом він проходить на activity діаграмі  за теорією яку я надсилав

**Відповідь від AI**

**Трасування «сценарій → шлях»:**
| Сценарій | Шлях на діаграмі |
|---|---|
| US-01, сценарій 1: успішне оформлення | товару достатньо [так] → fork → join → «Замовлення оформлено» |
| US-01, сценарій 2: недостатньо товару | товару достатньо [ні] → «Недостатня кількість товару» → кінець |
| US-02, сценарій 1: вибір відділення | [Нова Пошта] → запит → [так] → «Обрати відділення» → далі як US-01/1 |
| US-02, сценарій 2: служба недоступна | [Нова Пошта] → запит → [ні] → «тимчасово недоступний» → назад до вибору доставки |

## 11. component.puml 
**Промт**
> зроби мені component діаграму в plantuml там мають бути ui, api, сервіси, data access і бд, плюс зовнішні системи які в мене є, покажи інтерфейси які кожен компонент дає і які йому треба, і межу системи,назви бери з моїх sequence діаграм

**Відповідь від AI**
@startuml
top to bottom direction

actor "Customer\n(Клієнт)" as Customer
actor "Guest\n(Гість)" as Guest
actor "Manager\n(Менеджер)" as Manager

rectangle "Онлайн-магазин техніки" {

package "UI" {
[WebUI]
}

package "API / Backend" {
[REST API]
interface "IRestApi" as IRestApi
interface "IPaymentCallback" as IPaymentCallback
}

package "Сервіси" {
[CatalogService]
[AuthService]
[CartService]
[OrderService]
[PaymentService]
[DeliveryService]
interface "ICatalogService" as ICatalog
interface "IAuthService" as IAuth
interface "ICartService" as ICart
interface "IOrderService" as IOrder
interface "IPaymentService" as IPayment
interface "IDeliveryService" as IDelivery
}

package "Data Access" {
[CustomerRepository]
[ProductRepository]
[CartRepository]
[OrderRepository]
[PaymentRepository]
[DeliveryRepository]
interface "ICustomerRepository" as ICustomerRepo
interface "IProductRepository" as IProductRepo
interface "ICartRepository" as ICartRepo
interface "IOrderRepository" as IOrderRepo
interface "IPaymentRepository" as IPaymentRepo
interface "IDeliveryRepository" as IDeliveryRepo
}

package "БД" {
[База даних] as DB
interface "SQL" as ISQL
}
}

[Payment API] <<зовнішня система>> as PayAPI
[Nova Poshta API] <<зовнішня система>> as NPAPI
[Хмарне сховище] <<зовнішня система>> as Cloud
interface "IPaymentGateway" as IGateway
interface "INovaPoshta" as INP
interface "ICloudStorage" as ICloud

' --- актори ---
Customer --> WebUI
Guest --> WebUI
Manager --> WebUI

' --- UI -> API ---
WebUI ..> IRestApi
[REST API] -- IRestApi
[REST API] -- IPaymentCallback

' --- API -> сервіси ---
[REST API] ..> ICatalog
[REST API] ..> IAuth
[REST API] ..> ICart
[REST API] ..> IOrder
[REST API] ..> IPayment
[REST API] ..> IDelivery

' --- провайдери сервісів ---
CatalogService -- ICatalog
AuthService -- IAuth
CartService -- ICart
OrderService -- IOrder
PaymentService -- IPayment
DeliveryService -- IDelivery

' --- сервіси -> Data Access та інші сервіси ---
CatalogService ..> IProductRepo
AuthService ..> ICustomerRepo
CartService ..> ICartRepo
OrderService ..> ICartRepo
OrderService ..> IProductRepo
OrderService ..> IOrderRepo
OrderService ..> IDelivery
PaymentService ..> IPaymentRepo
PaymentService ..> IOrderRepo
PaymentService ..> IGateway
DeliveryService ..> IDeliveryRepo
DeliveryService ..> IOrderRepo
DeliveryService ..> INP

' --- провайдери репозиторіїв ---
CustomerRepository -- ICustomerRepo
ProductRepository -- IProductRepo
CartRepository -- ICartRepo
OrderRepository -- IOrderRepo
PaymentRepository -- IPaymentRepo
DeliveryRepository -- IDeliveryRepo

' --- Data Access -> БД ---
CustomerRepository ..> ISQL
ProductRepository ..> ISQL
CartRepository ..> ISQL
OrderRepository ..> ISQL
PaymentRepository ..> ISQL
DeliveryRepository ..> ISQL
DB -- ISQL
DB ..> ICloud

' --- зовнішні системи ---
PayAPI -- IGateway
PayAPI ..> IPaymentCallback
NPAPI -- INP
Cloud -- ICloud
@enduml

## 12. допис в traceability 
**Промт**
> допиши в traceability.md частину для 5 завдання треба щоб кожен компонент був привязаний до моїх попередніх моделей (сутності, вимоги, sequence, activity) і окремо кожна залежність між компонентами звідки вона взялась

**Відповідь від AI**
## Трасування компонентів (Завдання 5)

### Компонент → попередні моделі
| Компонент | Дані (сутності) | Вимоги / UC | Взаємодія (sequence) | Процес (activity) |
|---|---|---|---|---|
| WebUI | — | UC-01…UC-03, UC-05…UC-08, UC-10…UC-13 | `WebUI` | доріжка «Система (магазин)» |
| REST API | — | Req-11 | — | — |
| CatalogService | PRODUCT, CATEGORY, BRAND | UC-01, UC-02, UC-10; Req-12, Req-13 | — | — |
| AuthService | CUSTOMER | UC-11, UC-12; Req-07…Req-11; NFR-02 | — | — |
| CartService | CART, CART_ITEM | UC-13; Req-14 | — | — |
| OrderService | ORDER, ORDER_ITEM | UC-03, UC-04, UC-07, UC-08; Req-01, Req-03, Req-04 | `OrderService` | доріжка «Система (магазин)» |
| PaymentService | PAYMENT | UC-06; Req-02 | — | — |
| DeliveryService | DELIVERY | UC-05, UC-09, UC-14; Req-05, Req-15, Req-16 | `DeliveryService` | доріжка «Система (магазин)» |
| CustomerRepository | CUSTOMER | UC-11, UC-12 | — | — |
| ProductRepository | PRODUCT | UC-04; Req-01, Req-04 | `ProductRepository` | доріжка «Система (магазин)» |
| CartRepository | CART, CART_ITEM | UC-03, UC-13 | `CartRepository` | доріжка «Система (магазин)» |
| OrderRepository | ORDER, ORDER_ITEM | UC-03, UC-07, UC-08 | `OrderRepository` | доріжка «Система (магазин)» |
| PaymentRepository | PAYMENT | UC-06 | — | — |
| DeliveryRepository | DELIVERY | UC-05, UC-09 | — | — |
| База даних | усі сутності ER моделі | NFR-01 | — | — |
| Payment API | PAYMENT (`provider`, `transaction_id`) | UC-06; Req-02 | — | — |
| Nova Poshta API | DELIVERY (`branch_id`, `ttn`) | UC-05, UC-09; Req-05, Req-15, Req-16 | `Nova Poshta API` | доріжка «Nova Poshta API» |
| Хмарне сховище | — | NFR-01 | — | — |

### Залежність → джерело
| Звідки → Куди (інтерфейс) | Джерело |
|---|---|
| WebUI → IRestApi | sequence: `WebUI` викликає систему; усі UC клієнта |
| REST API → ICatalogService | UC-01, UC-02, UC-10 |
| REST API → IAuthService | Req-07, Req-09, Req-11 |
| REST API → ICartService | UC-13; Req-14 |
| REST API → IOrderService | sequence: `createOrder`; UC-07, UC-08 |
| REST API → IPaymentService | UC-06; Req-02 |
| REST API → IDeliveryService | sequence: `getBranches`; Req-05 |
| CatalogService → IProductRepository | Req-12, Req-13 |
| AuthService → ICustomerRepository | Req-07…Req-10 |
| CartService → ICartRepository | Req-14 |
| OrderService → ICartRepository | sequence: `getCartItems`, `clearCart` |
| OrderService → IProductRepository | sequence: `getProductForUpdate`, `decreaseStock`; Req-03 |
| OrderService → IOrderRepository | sequence: `saveOrder`; Req-03 |
| OrderService → IDeliveryService | sequence: `saveDelivery` |
| PaymentService → IPaymentRepository | PAYMENT; UC-06 |
| PaymentService → IOrderRepository | Req-02 (статус замовлення) |
| PaymentService → IPaymentGateway | UC-06; актор Payment API |
| DeliveryService → IDeliveryRepository | DELIVERY; Req-15 (`Delivery.ttn`) |
| DeliveryService → IOrderRepository | Req-15 (статус «відправлене») |
| DeliveryService → INovaPoshta | sequence: `getBranches`; Req-05, Req-15, Req-16 |
| Репозиторії (6) → SQL | ER модель |
| База даних → ICloudStorage | NFR-01 |
| Payment API → IPaymentCallback | UC-06; Req-02 |

## 13. Аудит
**Промт**
> ось відгук ai check по 5 завданню, вставляю його нижче. виправ по ньому обидві компонентні діаграми: прибери зайві лолліпопи, додай порти в backend і зроби бд як database. трасування і spec поки не чіпай, зроби тільки діаграми

**Відповідь від AI**
@startuml
top to bottom direction

rectangle "Онлайн-магазин техніки" {
component "WebUI" as WebUI
interface "IApi" as IApi
interface "IPaymentCallback" as IPaymentCallback
component "Backend" as Backend {
portin "HTTP" as pHttp
portin "callback in" as pCb
portout "до Payment API" as pPay
portout "до Nova Poshta API" as pNp
portout "SQL" as pSql
}
database "База даних" as DB
}

component "Payment API" as PayAPI <<зовнішня система>>
interface "IPaymentGateway" as IGateway
component "Nova Poshta API" as NPAPI <<зовнішня система>>
interface "INovaPoshta" as INP
component "Хмарне сховище" as Cloud <<зовнішня система>>
interface "ICloudStorage" as ICloud

WebUI ..> IApi
IApi -- pHttp

PayAPI ..> IPaymentCallback
IPaymentCallback -- pCb

pPay ..> IGateway
IGateway -- PayAPI

pNp ..> INP
INP -- NPAPI

pSql ..> DB : SQL

DB ..> ICloud
ICloud -- Cloud
@enduml

@startuml
left to right direction

component "Backend" as Backend {
portin "HTTP" as pHttp
portin "callback in" as pCb
portout "до Payment API" as pPay
portout "до Nova Poshta API" as pNp
portout "SQL" as pSql

component "Backend API" as API

component "CatalogService" as CatalogService
component "AuthService" as AuthService
component "CartService" as CartService
component "OrderService" as OrderService
component "PaymentService" as PaymentService
component "DeliveryService" as DeliveryService

component "ProductRepository" as ProductRepository
component "CustomerRepository" as CustomerRepository
component "CartRepository" as CartRepository
component "OrderRepository" as OrderRepository
component "PaymentRepository" as PaymentRepository
component "DeliveryRepository" as DeliveryRepository
}

' --- входи ---
pHttp --> API
pCb --> API

' --- API -> сервіси (через їхні інтерфейси) ---
API ..> CatalogService : ICatalogService
API ..> AuthService : IAuthService
API ..> CartService : ICartService
API ..> OrderService : IOrderService
API ..> PaymentService : IPaymentService
API ..> DeliveryService : IDeliveryService

' --- сервіси -> репозиторії ---
CatalogService ..> ProductRepository
AuthService ..> CustomerRepository
CartService ..> CartRepository
OrderService ..> CartRepository
OrderService ..> ProductRepository
OrderService ..> OrderRepository
OrderService ..> DeliveryService : IDeliveryService
PaymentService ..> PaymentRepository
PaymentService ..> OrderRepository
DeliveryService ..> DeliveryRepository
DeliveryService ..> OrderRepository

' --- виходи ---
PaymentService ..> pPay
DeliveryService ..> pNp
ProductRepository ..> pSql
CustomerRepository ..> pSql
CartRepository ..> pSql
OrderRepository ..> pSql
PaymentRepository ..> pSql
DeliveryRepository ..> pSql
@enduml

## 14. - редагуваня блоку Операції інтерфейсів
**Промт**
> у spec в блоці «Операції інтерфейсів» допиши операції для тих інтерфейсів, що назвав ai check: IApi, IPaymentCallback, IPaymentGateway, ICatalogService, IAuthService, ICartService, IPaymentService. saveOrder(...) розпиши параметрами як у sequence. в репозиторіїв інтерфейсів тепер нема, тому їхні операції запиши прямо на репозиторії

**Відповідь від AI**
**Операції інтерфейсів** (у дужках — джерело):

Межі Backend:
* `IApi` (порт HTTP) — запити WebUI; кожен передається операції сервісу нижче, напр. `getBranches(city)`, `createOrder(customerId, deliveryData)` (sequence)
* `IPaymentCallback` (порт callback in): `paymentResult(orderId, transactionId, status)` (UC-06, Req-02)
* `IPaymentGateway`: `createPayment(orderId, totalAmount)` → `transactionId` (UC-06, Req-02)
* `INovaPoshta`: `getBranches(city)` (sequence; Req-05, Req-16), `createTtn(orderId, city, branchId)` → `ttn` (Req-15)
* `ICloudStorage`: `uploadBackup(backupFile)` (NFR-01)

Сервіси:
* `ICatalogService`: `getProducts(categoryId, brandId)` (UC-01, UC-02), `suggest(query)` (Req-12), `search(query)` (Req-13)
* `IAuthService`: `register(fullName, email, phone, password)` (Req-07, Req-08), `login(email, password)` (Req-09, Req-10), `checkAuth(sessionId)` (Req-11)
* `ICartService`: `addToCart(customerId, productId)` (Req-14)
* `IOrderService`: `createOrder(customerId, deliveryData)` (sequence), `cancelOrder(orderId)` (Req-03), `getOrders(customerId)` (UC-08)
* `IPaymentService`: `pay(orderId)` (UC-06, Req-02), `handlePaymentResult(orderId, transactionId, status)` (Req-02)
* `IDeliveryService`: `getBranches(city)`, `saveDelivery(orderId, city, branchId)` (sequence), `registerTtn(orderId)` (Req-15)

Репозиторії (сервіси залежать від них напряму, без окремих інтерфейсів):
* `ProductRepository`: `getProductForUpdate(productId)`, `decreaseStock(productId, quantity)` (sequence), `increaseStock(productId, quantity)` (Req-03), `findByName(query)` (Req-12, Req-13)
* `CartRepository`: `getCartItems(customerId)`, `clearCart(customerId)` (sequence), `addItem(customerId, productId)` (Req-14)
* `OrderRepository`: `saveOrder(customerId, items, totalAmount, deliveryMethod, status)` (sequence), `updateStatus(orderId, status)` (Req-02, Req-03, Req-15), `getByCustomer(customerId)` (UC-08)
* `CustomerRepository`: `save(customer)` (Req-07), `findByEmail(email)` (Req-08, Req-09)
* `PaymentRepository`: `save(payment)` (UC-06)
* `DeliveryRepository`: `save(delivery)` (sequence `saveDelivery`), `setTtn(orderId, ttn)` (Req-15)