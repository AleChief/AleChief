# Технический и системный архитектор 1С

<p>
  <a href="https://infostart.ru/profile/271096/"><img src="https://img.shields.io/badge/%D0%98%D0%BD%D1%84%D0%BE%D1%81%D1%82%D0%B0%D1%80%D1%82-%D0%A1%D1%82%D0%B0%D1%82%D1%8C%D0%B8-24292F?style=flat-square" alt="Статьи на Инфостарте"/></a>
  <a href="https://www.linkedin.com/in/iaskeliainen/"><img src="https://img.shields.io/badge/LinkedIn-iaskeliainen-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://v8.1c.ru/tekhnologii/tekhnologii-krupnykh-vnedreniy/tsentry-korporativnoy-tekhnologicheskoy-podderzhki-tsktp/reyting-1c-ekspertov/"><img src="https://img.shields.io/badge/%D0%A0%D0%B5%D0%B9%D1%82%D0%B8%D0%BD%D0%B3_1%D0%A1_%D0%A6%D0%9A%D0%A2%D0%9F-%D0%A2%D0%BE%D0%BF_10-B71C1C?style=flat-square" alt="Рейтинг 1С ЦКТП Топ-10"/></a>
  <a href="https://uc1.1c.ru/account/summary/?token=587b7131beb5ae204a04244e533ac3ef"><img src="https://img.shields.io/badge/1%D0%A1-%D0%A1%D0%B5%D1%80%D1%82%D0%B8%D1%84%D0%B8%D0%BA%D0%B0%D1%82%D1%8B-24292F?style=flat-square" alt="Сертификаты 1С"/></a>
</p>

<p align="center">
  <a href="https://34-159-162-34.sslip.io/nepal-5e4bcae111/">
    <img src="assets/nepal-trek-hero.gif" width="820" alt="3D-поход по Непалу в браузере (бета): 25 маршрутов, включая Великую гималайскую тропу 1 270 км"/>
  </a>
</p>

Меня зовут Алексей Яскеляйнен. В 1С более 20 лет — проектирую архитектуру и высоконагруженные обмены данными, решаю сложные задачи производительности и внедряю прикладные ИИ/LLM-решения в экосистему 1С.

- **Техническая и системная архитектура 1С:** корпоративные решения (`1С:ERP`, `УХ`, `КА`, `ЗУП`, `ДО`, `1С:MDM`), сквозные контуры до `4 500` АРМ в одном юрлице с масштабированием на группу (номинант «1С:Проект года»), аудит кастомизаций (`420+` модулей) и Git-контуры релизов.
- **Обмены данными (1С и смежные системы):** шины и брокеры (`1С:Шина`, `Kafka` + [protobuf-декодер](https://infostart.ru/public/2861023/) на сотнях млн заказов, `RabbitMQ`, `Datareon` и `IBM WebSphere ESB`), потоковые интеграции с `SAP`, прямые SQL-обмены на `MS SQL` (ускорение в сотни раз), `REST / OData / SOAP`.
- **1С:Эксперт по тех. вопросам (топ-10 рейтинга ЦКТП):** кластеры `10 000+` пользователей (в т.ч. `1С:Документооборот`), нагрузочное тестирование (APDEX `0,5 → 0,95`), оптимизация `MS SQL` и `PostgreSQL` (ТЖ, ЖР, КИП), урезанные копии прод-БД («крошки»: `10+ ТБ → 30–50 ГБ` и `1,5 ТБ → 10–30 ГБ` с сохранением полных цепочек по основным процессам).
- **Прикладные навыки ИИ / LLM в 1С:** сквозной конвейер разработки 1С с ИИ-агентами и quality gates (релизные хотфиксы ↓ в `3` раза, полный цикл с доработками ↑ в `1,5–2` раза), промышленные учётные агенты (экономия токенов `2–3×`), перенос практик промышленной разработки (контрактная проверка инструментов, эталон, регрессионный дифф релизов в CI — сканер `MAGIQ`) в Open Source MCP для 1С.

```mermaid
flowchart TD
    ROOT["Алексей Яскеляйнен · 20+ лет в 1С · 1 070+ PR/issue"]
    ROOT --> A["1. Тех. архитектура и процессы"]
    ROOT --> B["2. Обмены и HighLoad-интеграции"]
    ROOT --> C["3. 1С:Эксперт и СУБД"]
    ROOT --> D["4. ИИ / LLM, MCP и Quality Gates"]
    ROOT --> E["5. Open Source и 3D / Web"]

    A --> A1["1С:ERP · УХ · MDM · ДО<br/>4 500 АРМ · Техлид 10–15 чел.<br/>EDT · Git · CI/CD · Аудит"]
    B --> B1["1С:Шина · Kafka + Protobuf<br/>RabbitMQ · Datareon · SAP<br/>Прямой T-SQL · REST/OData"]
    C --> C1["Топ-10 ЦКТП · 10 000+ польз.<br/>APDEX 0,5 → 0,95 · ТЖ / КИП<br/>MS SQL / PostgreSQL · Крошки БД"]
    D --> D1["ИИ-конвейер 1С (хотфиксы ↓3×)<br/>Бенчмарк 6 MCP · Evals<br/>CI-сканер релизов MAGIQ"]
    E --> E1["1 070+ PR/issue (Rust/Go/Java/TS)<br/>3D-поход по Непалу (25 маршр.)<br/>Three.js · WebGL 2 · Python GIS"]
```

## Разработки и Open Source

- **[QueryToSQLTransformer](https://github.com/AleChief/QueryToSQLTransformer)** (`17 ★`) — транслятор запросов 1С в нативный T-SQL `MS SQL Server` ([статья](https://infostart.ru/public/2855868/))
- **[mcp1c-aya-bench](https://github.com/AleChief/mcp1c-aya-bench)** (`11 ★`) — открытый бенчмарк MCP-серверов для разработки 1С (`1С:БП 3.0`, `1C:ERP WE EN`, прямая проверка ответов MCP и агента; статьи [2875527](https://infostart.ru/public/2875527/), [2882039](https://infostart.ru/public/2882039/), [2891025](https://infostart.ru/1c/articles/2891025/)) и [шуточная олимпиада MCP](https://github.com/AleChief/mcp1c-aya-bench/tree/main/docs/olympiad): три задачи, семь участников ([статья](https://infostart.ru/public/2883716/))
- **`MAGIQ` (релизный сканер MCP и карта ошибок)** — перенос практик промышленного контроля качества в Open Source (сверка всех инструментов собранного сервера с эталоном и прошлым выпуском в CI, [статья](https://infostart.ru/1c/articles/2893247/): на `code-index-mcp` доля сбоев упала с `13,4%` до `0,3%` за два релиза): встроен в CI [feenlace/mcp-1c#160](https://github.com/feenlace/mcp-1c/pull/160) и [itrous/bsl-analyzer#1261](https://github.com/itrous/bsl-analyzer/pull/1261), используется автором в [Regsorm/code-index-mcp#215](https://github.com/Regsorm/code-index-mcp/pull/215), открыт PR в [DitriXNew/EDT-MCP#1635](https://github.com/DitriXNew/EDT-MCP/pull/1635); отдельный репозиторий готовится к открытию
- **3D-игра-поход по Непалу (в разработке, [бета в браузере](https://34-159-162-34.sslip.io/nepal-5e4bcae111/))** — `25` маршрутов, включая «Великую гималайскую тропу» (`1 270` км), реальный рельеф и спутниковые данные (`JavaScript ES Modules`, `Three.js`, `WebGL 2`, `Web Workers`, `Web Audio`, `Node.js`, `Playwright`, `Python`, `Copernicus GLO-30 DEM`, `Sentinel-2`, `OpenStreetMap`, `ESA WorldCover`); исходники будут открыты позже
- **[agent-aya](https://github.com/AleChief/agent-aya)** (`7 ★`) — ИИ-помощник бухгалтера для `1С:БП 3.0` с уровнями Gartner, `human-in-the-loop` и откатом по квитанции ([часть 1](https://infostart.ru/public/2853281/), [часть 2](https://infostart.ru/public/2858221/))
- **[VA-Tests-ERP25](https://github.com/AleChief/VA-Tests-ERP25)** и **[VA-Tests-ERPUH33](https://github.com/AleChief/VA-Tests-ERPUH33)** — сценарии автотестов Vanessa Automation (`Gherkin`, RU/EN)
- **Вклад в Open Source (`1 070+` внешних PR и issue: `401` PR + `671` issue; основной фокус — английские конфигурации, производительность и CI-контроль качества):**
  - [yellow-hammer/vscode-1c-platform-tools](https://github.com/yellow-hammer/vscode-1c-platform-tools) (`TypeScript`): `62` PR · `133` issue ([PR](https://github.com/yellow-hammer/vscode-1c-platform-tools/pulls?q=is%3Apr+author%3AAleChief))
  - [DitriXNew/EDT-MCP](https://github.com/DitriXNew/EDT-MCP) (`Java`): `#3` соавтор, `66` PR · `126` issue ([PR](https://github.com/DitriXNew/EDT-MCP/pulls?q=is%3Apr+author%3AAleChief))
  - [itrous/bsl-analyzer](https://github.com/itrous/bsl-analyzer) (`Rust`): `86` PR · `98` issue ([PR](https://github.com/itrous/bsl-analyzer/pulls?q=is%3Apr+author%3AAleChief))
  - [Regsorm/code-index-mcp](https://github.com/Regsorm/code-index-mcp) (`Rust`): `#2` соавтор, `69` PR · `111` issue ([PR](https://github.com/Regsorm/code-index-mcp/pulls?q=is%3Apr+author%3AAleChief))
  - [feenlace/mcp-1c](https://github.com/feenlace/mcp-1c) (`Go`): `#2` соавтор, `54` PR · `63` issue ([PR](https://github.com/feenlace/mcp-1c/pulls?q=is%3Apr+author%3AAleChief))

## Свежие публикации и над чем работаю сейчас

- **Вышли две статьи:** прямой замер `6` MCP-серверов без агента ([2891025](https://infostart.ru/1c/articles/2891025/), `1С:БП 3.0` с расширением, `55` операций, `181 + 649` вопросов + `.epf/.erf`) и разбор карты ошибок в CI `MAGIQ` ([2893247](https://infostart.ru/1c/articles/2893247/), снижение сбоев с `13,4%` до `0,3%` за два релиза).

<p align="center">
  <a href="https://infostart.ru/1c/articles/2891025/">
    <img src="assets/mcp-1c-teaser-v04.gif" width="820" alt="Вышло: замер 6 MCP-серверов для 1С (1С:БП 3.0 + расширение, 55 операций × 6 MCP, 181 + 649 вопросов)"/>
  </a>
</p>

- **Сейчас в работе:** расширение сканера `MAGIQ` на новые Open Source MCP-проекты и подготовка его репозитория к открытию; доработка `25` маршрутов 3D-игры по Непалу (включая «Великую гималайскую тропу» `1 270` км) и подготовка к открытию исходников; развитие внутренних учётных ИИ-агентов и открытого [agent-aya](https://github.com/AleChief/agent-aya) для `1С:БП 3.0`.

> [!NOTE]
> Основная коммерческая разработка (HighLoad-интеграции `1С:ERP` + `Kafka`, урезанные копии прод-БД до `10+ ТБ`, промышленные ИИ-агенты и стенды приёмки MR) закрыта NDA и ведётся в корпоративном GitLab и под корпоративными учётными записями.

Пишу технические статьи на [Инфостарте](https://infostart.ru/profile/271096/) (включая [динамический RLS в ЗУП КОРП для холдинга > 15 000 сотрудников](https://infostart.ru/public/2608388/)), вхожу в [топ-10 рейтинга 1С:Экспертов ЦКТП](https://v8.1c.ru/tekhnologii/tekhnologii-krupnykh-vnedreniy/tsentry-korporativnoy-tekhnologicheskoy-podderzhki-tsktp/reyting-1c-ekspertov/), номинант [«1С:Проект года»](https://eawards.1c.ru/projects/proekt-raschet-sebestoimosti-v-razreze-dogovorov-proektov-servisov--58162/). Нахожусь в Нови-Саде, Сербия (`МСК−2`, удалённо).

---

## Демо проектов и Open Source вклада

<p align="center">
  <a href="https://github.com/AleChief">
    <img src="profile-summary-card-output/github_dark/3-stats.svg" width="405" align="middle" alt="GitHub Stats AleChief"/>
  </a>
  <a href="https://gitranks.com/profile/AleChief">
    <img src="https://gitranks.com/badge/user/AleChief/profile-card.svg?scheme=night" width="405" align="middle" alt="GitRanks AleChief"/>
  </a>
</p>

<p align="center">
  <a href="https://github.com/AleChief/QueryToSQLTransformer">
    <img src="assets/query-to-sql.gif" width="405" alt="QueryToSQLTransformer — транслятор запросов 1С в MS SQL T-SQL (17 stars)"/>
  </a>
  <a href="https://github.com/AleChief/mcp1c-aya-bench">
    <img src="assets/mcp1c-aya-bench.gif" width="405" alt="mcp1c-aya-bench — бенчмарк 6 MCP-серверов для 1С (11 stars)"/>
  </a>
</p>

<p align="center">
  <a href="https://github.com/DitriXNew/EDT-MCP/pulls?q=is%3Apr+author%3AAleChief">
    <img src="assets/contrib-edt-mcp.gif" width="405" alt="Вклад AleChief в DitriXNew/EDT-MCP — #3 соавтор (66 PR, 126 issue)"/>
  </a>
  <a href="https://github.com/Regsorm/code-index-mcp/pulls?q=is%3Apr+author%3AAleChief">
    <img src="assets/contrib-regsorm.gif" width="405" alt="Вклад AleChief в Regsorm/code-index-mcp — #2 соавтор (69 PR, 111 issue)"/>
  </a>
</p>
