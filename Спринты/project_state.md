# Состояние проекта: Торговый терминал MOEX

> **Это главная точка входа для любой новой сессии Claude.**
> Прочитай этот файл первым, чтобы понять, где мы находимся.
>
> Последнее обновление: 2026-09-23 (**S8R, аудит «с нуля» A–T: 101 карточка-рецепт, 3 блокера деплоя (побег из песочницы, инъекция через SOURCE, открытый /auth/setup), ничего не чинилось — по решению заказчика Q1**. Отчёт `Sprint_8_Review/audit_2026-09.md`, задание исполнителю `prompt_s8r_audit_fixes.md`, PR moex-terminal #27 с 26 доказательными xfail-тестами. Гейты = baseline.)
>
> **2026-09-23 — S8R: независимый аудит с нуля (17–23.09, оркестратор + 18 ревьюеров, ветка кода `s8r/audit` от `develop` `eb769cc`).** Аспекты A–T по промпту заказчика; **ни одна находка не исправлялась** (Q1) — 101 карточка `S8R-AUDIT-001…101` (3 blocker / 24 high / 53 medium / 21 low) с рецептами для junior-модели и 26 `xfail(strict=True)`/`it.fails`-тестов, зелёных в CI до фикса. Блокеры: код стратегии выходит из песочницы (001, воспроизведено), `SOURCE` конструктора попадает в код без экранирования (002), `POST /auth/setup` открыт всегда (033). HIGH — торговый контур («нет ответа ≠ нет ордера» 024/007/030/074, частичное исполнение 025, сайзинг 026, стрим 061, CB просадки 068, short 032, SL/TP 075, удаление стратегии 069, риск-параметры 080), секреты/сессии (034–036), фронт `localhost` (055), бэктест-пул (078), корп. действия (089–091), backup (092), календарь MOEX (093), гонки счетов (099/101). Пройдены полностью A, B, C, D, E, G, J, K, P, Q, R, T; частично F, H, I, L, M, N, O; **S (живой брокер) не проходился** — ни одного ордера на счёте #3. Ждут решений заказчика: 001, 033, 032, 027, 024/030, 081, 070, 087, 091, 095, G2-09, 2FA, GPL, 049, `stash drop`. Sprint 9 не стартовал.
>
> Последнее обновление: 2026-08-04 (**S8R, хвост комиссии и налоговый модуль: налоговая база больше не занижается в lot_size раз, комиссия появилась во всех трёх режимах, красный nightly вскрыл дефект rate-limiter под Model A**. Гейты: pytest 2406, vitest 855, E2E 169/3/0. Новая ловушка — gotcha-54. ФТ → v3.3, ТЗ → v2.3.)
>
> **2026-08-04 — S8R: хвост комиссии, налоговый модуль и стабильность E2E** (одиночная сессия, ветка `s8r/tax-and-commission-tail` от `develop` `cff1eb7`).
> **Красный nightly оказался дефектом продукта, а не теста.** Сюита `P1 Auth-hardening` падала на «WS не отдал кадр», но лог backend'а показал `GET /auth/me → 429` и `WebSocket /ws/trading-sessions/undefined → 403`: тест не проверял статус и брал `id` из тела ошибки. Причина 429 — `RateLimitMiddleware._get_key` искал JWT только в заголовке `Authorization`, которого после перехода на Model A нет ни у одного браузерного запроса: ключ деградировал до IP, и лимит 200 req/min стал общим на всех пользователей (за обратным прокси выбирался бы ещё быстрее). Дефект дожил до этого дня потому, что nightly впервые пошёл на живом backend'е.
> **Налоговый модуль занижал базу в lot_size раз (`S8R-TAX-PNL-LOSES-LOT-SIZE`).** Результат сделки считался по лотам, а не по штукам. Критерий приёмки — сходимость с движком, а не «формула поправлена»: тест гоняет ту же сделку через `RiskMonitor._apply_close` и сверяет. На инструменте с лотом 10: `TaxLot.realized_pnl` **487,25 ₽** против `pnl − commission` = **487,25 ₽**, расхождение 0,00 ₽ (до фикса — 37,25 ₽). Попутно найдено расхождение половинок комиссии: `round(total/2)` на 12,75 ₽ давал 12,76 ₽ в колонках отчёта. **Отчёты, сформированные раньше, требуют перегенерации** — записано в `deployment_guide` §7.
> **Комиссия sandbox/real (`Q2=a`, фактическая).** Источник — `OrderState.executed_commission` из того же `GetOrderState`, которым движок уже уточняет цену исполнения: комиссия там привязана к ордеру, и разбор `GetOperations` с сопоставлением операций не нужен (решение принято исполнителем, постановка предполагала `GetOperations`). Когда факта нет (в песочнице комиссия не удерживается) — оценка по тарифу счёта с пометкой `commission_source='estimated'`, в интерфейсе знак ≈. Сверка sandbox против paper на одних данных: комиссия **12,75 ₽** и «чистый P&L» **487,25 ₽** в обоих режимах. Денежный учёт sandbox/real не тронут — баланс ведёт брокер.
> **Тариф брокерского счёта (`Q5=a`)** — `broker_accounts.commission_pct`, поле в «Настройки → Брокер». Paper наследует его при запуске, если ставка не задана; sandbox/real считают по нему оценку.
> **Интерфейс (`Q6=a`):** пометка источника в журнале сделок, карточка «Комиссия за период» в статистике. **3-НДФЛ (`Q3=b`):** колонка «Режим» и примечание про виртуальные деньги песочницы.
> **Флейк E2E закрыт (`Q4=a`)** — тест проверял флаг сразу после `click()`, тогда как запрос уходит позже; на CI это маскировали `retries: 2`. Критерий приёмки выполнен: **40 passed за 10 прогонов подряд** (`--repeat-each=10 --retries=0`).
> **Код-ревью (5 независимых ревьюеров) нашло 6 реальных дефектов в свежих правках — все исправлены.** Комиссия входа терялась на основном пути песочницы (`PLACED → опрос статуса`) и при восстановлении зависшей сделки; комиссия выхода — при закрытии по SL/TP в sandbox/real; paper-сделки оставались без источника; оценка выхода завышалась при частичном исполнении входа; ноль от **реального** брокера подменялся оценкой. Одна находка отклонена как предсуществующая и заведена карточкой.
> **Новая находка high, не чинилась:** `S8R-SLTP-SANDBOX-NO-BROKER-ORDER` — `RiskMonitor` закрывает позицию только в учёте терминала, ордер брокеру не отправляет **ни в одном режиме**; в sandbox/real позиция после стопа остаётся открытой у брокера. Плюс `S8R-CLOSE-POSITION-NO-LOCK` (medium) и две low.
> Гейты: pytest **2406 passed / 1 xfailed / 0 failed**, vitest **855 / 124 файла**, tsc 0, eslint 0, ruff 0, mypy Success (177 файлов), bandit 0, E2E **169 passed / 3 skipped / 0 failed** одним прогоном. Stack Gotchas 53 → **54** (gotcha-54: `info/exclude` в worktree пишется в общий gitdir), `INDEX.md` version 19. ФТ **v3.2 → v3.3**, ТЗ **v2.2 → v2.3**.

> **2026-07-30 — Хвост Sprint_8_Review (одиночная сессия, ветка `s8r/tail-fixes` от `develop` `81ef068`; НЕ закоммичена).**
> **Блок A — все пять карточек закрыты test-first.** `S8R-DEPLOYMENT-GUIDE-MIGRATION-SYNC` (гайд §3.3/§7 догнал миграцию `d1e2f3a4b5c6`), `S8R-WS-CLEANUP-TIMEOUT-SILENT` (ImportError → 3 passed), `S8R-SANDBOX-ACCOUNT-ID-COLLISION` (3 failed → 31 passed; попутно закрыт смежный дефект — живой, но не первый активный счёт **молча подменялся соседним**), `S8R-BROKER-FACTORY-BYPASS` = `BE-BROK-13` (4 failed → 184 passed), `S8R-RECONCILE-DAILYSTAT-EVENT` (2 failed → 7 passed, использован существующий `trade.closed` — новый `event_type` не заводился).
> **Побочная находка A4 — тесты ходили в реальный T-Invest.** Патч класса `TInvestAdapter` перестал действовать после перевода на `BrokerFactory` (реестр держит ссылку, захваченную при импорте), и вскрылось, что `test_broker` шёл 101 с с `UNAUTHENTICATED 40003` от живого API. После переноса патча на фабрику — те же 184 теста за **2,3 с**, без сети.
> **Код-ревью блока A (5 ревьюеров) нашло 2 дефекта в свежих правках — оба конкурентные, оба исправлены.** (1) Реконсиляция задваивала `DailyStat` и слала два `trade.closed` на одну сделку: один sandbox-счёт обслуживает несколько сессий, у каждой свой `AsyncSession`; пока закрытие было идемпотентной перезаписью полей, гонка была безобидна, а добавленные `_update_daily_stat`+`publish` — нет (на первой за день сделке ещё и `IntegrityError` на `uq_daily_stat`). (2) Два `BrokerAccount` одного токена получали один `account_id`: проверка «занят ли счёт» — обычный SELECT, то есть TOCTOU. Обе гонки воспроизведены детерминированно и закрыты сериализацией через новый `app/common/locks.py::keyed_lock` (приём Circuit Breaker, gotcha-05).
> **Метрики стали живыми (решение заказчика, вне блоков A/B/C).** Вскрылось, что метрики существовали только на бумаге: `/admin/metrics` рисовал **зашитые в код mock-массивы**, `@timed_event` писал в structlog на уровне DEBUG и никуда не агрегировал, декоратора `trading.signal_to_order` из ТЗ §4 **не существовало**, `PerformanceObserver` не был реализован нигде. Реализовано: кольцевой буфер `app/common/metrics_store.py`, запись из `@timed_event`, недостающий декоратор на `OrderManager.process_signal`, callable-layout Dash (иначе страница застыла бы на состоянии при импорте), клиентский LCP → `POST /api/v1/observability/lcp`. Проверено вживую: отправленные замеры попали в график, пустые метрики честно подписаны «нет замеров».
> **B1 — измеренный потолок.** `signal.process` ≤ 5,6 мс p95 на любой нагрузке; `trading.signal_to_order` p95: 1 сессия — 21 мс, 5 — 33 мс, 20 — **172 мс**, 40 — **828 мс**. **Цель ТЗ < 500 мс держится до ~20 одновременных сессий и нарушается при 40** (в 1,7×). Узкое место — не стратегия, а обвязка ордера (последовательные записи в SQLite). Решение о поднятии потолка — за заказчиком.
> **B3 — развёртывание с нуля.** Docker CLI в окружении отсутствует, docker-часть не выполнялась (имитировать не стал). Нативно пройдена цепочка, которую чинила миграция: чистая БД → `upgrade head` → `current` = `d1e2f3a4b5c6` → сверка `Base.metadata` (30 таблиц, 0 недостающих) → `setup` **201** → `login` **200** при `DEBUG=false`.
> **B4 — три расхождения гайда с кодом, все исправлены.** Закрытие позиций best-effort (гайд подавал как гарантию) — добавлен обязательный шаг проверки; скрипт из гайда **не запускался** (`AsyncSessionLocal is None` вне lifespan) — проверено исполнением и исправлено; альтернативная реконсиляция забывала `peak_equity`, по которому CB считает drawdown — завышенное значение поставило бы сессии на паузу без причины.
> **B2 НЕ ВЫПОЛНЕН.** Стенды заказчика (:8100, :8110) на момент старта сессии уже были погашены (агент их не трогал). Нужны пароль пользователя и T-Invest/Telegram из `.env` — ожидает заказчика.
> **Блок C.** Worktree `s8r-sandbox` и `s8r-develop-merge` удалены после самостоятельной сверки с `origin/develop`; `.git/info/exclude` вычищен. Ветка `s8r/merge-to-develop` **не удалена** — команда заблокирована permission-правилом; безопасность проверена (её единственный коммит вне `develop` — merge, чьё разрешение конфликта побайтово совпадает с `origin/develop`).
> Гейты хвоста: pytest **2276 / 1 xfailed / 0 failed**, vitest **842 / 122 файла**, tsc 0, eslint 0, ruff 0, mypy Success (174 файла), bandit 0 medium+, E2E **162 / 3 skipped / 0 failed** одним прогоном. Stack Gotchas 49 → **50** (gotcha-50: скрипт вне worktree молча меряет код основного чекаута через editable-install), `INDEX.md` version 15. ТЗ **v1.8 → v1.9**.
>
> **2026-07-29 — S8R финальное сведение (пятая волна).**
> **Мержи.** **PR #10 смёржен** merge-commit'ом в `s8r/bug-31-unified-codegen` (`cc04ef5`); дерево `bug-31` после мержа побайтово равно дереву `backlog-fixes`. Сверка по remote-рефам вскрыла, что **`p1/wave2-backend` уже полностью содержится** в S8R-ветке (прямой предок), как и `p1/wave3-frontend`, `p1/auth-hardening`, `s8r/acceptance-fixes-2026-07-26` — сводить их не требовалось; локальный ref `s8r/bug-31` был протухшим (behind 92), из-за чего счётчики коммитов в постановке цикла расходились с фактом. Единственный конфликт при сведении в `develop` — `frontend/e2e/s5-paper-trading.spec.ts`: обе стороны **независимо сделали один и тот же** фикс flaky-теста (та же `currentStatus`, та же `sessionPayload()`), S8R дополнительно снял 6 `networkidle`; разрешение — версия S8R + развёрнутый комментарий из PR #6.
> **`S8R-SANDBOX-ACCOUNT-STALE-REOPEN` (medium) закрыт** по решению заказчика (вариант «автодетект + кнопка в UI»; в живой сессии — обновить счёт и продолжить торговать). Новый модуль `app/broker/sandbox_recovery.py` (вынесен отдельно: потребители — и `broker/service.py`, и `trading/engine.py`, обратный импорт замкнул бы цикл); три точки подключения строго под `is_sandbox`; ручной endpoint `POST /broker-accounts/{id}/reopen-sandbox` + кнопка на `/settings?tab=broker`. **Ключевая добавка к выбранному варианту:** при подмене счёта сессия реконсилирует позиции — старый счёт удалён брокером вместе с позициями, и без этого SL/TP закрывали бы несуществующие позиции, а CB мерил бы просадку по мёртвым данным. +23 теста.
> **Флейк `test_order_passes_when_no_violations` (low) закрыт — причина воспроизведена детерминированно.** `process_signal` → `ensure_lot_size_strict` → при пустом кэше инструментов **реальный сетевой запрос** в T-Invest/MOEX ISS; при подтормаживании ISS строгий резолв бросает `LotSizeUnavailableError`, CB блокирует сигнал fail-closed, `process_signal` возвращает `None`. RED: `MOEX_ISS_BASE_URL=http://127.0.0.1:9 pytest … → 1 failed`, в обычных условиях — passed. Тот же класс, что закрытый `test_max_positions_limit`. GREEN: `autouse`-фикстура патчит lot_size (приём уже применён в соседнем `test_engine.py`) — 4 passed в условиях сбоя, 65 passed по директории, файл ускорился с ~3 с до 0.23 с.
> **E2E — 162 passed / 3 skipped / 0 failed** из 165 (паритет с baseline 163/3: разница — один `auth-hardening`-тест, проходящий на моках). Два ложных вывода стоили двух лишних прогонов: (а) «набор завис» — виснет **выход** Playwright уже после последнего пройденного теста (0% CPU, браузеров нет, сводки нет) → **[gotcha-49](../Develop/stack_gotchas/gotcha-49-playwright-hangs-after-last-test.md)**, Stack Gotchas 48 → **49**; (б) «регресс в `s7-export`» — 2 падения появлялись только когда параллельно шёл backend-pytest, чистый прогон дал 0. Урок: не гонять тяжёлое параллельно с E2E.
> Гейты пятой волны: pytest **2246 passed / 1 xfailed / 0 failed**, vitest **835 / 121 файл**, tsc 0, eslint 0, ruff 0, mypy Success (171 файл), bandit 0 issues.
>
> **2026-07-28/29 — closeout S8R: PR #10 полностью зелёный, backend job в CI снова работает** — тесты не выполнялись ~3 недели; E2E-набор пошёл одним прогоном. Первый реальный прогон CI вскрыл и закрыл три дефекта, включая гонку в WS-хендлере, вешавшую весь набор. Плюс закрыт `S8R-ALEMBIC-FRESH-DB-DRIFT` — чистая установка отдавала 500 на входе. ТЗ → v1.8.
>
> **2026-07-28 — S8R closeout (четвёртая волна).** Закрыт остаток раздела «⬜ ОТКРЫТО» из `Sprint_8_Review/backlog.md`.
> **CI (high).** Гипотеза подтверждена по логу до правки: `pytest` падал на **импорте** `tests/conftest.py` → `app.main` → `settings = Settings()`, а не на тестах. В `.github/workflows/ci.yml` job `backend` получил `env` с не-дефолтными фиктивными `SECRET_KEY`/`ENCRYPTION_KEY` при `DEBUG=false` — **выбран вариант, сохраняющий production-гейт секретов** (`DEBUG=true` отвергнут: глушит гейт и уводит тесты с прод-путей — strict-режим `CryptoService`, `Secure`-cookie). ⚠️ Первоначальная оценка «паритет 2222 passed» была получена прогоном, где перебивались только ключи, а `DEBUG` молча брался из `.env` (=true) — то есть `DEBUG=False` не проверялся. Честная проверка (`DEBUG=false` + без `.env`) вскрыла 5 падений; после их разбора — **2223 passed / 1 xfailed / 0 failed**, см. запись про первый прогон CI ниже.
> **E2E (medium).** `waitForLoadState('networkidle')` убран из всех спек — 20 файлов, 34 вхождения; где следом идёт `expect(...).toBeVisible()`/`click()` — просто удалён, где шла кастомная логика — заменён на ожидание конкретного маркера. **Набор впервые прошёл одним прогоном: 163 passed / 3 skipped, 9.6 мин, без зависаний** (было: только пофайлово, 158 passed / 4 failed).
> **4 падавших теста `s5-account.spec.ts` (low) — дефект теста, не продукта.** Фикс `S8R-ACCEPTANCE-FIX-BUG-4` добавил в `AccountPage` загрузку `GET /tax/reports` при монтировании, мок не завели → 401 → `accountStore.error` подменял страницу алертом. Добавлен `mockTaxReports()`: **4 failed → 4 passed**.
> **`auth-hardening.spec.ts` (low).** Спека параметризована (`PW_ORIGIN`), прогнана на выделенном стенде `:8120`/`:5193` без остановки стенда заказчика — **7 passed / 0 failed за 5.0 с**. Попутно: дефолтный `LOGIN_RATE_LIMIT_PER_MINUTE=5` меньше числа логинов в спеке (нужен ≥ 10), а без `wizard_completed_at` у тест-пользователя модалка мастера съедает все клики — [gotcha-47](../Develop/stack_gotchas/gotcha-47-modal-blocks-clicks-retry-until-global-timeout.md), Stack Gotchas 46 → **47**.
> **`.env.example`** дополнен четырьмя `BACKTEST_DATA_TIMEOUT_*` с русскими комментариями.
> **`S8R-ALEMBIC-FRESH-DB-DRIFT` (high) — найден и закрыт в тот же день.** На **чистой** БД после `alembic upgrade head` отсутствовали таблица `user_ai_settings` и 8 колонок (`strategies.description`, `instruments.logo_name`, 6 в `ai_provider_configs`) → `POST /auth/login` отдавал 500, то есть развёртывание по `deployment_guide.md` давало неработающий вход. Существующие стенды не затронуты (их БД «доросли» раньше) — поэтому дефект и не всплывал. Класс — [gotcha-13](../Develop/stack_gotchas/gotcha-13-forward-model-drift.md). По отдельной команде заказчика объём цикла расширен и дефект закрыт TDD: RED — новый `test_fresh_db_schema_matches_models` (сверяет всю `Base.metadata` с фактической схемой чистой БД; прежний `test_all_tables_exist` смотрел только список таблиц), GREEN — идемпотентная миграция `d1e2f3a4b5c6`. Проверено сквозняком: на чистой БД `setup` **201**, `login` **200**; на копии рабочей БД миграция проходит без дублей.
> **Первый за три недели реальный прогон backend-job в CI вскрыл три дефекта, невидимых локально.** (а) `test_auth_cookie_secure` — 3 теста держались на `DEBUG=true` из `.env` разработчика: при `DEBUG=False` cookie уходят с `Secure`, httpx их по http не переотправляет → 403. (б) `test_backup_cli` — 2 теста: подпроцесс стартует со стерильным окружением и держался на наличии `.env`. (в) **зависание всего прогона** — job горел до 6-часового лимита runner'а, не назвав ни одного теста. Диагностику дали добавленные в `ci.yml` `timeout-minutes: 40`, `PYTHONUNBUFFERED=1` и `faulthandler_timeout=120`: сторож указал на `test_ws_sessions.py::test_auth_via_cookie`. Диагноз занял три итерации — первые две (`cancel()` без `await` в `ws_sessions.py`; уехавшая версия `anyio` 4.13→4.14.2) зависание не снимали, обе правки оставлены как полезные сами по себе. **Настоящая причина — кросс-loop доступ к aiosqlite:** async-фикстуры идут в loop pytest-asyncio, `TestClient` — в своём loop портала, а `:memory:` + `StaticPool` давали им одно соединение, чей `Future` привязан к loop создателя. Фикс — файловая БД в `tmp_path` + `NullPool`. Stack Gotchas 47 → **48** ([gotcha-48](../Develop/stack_gotchas/gotcha-48-cancelled-tasks-not-awaited-hang-testclient.md)). **PR #10 полностью зелёный: backend 2223 passed / 1 xfailed / 0 failed за 5 мин 45 с, frontend и security-scan pass.** Уроки: сломанный гейт не просто не ловит новые дефекты — он копит старые; а при «локально зелено, в CI красно» первым вопросом должен быть «что отличается на раннере?», а не «что не так в коде?».
> Гейты closeout: pytest **2223 / 1 xfailed / 0 failed** — и локально (в конфигурации CI-шага: `DEBUG=false`, без `.env`, с coverage), и **в самом CI**, vitest **832 / 120 файлов**, tsc 0, eslint 0, ruff 0, mypy 0, bandit 0 medium+. ТЗ §9 дополнено контрактом окружения CI, запретом `networkidle` в спеках и требованиями к стенду `auth-hardening` (ТЗ **v1.7 → v1.8**). ФТ не менялись — пользовательское поведение не затронуто.
>
> **2026-07-27 — Дозакрытие S8.8 и актуализация документации.** Заказчик проверил глазами единственный оставшийся пункт чеклиста (S8.8 «Изменение формы») и **завернул** его: «при попытке переместить точку линии она исчезает с графика». Разбор (systematic-debugging + Playwright с временной инструментацией) дал **два дефекта**: **BUG-33** (HIGH — `series.attachPrimitive()` не запрашивает перерисовку, `renderer.draw()` не вызывался ни разу после загрузки: фигура была и в store, и в БД, но холст пустой; появлялась только после движения мыши/pan/нового бара — то же делало фигуры «пропавшими» после F5 и re-attach) и **BUG-34** (MEDIUM — drag стартовал только для **уже выделенной** фигуры, иначе захват проваливался в lightweight-charts и вместо перемещения точки начиналось панорамирование: фигура уезжала вместе со свечами). Фиксы test-first: `param.requestUpdate()` в `attached()`; выбор фигуры под курсором вынесен в общую `pickTopHit()` (click/hover/меню/drag), `onPointerDown` выделяет фигуру и пере-опрашивает hit-тест ради нужного handle. **Гейт: vitest 772 passed (111 файлов), tsc 0, eslint 0.** Верифицировано на стенде: линия видна сразу после F5 без движения мыши, конец линии и угол прямоугольника тянутся с первого захвата, панорамирование по пустому месту не сломано. Пункт S8.8 переведён `[-]` → `[x]` — **непокрытых пунктов чеклиста не осталось**. Ловушка занесена в `Develop/stack_gotchas/gotcha-36-attachprimitive-no-redraw.md`. **PR #9** (`s8r/acceptance-fixes-2026-07-26` → `s8r/bug-31-unified-codegen`) собирает все пять фиксов приёмки: BUG-32, BUG-33, BUG-34, FIND-06, FIND-01 — **ожидает мержа**. **Документация синхронизирована** (правило «на каждом ревью обновлять ФТ и ТЗ»): ФТ **v2.5 → v2.8** (Model A auth, денежный учёт paper, перенос капитала из бэктеста, поведение инструментов рисования, торговые часы для закрытия, ограничения AI-провайдеров), ТЗ **v1.5 → v1.6** (cookie-контракт Model A + правило `X-CSRF-Token` для не-axios клиентов, `PaperPortfolioAccountant` и инвариант `Δequity == trade.pnl`, контракт слоя разметки графика, Alembic и `DATABASE_URL`, drain paper-сессий при выкатке, baseline тестов); ссылки на версии поправлены в `deployment_guide.md` и `development_plan.md`.
>
> **2026-07-26 — Gate Sprint_8_Review: ✅ PASS WITH NOTES.** Финальный прогон приёмки выполнен на изолированном стенде (worktree `s8r-acceptance` от `s8r/bug-31-unified-codegen`, копия рабочей БД `acceptance.db`, backend :8100 / frontend :5173, T-Invest-стримы придержаны). UI-секции **S8.1–S8.12 + S8.17 пройдены через Playwright** со скриншотами-evidence (`Sprint_8_Review/screenshots/`, 39 файлов): админ-меню и отказ non-admin, Dash-метрики, error-boundary (сбой сымитирован перехватом сети — соседние блоки живы, «Повторить» лечит), статус-бейджи + переходы + фильтр «Пауза», 4 виджета дашборда, Telegram-мастер (+ **реальная доставка**: `telegram_notification_sent`, `email_notification_sent`), 17 типов уведомлений, рисование на графике (клик–клик, drag, persist после F5, удаление, внутридневные ТФ), AI-описание → блоки на **живом** `deepseek-v4-pro`, панель фоновых бэктестов (лимит 3 + автосворачивание), вкладки результата бэктеста (зоны, `TradeDetailsPanel`, запуск торговли). Ф2b: WS-рукопожатие `connected → auth_ok → subscribed` (cookie-auth Model A) и арифметика BE-TRAD-06 на UI (позиция −273,50 ₽ = (269,14−296,49)×10, −9,22% поз. / −0,27% кап.). **Исправлено test-first прямо в цикле приёмки:** **BUG-32** (HIGH — AI-помощник был полностью нерабочим: SSE-клиент `aiStreamClient.ts` ходил голым `fetch` без `X-CSRF-Token` → 403 «CSRF token отсутствует»; тот же класс, что BUG-21, но другой клиент), **FIND-06** (MEDIUM — `alembic/env.py` игнорировал `DATABASE_URL` и катил миграции в БД из `alembic.ini`; всплыло как 500 `ON CONFLICT clause does not match any PRIMARY KEY or UNIQUE constraint` при сохранении настроек уведомлений — прямая грабля деплоя Sprint 9), **FIND-01** (LOW — «Запустить торговлю из бэктеста» не переносила капитал). **Гейт после фиксов: backend 2186 passed / 1 xfailed / 0 failed, frontend vitest 765 passed, tsc 0, eslint 0, bandit 0 medium+.** Открытых багов severity ≥ medium нет. Остаток (S9-backlog, косметика): пустой SPA-роут `/admin/metrics`, сырое «Request failed with status code 503» при залповом запуске 4 фоновых бэктестов (+ осиротевшие `queued`-строки), молчаливое игнорирование ввода AI на несохранённой стратегии, англоязычные предупреждения парсера блоков, Email-тумблер для событий вне `EMAIL_ALLOWED_EVENTS`, автозаполнение менеджером паролей в поле «Bot token». Требует прод-условий: живые p50/p95 «сигнал→ордер» под нагрузкой и визуальный resize фигуры на графике. Детали: `Sprint_8_Review/acceptance_checklist.md` (вердикт внизу) + `Sprint_8_Review/s8r_acceptance_run_2026-07-26.md`.
>
> **2026-07-06 — Полное код-ревью всей кодовой базы + исправление всех 7 критических (P0).** Многоагентный аудит (~344 находки): `Спринты/Code_Review_Full_2026-07/` (отчёт, бэклог, верификация, TDD-задачи P0/P1). Все 7 critical (C1–C7: webhook fail-open, IDOR сессий, дефолтные ключи, cookie Secure, утёкший секрет, close_all_positions, реверс-сплит) исправлены test-first (Opus 4.8), `/code-review` по trading пройден, смёржено в `s8r/bug-31-unified-codegen` и запушено (`1107ec3`). Детали: `Code_Review_Full_2026-07/P0_FIXES_LOG.md`. C5-чистка git-истории пропущена по решению заказчика (репозиторий приватный).
>
> **2026-07-06 — P1 Волна 1 (backend) исправлена и запушена (`a936e1a`).** 18 High: be-trading (BE-TRAD-03/04/05/07/08/09), be-market-data (BE-MKT-01..05), be-backtest (BE-BTST-01/02/04 + WS-authz AUTHZ-04), be-strategy (BE-STRAT-03/04 + 02 частично). `/code-review` по trading нашёл 9 дефектов в свежих фиксах (2 money-критичных: BE-TRAD-09 не закрывал ×10; фантом-close при figi=None) — все исправлены test-first (`review-followup` FIX-1..9). Гейт: 1329 passed, pyright 0. Детали: `Code_Review_Full_2026-07/P1_WAVE1_LOG.md`. **Осталось:** P1 Волна 2 (auth/broker/notification/ai/runtime/misc) + Волна 3 (frontend); NEEDS-REVIEW BE-TRAD-06 / BE-STRAT-02 / BE-MKT-02 → ARCH.
>
> **2026-07-07 — P1 Волна 2 (backend) исправлена и запушена в `p1/wave2-backend` (Develop, HEAD `9cd44aa`; remote `s8r/bug-31` не тронут — Волна 2 на отдельной ветке для ревью/мержа).** 13 High через 6 DEV-агентов в worktree'ах: be-auth-session (BE-AUTH-02/03), be-broker (BE-BROK-01/02), be-notification (BE-NOTIF-02/03 + alembic `c9f1a2b3d4e5`), be-ai (BE-AI-01/02), be-runtime (BE-RT-01/02/03), be-misc (BE-MISC-17/18/19). `/code-review` (xhigh, 10 углов + верификация) нашёл **8 дефектов в свежих фиксах** + до-верификация мультиплексора **ещё 5** — все исправлены test-first (5 review-коммитов): CB fixed_sum обходил лимит ×3 + fail-closed паузил сессию + сеть под lock без таймаута (BE-RT-01); блокирующий DNS в event loop + SSRF-обход редиректом + Ollama-500 (BE-AI-01); неатомарная reuse-detection refresh → 500/обход (BE-AUTH-03); потеря уведомлений при shutdown + shield-сирота (BE-NOTIF-02); мультиплексор — двойной SUBSCRIBE/reconnect без backoff/отравленная пара/interval-less broadcast/воскрешение mux (BE-BROK-01, K1-K5). Гейт: **2129 passed, 0 failed, pyright 0 новых**. Детали: `Code_Review_Full_2026-07/P1_WAVE2_LOG.md`. **Осталось:** Волна 3 (frontend); backlog: P1W2-SSRF-PINNING, P1W2-AI-LOCAL-PROVIDER-UPGRADE, P1W2-SANDBOX-EPHEMERAL-PROC, P1W2-BE-MISC-19-TAX-CATEGORIES, P1W2-MULTIPLEXER-STOPPED-CANDLE-RACE (low).
>
> **2026-07-07 — Решения по продолжению P1 (заказчик).** (1) **Ветвление:** копить `p1/wave*` отдельно (`p1/wave2-backend` есть, дальше `p1/wave3-frontend`, `p1/auth-hardening`), remote `s8r/bug-31` не трогать; свести всё в `s8r/bug-31` одним PR/мержем с финальным ревью ПОСЛЕ всех волн. Локальный `s8r/bug-31` возвращён к remote (a936e1a); живой чекаут Develop — на `p1/wave2-backend`. (2) **Auth-hardening вынесен** из Волны 3 в отдельную координированную backend+frontend мини-волну: CFG-FE-01 (токены→HttpOnly cookie) + P1W2-REFRESH-GRACE (grace-окно + single-flight + cross-tab) — `Code_Review_Full_2026-07/P1_AUTH_HARDENING_HANDOFF.md`. Волна 3 (frontend) — без CFG-FE-01: `P1_WAVE3_HANDOFF.md`. (3) Открытая мелочь: `backend/.env.example` не содержит `AI_ALLOW_PRIVATE_PROVIDER_URLS=false` — заблокировано permission-правилом `.env*` (правится вручную; флаг задокументирован в `config.py`).
>
> **2026-07-07 — P1 Волна 3 (frontend) исправлена в ветке `p1/wave3-frontend` (Develop, база `9cd44aa`; remote `s8r/bug-31` не тронут; коммиты/push ожидают подтверждения).** ~23 High через 6 DEV-агентов Opus test-first в worktree'ах: fe-security (WS-кластер CFG-FE-02/FE-NET-01/FE-STOR-12 → auth-handshake первым сообщением вместо токена в query-string + FE-STOR-13), fe-network (FE-NET-03 Decimal-нормализатор + FE-NET-04 reconnect backoff), fe-charts (FE-CHART-01 vline sequential + FE-CHART-02 рефактор CandlestickChart 907→702 + FE-CHART-03 mskTime), fe-backtest-ui (FE-BTST-13/14/15/16), fe-core-refactor (FE-PAGE-01 рефактор StrategyEditPage 1101→783 + FE-PAGE-02 + FE-CORE-01/02/06/07/08), fe-ui-misc (FE-STRAT-01 allow-list блоков фронт+бэк + FE-TRAD-01/02 + FE-UI-01). Мерж 6 веток — clean, без конфликтов. `/code-review` (xhigh, 5 углов Opus — перезапуск после исчерпания лимита Fable 5) нашёл **6 дефектов в свежих фиксах** — исправлены test-first (`0e039be`): WS-auth контракт (4001→4401 + onclose-guard + e2e-мок auth_ok — устранён reconnect-шторм на протухшем токене), visibleRafLoop (ResizeObserver-пробуждение), StrategyBacktestsTable (formatDate вместо new Date, BUG-3/4), backtestStore race-guard, ws.py binary-frame/timeout. Гейт: **vitest 745 / 0 failed, tsc 0, backend backtest+trading+strategy 860 / 0 failed** (полный backend 2152 на живом `.env`). Детали: `Code_Review_Full_2026-07/P1_WAVE3_LOG.md`. **CFG-FE-01/FE-NET-02/FE-PAGE-03 НЕ делались** (дубли → auth-мини-волна). **Осталось:** Playwright-скриншоты (нужен инстанс на коде волны 3 — ожидает решения); push обеих веток (по подтверждению); auth-hardening мини-волна; backlog: P1W3-WS-AUTH-CONSOLIDATE, P1W3-DRAWINGS-MSK-CONSOLIDATE, P1W3-BACKTESTAPI-DECIMAL-CONVENTION, P1W3-MULTIPLEX-WS-REFRESH.
>
> **2026-07-08…09 — Auth-hardening мини-волна (backend+frontend, координированно) реализована в ветке `p1/auth-hardening` (Develop, worktree; база `0e039be`; remote `s8r/bug-31` не тронут; НЕ запушено).** Model A — оба JWT переведены из `localStorage` в **HttpOnly+Secure cookie** (CFG-FE-01) + устранён разлогин двух вкладок через **единый cross-tab single-flight refresh** на `navigator.locks` (P1W2-REFRESH-GRACE; grace-окно сознательно НЕ вводилось — по итогам независимого ревью дизайна). Метод: brainstorm → независимое ревью дизайна с верификацией по коду → spec (`P1_AUTH_HARDENING_DESIGN.md`) → план (`P1_AUTH_HARDENING_PLAN.md`) → 18 тасков subagent-driven (implementer+reviewer Opus, test-first). **Backend (8):** `get_access_token` cookie∨Bearer; `login/setup/refresh` ставят 3 cookie (access path=/, refresh path=/api/v1/auth/refresh, csrf TTL=refresh), тело без токенов (`AuthMetaResponse`); refresh из cookie + CSRF double-submit (убран из exempt); logout стирает 3 cookie; WS cookie-auth на upgrade ×3 (`common/ws_auth.py`) + `auth_ok` первым кадром + Origin-check. **Frontend (7):** `api/session.ts` single-flight; client/aiStream на cookie; authStore без токенов + logout→backend + `partialize{user}`; LoginPage/SetupPage bodyless; bootstrap `/auth/me` под loading-гейтом; WS-хуки без токена. **Гейт: backend 2170 passed/0 failed, pyright 0 новых; frontend tsc 0 + vitest 761/0.** `/code-review` backend **MINOR-ONLY**, frontend **MINOR-ONLY** (3 фикса), финальное whole-branch ревью **READY-TO-MERGE** (cross-cutting контракт согласован). Детали: `Code_Review_Full_2026-07/P1_AUTH_HARDENING_LOG.md`. **Побочно закрыт `P1W3-WS-AUTH-CONSOLIDATE`.** **Осталось:** push (по подтверждению, ветки обоих репо); финальное сведение всех `p1/wave*`+`p1/auth-hardening` в `s8r/bug-31`. Backlog: P1-AUTH-NET-LOSS-RELOGIN, P1W3-MULTIPLEX-WS-REFRESH (1006-reconnect), WS-revoked-token, refresh rate-limit per-IP.
>
> **2026-07-09 — Playwright E2E волны auth-hardening ✅ (реальный браузер, cookie-flow).** Отдельный инстанс: backend+frontend из worktree, изолированная тест-БД `data/e2e_auth.db` (схема из моделей, `DEBUG=true`→Secure=false, тест-юзер через `/setup` — пароль sergopipo не понадобился). План `e2e_auth_hardening_plan.md` → фикс фикстур под Model A → новые сценарии → **реальный прогон**. **`e2e/auth-hardening.spec.ts` — 7/7 passed:** login→3 HttpOnly-cookie→работа→logout (cookie исчезли); тихий refresh при удалённом access (без разлогина); **две вкладки через ротацию — ни одну не выкидывает** (P1W2-REFRESH-GRACE); reload через cookie-бутстрап `/auth/me`; WS `/ws`+`/ws/trading-sessions` cookie-auth на upgrade + `auth_ok` (+ негатив: без cookie нет auth_ok). Контракт cookie (имена/flags/path/TTL) верифицирован вживую = DESIGN §3. **Регрессия mock-suite (CI=1): 161 passed, 3 skipped, 1 flaky** (`s5-account` — проходит изолированно). Всплывшие 8 падений — пре-существующий дрейф фикстур (git: файлы не менялись волной), не регресс Model A, починены в E2E-скоупе: FirstRunWizard-модалка (гейт читает `/auth/me`), `/user-favorites` backend-миграция (S8R BUG-20), `mockS7Apis` гейт `/users/me`→`/auth/me` (S8 W8t). Файлы: `e2e/auth-hardening.spec.ts` (new), `e2e/fixtures/api_mocks.ts`, `e2e/s5-favorites.spec.ts`, `e2e/s7-front2.spec.ts`, `e2e/s7r-chart-drawings-fix.spec.ts`, `scripts/playwright_login.sh`. **Волна auth-hardening полностью готова; осталось только push + сведение в `s8r/bug-31` (по подтверждению).**
>
> **2026-07-22 — BE-TRAD-06 (денежный учёт paper-портфеля, Model A) ЗАКРЫТ — последняя открытая P1.** PR #7 (`p1/auth-hardening` → `s8r/bug-31-unified-codegen`) **смёржен** (merge-commit `94721e8`, fast-forward) по решению заказчика; ветка `p1/be-trad-06` создана от обновлённого `s8r` (worktree, живой чекаут не тронут). Метод: superpowers **subagent-driven-development** по готовому плану (7 задач, TDD Red→Green, implementer+reviewer на каждую + финальное whole-branch ревью Opus). **Model A:** `balance`=свободный кэш, `blocked_amount`=капитал открытых позиций по входу, `equity=balance+blocked`; единая точка мутации `PaperPortfolioAccountant`; три точки учёта починены (buy-fill списывает+reject при нехватке; ручное/all-close и SL/TP-close кредитуют ×lot_size); инертный T+1 нейтрализован (`unblock_settled_funds`→no-op, `available=balance`); CB/AI не менялись. Инвариант `Δequity==trade.pnl` (после review-fix quantize — копейка-в-копейку и для облигаций). **Гейт: `test_circuit_breaker+test_trading` = 327 passed, 0 failed; ruff/py_compile чисто; 0 новых pyright; CB-drawdown на paper реально срабатывает** (`test_cb_drawdown_triggers_on_paper`). Финальное ревью: **0 Critical**, все actionable-Minor закрыты (`50f3335`). Коммиты `035f817..50f3335`. **Deploy-нюанс (не код-баг):** paper-позиции на границе деплоя → разовый drain открытых paper-сессий перед апдейтом (`deployment_guide.md` §7). Детали: `Code_Review_Full_2026-07/BE_TRAD_06_LOG.md`. **Открытых P1 не осталось.**

---

## Текущая фаза: **Sprint_8_Review — после аудита «с нуля» (2026-09-23): 101 карточка открыта, 3 блокера деплоя; следующий цикл — фиксы по `prompt_s8r_audit_fixes.md` после решений заказчика. Sprint 9 не стартовать.**

> ⚠️ 2026-07-09: секция ниже актуализирована — W7 давно сделан (был устаревший статус «стартует 2026-05-14»).

- **Sprint 8 (код, основной scope)** — 🏁 закрыт окончательно 2026-05-13 (W3+8.R+W4+W5+W5-hotfix). M4 Production-ready тэг по факту относится только к paper-trading.
- **Sprint 8 W7 (BUG-1, sandbox/real trading)** — ✅ **сделан** (коммит `fbd616b` + доработки `s8-w8a…w8h`, Вариант C++ синхронный fill). 33 юнит-теста зелёные. **Живо переподтверждён 2026-07-09** (свежий реальный sandbox buy→sell на текущем коде: filled + `broker_order_id`, per-share цена через GetOrderState). ⚠️ При этом выявлено: T-Invest пересоздал sandbox-аккаунт — старый `account_id` в БД протух, обновлён на живой `f925da17…` (иначе новая sandbox-сессия падала «Account not found»). См. backlog `S8R-SANDBOX-ACCOUNT-STALE-REOPEN`.
- **Sprint_8_Review — доведение, вторая волна** — ✅ **ЗАКРЫТА 2026-07-27.** По команде заказчика закрыты все 6 находок «попутно» (ruff F401 в alembic — из-за него CI job `lint` был красным и PR #9 висел UNSTABLE; серверная нормализация email в `PUT`; диагностика в `detail` PDF-экспорта; сырой `e.message` в Grid Search; REST-реконсиляция «висящих» фоновых бэктестов; разбор плавающего `test_max_positions_limit` — оказалось, юнит-тест ходил в MOEX ISS за размером лота). Плюс адаптивный таймаут выборки данных по запросу заказчика (`clamp(чанки × 15 с, 60 с, 1800 с)` вместо фиксированных 180 с). Гейт: pytest **2222/0 failed**, vitest **831/120 файлов**, tsc 0, eslint 0, ruff 0, mypy 0, bandit 0 medium+. E2E: **158 passed / 4 failed / 3 skipped** (4 падения предсуществующие — подтверждено прогоном той же спеки на базовой ветке; `auth-hardening.spec.ts` требует штатных портов 8000/5173 и не прогонялся). Stack Gotchas 45 → **46**. Коммит `a5698a7`.
- **Sprint_8_Review — остаток приёмки (8 замечаний)** — ✅ **ЗАКРЫТ 2026-07-27.** Все 8 карточек вердикта PASS WITH NOTES исправлены в текущем цикле (решение заказчика от 2026-06-11: багфиксы — в цикле приёмки, не в S9). Ветка кода `s8r/backlog-fixes-2026-07-27` от `s8r/acceptance-fixes-2026-07-26` (PR #9 на момент работ не смёржен). 4 параллельных DEV-агента в изолированных worktree, TDD по каждой карточке. Гейт: backend **2213 passed / 1 xfailed / 0 failed** (baseline 2186, +27 новых тестов), vitest **828 passed / 119 файлов** (baseline 772/111, +56), tsc 0, eslint 0, mypy 0, bandit 0 medium+. Evidence — 10 скриншотов `Sprint_8_Review/screenshots/s9-*.png`, проверка на изолированном стенде :8110/:5183 на копии БД приёмки. Stack Gotchas: 36 → **45** (9 новых). Детали по каждой карточке — `Sprint_8_Review/backlog.md`.
- **Sprint_8_Review** — ✅ **ЗАКРЫТ 2026-07-26, вердикт PASS WITH NOTES.** Все шаги чеклиста закрыты (102 `[x]`, 2 `[-]` — resize фигуры глазами и живые p95 «сигнал→ордер», оба требуют прод-условий). В цикле приёмки исправлены BUG-32 (HIGH), FIND-06 (MEDIUM), FIND-01 (LOW). Гейт: backend 2186 / frontend 765 / tsc 0 / eslint 0 / bandit 0 medium+. Артефакты: `Sprint_8_Review/acceptance_checklist.md`, `s8r_acceptance_run_2026-07-26.md`, `screenshots/`.
- **P1 код-ревью (P0+P1)** — ✅ волны 1/2/3 + auth-hardening + E2E + **BE-TRAD-06** готовы. PR #7 (`p1/auth-hardening` → `s8r/bug-31-unified-codegen`) **смёржен** (`94721e8`). **BE-TRAD-06 закрыт** (2026-07-22, ветка `p1/be-trad-06`, коммиты `035f817..50f3335`, гейт 327 passed / 0 failed, финальное ревью 0 Critical) — см. `Code_Review_Full_2026-07/BE_TRAD_06_LOG.md`. **Открытых P1-находок не осталось.** **Сведение в `s8r/bug-31-unified-codegen` ЗАВЕРШЕНО** (PR #7 `94721e8` + PR #8 `eba6427`; wave2/wave3 уже содержались) — s8r содержит все P0/P1 + BE-TRAD-06. Осталось только: деплой-нюанс BE-TRAD-06 (разовый drain paper-сессий при выкатке, `deployment_guide.md` §7).
- **Sprint 9 "Перевод в продуктив"** — ⬜ запланирован, стартует после Gate Sprint_8_Review. Содержание: фаза 9.1 = Mac mini Docker prod (18080) + LAN + backup; фаза 9.2 = canary (18081) + автоматизация.
- **Sprint 9 "Перевод в продуктив"** — ⬜ запланирован, стартует после Gate Sprint_8_Review (PASS / PASS WITH NOTES, который зависит от W7). Содержание: фаза 9.1 = Mac mini Docker prod (18080) + LAN + backup; фаза 9.2 = canary (18081) + автоматизация. Спека-черновик: `docs/superpowers/specs/2026-05-13-s8-w6-design.md`.

## Прогресс по спринтам

| Спринт | Название | Статус | Ключевой результат | Отчёт |
|--------|----------|--------|-------------------|-------|
| S1 | Фундамент | ✅ завершён | Auth, дашборд, CI, 68 тестов | Sprint_1/sprint_report.md |
| S2 | Данные и графики | ✅ завершён | Брокер, графики, шифрование, 175 тестов | Sprint_2/sprint_report.md |
| S3 | Стратегии + редактор | ✅ завершён | Blockly, Sandbox, CSRF, 320 тестов | Sprint_3/sprint_report.md |
| S4 | AI + бэктестинг | ✅ завершён | AI chat, Backtest Engine, 577 тестов | Sprint_4/sprint_report.md |
| S5 | Торговля | ⚠️ завершён с замечаниями (весь долг устранён в S5R + closeout) | Trading Engine, Paper Trading, Circuit Breaker, Bond/Tax, 548 тестов + 23 E2E | Sprint_5/arch_review_s5.md |
| **S5 Review** | **Внеплановое ревью + 3 волны closeout + wave 4 (chart bug-fixes): стабилизация перед S6** | **✅ закрыт полностью** | **CI зелёный впервые с 2026-04-03 на всех 5 ветках + develop. Live Runtime Loop замкнут, реальные позиции T-Invest (source через FIGI), 109 Playwright passed (моки, работают 24/7 без seed), **15** Stack Gotchas, 2 бизнес-бага починены, schema drift устранён, tinvest stream API исправлен, iss_tail_fetch timezone, кнопка Запустить торговлю из бэктеста подключена. **Wave 4 (фазы 3.3–3.7, 2026-04-16):** T-Invest naive→aware (gotcha-15), client-side `candlesCache` + persist в localStorage, race-guard в `fetchCandles`/`fetchOlderCandles`, фикс D-мигания в ChartPage. Крупные треки (backend prefetch, live-агрегация 1m→D, sequential-index mode, 401 debug) вынесены в **Sprint_5_Review_2** (S5R-2). Вердикт ARCH: PASS WITH NOTES, блокеров нет.** | **Sprint_5_Review/arch_review_s5r.md** + **Sprint_5_Review/changelog.md** разделы closeout + фазы 3.3–3.7 |
| **Sprint_5_Review_2** | **Chart hardening — 5 треков патч-цикла** | **✅ закрыт (ARCH: ПРИНЯТ)** | **Трек 4:** 401 fix (cleanup+guard+gotcha-16). **Трек 5:** TF-aware upsertLiveCandle. **Трек 3:** sequential-index mode intraday. **Трек 1:** prefetch свечей при логине (warm cache). **Трек 2:** верификация агрегации 1m→D/1h/4h (12 тестов, багов нет). ARCH-ревью: 15 проверок, 14 OK, 1 minor. Тесты: 238 frontend + 623 backend = 861 total, 0 failures. | Sprint_5_Review_2/arch_review_s5r2.md |
| **S6** | **Уведомления + Security** | **✅ завершён** | Telegram, Email, In-app, Recovery, Graceful Shutdown, SDK upgrade (beta117), Stream Multiplex, E2E infra, Security tests. 685 backend + 250 frontend + 10 E2E S6 = **945 тестов**. Доп. работы сессий 22-24.04: карточки сессий (Decimal, unrealized P&L), CB fixes (commit, trading hours, downtime), маркеры сделок на графике, правила плагинов в CLAUDE.md, Playwright автологин. | Sprint_6/arch_review_s6.md |
| **Sprint_6_Review** | **Промежуточное ревью M3: code review + UI-проверки + документация** | **✅ завершён (PASS, 2026-04-24)** | **Code review (8 разделов, 6 fixes).** **E2E регрессия:** 107→119 passed (0 failed). **3 code fixes** обнаружены только при E2E/визуальной верификации: AISettingsPage (`providers??[]` + `toLocaleString` guard), marketDataStore (`candles=[]` default). **Визуальная верификация S6:** 6 скриншотов, 5/6 OK. **EVENT_MAP фикс:** 8 publish-сайтов (runtime.py + engine.py) — 5 event_type теперь корректно подставляют `{strategy_name}`/`{ticker}`/`{direction}`/`{volume}`/`{pnl}`. **Документация:** ФТ/ТЗ/development_plan актуализированы за S5+S6. Итого: **11 FIXED + 1 FP + 3 перенесены в S7** (NS singleton, 5 event_type, inline-кнопки Telegram). **Milestone M3 достигнут.** | Sprint_6_Review/code_review.md, backlog.md |
| **S7** | **Should-фичи + переносы + AI-команды + post-S7 closeout** | **🏁 закрыт окончательно (2026-05-12)** | **17 задач + 7.R + ~30 post-S7 closeout волн.** Формально завершён 2026-04-26 (ARCH 7.R PASS WITH NOTES, M3 Phase 1 feature-complete). 27.04 → 12.05 — 16 рабочих дней post-S7 closeout: multiplexer singleton hotfix, paper SL/TP мониторинг, telegram positions/balance/close polish, P&L dual % формат, Grid Search + applySync полировка, chart drawings backlog (context menu, position-edit, trade markers exact-price), OHLCV timeframe filter, close_position exit/PnL fix, S7R-EQUITY-PER-TRADE + EQUITY-BY-INDEX (BusinessDay-индексы), S7R-BACKTEST-EXPORT-RU (русские заголовки + auto-landscape + DejaVu), S7R-NIGHTLY-CI-MOCKS (Playwright без backend на CI), ruff F821/F841 + mypy non-None narrowing. **Финальные тесты: 750 backend unit / 468 frontend vitest / 142 Playwright nightly, CI на develop ✅.** **DEFERRED-S8:** 25+ карточек (3 medium-high, ~10 medium, ~10 low) — не блокеры. | Sprint_7/arch_review_s7.md + Sprint_7/changelog.md (запись «🏁 SPRINT 7 FINAL CLOSEOUT 2026-05-12») |
| **S8** | **Стабилизация (M4 Production-ready)** | **🏁 закрыт + W4 ✅ + W5 ✅ (2026-05-13, ARCH 8.R: PASS WITH NOTES)** | **W0+W1+W2+W3+8.R+W4+W5 за 2 дня (12-13.05).** Coverage 71% → **≥84.83% TOTAL** (gate `--cov-fail-under=80` в CI). Per-module: market_data/service 50→**83%**, strategy/service 51→**97%**, backtest/router 25→**87%**, dispatchers 0→100%, trading/service 51→88%, adapter 24→95%, backtest/engine 55→96%. Security: 3 high + auth rate tighten (60 → 5/min) закрыты, bandit/safety в CI. Admin role + Plotly Dash `/admin/metrics`. Event sync: EVENT_MAP=17 ↔ EVENT_TYPE_LABELS=17. Dashboard widgets: 4 виджета (Sparkline, Health WS, Balance с RUB/USD toggle, ActivePositions, responsive cols). Drawing editing + intraday coords + legacy backfill. Production-ready инфра: Docker compose + Dockerfile + nginx + launchd + Cloudflare Tunnel + deployment_guide.md v1.0. Документация: ФТ v2.5 (17 EVENT_TYPE_LABELS), ТЗ v1.5 + §8.10 Deployment Architecture, dev_plan v2.1, perf_baseline_w5. Stack Gotchas: 23 → **32**. Performance: `@timed_event` overhead 14 мкс, hot-path synthetic 1.4-2.5 мс (все цели ТЗ с запасом). **Финальные тесты после W5: 1547 backend / 0 failed @ ≥80% coverage, 578 vitest / 0 failed, 160 Playwright / 1 flaky / 3 skipped, 0 lint warnings (--max-warnings 0), 0 xfailed (event_delivery race починен).** ARCH 8.R: 0 блокеров. W4 закрыл 12/18 carry-over + 1 partial; W5 закрыл оставшиеся 7/7. Все 25 W3+W4 carry-over закрыты внутри S8. Sprint_8_Review — без накопления переносов, только финальная приёмка решений. | Sprint_8/arch_review_s8.md, Sprint_8/changelog.md, Sprint_8/sprint_state.md, Sprint_8_Review/backlog.md, Sprint_8/perf_baseline_w5.md |

**Легенда:** ⬜ не начат · 🔄 в процессе · ✅ завершён · ⚠️ завершён с замечаниями

## Что делать дальше

```
ТЕКУЩЕЕ ДЕЙСТВИЕ (2026-10-24, 11:20 МСК): **Б-0 часть 2 — тестовый стенд `scripts/staging.sh` сдан Autopilot'ом в ветке `feat/008-b0-release-contour` (`3d8c02a`, `578465d`, `5ed722b`, `5f35466`, `d79fa35` — блок Autopilot в `CLAUDE.md` кода); ветка запушена, PR #94 в `develop` открыт 24.10, мерж — по команде заказчика.** Живой прогон `reset v1.0.0` → `up` → `down` → повторный `reset` → `up`/`down` пройден, слепая приёмка повторила; основная сессия перепроверила: 47 тестов стенда passed, `bash -n` ok (shellcheck не установлен), стенд остановлен, рабочий терминал (pid 14950, :8000 200) и стенд наблюдений (:8111 200) не тронуты, `terminal.db.moved-2026-10-23` не менялся. Адрес стенда — `http://127.0.0.1:5384` (не `localhost`: общие cookie с рабочим терминалом), вход — `Develop/.claude/staging-data/login.json`, у backend стенда свой `SECRET_KEY` на каждый `up`, `up` отказывает при не-paper сделках в полёте. В корневом `CLAUDE.md` — +9 строк блока Autopilot (по слову заказчика). CI GitHub не запускается (квота Actions) — мерж по локальным гейтам. **A-01 «Хранилище баров» сдан Autopilot'ом (24.10, 20:00 МСК)** — ветка `feat/008-a01-bar-storage`, 13 коммитов от `76480cc` (последний `ec54a48`), запушена, PR #95 в `develop` открыт 24.10 (CI не стартует — биллинг Actions); 79 из 80 требований (Sharpe 30m — A-06, переключатель «внебиржевые часы» — Б-02). Основная сессия перепроверила: полный pytest 6475 passed / 1 skipped, бэкофф переподписки закрытых минут сбрасывается только по первой минуте (5 с → 5 мин), удалённые тесты — вместе с удалёнными `_find_gaps`/`_fetch_via_broker`/`_build_current_candle`, проверки перенесены. Известное: 14 тестов цены после F2 проверяют «цены нет» вместо «цена есть»; свежесть цены дневной сессии — в календарных сутках (понедельник). В рабочей БД сессий D/W/M нет. ФТ v4.8, ТЗ v4.0, гайд по деплою v1.3 правлены сборкой, не закоммичены. **Тестовый стенд 24.10 (20:28–20:45 МСК) — не принят:** архивы `history-data` не грузятся (httpx без корня Минцифры, 13/13 `CERTIFICATE_VERIFY_FAILED`), скрипт сверки без обёртки не запускается; остальное сошлось (миграции 4 с, агрегат = T-Invest, объём = ISS, дилерские свечи раздельно, рабочий терминал не задет). Повтор 21:14 на `71d5a5f` (исправление сессии A-01, локально, без push): TLS архива и скрипт сверки исправлены, догрузка без сбоев (11 мин 20 с), но **дефект 3** — архив запрашивается FIGI вместо uid инструмента (`instrumentId`), все архивы 404, догрузка поштучно ≈ 3,5 тыс. `GetCandles`. Третий заход 21:52 на `ccf0302` (архив по uid, локально): архивы скачиваются, догрузка 6 мин 10 с без сбоев, но **дефект 4 (блокирует)** — архив хранит историю «как была», `GetCandles` — пересчитанной к текущему состоянию, а ряд складывается из обоих: у T цены будней ≈3000 и суббот ≈300 до дробления 10:1 (≈15.04.2026), у SBER объём будней до 08.2025 ×0,1. Решение заказчика (24.10): хранить «как было», дробления из `corporate_actions`, лот на дату из сверки с ISS, при чтении по умолчанию с учётом дроблений; переключатель на графике — Б-02. Исправлено `11bd9f0` (локально); четвёртый заход 23:13: «как было» работает (T в БД ≈3200 до дробления, при чтении гладко, объём SBER = ISS), но **дефекты 5–6** — неправдоподобный лот на дату (LKOH 1419, GAZP 11) и дни без биржевых торгов из архива дилерскими минутами в основном ряду (T 15.04.2026 при чтении 31,98). Исправлено `9f43de4` (локально, без push; эталонные дни — в фикстурах тестов), ждёт повтора стенда. Дефекты 5–6 исправлены `9f43de4` (локально); пятый заход 25.10 00:22: данные верны (T 13–15.04 в дилерском ряду, без провала при чтении; лоты правдоподобные; SBER у смены лота = ISS), догрузка 7 мин 47 с; **дефект 7** — ISS относит торги выходного дня к понедельнику (сверка ложно метит понедельники, они же идут мимо архива). Исправлено `2b7c97a` (локально, без push): объём дня ISS — по календарным дням (сессия выходного дня ISS вычитается из итога); ждёт повтора стенда. Дефект 7 исправлен `2b7c97a` (локально, ветка на 5 коммитов впереди `origin`); **шестой заход 25.10 01:28 — все проверки выходного дня пройдены** (мимо архива 339 дней вместо 601, сверка 2992 ok / 1 mismatch, догрузка 6 мин 43 с, регрессии нет, рабочий терминал не задет). **26.10: живая свеча D/W/M — PASS** (повтор 12:15–12:25 МСК после формального FAIL задачи из-за точки наведения скрипта; дефект «свеча W/M сжимается на ~1,6 с при открытии канала» — в Б-02). **Б-0 влит в `develop`** (PR #94, `68ff442`); `develop` влит в ветку A-01 (`50805c1`), гейты, push и мерж #95; тег — позже, релиз пачкой доработок (решение заказчика 26.10). Стенд оставлен запущенным на `2b7c97a`. Отчёт — `s8r-evidence/008/A-01/stand_2026-10-24.md`; стенд оставлен запущенным на `ccf0302`. Ориентиры сборки для повтора: миграции ≤ 1,8 с на ревизию, кэш 420 950 → 269 строк, первая фоновая догрузка ≈ 1,1 тыс. запросов (3–7 мин), сверка `check_aggregation_vs_tinvest.py`. После мержа Б-0 — `deployment_guide.md` (раздел о стенде). **Б-01 «Новости» (25.10):** бриф `Планы на развитие/008_unified_plan/briefs/Б-01_news.md`, worktree `Develop/.claude/worktrees/008-b01` (ветка `feat/008-b01-news` от `develop` `76480cc`) — сборка сдана Autopilot'ом 25.10 (10 коммитов, `0fe5542`, не запушена; pytest 6256 passed / 1 skipped); идеи аналитиков T-Invest вынесены в отдельный блок Б-13 после A-02 (A8) и Б-01 (решение заказчика 25.10). **A-05 «Дефекты этапа 1» (25.10):** бриф `Планы на развитие/008_unified_plan/briefs/A-05_stage1_defects.md` (C4 лоты в бэктесте, B12 тихие потери разбора, D5 повтор доставки, E3 пометка ISS), worktree `Develop/.claude/worktrees/008-a05` (ветка `feat/008-a05-stage1-defects` от `develop` `76480cc`) — сборка сдана Autopilot'ом 25.10 (11 коммитов, `02a5317`, не запушена; R06 «отчёт разбора в ИИ-чат» отложен в свой блок B12). У A-01, Б-01 и A-05 одна родительская миграция `a7c1d9e2b4f8`: ветка, которая мержится позже, перевешивает `down_revision`. Проверка дилерских часов закрыта 25.10; решение заказчика 26.10 — рекомендация принята полностью, `addendum_dealer_hours.md` заполнен. **Следующая пара (26.10):** брифы A-03 «Часы торгов и стопы внутри бара» (`briefs/A-03_trading_hours_stops.md`) и Б-02 «Графики: панели и виды» (`briefs/Б-02_chart_panels.md`) готовы; worktree `008-a03` и `008-b02` — от `develop` после мержа A-01; поток дилерских свечей и канал `dealer:{ticker}:{tf}` — в A-03, Б-02 показывает. Релиз — пачкой доработок по решению заказчика 26.10; готовый блок мержится сразу; текст ФТ и ТЗ дефекта 14 (T+1) — сессия документации при сдаче блока. **A-01 влит в `develop`** (`917d9dc`); стенд на коммите мержа принят (догрузка 7 мин 47 с, ошибок 0), оставлен на `917d9dc`. **26.10 запущены Autopilot A-03** (сессия `a03-hours-stops`, worktree `008-a03`) **и Б-02** (`b02-chart-panels`, `008-b02`) — оба от `917d9dc`; следом по конвейеру — привести Б-01 и A-05 к `develop` и проверить на стенде. **03.11:** A-03 сдан 02.11 (`87b923a`, исправления по стенду `bb8799e`) и на тестовом стенде — синхронизация `TradingSchedules` подтверждена вживую, ночная проверка отложенного входа до 04.11 10:00 МСК; Б-02 сдан 26.10, PR #111 (CI 4 из 4 на `7461bb6`), повтор на стенде 04.11 с ~10:15 МСК; рабочий терминал работает с 30.10 (после перезагрузки машины 28.10 поднят `stand.sh start`). Решение заказчика 03.11: на тестовый стенд сессии входят сами по `login.json` (корневой `CLAUDE.md`). **03.11 запущен Autopilot A-02** «Старая история и дивиденды» (сессия `a02-history-dividends`, worktree `008-a02`, ветка `feat/008-a02-old-history-dividends` от `917d9dc`, бриф `briefs/A-02_old_history_dividends.md`). Вечером 03.11 A-02 сдан (`f13c01b`, `CLAUDE.md` — `7d8bc10`, не запушен) — в очереди на стенд после A-03 и Б-02; построенных и не влитых блоков пять (A-02, A-03, A-05, Б-01, Б-02), у остальных блоков «После» в `develop` ещё нет. **04.11:** A-03 и Б-02 прошли стенд; **A-03 влит в `develop`** (PR #112, `dd6d8fa`, голова Alembic `d92b7dd5c939`); **A-05 влит** (PR #113, `185b9be`, голова Alembic `cdb15f21e5ca`); Б-02, Б-01, A-02 подтягивают `develop` без push и стенда (ADR: Б-02 → 0024–0029, A-02 → 0030–0036), дальше стенд и мерж по очереди Б-02 → Б-01 → A-02 по слову заказчика; A-04 разблокирован. **05.11:** красный CI `develop` починен — PR #114 влит первым (`d26e5c5`); Б-02, Б-01, A-02 подтянули `develop` (гейты зелёные), Б-02 подтягивает ещё раз с #114. Брифы A-04 и Б-04 готовы (ждут ответов заказчика на 7 вопросов); worktree `008-a04` от `d26e5c5`; Б-04 — после мержа Б-02; A-06 — после A-04 (общие файлы торгового движка). A-04 — Autopilot запущен 05.11. **Б-02 влита в `develop`** (PR #111, `4c70407`, голова Alembic `0acf47e6607f`); Б-01 подтягивает `develop`, Б-04 к запуску готов (worktree `008-b04`); 05.11 — пауза по решению заказчика, затем снята: A-04 продолжает сборку (5 из 6), Б-01 на тестовом стенде (`a4e320c`), PR #115 (двойные дневки D без T-Invest, ошибка A-01) влит по слову заказчика (`45a67bd`), база Б-04 сдвинута на него; «внебиржевые часы» — разовые задачи 07–08.11, замечания — PR с Auto-fix. **Вечер 05.11:** сборка A-04 сдана (`28b8926`, не запушена; гейты: backend 7480, vitest 1783, E2E блока 14; слепая приёмка 19 из 20 — у CB нет отчёта «закрыто N из M» с причиной, вопрос заказчику; миграция `5613e921bcc1` пока поверх `cdb15f21e5ca`); Б-01 на стенде `a4e320c`: всё дневное PASS, итог — 06.11 ≈ 15:10 (суточный прирост архива, вечерние реакции); замечания стенда: ЦБ не отвечает через прокси окружения (лечится `NO_PROXY`, решение заказчика), в словаре нет «GloraX» → `GLRX`, фоновая догрузка A-01 раздула копию БД 114 → 487 МБ за 12 мин. Поздно вечером 05.11: A-04 доделан до стенда по решению заказчика «Доделать до стенда» (T07 `2e97c98` — отчёт CB «закрыто N из M» с причиной; повторная сдача `0535d2f`, приёмка 21 из 21); **Б-04 «Рисунки» — Autopilot запущен по слову заказчика и сдан** (`63a072f`, `e64ca49`; миграция `b6b5064c0be6` удаляет рисунки с годом < 2000; список стендовых проверок `staging-checks.md`, ≈ 2,5 ч); очередь стенда — «Да, Б-04 до A-04»: Б-01 → A-02 (выходные 07–08.11) → Б-04 (утро 09.11) → A-04 (с 09.11 днём, sandbox #3). **06.11:** итог стенда Б-01 на `a4e320c` — PASS WITH NOTES (за сутки 950 новостей без дублей, реакции 95 из 95 совпали с ISS; на выкатку — `www.cbr.ru` в `NO_PROXY`, архив ≈ 0,5 МБ в сутки, ширина 1024 px — мелочь блока); по слову заказчика «Да, влить Б-01» **Б-01 влита в `develop`** (PR #116, `3c65d27`, CI 4 из 4, голова Alembic `b01e7a5c3d92`). A-02 подтягивает `develop`, перевешивает миграцию `79f3c238dbb8` на `b01e7a5c3d92` и поднимает тестовый стенд на выходные — на нём 07.11 проверка «внебиржевых часов» Б-02 и 09.11 реакции Б-01 на торги выходного дня. **07–09.11:** стенд A-02 на `104b9e2`: ночная загрузка дивидендов T-Invest упиралась в лимит запросов (100–176 бумаг из 510, в списке TQBR были паи фондов) — по слову заказчика «Да, чинить сейчас» правка `088b9e6` (только акции TQBR — 261, пауза 0,8 с, ожидание и повтор при отказе по лимиту); `reset 088b9e6` 09.11 — 261 бумага за 5 мин без сбоев; **вердикт A-02 — PASS WITH NOTES**, PHOR — вариант (а). Б-02: проверка «внебиржевых часов» 07.11 — FAIL (дилерские свечи за правым краем), правка — PR #120 (Auto-fix, мерж по слову заказчика). Б-01: реакции на торги выходного дня — PASS WITH NOTES (ложная привязка AKRN, `NO_PROXY` для ЦБ — решения заказчика). По слову заказчика «Да, влить A-02» **A-02 влит в `develop`** (PR #121, `d4223c9`, CI 4 из 4, голова Alembic `79f3c238dbb8`; живой бэктест SBER D 2017–2019 без предупреждений). Документация A-02 — ФТ 4.13, ТЗ 4.5, гайд v1.8 (вставка черновика `drafts/A-02_docs_draft.md`). Дальше по очереди стенда: Б-04 подтягивает `develop`, перевешивает `b6b5064c0be6` на `79f3c238dbb8` и встаёт на стенд (≈ 2,5 ч), затем A-04 (часы торгов, ночь, sandbox #3). Бриф Б-07 ждёт ответов заказчика на 13 развилок. **09–10.11:** Б-04 — стенд PASS WITH NOTES, **влита** (PR #122, `0a5927d`, голова Alembic `b6b5064c0be6`); старые линии SBER не перерисовывать (решение заказчика, PR #123 `a6798da`, ADR 0054); правка Б-02 #120 влита (`9adbc34`), живая проверка — PASS WITH NOTES, главный случай (дилерские свечи справа) — суббота 14.11; лимит backend-job CI 40 → 60 мин (PR #124, `2d93cbe`). A-04 — стенд PASS WITH NOTES (без ордеров, sandbox #3 — 2 ордера, ночь на paper с выходом из списка в 07:00), **влит** (PR #125, `92eb2ee`, голова Alembic `5613e921bcc1`); не проверено — `/stopall` и CB вживую (после выкатки). Починка времени бэктеста — стенд PASS, **влита** (PR #126, `7a0e137`). Документация — ФТ 4.16, ТЗ 4.8, гайд v1.10 (Б-04, A-04, починка времени). Запущены Autopilot **Б-07** «ИИ-разметка и алерт новостей» (13 развилок решены заказчиком, разметка каждую минуту, лимит 200 алертов — в A-11; пункт 7 — выключатели раздела «Новости» в настройках) и **A-06** «Договор исполнения» (5 развилок; прогрев B5 перенесён из A-07; старые бэктесты — пометка и кнопка «Удалить все старые»). Тестовый стенд — на `2e9ea4b`. К выпуску `v1.1.0` ждут решений заказчика: AKRN в словаре новостей, `www.cbr.ru` в `NO_PROXY`, dependabot #117–119; в CI замечена гонка в teardown `test_aggregator_gap` (первый случай). **11–12.11:** решения заказчика к `v1.1.0` — `www.cbr.ru` в `NO_PROXY` (`~/.zshrc`, рабочий терминал подхватит при перезапуске на выкатке), AKRN — исключениями в доработке Б-07, dependabot #117–119 — одной веткой `chore/deps-v1.1.0` (PR #127, мерж после Б-07); стенд A-06 — sandbox #3 SBER 1m 1 лот и чтение данных через #2. Б-07 на стенде `5a49ea6` (сутки без ИИ) — PASS WITH NOTES; по слову заказчика **Б-07 влита в `develop`** (PR #128, `9b2dbc9`, CI 4 из 4, голова Alembic `b07a1e5c0d42`, ИИ-разметка по умолчанию выключена). Доработка `feat/008-b07-dict-hints` (замечания стенда 1–4, AKRN, фильтр слов «с начала слова», словарь в подсказке ИИ) — до `v1.1.0`. Дальше: мерж #127 → A-06 на стенд (перевешивает `8bddf72586cf` на `b07a1e5c0d42`) → 14.11 главный случай Б-02. **12–13.11:** зависимости v1.1.0 **влиты** (PR #127, `cdea400`, CI 4 из 4; #117–119 закрыты). С 12.11 ≈ 16:52 UTC GitHub Actions не запускается (оплата); решение заказчика 13.11 — до декабря мерж в `develop` по локальным гейтам (`delivery_blocks.md` §1 п. 9). Нестабильные тесты backend — сессия `backend-ci`, PR #129 (`fix/flaky-tests`, только тесты: БД-файл с `NullPool` вместо `:memory:` на `StaticPool`). По слову заказчика «Влить как есть (а)» **доработка Б-07 влита** (PR #130, `402e7e0`, первый мерж по локальным гейтам: pytest 8316 + 1 skip, 92,91 %; vitest 2495; E2E 289 + 1 skip; голова Alembic `b07d34cd8897`); ИИ-разметка выключена, модель и подсказка — после `v1.1.0`. Дальше: A-06 забирает `develop` (перевешивает `8bddf72586cf` на `b07d34cd8897`) → стенд A-06 (sandbox #3); #129 — свежий `develop` и гейты заново; 14.11 главный случай Б-02; документация доработки Б-07 (ФТ, ТЗ, гайд §7). **13–16.11:** нестабильные тесты влиты (PR #129, `b3ce7c4`, тесты на файловой БД `tests/file_db.py`). Б-02 — главный случай «внебиржевых часов» PASS 15.11 (после торгов выходного дня), сессия в архиве. **A-06** — свежий `develop` влит, PR #131 (голова `14d76e3`, локальные гейты зелёные: pytest 8626 + 1 skip, 93,06 %); тестовый стенд с 15.11: спред, денежный рынок, Sharpe, дивиденды, эталон B14 (побайтно, скрипт эталона переведён на таблицу периодов — `14d76e3`), журнал paper ✔; sandbox #3 16.11 — 8 ордеров по 1 лоту SBER, журнал сходится, сессия шла 24 мин вместо 15–20; вердикт — после вечерней проверки 16.11 23:57 МСК, мерж — по слову заказчика. После мержа #131 — отдельными ветками календарь терминала по таблице периодов и цена ручного выхода sandbox/real (находка 4), затем PR с записями `CLAUDE.md` кода (Б-07, `backend-ci`); ≈ 15 файлов тестов с фоном в общем `StaticPool` — после `v1.1.0`. Документация Б-07 — ФТ 4.17, ТЗ 4.9, гайд v1.11. **16.11 — брифы следующей пары готовы:** A-07 «Фаза 0: модуль условий и движок» (`briefs/A-07_phase0_engine.md`, ADR 0080–0089, 7 развилок решены: эталон B14 коммитит A-06 отдельным PR после #131, канон `ta` — TradingView, PyneCore — во временный venv) и Б-03 «Скринер: снимок и карта» (`briefs/Б-03_screener_snapshot.md`, ADR 0090–0099, 8 развилок — по рекомендации: макеты первым таском, своя таблица итогов ISS). Старт Б-03 — после мержа #131, A-07 — после мержа #131 и PR эталона; worktree `008-a07`/`008-b03` и ветки создаёт координатор по слову заказчика. Календарю терминала — ADR 0110 (0080 занят A-07). **16–17.11:** по слову заказчика «Да, Б-03 сейчас» Б-03 стартовал до мержа #131 — worktree `008-b03`, ветка `feat/008-b03-screener-snapshot` от `14d76e3` (голова PR #131), Autopilot `b03-screener`; макеты — скринер Б, карта А; живая проба T-Invest — заменена сверкой на стенде (R55/R56); ремонт по ревью `b8321fb`, идут финальные гейты. **A-06 — вердикт стенда PASS WITH NOTES** (17.11 00:05 МСК, `06a231f`): paper ↔ бэктест за 16.11 — 1211 из 1213 сделок совпали побайтно, расхождения — обрывы потока T-Invest и позиция, открытая на конец дня; копия стенда возвращена (лимит CB 50, paper 12–15 остановлены). Замечания вне блока: предупреждение «стоп ≤ проскальзывания», цена ручного выхода sandbox/real, исполнение после обрыва потока по дозагруженной минуте (A-07/поток), календарь. **A-06 влит в `develop`** 17.11 по слову заказчика (PR #131, `2927e39`, голова Alembic `8bddf72586cf`); сигнал разослан — PR эталона B14 (A-06), календарь (ADR 0110), цена ручного выхода (PR #139, без своего ADR — дополнения ADR 0072/0073), `CLAUDE.md` кода, каждая в своём worktree от `2927e39`; A-07 — после мержа эталона. Документация A-06 — ФТ 4.18 (§22 «Договор исполнения»), ТЗ 4.10, гайд v1.12. Б-03 сдан 16.11 23:18 МСК (`ee31ed9`, 88 из 90, R55/R56 — на стенде); 17.11 — PR #142 (с `develop` `ede13c3`), стенд PASS WITH NOTES 17.11 17:42 МСК; главное замечание — R24: бумаги без торгов (PIKK, MGNZ, GAZC/GAZS/GAZT) показаны «live» без пометки задержки, по решению заказчика отремонтировано (`c4cf969`: давняя цена брокера — по ISS с пометкой), ночной статус R55 пройден 18.11 01:30 МСК; ветка с `develop` `da73abf` (`2ce61d7`) запушена в #142 18.11 после гейтов CI-режима (pytest 8835 + 1 skip, 93 %; фронт 2665; MERGEABLE), стенд пересоздан на ней, **перепроверка 18.11 пройдена** (снимок 11:57 МСК: live 243, ISS 18; PIKK, MGNZ, GAZC/GAZS/GAZT, OMZZP — по ISS со значком задержки, KBSB торговалась — live; замечание R24 закрыто); **Б-03 влит в `develop` 18.11 в 12:55 МСК** (PR #142, `98d8f23`, голова Alembic `b03e5c71a9d4`), `develop` = `98d8f23`; документация Б-03 — ФТ 4.19 (§23 «Скринер и карта рынка»), ТЗ 4.11 (§3.31, §4.19, §5.18, §6.12), гайд v1.13 (врезка Б-03 в §7: ≈ 2 ч до колонок брокера, 5 поправок секторов после выкатки); 5 поправок секторов — после выкатки. PR #141 влит. Эталон B14 влит 17.11 в 12:00 МСК (PR #138, `90ac3a7`); очередь без стенда по слову заказчика — календарь влит 17.11 в 15:05 МСК (PR #140, `ede13c3`, ADR 0110; ФТ §1.7, ТЗ §5.9), цена ручного выхода sandbox/real влита 17.11 в 15:25 МСК (PR #139, `7ed702c`; ФТ §22.2, ТЗ §5.17), PR #141 (`CLAUDE.md` кода: `tests/file_db.py`, gotcha-96, Б-07, календарь, цена выхода) влит в 17:14 МСК, `develop` = `da73abf`; A-07: worktree `008-a07` (ветка на `da73abf`), **Autopilot запущен 18.11 в 11:31 МСК** по слову заказчика (сессия `a07-phase0-engine`, `semi strict`); **A-07 сдан 18.11** (`38d413a1`, `CLAUDE.md` кода — `b4fc3028`): спайк на эталоне B14 — 0 расхождений на 6 версиях, у 77 из 99 только правило B3; свой движок 68–513 тыс. баров/с, PyneCore в 5–9 раз медленнее и B3 — 1 из 12; ADR 0086 рекомендует свой движок — **решение заказчика 18.11: свой движок** (PyneCore — только эталон формул в тестах; развилка 3 и прогрев RSI/ATR — в A-08); PR #144 открыт по слову заказчика, голова `02ad8f94` (решение по движку записано в ADR 0086), мерж — по локальным гейтам на голове PR. **CI на GitHub — редко (решение заказчика 18.11):** бесплатный лимит Actions (2000 мин в месяц) исчерпан до 1 декабря, за месяц до 12.11 ушло ≈ 3000 мин; CI — один прогон на `develop` перед тегом выпуска или по слову заказчика, мерж — по локальным гейтам (`delivery_blocks.md` §1 п. 9), сессии CI сами не запускают; **CI и Playwright — только ручной запуск** (`workflow_dispatch`): PR #145 влит 18.11 в 17:37 МСК по слову заказчика (`58ff49bc`); **A-07 влит 18.11 в 21:32 МСК** по слову заказчика «мерж» (PR #144, `953465fb`, локальные гейты на `02ad8f94`, `safety` не выполнен — таймаут TLS), `develop` = `953465fb`; **план выкатки `v1.1.0`** — `008_unified_plan/release_v1.1.0.md` (19.11; решения Р1–Р4 приняты 29.11 «по рекомендациям»); **29.11 — блокер выпуска: ISS на корне Минцифры с 23.11** (httpx отвергает, ISS не отвечает и рабочему `v1.0.0`), починка — сессия `fix-iss-ca` (запущена 29.11); стенд был на `953465fb`; **Р3 — PR #148 влит 30.11** по слову заказчика «Да, влить #148» (`d8d4e1c0`, только документация кода), `develop` = `d8d4e1c0`; ветка починки ISS `fix/iss-russian-trusted-root` (`f74babf6`, 4 коммита, pytest 9421 passed) — **PR #151 влит 30.11** по слову заказчика «Да, влить #151» (`a9269d90`); **кандидат `v1.1.0` = `develop` `a9269d90`**, тестовый стенд на нём с 08:08 CET 30.11; **этап А принят 30.11** (фон 2 ч 05 мин без ошибок ISS, осмотр целиком — работает; журнал исполнений paper — после первой сделки или в E2E); **этап Б 30.11**: полный E2E — 322 passed / 1 skipped / 0 failed (свои порты 5484/8411); `safety` без прокси — 55 уязвимостей в 9 пакетах (`pillow`, `starlette`, `weasyprint` и др., те же — в рабочем `v1.0.0`; CI-job их не видит); **тег `v1.1.0` поставлен и отправлен 30.11** (`a9269d90`, по слову «Да, ставить тег»; уязвимости — сессия «Зависимости: закрыть 55 уязвимостей safety» → `v1.1.1`); **PR #152 влит 30.11** — `develop` `426b7db1`: 8 пакетов backend обновлены, `safety` 0 уязвимостей (2 исключения: `protobuf`, `apscheduler` до 31.03.2027), CI `security-scan` по lock-файлам, pytest 9424, E2E 322 passed; это кандидат `v1.1.1` (нужен этап А на стенде, затем тег по команде); дальше этап В — выкатка `v1.1.0` (заказчик 30.11: «Нет, выкатим v1.1.0», `v1.1.1` — следующим выпуском); **01.12 «Да, сегодня» — выкатка назначена на 18:52 МСК**, подготовка сделана, в план добавлен шаг миграций §5 п. 5а; **`v1.1.0` выкачен на рабочий терминал 01.12 в 18:52–18:53 МСК** (простой ≈ 45 с, 16 миграций, снимок `terminal.db.bak-2026-12-01-pre-v1.1.0`; шаги 7 и 9 сделаны — счёт #2 отмечен, 5 поправок секторов, SBER без старых линий); **выкатка принята 01.12, 21:27 МСК** — фон закончен в 20:44 МСК (`history_backfill_done` 1 ч 47 мин, скринер `broker=synced`, `ready=True`, 106 ликвидных), `error` 0, шаг 10 пройден (свечи 1m/D, новости 7 / словарь 228 / ИИ выкл., рисунков 0, стопов 0, бэктесты помечены 65/65, поправок 9), БД 1,54 ГиБ, свободно 50 ГиБ; GAZP и LKOH получат T-Invest-часть ночью (счёт отмечен через 24 мин после старта); отчёт `s8r-evidence/008/v1.1.0/rollout_report_2026-12-01.md`; **первая ночь 02.12 пройдена** — все ночные задания без ошибок, GAZP и LKOH догружены, дивиденды 261/261, ночная копия 2,05 ГиБ за 18 с с `integrity_check`; **`v1.1.1` этап А принят 02.12** (стенд на `426b7db1`, вход, WebSocket, PDF WeasyPrint 70, ISS по TLS, бэктест, paper — без ошибок; отчёт `s8r-evidence/008/v1.1.1/stand_report_2026-12-02.md`), **тег `v1.1.1` поставлен 02.12** (`426b7db1`, объект `8724bc0c`, на origin); **`v1.1.1` выкачен на рабочий терминал 02.12, 18:52 МСК и принят** (слово заказчика «Сегодня вечером»; простой ≈ 44 с, миграций 0, снимок `terminal.db.bak-2026-12-02-pre-v1.1.1` 2,05 ГиБ, новые пакеты в работе, фон 67 с, `error` 0; отчёт `s8r-evidence/008/v1.1.1/rollout_report_2026-12-02.md`; PDF на рабочем терминале проверен 03.12 — кодом и через интерфейс после входа заказчика); дальше — правка «Rollback» в гайде, живые проверки; **бриф A-08 готов 01.12** (`briefs/A-08_phase1_backtest.md`), **развилки A-08 решены 03.12 — все семь по рекомендациям** (**A-08 собран и сдан 03.12** — коммит `fa83128e` в `feat/008-a08-phase1-backtest`, не влит. 3 вопроса решены 04.12 «Да, по рекомендациям»: docstring `contract.py` — только две строки; непереводимые версии не сохранять, 422; прогрев ×12. Правка внесена и проверена: сверка та же, 807 + 1256 тестов. Полный pytest — 9954 passed. В индексе ветки, не закоммичена. Предложение для `CLAUDE.md` за заказчиком); снимок `pre-v1.1.0` удалён 03.12 (в Корзину); запуск — `gh workflow run CI --ref develop`.

ПРЕДЫДУЩЕЕ ДЕЙСТВИЕ (2026-10-23, 20:35 МСК): **развитие по плану 008 (`Планы на развитие/008_unified_plan/`, блоки и конвейер — `delivery_blocks.md`); блок Б-0 «Контур выпусков»: рабочий терминал переехал в `~/MoexTerminal`.** Код — `~/MoexTerminal/app` на теге `v1.0.0` (`76480cc`, тег пока только локальный), данные — `~/MoexTerminal/data` (БД скопирована backup API, снимок `backups/terminal.db.bak-2026-10-23-pre-move`), управление — `~/MoexTerminal/data/stand.sh`. Переключение 20:30–20:31 МСК, простой ≈ 70 с; сессия LKOH восстановилась (`restored=1`, `mismatched=0`). Старая БД в `Develop/` — `terminal.db.moved-2026-10-23` (для отката). Дальше в Б-0 — `scripts/staging.sh` (тестовый стенд :8211/:5384); блок A-01 — бриф и worktree `008-a01` готовы, запуск Autopilot — командой заказчика. Фиксы S8R — тем же конвейером; задачи 572 (24–25.10) и `s8r-obs-daily` — на стенде наблюдений, переезд их не касается.

ПРЕДЫДУЩЕЕ ДЕЙСТВИЕ (2026-10-20, 11:05 МСК): **план на остаток чеклиста утверждён заказчиком — 688 принят по тестам, 139/456 перенесены в проверки после деплоя (как 443), 572 — отложенные задачи `s8r-572-sat` (Сб 24.10 19:10 МСК) и `s8r-572-sun` (Вс 25.10 09:30 МСК) на стенде-копии; чеклист 364 [x] / 6 [~] / 0 [ ]**. 687/689 — после отсечки LKOH 09.12 (`s8r-obs-daily`). `develop` `76480cc`; рабочий стенд на нём (фоновый процесс); копия — backend на `s8r-scen` (`obsstand.sh` теперь поднимает его по умолчанию), стенд наблюдений до 10.12. Детали — fixes_progress.md.

ПРЕДЫДУЩЕЕ ДЕЙСТВИЕ (2026-10-20, 10:55 МСК): **заход на стенде-копии завершён — 381 (утро), 382 и 493 (день) пройдены вживую, 417 и 573 приняты по тестам, 443 — в проверки после деплоя; чеклист 363 [x] / 7 [~] / 0 [ ]; на sandbox #3 только рубли**. Остаток: 572 (выходные 24–25.10), 687–689 (после 09.12), 139/443/456 (прод). `develop` `76480cc`; рабочий стенд на нём (фоновый процесс); копия — backend на `s8r-scen` (`76480cc`), стенд наблюдений до 10.12. Детали — fixes_progress.md.

ПРЕДЫДУЩЕЕ ДЕЙСТВИЕ (2026-10-20, 10:20 МСК): **сценарий 381 пройден вживую на стенде-копии (утренняя сессия: уровень пробит 157 раз, сделка открыта, P&L нет; в 10:02 позиция закрыта, на sandbox #3 только рубли); чеклист 360 [x] / 10 [~] / 0 [ ]**. Днём — 382 и 493 на копии через `faultproxy.py`, решение по 417. `develop` `76480cc`, рабочий стенд на нём. Детали — fixes_progress.md.

ПРЕДЫДУЩЕЕ ДЕЙСТВИЕ (2026-10-19, 22:44 МСК): **готов утренний заход 20.10 на стенде-копии — сценарий 381: sandbox #23 SBER держит 1 лот на ночь (ордер `6c630554…`), отложенные задачи 06:50 / 09:45 / 10:02 МСК (`scen381.py`); днём 382/493 (и решение по 417); 573 → [x], 443 → после деплоя; чеклист 359 [x] / 11 [~] / 0 [ ]**. `develop` `76480cc`, рабочий стенд на нём (фоновый процесс). Детали — fixes_progress.md.

ПРЕДЫДУЩЕЕ ДЕЙСТВИЕ (2026-10-19, 22:27 МСК): **S8R-FIX-140/141/142 закрыты — PR #92 и #93 смержены, `develop` `76480cc`; рабочий стенд на `76480cc` (фоновый процесс вне сессии Claude, Node 24), сессия #2 LKOH работает; открытых PR и карточек кода нет; чеклист 358 [x] / 12 [~] / 0 [ ]**. Остаток `[~]` — по окнам рынка и прод-условиям (fixes_progress.md). Детали — fixes_progress.md.

ПРЕДЫДУЩЕЕ ДЕЙСТВИЕ (2026-10-19, 22:24 МСК): **PR #92 (S8R-FIX-140/141, зависания pytest) смержен → `develop` `edb933d`, рабочий стенд подтянут (фоновый процесс, `--reload`), сессия #2 работает; S8R-FIX-142 (отмена вызывающего в `stop()`, пауза под защитой) — PR #93 открыт, гейты зелёные (6117 passed), мерж по команде заказчика**. Чеклист 358 [x] / 12 [~] / 0 [ ]. Docs не закоммичены — коммит вместе с итогом мержа 142. Детали — fixes_progress.md.

ПРЕДЫДУЩЕЕ ДЕЙСТВИЕ (2026-10-19, 20:10 МСК): **рабочий стенд = `develop` `c55bbbf` на Node 24, AI-чат через OpenRouter (openai 3.31) проверен заказчиком вживую (Claude/#81 — провайдер не используется, проверка на моках — принятый риск, решение заказчика); зависания полного pytest исправлены — S8R-FIX-140/141 в ветке `s8r/fix-140-141-test-hangs` (не запушена), S8R-FIX-142 в worktree (не закоммичен)**. Чеклист 358 [x] / 12 [~] / 0 [ ]. Дальше — push/PR/мерж по командам заказчика. Детали — fixes_progress.md.

ПРЕДЫДУЩЕЕ ДЕЙСТВИЕ (2026-10-19, 19:40 МСК): **рабочий стенд обновлён до `develop` `c55bbbf` (S8R-FIX-139 + сводный бамп зависимостей PR #91) и перезапущен на Node 24** — снимок `terminal.db.bak-2026-10-19-pre-c55bbbf`, venv из lock (TA-Lib и distro удалены), `pnpm install`; сессия #2 LKOH paper восстановлена, health 200, журнал без ошибок. Чеклист 358 [x] / 12 [~] / 0 [ ]. Ждут: живая проверка ключа Claude заказчиком (#81); правка зависаний async-тестов (worktree `s8r-hang`) — ревью и коммит по команде. Детали — fixes_progress.md.

ПРЕДЫДУЩЕЕ ДЕЙСТВИЕ (2026-10-19, 17:20 МСК): **сводный бамп зависимостей смержен — PR #91 → `develop` `c55bbbf` (Dependabot #77–#89 + правки, TA-Lib удалён); машина разработки на Node 24; ТЗ 3.9**. Чеклист 358 [x] / 12 [~] / 0 [ ]. Вечером — обновление рабочего стенда `d48c6f3` → `c55bbbf` с переустановкой venv, `pnpm install` и перезапуском на Node 24, затем живая проверка ключа Claude (#81) заказчиком, коммит docs и свод `main`. Детали — fixes_progress.md.

ПРЕДЫДУЩЕЕ ДЕЙСТВИЕ (2026-10-19, 16:20 МСК): **Dependabot PR #77–#89 разобраны отдельной сессией — 6 мержить как есть, 6 после правки, #86 после перехода на Node 24; сводное состояние зелёное (pytest 6093, E2E = эталон); ничего не смержено**. Ждут решения заказчика по способу мержа, Node 24 и #81/#84. Рабочий стенд `d48c6f3` → `479a429` вечером (19:06 МСК, без зависимостей), затем коммит docs и свод `main`. Детали — backlog «Цикл 2026-10-19 (день)», fixes_progress.md.

ПРЕДЫДУЩЕЕ ДЕЙСТВИЕ (2026-10-19, 12:20 МСК): **PR #90 смержен по команде заказчика → `develop` `479a429`, S8R-FIX-139 ✅; чеклист 358 [x] / 12 [~] / 0 [ ]**. Рабочий стенд `d48c6f3` → обновить до `479a429` вечером (напоминание 19:06 МСК; миграций и зависимостей в диапазоне нет), затем коммит docs и свод `main`. Отработавшие задачи `s8r-weekend-*` удалены, `s8r-obs-daily` работает. Dependabot PR #77–#89 — разбор в отдельной сессии (решение заказчика). Детали — fixes_progress.md.

ПРЕДЫДУЩЕЕ ДЕЙСТВИЕ (2026-10-19, 11:40 МСК): **ордерные сценарии M1–M9 выполнены (чеклист 357 [x] / 13 [~] / 0 [ ]); S8R-FIX-139 исправлен по варианту «а» — PR #90, проверено вживую на копии; мерж — по команде заказчика**. Docs сценариев закоммичены (`265eb92`, `main` `a2bd60b`), правки по FIX-139 (ТЗ 3.8, учёт) — ещё нет. Рабочий стенд `d48c6f3` → обновить вечером (напоминание 19:05 МСК). Dependabot открыл PR #77–#89 (зависимости фронта) — разбор отдельно. Отложенные задачи снова запускаются (`s8r-obs-daily` 19.10 ✅). Детали — fixes_progress.md.

ПРЕДЫДУЩЕЕ ДЕЙСТВИЕ (2026-10-19, 11:15 МСК): **ордерные сценарии M1–M9 на стенде-копии выполнены — 15 пунктов `[x]`, чеклист 357 [x] / 13 [~] / 0 [ ]; находка S8R-FIX-139 (сверка не видит купленную вручную бумагу сессии) ждёт решения**. На sandbox #3 только рубли. Ошибка исполнителя: повторный вход после «Закрыть все» — лишний sandbox-ордер и 4 письма вместо одного. Рабочий стенд `d48c6f3` → обновить до `develop` `70848d8` вечером (решение заказчика). Детали — fixes_progress.md «Следующий шаг».

ПРЕДЫДУЩЕЕ ДЕЙСТВИЕ (2026-10-19, 10:10 МСК): **субботняя позиция SBER #14 закрыта в понедельник (sell 1 лот `093b1a6e…`, 10:04 МСК по 287,30, чистый P&L −0,54 ₽, сессия остановлена) — отложенная задача Сб 17:40 не запустилась (доступ организации к Claude Code отключён; так же — ежедневные наблюдения); S8R-FIX-050 ✅; чеклист 343 [x] / 27 [~] / 0 [ ]**. `develop` `70848d8`, рабочий стенд `d48c6f3`. Дальше — ордерные сценарии M1–M9 на стенде-копии. Детали — fixes_progress.md «Следующий шаг».

ПРЕДЫДУЩЕЕ ДЕЙСТВИЕ (2026-10-17, 14:20 МСК): **PR #76 смержен — FIX-137/138 ✅, `develop` `70848d8` (после стенда — PR #74–#76); открытых PR и карточек кода нет; чеклист 343 [x] / 27 [~] / 0 [ ]**. Рабочий стенд `d48c6f3` — обновление по команде заказчика. Сегодня: 17:40 по Mac — закрытие sandbox SBER #14, 18:07 — «Выходной» (стр. 572), 18:13 — контрольный прогон FIX-050, затем коммит docs и свод `main`. Пн 19.10 с 10:00 МСК — ордерные сценарии на копии + письмо `all_positions_closed` (стр. 77). Детали — fixes_progress.md «Следующий шаг».

ПРЕДЫДУЩЕЕ ДЕЙСТВИЕ (2026-10-17, 13:50 МСК): **PR #75 смержен (`develop` `7d9bbbe`, FIX-135/136 ✅); FIX-137/138 (вариант «а») — PR #76, проверено вживую на копии; ФТ 4.7 / ТЗ 3.7; UI-чеклист — раздел S8.62, итог 341 [x] / 29 [~] / 0 [ ]**. Мерж PR #76 — по команде заказчика. Сегодня: 17:40 по Mac — закрытие sandbox SBER #14, 18:07 — «Выходной» (стр. 572), 18:13 — контрольный прогон FIX-050, затем коммит docs и свод `main`. Пн 19.10 с 10:00 МСК — ордерные сценарии на копии + письмо `all_positions_closed` (стр. 77). Детали — fixes_progress.md «Следующий шаг».

ПРЕДЫДУЩЕЕ ДЕЙСТВИЕ (2026-10-17, 13:10 МСК): **решения заказчика по остаткам исполнены: PR #74 смержен (`develop` `875597e`, FIX-134 ✅), FIX-011 и FIX-017 закрыты, обрыв связи вызван на стенде-копии (стр. 574 и 434 `[x]`), стр. 250 и 344 `[x]`; чеклист 339 [x] / 27 [~] / 0 [ ]**. Косметика S8R-FIX-135/136 — ветка `s8r/fix-135-136-ui-format` (PR после гейтов, мерж по команде); новые находки S8R-FIX-137/138 ждут решения. Сегодня: 17:40 по Mac — закрытие sandbox SBER #14, 18:07 — «Выходной» (стр. 572), вечером — контрольный прогон FIX-050, коммит docs и свод `main`. Пн 19.10 с 10:00 МСК — ордерные сценарии на копии + письмо `all_positions_closed` (стр. 77). Детали — fixes_progress.md «Следующий шаг».

ПРЕДЫДУЩЕЕ ДЕЙСТВИЕ (2026-10-17, 12:00 МСК): **субботнее окно — sandbox SBER #14 вошёл в 11:52 МСК (ордер ушёл, `weekend_flag=True`), закрытие по задаче в 18:40 МСК; S8.42 п.2 `[x]`, чеклист 335 [x] / 31 [~] / 0 [ ]**. FIX-134 — PR #74 (мерж по команде); docs `48e757d`, `main` `a179e11`. Пн 19.10 с 10:00 МСК — ордерные сценарии на стенде-копии. Детали — fixes_progress.md «Следующий шаг».

ПРЕДЫДУЩЕЕ ДЕЙСТВИЕ (2026-10-16, 20:30): **перепроверка «после мержа» — 14 пунктов `[x]`, чеклист 334 [x] / 32 [~] / 0 [ ]**; docs `main` сведён (`33f2ef4`), docs PR #1 закрыт без мержа. Новая находка **S8R-FIX-134** (тест падает в окружении CI, `develop` красный «в тени» из-за квоты Actions) — исправление — PR #74 (`s8r/fix-134-sandbox-test-debug`), мерж по команде заказчика. **Стенд наблюдений** (копия БД, :8111/:5284, `s8r-evidence/obs/`) — не гасить до 10.12: paper-шорт LKOH #13 до отсечки 09.12; отложенные задачи `s8r-weekend-*` (Сб 17.10, sandbox SBER на субботнее окно) и `s8r-obs-daily`. **Пн 19.10 с 10:00 МСК** — ордерные сценарии на копии (план — fixes_progress.md). Деплой не делать (решение заказчика). Рабочий стенд = develop `d48c6f3`.

ПРЕДЫДУЩЕЕ ДЕЙСТВИЕ (2026-10-16, 17:30): **репо документации переименован `SergoPipo/test` → `SergoPipo/moex-terminal-docs`** (решение заказчика; `origin` обновлён, корневой `CLAUDE.md` и память — новое имя; старые URL GitHub перенаправляет). Рабочий стенд = develop `d48c6f3`. Открытых карточек кода нет. Ждёт: CI GitHub (квота Actions). Детали — fixes_progress.md «Следующий шаг».

ПРЕДЫДУЩЕЕ ДЕЙСТВИЕ (2026-10-16, 17:18): **PR #73 смержен → develop `d48c6f3`, рабочий стенд подтянут** (`git pull`, изменился только `Develop/CLAUDE.md` — путь к venv; backend не перезапускался, детект ≈23:01 по Mac). Старый venv, локальную и удалённую ветку `s8r/rename-paths` заказчик удалил. Открытых карточек кода нет. Ждёт: CI GitHub (квота Actions). Детали — fixes_progress.md «Следующий шаг».

ПРЕДЫДУЩЕЕ ДЕЙСТВИЕ (2026-10-16, 17:15): **каталог переименован `Test` → `Moex-Terminal`, окружение восстановлено, рабочий стенд = develop `4028d83` поднят в 17:01** (журнал чистый, сессия #2 LKOH paper восстановлена, health 200, 5173 200, ngrok жив; следующий детект корп. действий ≈23:01 по Mac). Память Claude перенесена в новый ключ, `~/.claude/settings.json` — новые пути, venv backend пересоздан (старый — `.venv.old-Test`, удалит заказчик), `pnpm install`. Пути в файлах: код — `Develop/CLAUDE.md` (ветка `s8r/rename-paths`, коммит `6ee41c7` → PR #73 в develop, мерж по команде заказчика), docs — скрипты запуска и гайды. Smoke-гейт: pytest 6079 / 1 skipped, ruff/mypy/bandit 0, typecheck 0, vitest 1482. ФТ 4.6 / ТЗ 3.6, чеклист 320 [x] / 46 [~] / 0 [ ]. Открытых карточек кода нет. Ждёт: CI GitHub (квота Actions). Детали — fixes_progress.md «Следующий шаг».

ПРЕДЫДУЩЕЕ ДЕЙСТВИЕ (2026-10-15, 22:30): **рабочий стенд = develop `4028d83`** (S8R-FIX-129…133, 130), перезапуск 22:24 чистый. **S8.60 пройден вживую**: детект 22:23 провёл SBER 37,64 ₽ (реестр 20.07.2026) — остановленная paper #1 +376,40 ₽, уведомления владельцам позиций (пользователи 1 и 4). ФТ 4.6 / ТЗ 3.6, чеклист 320 [x] / 46 [~] / 0 [ ]. Открытых карточек кода нет. Ждут: переименование каталога `Test` → `Moex-Terminal`; CI GitHub (квота Actions). Детали — fixes_progress.md «Следующий шаг».

ПРЕДЫДУЩЕЕ ДЕЙСТВИЕ (2026-10-15, вечер, поздно): **S8R-FIX-131/132/133 смержены — develop `4028d83`** (PR #71, #70, #72 по командам заказчика, локальные гейты; объединённое 131+132 — pytest 6078, 133 — 6079): дивиденд и купон шорта со знаком минус и приписка «по короткой позиции сумма спишется», уведомление о сплите владельцу открытой позиции остановленной сессии. ФТ 4.6 / ТЗ 3.6, чеклист 319 [x] / 47 [~] / 0 [ ]. Стенд — `833ac34` (S8R-FIX-129): **после детекта ≈22:23 сверить S8.60 (SBER 20.07.2026 → paper #1) и обновить стенд до `4028d83`** (команда заказчика). Ждут также: переименование каталога `Test` → `Moex-Terminal`; CI GitHub (квота Actions). Детали — fixes_progress.md «Следующий шаг».

ПРЕДЫДУЩЕЕ ДЕЙСТВИЕ (2026-10-15, вечер): **S8R-FIX-129 — дивиденды по позициям остановленных сессий — PR #69 смержен, develop `833ac34`, рабочий стенд обновлён** (снимок `terminal.db.bak-2026-10-15-pre-833ac34`, перезапуск чистый). Детект берёт тикеры живых и остановленных сессий со сделками (верхний регистр, граница — год), уведомление о выплате получает и владелец начисленной позиции; 13 тестов, 9 мутаций, ревью — 3 находки исправлены. ФТ 4.4 / ТЗ 3.4, чеклист 319 [x] / 44 [~] / 0 [ ]. Ждут: детект ≈22:23 по Mac (S8.60 — SBER 20.07.2026 → paper #1); решения заказчика по находкам ревью 129 (уведомление о сплите владельцу остановленной сессии; положительный дивиденд короткой позиции); переименование каталога `Test` → `Moex-Terminal`; CI GitHub (квота Actions). Детали — fixes_progress.md «Следующий шаг».

ПРЕДЫДУЩЕЕ ДЕЙСТВИЕ (2026-10-15, день): **S8R-FIX-130 (AI-провайдер за прокси/VPN) — PR #68 смержен, develop `8f5ce74`, рабочий стенд обновлён до `8f5ce74`** (после детекта дивидендов; снимок БД `terminal.db.bak-2026-10-15-pre-8f5ce74`, перезапуск чистый, сессия #2 восстановлена). OpenRouter за правилом Proxifier проходит проверку адреса — **Qwen проверен заказчиком: «Ключ валиден»** (заглушки прокси/VPN — только для известных AI-провайдеров и только по https). **Детект дивидендов S8.58 пройден** (15:30): LKOH 278 ₽ проведён — paper #2 +278 ₽, LKOH 535 ₽ ждёт реестра, два уведомления с обеими датами; SBER не детектирован — paper #1 остановлена (предложение S8R-FIX-129, решение заказчика). ФТ 4.3 / ТЗ 3.3, чеклист 319 [x] / 43 [~] / 0 [ ]. Ждут: решение по 129, переименование каталога `Test` → `Moex-Terminal` (план в fixes_progress), CI GitHub (квота Actions). Детали — fixes_progress.md «Следующий шаг».

ПРЕДЫДУЩЕЕ ДЕЙСТВИЕ (2026-10-15, утро): **S8R-FIX-122 (дивиденды из T-Invest + отсечка T+1) и S8R-FIX-127 (отмена обычного бэктеста, общий лимит) смержены — develop `834a05b`** (PR #65/#66 по локальным гейтам; объединённое состояние: pytest 6038, vitest 1478). **Рабочий стенд обновлён до `834a05b`** (снимок БД `terminal.db.bak-2026-10-15-pre-834a05b`, перезапуск чистый, сессия #2 восстановлена). Живая проверка 127 пройдена (отмена обычного бэктеста, общий лимит) — чеклист 317 [x] / 43 [~] / 0 [ ]. Лимит 3 оставлен (решение заказчика). **S8R-FIX-128** (лимит фонового запуска — только сервер, значки статусов в таблице стратегии) — PR #67 смержен, **develop `b10c562`**, рабочий стенд обновлён. Ждут: первый детект дивидендов (~15:30, пункт S8.58); CI GitHub стоит (квота Actions). ФТ 4.2 / ТЗ 3.2. Детали — fixes_progress.md «Следующий шаг».

ПРЕДЫДУЩЕЕ ДЕЙСТВИЕ (2026-10-14, ночь): **S8R-FIX-122 и S8R-FIX-127 готовы, ждут коммита по команде заказчика.** `s8r/fix-122-dividends-tinvest` — дивиденды из T-Invest `GetDividends` + отсечка T+1 (решения заказчика), ревью исправлено, pytest 6011. `s8r/fix-127-backtest-jobs` — обычный бэктест через `BacktestJobManager` (отмена, общий лимит), три раунда ревью исправлены, pytest 5998, vitest 1478. ФТ 4.2 / ТЗ 3.2, чеклист 315 [x] / 45 [~] / 0 [ ]. Develop `1454c16`, рабочий стенд — `e527a05`; CI GitHub стоит (квота Actions). Детали — fixes_progress.md «Следующий шаг».

ПРЕДЫДУЩЕЕ ДЕЙСТВИЕ (2026-10-14, поздний вечер): **PR #63/#64 смержены — develop `1454c16`** (гейт объединённого состояния зелёный: pytest 5971, vitest 1459). В работе по решениям заказчика: S8R-FIX-127 (обычный бэктест через BacktestJobManager) и дивиденды через `GetDividends` T-Invest — две ветки от `1454c16`. CI GitHub стоит: исчерпана квота Actions (~2 600 из 2 000 мин) — решение в Billing у заказчика. Рабочий стенд — ещё `e527a05`.

ПРЕДЫДУЩЕЕ ДЕЙСТВИЕ (2026-10-14, вечер): **цикл закоммичен и запушен — PR #63 (`s8r/fix-checklist-run`, `caf448f` + `d2d81b8`) и PR #64 (`s8r/fix-093-grpc-resolver-import`, `9a1e7c6`) ждут мержа по локальным гейтам (CI GitHub снова не стартует — биллинг).** Решения заказчика 2026-10-14 исполнены (Dependabot-пауза не нужна, причина входа/выхода — не в этой версии, автоповтор при лимите T-Invest, мелочи, инструкция ротации ключа); ждут решения: дивиденды, S8R-FIX-127, мерж. Детали — fixes_progress.md «Следующий шаг».

ПРЕДЫДУЩЕЕ ДЕЙСТВИЕ (2026-10-14): **цикл «обновление стенда + сплошная проверка UI-чеклиста S8.1–S8.58 + исправления + ордерный сценарий на sandbox #3» — сценарий и проверка завершены, код готов к коммиту по команде.** Сплошная проверка (5 QA + перепроверка qa6 15/15 PASS) и живой сценарий перенесены в обе копии `ui_checklist_s8.md` (**315 [x] / 42 [~] / 1 [ ]** из 358; [ ] — S8.12 п.4, ждёт решения). Ордерный сценарий на sandbox #3 (рабочий стенд, `DEV_MODE=false`): A1/A2/A4/A5/A9, `/balance` с заблокированной заявкой и после отмены, `/status`, `/positions`, тестовое сообщение, 3-НДФЛ 2026, закрытие из карточки с маркером на графике, «Закрыть все» → Telegram, «Запустить заново»; вскрыл S8R-FIX-124 (high), 125, 126. Итог счёта #3 — только рубли, открытых сделок 0; брокеру в этой сессии ушли отмена лимитной SBER и два sell по 1 лоту (закрытие #56/#57). Стенд возвращён к штатному запуску (`GRPC_DNS_RESOLVER=native bash scripts/start.sh`, DEV_MODE из `.env`, вкладка c11), сессия #2 восстановлена. Код: ветка `s8r/fix-checklist-run` (worktree `wt-s8r-fix`, S8R-FIX-094…126 + три раунда ревью) — финальный гейт pytest **5950 passed / 1 skipped**, ruff/mypy/bandit 0, typecheck/build/lint 0, vitest **1450**, Playwright (Vite ветки :5299) 174 passed / 2 failed: `auth.spec` 401-race (падает и на develop в локальной обвязке) и `s7r-chart-drawings-fix` — запуск без `CI=1` (ошибка исполнителя): тест «нужен реальный backend» сходил на :8000 рабочего стенда, одна неудачная попытка входа несуществующего `e2e_auth`, ничего не изменено; с `CI=1` тест пропускается; `s8r/fix-093-grpc-resolver-import` (`wt-s8r-react`) — pytest 5868, `s8r/dependabot-pause` (`wt-s8r-ops`) — 5864, ruff/mypy/bandit 0 (в обоих единственное падение — `test_backup_cli` при занятом :8000, изоляция исправлена в ветке фиксов). Ничего не закоммичено. Ход — backlog.md (раздел цикла), fixes_progress.md «Следующий шаг».

ПРЕДЫДУЩЕЕ ДЕЙСТВИЕ (2026-10-13, вечер): **цикл «обновление стенда + сплошная проверка UI-чеклиста S8.1–S8.58» идёт.** Стенд заказчика обновлён до `develop` `e527a05` (снимок БД `terminal.db.bak-2026-10-13-pre-e527a05`, миграция `a7c1d9e2b4f8`), запущен `GRPC_DNS_RESOLVER=native bash scripts/start.sh` (вкладка «стенд (backend+frontend)»), туннель `unedited-floral-hardcover.ngrok-free.dev` и webhook не перезапускались. Найдена и исправлена **S8R-FIX-093** (фикс 083 не действовал — брокерский контур на этой машине молчал), ветка `s8r/fix-093-grpc-resolver-import`, не закоммичена. Сплошная проверка — 4 QA-агента на стендах-копиях (`s8r-evidence/checkrun/checkstand.sh`), журнал — fixes_progress.md «Следующий шаг».

ПРЕДЫДУЩЕЕ ДЕЙСТВИЕ (2026-10-13, день): **цикл «закрыть все незакрытые замечания» завершён — открытых карточек кода не осталось.** Ветка `s8r/fix-tails-ui` (worktree `wt-s8r-react`) поверх `s8r/fix-080-react-compiler-rules` (PR #58) с влитой 085 (PR #56). Закрыто 26 карточек: 087, 088, 089 (общий хук `useAsyncData`), 007, 014, 011 (фронт), 022 (фронт+backend), 001, 004, 010, 013, 015 (все три пункта), 002, 003, 006, 009, 012, 019, 020, 023, 024, 079; частично — 008, 017, 018, 021 (остатки требуют решения заказчика или миграции данных на рабочей БД). Бухгалтерия: 070, 071, 082, 083, 084, 085 были уже закрыты, 077 и 081 — решениями заказчика. **Гейты:** backend полный pytest **5839 passed / 1 skipped / 1 failed** (`test_backup_cli` отказывается делать restore, пока на :8000 слушает стенд заказчика — известный артефакт, не регресс); frontend typecheck/lint/build 0, vitest **1376 passed**; Playwright — полный набор **176 passed / 6 failed / 1 skipped** из 183 на своём vite :5273 (6 падений — `auth-hardening.spec.ts`, он по условию требует ЖИВОГО backend с изолированной БД и `PW_ORIGIN` фронта; своего backend не поднимал — команда с экспортом `SECRET_KEY`/`ENCRYPTION_KEY` отклонена permission-правилом, обходить не стал; область закрыта 534 backend-тестами auth/ws/admin). Новый spec `e2e/s8r-fix-079-tables-v9.spec.ts` — **7/7**: пагинация, сброс страницы фильтром, оба направления сортировки, `sortFn: 'datetime'`, рендер всех ячеек после миграции `@tanstack/react-table` 8 → 9. Документы обновлены: backlog.md, fixes_progress.md, ФТ (v4.0, 2026-10-13 — видимое поведение 006/007/008/009/013/014/015/022), ТЗ (v3.0, 2026-10-13 — §1.2 TanStack Table 9.3+, §3.17 без `peak_equity`, §5.2.4 бары обрыва, §5.8 просадка и пик, §8.6 бюджет restore и сверка, §9.1 окружение тестов, §11.4/§11.5 остановка и очередь grid), обе копии `ui_checklist_s8.md` (раздел **S8.58**, итого 358 пунктов). **`/code-review` (xhigh) по второй половине цикла — 2 находки, обе исправлены здесь же:** состав бумажного equity после S8R-FIX-015 оказался записан в трёх местах по-разному (пик бумажного портфеля поднимал только денежный учёт, а блок состояния CB на экране считал просадку по третьей формуле и показывал 0 % там, где движок уже видел просадку) — сведено к `paper_equity_by_session` / `paper_peak_equity`, 4 новых теста, 4 мутации красные; структурные тесты карточки 015 переписаны на поведенческие. **Третья находка — из самого прогона:** `test_job_goes_to_error_with_reason` упал `assert 'done' == 'error'` при зелёном изолированном прогоне — провал бэктеста доходил до job'а перечитыванием `backtests.status`, и в зазоре записи превращался в `done` с ложным «Бэктест завершён» (BUG-31 закрывал по следствию). Теперь задача возвращает причину значением; 3 теста, 2 мутации красные. **Мержи 2026-10-13:** PR #56, #57, #58, #59, #60, #61, #62 и Dependabot #53 смержены — **develop `e527a05`**, открытых PR не осталось. #60/#61/#62 смержены по команде заказчика на локальных гейтах (CI у GitHub недоступен до следующего месяца): контрольный прогон ОБЪЕДИНЁННОГО состояния трёх ветвей — ruff 0, mypy 0 (207 файлов), bandit 0, pytest **5863 passed / 1 skipped** (падает только `test_backup_cli` — CLI не делает restore, пока на :8000 живёт стенд), фронт typecheck/lint/build 0, vitest 1376 passed. Этот прогон поймал регрессию, невидимую на отдельной ветке: комментарий bash-guard'а в `start.sh` цитировал `tee -a logs/dev.log`, и проверка порядка `umask` из S8R-FIX-003 приняла цитату за первое вхождение — починено комментарием и тем, что тест больше не учитывает комментарии, мутации красные.  #41 закрыт как выполненный (react-table пришёл с 079), #38 — как неприменимый (SDK держит `protobuf<5`), #55 Dependabot закрыл сам (плагины eslint уже на нужных версиях после #58). #54 закрыт как замещённый — пины и пересобранный lock в **PR #61** (проверено на отдельном venv: pip check чист, verify_install OK, pytest 5839 passed). **⚠️ CI GitHub Actions не запускается с 12:23 UTC 2026-10-13** («recent account payments have failed or your spending limit needs to be increased»). Решение заказчика — отложить до следующего месяца: план не позволяет частые прогоны, мерж идёт по локальным гейтам, nightly Playwright в Actions до того же срока не отработает. **Стенд поднят заново 2026-10-13** после перезагрузки Mac mini: backend :8000, frontend :5173, сессия #2 (LKOH 5m) восстановлена, туннель `unedited-floral-hardcover.ngrok-free.dev`, Telegram webhook зарегистрирован. Запуск вскрыл шесть дефектов самих скриптов — карточка **S8R-FIX-092**, **PR #62**: `start.sh` падал под `sh` (bash-only, process substitution), ngrok не поднимался из-за `HTTP_PROXY` в профиле (`ERR_NGROK_9009`) и молчал о причине, webhook регистрировался при мёртвом backend, отказ Telegram возвращал код 0, парсер настроек рвал значения с пробелом, агент умирал с терминалом. Всё закрыто, добавлены `--check` и 14 тестов со стабами. Команда запуска: `bash scripts/start.sh` (не `sh`). **Решения заказчика 2026-10-13 исполнены:** 021 — работы не потребовалось, привязка шифртекста к записи закрыта ещё S8R-AUDIT-042, прогон `rebind-encrypted-secrets` на копии рабочей БД дал «nothing to rebind» (копия удалена, рабочая БД и стенд не тронуты), правило закреплено тестом-инвариантом; 023 — оставлено как есть по решению; 008 — отсечка по дате сплита действует с S8R-AUDIT-091, записано в ФТ §6.4; 018 (третий пункт) — три копии уведомлений сведены к `_notify_session`. `docker compose build` (pre-deploy A8) — docker на этой машине не установлен, остаётся на Mac mini. `app/cli/secrets_rotation.py` закрыт permission-правилом. **Сплошная сверка остатка backlog:** незакрытых карточек, которые можно сделать сейчас, нет. Семь `S8R-SR-*` из раздела переносов закрыты ещё в W4/W5 (бенчмарки, покрытие 83/97 %, переключатель RUB/USD с курсом ЦБ, nightly, фикстуры доставки событий) — отмечены; `S8R-FIX-040` закрыта S8R-AUDIT-086; `S7R-SESSION-RERUN-PAYLOAD-BROKEN` закрыта в S8; `S8R-FIX-078` заблокирована апстримом (SDK T-Invest держит `protobuf<5`), Dependabot #38 закрыть как неприменимый; `docker compose build` на Mac mini — заказчик. Предыдущее состояние цикла — в fixes_progress.md «Следующий шаг».
  develop = 2d460cf: смёржены #28 BLOCKER, #29 HIGH, #30 S8R-FIX-029, #31 MEDIUM,
  #32 LOW (20 карточек + S8R-FIX-054 + REV-LQ/REV-CI2; CI 5171/0; E2E 173/0;
  три оси ревью — 0 открытых). Аудит S8R-AUDIT-001…101 закрыт целиком.
  Пакет находок S8R-FIX-030…060 — ветка s8r/fix-findings (кроме требующих
  решения заказчика: 052, 058). Закрыты: 047, 049 (комиссия по сторонам,
  миграция c04dc4f891a2), 051 (алерты по стриму), 054, 055 (форма CB),
  056 (канонический тикер), 035/036/057 (бэктест), 060/050 (тесты),
  пачка BR (030, 032, 044, 053, 064 — корень 045), пачка TR (042, 041, 037,
  039, 048; миграция 752ae89f7ec2), CFG (031, 033, 034, 046), FE (038),
  TB (043, 059, 061), 067, 068, TR2 (062, 063, 065, 066). Пакет закрыт,
  кроме 052/058 (решение заказчика). PR #44 смёржен 2026-10-06 (develop
  48f6773, CI ✅): гейт 5631/0, vitest 1281, E2E 175/0, ревью по трём
  осям — находки исправлены. Ждут заказчика: 052, 058, вопрос по 063
  (оценка сделки без цены для лимита CB), Dependabot #34–#43, лицензии,
  docker build (A8). Команды заказчику — fixes_progress.md.
  Мерж PR — исполнитель сам при зелёном CI. Команды удаления веток/worktree/
  stash — заказчику (fixes_progress.md, «Команды заказчику»).
  Продолжение: «выполни @Спринты/Sprint_8_Review/prompt_s8r_fixes.md —
  продолжение»; состояние — Sprint_8_Review/fixes_progress.md (читать первым).

  ПАКЕТ BLOCKER — ЗАКРЫТ, PR moex-terminal #28 (s8r/fix-blocker → develop),
  мерж — по команде заказчика:
    033 (967fe10) /auth/setup закрыт после первого пользователя, новые — admin;
    002 (47bf073) значения полей блоков по схеме, SOURCE не интерполируется;
    001 (c6bf111) исполняется только код из IR блоков, прокси вместо модулей,
        legacy live-путь и /sandbox/* удалены (попутно закрыта 028).
    Гейт: 2711 passed / 19 xfailed / 0 failed, coverage 87 %, E2E 171/1/0;
    три оси ревью: 0 / 0 / 1 low (исправлено 9f676aa).
  ПАКЕТ HIGH — НА ПАУЗЕ (ветка s8r/fix-high стеком от s8r/fix-blocker,
    запушена до 6012089): закрыты 034, 035 (миграция c5e8b2a7f913), 036,
    093, 007, 089; 090 закоммичен в worktree B (6e5a6c2), не перенесён;
    024 и 091 прерваны посреди работы (частичные правки не закоммичены). ВОПРОС ЗАКАЗЧИКУ (093): торги выходного дня MOEX
    (с 2025) — считать ли Сб/Вс торговыми днями терминала? Сейчас — нет.
  Sprint 9 НЕ стартовать.

ПРЕДЫДУЩЕЕ ДЕЙСТВИЕ (2026-09-23): аудит «с нуля» — ВЫПОЛНЕН, фиксы НЕ начаты
  Ветка кода s8r/audit от develop eb769cc — только доказательные тесты,
  PR moex-terminal #27 → develop (CI зелёный). Кода приложения не касались.
  Отчёт: Sprint_8_Review/audit_2026-09.md (101 карточка, §1–§9).
  Задание исполнителю: Sprint_8_Review/prompt_s8r_audit_fixes.md.
  Прогресс/чекпойнты: Sprint_8_Review/audit_progress.md.

  ЧТО ДАЛЬШЕ (по команде заказчика):
    1. Решения заказчика по списку из audit_2026-09.md §8
       (001, 033, 032, 027, 024/030, 081, 070, 087, 091, 095, G2-09).
    2. Мерж PR #27 в develop; цикл фиксов по prompt_s8r_audit_fixes.md:
       BLOCKER 033 → 002 → 001, затем HIGH, MEDIUM, LOW — каждая карточка
       начинается со снятия xfail-маркера (RED) и заканчивается GREEN.
    3. После пакета HIGH — живой прогон S-1/S-2/S-7 на счёте #3.
    4. Дозакрытие аспектов ⏸ (F, H1, I2, L2–L7, M, N, O, S) — отдельно,
       если заказчик решит.
    5. Заказчику руками: git stash drop stash@{0} в Develop/ (после
       проверки .env.example); команды удаления merged-веток из карточки 049;
       ручная проверка трёх сценариев рисования мышью.

  Уборка после аудита выполнена: стенд :8000/:5173 остановлен, worktree
  wt-s8r-audit удалён, Vite-кэш снят, симлинк .env не создавался,
  рабочая БД и счёт #3 не затрагивались, Develop/ на develop eb769cc
  (правка .env.example заказчика сохранена).

ПРЕДЫДУЩЕЕ ДЕЙСТВИЕ (2026-08-10, вечер): цикл «гигиена раздела B»
  ВЫПОЛНЕН ПОЛНОСТЬЮ — ветка s8r/hygiene от develop 7827745.
  Ответы заказчика: Q1=a, Q2=a, Q3=a, Q4=a, Q5=a, Q6=b, Q7=b, Q8=a,
  Q9=a, Q10 — ветка s8r/hygiene, пуш, PR, свод документации в main.
  Sprint 9 по-прежнему НЕ стартовать: S9 = только развитие, после сдачи.

    РАЗДЕЛ B ЧЕКЛИСТА ЗАКРЫТ ЦЕЛИКОМ — пять карточек, которые
    прошлый цикл не успел (время ушло на сломанную сборку фронтенда):

    1. Режим B снова доступен. Импорт стратегии из текстового шаблона
       жил в коде с Sprint 5, но кнопки не было — функция была
       недостижима, а два E2E-теста стояли отключёнными и создавали
       ложное впечатление покрытия. Кнопка «Режим B» вернулась в шапку
       редактора стратегии. Сам шаблон исправлен: было десять секций,
       разбирается семь — название, инструменты и таймфрейм
       пользователь заполнял впустую. Добавлена кнопка «Скопировать
       пример»: по пустым заголовкам внешний ИИ пишет текст, который
       парсер не понимает. Оба теста сняты с отключения и проходят.
    2. Тариф брокерского счёта для бумажной сессии стал достижим из
       формы запуска. Наследование работало на сервере с 04.08, но
       форма отправляла счёт только для песочницы и реального режима —
       ветка не включалась ни при каком действии пользователя. Теперь
       в форме выбор: ввести ставку вручную или взять тариф счёта;
       выбранный тариф виден сразу, нулевой сопровождается
       предупреждением. Ставка фиксируется при запуске.
    3. Завершённые фоновые бэктесты сворачиваются сами через 30 секунд.
       Карточка с ошибкой остаётся — причина отказа больше нигде не
       видна; при открытом списке отсчёт не идёт.
    4. Терминал перестал долбить брокера из-за одного нерезолвящегося
       тикера: отрицательный ответ помнится 15 минут, а сбой связи НЕ
       кэшируется — иначе минутная потеря сети ослепила бы терминал на
       четверть часа уже после восстановления.
    5. Сценарий 7.9 (backup/restore) закрыт pytest-тестом: проверяются
       данные, а не коды возврата — восстановление потерянной строки,
       целостность файла, содержимое pre-restore-снимка, попадание в
       бэкап транзакции из WAL, ротация по времени.

    Миграций нет. Живой sandbox-счёт заказчика не затрагивался.
    Документы: ФТ v3.9, ТЗ v2.9, ui_checklist_s8 — 267 пунктов
    (секции S8.35–S8.38).

  Предыдущий цикл (доведение до деплоя, ветка s8r/pre-deploy):
  Ответы заказчика: Q1=c, Q2=b, Q3=b, Q4=b, Q5=b, Q6=a, Q7=b, Q8=a,
  Q9=a, Q10=b, Q11=a, Q12 — ветка s8r/pre-deploy, пуш и PR.
  Sprint 9 по-прежнему НЕ стартовать.

    ГЛАВНОЕ: PRODUCTION-СБОРКА ФРОНТЕНДА НА develop БЫЛА СЛОМАНА.
    frontend/Dockerfile собирает образ командой `pnpm build`
    (= `tsc -b && vite build`), а `tsc -b` падал со 102 ошибками типов в
    45 файлах. То есть первый же шаг развёртывания — `docker compose build`
    — завершился бы ошибкой, и об этом мы узнали бы на Mac mini.

    ПОЧЕМУ ЭТОГО НИКТО НЕ ВИДЕЛ: гейт «tsc 0», зелёный во всех прошлых
    циклах и стоящий в CI (`pnpm tsc --noEmit`), НЕ ПРОВЕРЯЛ НИ ОДНОГО
    ФАЙЛА. Корневой frontend/tsconfig.json — solution-файл с "files": [],
    и без флага -b такая команда завершается мгновенно с кодом 0.

    Среди 102 ошибок были настоящие дефекты, а не только расхождения
    в тестовых фикстурах:
    1. Тип сделки объявлял направление как long/short, backend отдаёт
       buy/sell — сравнения в UI компилятор считал заведомо ложными.
    2. После апгрейда библиотеки сплит-панелей проп переименован
       (direction → orientation): в трёх местах он молча игнорировался.
    3. Страница списка бэктестов читала поля, которых нет в её типе.
    4. Запуск бэктеста мог вернуть undefined вместо id, и подписка на
       прогресс вешалась в пустоту.
    Все 102 устранены, `pnpm build` проходит, dist/ собирается.
    Гейт починен: в package.json добавлен `typecheck: tsc -b`, в CI
    шаг заменён на `pnpm typecheck` + добавлен `pnpm build` — ровно то,
    что делает Dockerfile.

    ЧТО ЕЩЁ ИЗМЕНИЛОСЬ ДЛЯ ПОЛЬЗОВАТЕЛЯ:
    1. «Запустить заново» снова работает для песочницы и реального счёта
       (раньше давала 422: терялись счёт, таймфрейм и сам режим). Тело
       запроса теперь собирает одна общая функция — та же, что у формы
       запуска, поэтому поля больше не разъедутся.
    2. Кнопка «Запустить заново» гасится заранее, если по этому
       инструменту на этом счёте уже работает другая сессия, — с текстом,
       какая именно мешает.
    3. Брокерский счёт нельзя удалить, пока на нём есть работающие,
       приостановленные или снятые рестартом сессии: раньше удаление
       молча обнуляло у них привязку к счёту, и они продолжали торговать
       вне запрета дублей. В отказе перечислены мешающие сессии.
    4. Курс доллара в виджете баланса — по официальному фиксингу ЦБ РФ
       (было: константа 90 ₽/$). Если ЦБ недоступен — показывается
       последний известный курс с датой; если неизвестен вовсе —
       переключатель валюты просто не показывается.
    5. Двойной клик «Стоп» одновременно с «Возобновить» больше не может
       тихо отменить остановку.

    КОД-РЕВЬЮ (4 независимых ревьюера): 4 находки, все закрыты здесь же.
    Главная — про мою же правку: лок сделки на пути открытия позиции давал
    встречную блокировку двух сессий одного sandbox-счёта (обе простояли бы
    до 30 секунд, а сверка после переоткрытия сорвалась бы). Восстановление
    теперь идёт без удержания этого лока. Ещё три: bandit-подавления не были
    занесены в .bandit; отказ сервера при «Запустить заново» пропадал молча;
    правка типов теряла вложенное условие в старом формате блоков.

    ГЕЙТЫ: pytest 2589 / 1 xfailed / 0 failed · vitest 902 / 129 файлов ·
    tsc -b 0 (впервые по-настоящему) · pnpm build ✅ · eslint 0 ·
    ruff 0 · mypy Success (178) · bandit 0 medium+.
    МИГРАЦИЙ НЕТ (Q9=a), alembic head прежний — a7b8c9d0e1f2.
    РАБОЧАЯ БД НЕ ТРОГАЛАСЬ, живой sandbox-счёт #3 не открывался (Q10=b).

    НЕ СДЕЛАНО (осознанно, приоритет отдан сломанной сборке):
    пять карточек гигиены раздела B — негативный кэш FIGI, тариф paper
    из UI, E2E на backup/restore CLI, авто-сворачивание фоновых
    бэктестов и возврат «Режима B» (Q7=b). Остаются открытыми
    в backlog с оценками.

  ---
  Предыдущее (2026-08-06): цикл «один инструмент — одна сессия на
  счёте» ВЫПОЛНЕН — см. backlog, раздел от 2026-08-06.
  Ответы заказчика закрыты полностью (Q1=a, Q2=a, Q3=a, Q4=a, Q5=a, Q6=a,
  Q7=a, Q8=a, Q9, Q10, Q11, Q12=a). Q12 в первом ответе не пришёл —
  реализация шла по варианту (a) на усмотрение исполнителя и была вынесена
  в отчёт отдельным пунктом; заказчик подтвердил (a) тем же днём.
  Sprint 9 по-прежнему НЕ стартовать.

    ГЛАВНОЕ, ЧТО ИЗМЕНИЛОСЬ ДЛЯ ПОЛЬЗОВАТЕЛЯ:
    1. По одному инструменту на одном брокерском счёте теперь можно вести
       только ОДНУ стратегию. Причина не формальная: позиции у брокера
       обезличены, и две сессии по одному тикеру делили общий пул бумаг —
       стоп-лосс одной мог закрыть бумаги, которые учёт относил к другой,
       а результат каждой считался по её цене входа. Тот же тикер на ДРУГОМ
       счёте разрешён. Бумажный режим не ограничен.
    2. Форма запуска предупреждает ЗАРАНЕЕ: кнопка «Запустить» неактивна, а
       под формой видно, какая именно сессия мешает и почему. Раньше вторая
       сессия просто запускалась.
    3. «Возобновить» тоже проверяется — вторую сессию можно было создать
       раньше, чем запустят первую.
    4. Существующие сессии не тронуты: пара #4/#6 осталась в истории как
       есть, запрет действует на новые запуски. Перезапуск терминала такую
       пару переживает — поднимается одна.
    5. Ложное «расхождение с брокером» больше не показывается: раньше
       суммарный портфель счёта сравнивался со сделками ОДНОЙ сессии, и при
       нескольких сессиях «у брокера больше» получалось всегда. Теперь
       сравнивается сумма по всему счёту, а портфель запрашивается один раз
       на счёт, а не на каждую сессию.

    Код-ревью (3 независимых ревьюера) нашло 9 находок, 8 подтвердились и
    закрыты в этом же цикле. Две из них — прямое следствие обобщения «по
    сессии» → «по счёту»: ослабла защита от неполного портфеля песочницы, и
    незакрытая сделка ОСТАНОВЛЕННОЙ сессии могла заглушить здоровую соседку.
    Ещё одна отменила моё же решение не трогать статус: сессия, которую
    восстановление не поднимает, оставалась «активной» без listener'а —
    не торговала, не сверялась, но в интерфейсе выглядела работающей.
    Одна находка НЕ подтвердилась и отклонена разбором.

    МИГРАЦИЙ НЕТ (Q5=a). Alembic head прежний — a7b8c9d0e1f2.
    РАБОЧАЯ БД НЕ ТРОГАЛАСЬ. Живой брокер не требовался: sandbox-счёт #3
    не открывался, .env не читался, симлинк не ставился.

    ГЕЙТЫ: pytest 2552 / 1 xfailed / 0 failed · vitest 864 / 125 ·
    tsc 0 · eslint 0 · ruff 0 · mypy Success (177) · bandit 0 medium+ ·
    E2E 169 passed / 3 skipped одним прогоном · nightly на develop ЗЕЛЁНЫЙ.
    Stack Gotchas 58 → 59, INDEX version 23.
    Документация: ФТ v3.7, ТЗ v2.7, ui_checklist S8.30 (обе копии).

    ПОСТ-МЕРЖ CI НА develop — ЗАКРЫТ 2026-08-10 (перезапуск, правок кода нет).
    Прогон 31119745716 на fe46f00: backend 2558 passed / 1 xfailed,
    frontend 864 / 125, security-scan pass — все три джобы зелёные.
    С 06.08 по 09.08 гейт висел НЕ из-за кода: джобы backend и frontend
    четыре раза подряд завершались с НУЛЁМ выполненных шагов (раннеры не
    выделялись, отмена ровно через 15 мин; на одной попытке Service
    Unavailable на «Set up job»). Инцидент GitHub Actions — тот же класс,
    что 31 июля. 2558 против 2552 выше — +6 тестов paper-цикла.

    ОТКРЫТО ПОСЛЕ ЭТОГО ЦИКЛА (новые находки, чинить отдельно):
    - S8R-RESUME-STOP-NO-SESSION-LOCK (low) — «Стоп» и «Возобновить» по одной
      сессии одновременно: побеждает последний коммит, «Стоп» может молча
      отмениться. Предсуществующее.
    - S8R-DELETE-ACCOUNT-ORPHANS-SESSIONS (low) — удаление брокерского счёта
      обнуляет broker_account_id у живых сессий и выводит их из-под запрета.
    - S8R-PAPER-CONFLICT-BY-VERSION-NOT-TIMEFRAME — ЗАКРЫТА в тот же день
      по вашему указанию: ограничение снято, две paper-сессии по одному
      тикеру запускаются свободно (в том числе на одинаковых настройках).
      У каждой свой виртуальный портфель, брокерских бумаг они не занимают.
      Запрет для песочницы и реального счёта не затронут.

    СПИСОК «ДО ДЕПЛОЯ И ДО S9» — 2026-08-10, по вашему запросу.
    Sprint_8_Review/pre_deploy_checklist.md. Проведена сплошная сверка
    33 карточек-переносов Sprint 7 С КОДОМ (не с документами): 28 из них
    фактически закрыты волнами S8 W4/W5 и приёмкой, но заголовки в backlog
    не обновлялись — раздел «Sprint 7 — переносы» вводил в заблуждение.
    Реально открыты 5. СРОЧНАЯ ОДНА: S7R-CI-NODE24-MIGRATION, дедлайн
    2026-09-16 — после этой даты Node 20 удаляют с раннеров и CI встанет
    целиком (coverage-gate и security-scan в том числе).
    Блокеры деплоя: Node 24; mock-курс 90 ₽/$ в BalanceWidget (в проде
    пользователь увидит неверные деньги); docker compose ни разу не
    запускался семантически; «Запустить заново» даёт 422 для sandbox/real
    (S7R-SESSION-RERUN-PAYLOAD-BROKEN, подтверждено в коде); удаление
    брокерского счёта выводит живые сессии из-под запрета дублей.
    Гигиена до S9: 6 карточек low, ~12 ч суммарно.

  ---
  Предыдущее (2026-08-06): цикл «FIGI сделок, гонка реконсиляций и
  хвост сверки» ВЫПОЛНЕН — см. backlog, раздел от 2026-08-06.
  Ответы заказчика закрыты полностью (Q1=a, Q2=b, Q3=a, Q4=a, Q6, Q7, Q8).
  Sprint 9 по-прежнему НЕ стартовать.

    ГЛАВНОЕ, ЧТО ИЗМЕНИЛОСЬ ДЛЯ ПОЛЬЗОВАТЕЛЯ:
    1. Сверка с брокером наконец РАБОТАЕТ на sandbox/real-сделках. Раньше в
       сделку писался фиктивный `paper_SBER` либо (после прошлого фикса)
       вообще ничего — справочник инструментов у вас пуст по FIGI, а другого
       источника не было. Теперь FIGI берётся у самого брокера и кэшируется.
       Проверено на живом счёте: куплен 1 лот SBER → сделка получила
       BBG004730N88 → СВЕРКА СОШЛАСЬ (расхождения нет, сессия работает).
       Счёт возвращён в исходное состояние.
    2. Расхождение теперь проверяется НЕ только при старте, а раз в 15 минут
       в фоне. Сессия без открытых сделок и без пометки не опрашивается —
       лишних запросов к брокеру нет.
    3. Ложных остановок стало меньше. Если у брокера бумаг БОЛЬШЕ, чем знает
       сессия (второй сессией на том же счёте или вашей ручной покупкой) —
       это показывается, но сессию больше не глушит. Пауза осталась только
       там, где бумаг у брокера МЕНЬШЕ, то есть наша позиция не обеспечена.
    4. Возобновление сессии после расхождения больше не «молчит»: если она
       снова уходит на паузу, приходит уведомление, а не тишина.

    Код-ревью (3 независимых ревьюера) нашло 11 находок, 10 подтвердились и
    закрыты в этом же цикле (5 failed → 7 passed). Две из них — прямое
    следствие фоновой сверки: она превращала разовые дефекты старта в
    остановку торговли каждые 15 минут. Ещё одна (зависшая сделка запирала
    ВЕСЬ счёт вместе с SL/TP) — следствие унификации локов.
    Одна находка НЕ подтвердилась и отклонена с измерением.

    МИГРАЦИЯ: a7b8c9d0e1f2 (данные: paper_* → настоящий FIGI либо NULL у
    sandbox/real-сделок; paper-сделки не тронуты). Head — a7b8c9d0e1f2.
    РАБОЧАЯ БД НАКАТАНА (Q4=a): c3d4e5f6a7b8 → a7b8c9d0e1f2, бэкап
    data/terminal.db.bak-2026-08-06, integrity_check ok, данные целы.
    Backend с вашей БД теперь поднимется — схема догнала код.

    ГЕЙТЫ: pytest 2518 / 1 xfailed / 0 failed · vitest 858 / 124 ·
    tsc 0 · eslint 0 · ruff 0 · mypy Success (177) · bandit 0 ·
    E2E 169 passed / 3 skipped одним прогоном · nightly на develop ЗЕЛЁНЫЙ.
    Stack Gotchas 57 → 58, INDEX version 22.
    Документация: ФТ v3.6, ТЗ v2.6, ui_checklist S8.29 (обе копии).

    КЛЮЧИ .env ПРИВЕДЕНЫ В ПОРЯДОК (2026-08-06, вечер):
    SECRET_KEY сменил заказчик, ENCRYPTION_KEY ротирован перешифровкой —
    оба по 64 байта. 3 брокерских токена и 2 AI-ключа перешифрованы новым
    ключом, повторный ввод не потребовался; проверено живым вызовом T-Invest.
    Бэкапы: terminal.db.bak-reencrypt-2026-08-06, .env.bak-reencrypt-2026-08-06.
    Побочно: при DEBUG=false слабый ключ давал fail-fast, то есть в
    production-режиме стенд бы не поднялся — теперь поднимается.
    Карточка S8R-ENV-KEYS-TOO-SHORT ЗАКРЫТА.

    ОТКРЫТО ПОСЛЕ ЭТОГО ЦИКЛА (новые находки, чинить отдельно):
    - S8R-RECONCILE-NO-ACCOUNT-DEDUP (low) — фоновая сверка опрашивает
      портфель на каждую сессию отдельно; 10 сессий одного счёта = 10
      одинаковых запросов. Таймаут ограничивает ущерб, дедупликации нет.
    - S8R-ENTRY-PATH-NO-CLOSE-LOCK (low) — путь открытия позиции не берёт
      лок сделки (предсуществующее).
    - S8R-TRADES-WITHOUT-FIGI-UNMATCHABLE (low) — сделка, открытая ДО
      миграции и оставшаяся открытой, FIGI задним числом не получит. У вас
      таких нет (все sandbox-сделки закрыты).
    - S8R-FIGI-NO-NEGATIVE-CACHE (low) — неудачный резолв FIGI не кэшируется.

  ---
  Предыдущее (2026-08-05, вечер): цикл «сверка с брокером как
  источником правды» ВЫПОЛНЕН — см. backlog, раздел от 2026-08-05 (вечер).
  Ответы заказчика закрыты полностью (Q1=a, Q2=a, Q3=a, Q4=a, Q5, Q6, Q7).
  Sprint 9 по-прежнему НЕ стартовать.

    ГЛАВНОЕ, ЧТО ИЗМЕНИЛОСЬ ДЛЯ ПОЛЬЗОВАТЕЛЯ:
    1. Закрывающий ордер больше не теряется при перезапуске backend.
       Его идентификатор сохраняется ДО ожидания ответа брокера, и при
       следующем старте (далее раз в минуту) терминал СПРАШИВАЕТ у брокера
       судьбу ордера. Повторно ордер не отправляется никогда.
       Проверено на живом sandbox-счёте: сделка #53 доехала до closed,
       exit_price=287,29 (факт брокера), комиссия 0,14 (source=broker),
       позиция SBER у брокера исчезла, DailyStat сошёлся.
    2. Позиции сверяются с брокером при старте сессии — теперь и в sandbox
       (раньше только real; именно поэтому сделки #42/#43 числились
       открытыми с июня). Расхождение ПОКАЗЫВАЕТСЯ: пауза сессии, пометка
       «Расхождение с брокером» в карточке с обоими числами, уведомление.
       Позиции НЕ закрываются и объём НЕ переписывается.
    3. Спорадический сбой песочницы (INTERNAL 70001) распознаётся: чтение
       повторяется автоматически, пользователь видит понятный текст.
       Отправка ордера не повторяется — сообщение предупреждает сверить
       портфель, «ордер мог уйти». За вечер это подтвердилось трижды на
       живом брокере, включая случай, когда ордер ушёл несмотря на ошибку.

    Код-ревью (2 независимых ревьюера) нашло 12 реальных дефектов в свежих
    правках — все закрыты в этом же цикле (9 failed → 12 passed). Три из них
    делали позицию НЕЗАКРЫВАЕМОЙ из терминала, ещё один (штуки против лотов)
    останавливал бы здоровую сессию на каждом рестарте.

    МИГРАЦИИ: d4e5f6a7b8c9 (live_trades.exit_broker_order_id,
    exit_order_placed_at) и e5f6a7b8c9d0 (trading_sessions.position_mismatch_at,
    position_mismatch_note). Head — e5f6a7b8c9d0. deployment_guide §7 обновлён.

    ОТКРЫТО ПОСЛЕ ЭТОГО ЦИКЛА (новые находки, чинить отдельно):
    - S8R-SANDBOX-TRADES-FAKE-FIGI (medium) — у sandbox-сделок в figi лежит
      `paper_SBER` вместо настоящего FIGI, поэтому сверка не может
      сопоставить их с портфелем брокера.
    - S8R-RECONCILE-LOCK-DIVERGENCE (low) — реконсиляция удалённого счёта и
      закрытие сделки берут РАЗНЫЕ локи; узкое окно на задвоение DailyStat.
      Унификация в лоб даёт дедлок — чинить отдельно и осознанно.
    - S8R-RECONCILE-NOT-PERIODIC (low) — сверка только при старте сессии.

  ---
  Предыдущее (2026-08-05, день): цикл «SL/TP у брокера, гонки и
  уведомления» ВЫПОЛНЕН — см. backlog, раздел от 2026-08-05.
  Ответы заказчика закрыты полностью (Q1=a, Q2=a, Q3=a, Q4=b, Q5=a, Q6, Q7, Q8).
  Sprint 9 по-прежнему НЕ стартовать.

    ГЛАВНОЕ: стоп-лосс и тейк-профит в sandbox/real теперь действительно
    закрывают позицию У БРОКЕРА (встречный market-ордер через
    OrderManager.close_position), а не только в учёте терминала. Сверено на
    живом sandbox-счёте: GetPositions до — SBER 1 шт, после срабатывания
    стопа — позиции нет. Если ордер не ушёл, сделка НЕ помечается закрытой,
    и пользователь получает уведомление.
    Двойное закрытие одной сделки исключено (keyed_lock по trade_id, оба
    режима). Уведомление о закрытии показывает чистый P&L и комиссию.

    Код-ревью (3 ревьюера) нашло 7 реальных дефектов в свежих правках —
    все закрыты в этом же цикле (7 failed → 9 passed).

    ГЕЙТЫ: pytest 2441 / 1 xfailed / 0 failed · vitest 855 / 124 ·
    tsc 0 · eslint 0 · ruff 0 · mypy Success (177) · bandit 0 ·
    E2E 169 passed / 3 skipped одним прогоном · nightly на develop ЗЕЛЁНЫЙ
    (run 30986475050, запущен вручную — планового после PR #17 ещё не было).
    Stack Gotchas 54 → 56, INDEX version 20.
    Документация: ФТ v3.4, ТЗ v2.4, ui_checklist S8.25–S8.27 (обе копии).

    ОТКРЫТО ПОСЛЕ ЭТОГО ЦИКЛА (новые находки, чинить отдельно):
    - S8R-EXIT-ORDER-NOT-TRACKED (high) — id закрывающего ордера нигде не
      сохраняется. Рестарт backend в момент, когда ордер в полёте, оставит
      сделку навсегда открытой в терминале при закрытой позиции у брокера.
      Нужна колонка live_trades.exit_broker_order_id + доучёт при старте.
    - S8R-SANDBOX-POSITIONS-NOT-RECONCILED (medium) — нет сверки открытых
      позиций с брокером при старте сессии. На стенде уже проявилось:
      сделки #42 и #43 числятся открытыми с 25-26 июня, у брокера позиций
      нет (счёт 8de9093c брокером удалён).
    - S8R-TINVEST-SANDBOX-FLAKY-70001 (low) — песочница спорадически
      отвечает INTERNAL 70001; движок ведёт себя верно, но текст ошибки
      пользователю ничего не объясняет.

    ПРИМЕНЕНО 2026-08-05 (по команде заказчика):
    - CI по PR #18 зелёный, backend-job реально прогнал 2441 passed —
      совпадает с локальным; frontend 855/124.
    - РАЗЪЕХАВШИЕСЯ СДЕЛКИ ЗАКРЫТЫ (решение заказчика по Q1-бис). Бэкап
      `data/terminal.db.bak-2026-08-05` (через backup API SQLite, gotcha-19).
      Закрытие выполнено штатным путём продукта
      (`OrderManager._reconcile_positions_after_reopen` для счетов #3 и #4),
      а не ручным UPDATE — иначе DailyStat разошёлся бы с числом сделок
      (S8R-RECONCILE-DAILYSTAT-EVENT). Результат: #42 (сессия 3) и #43
      (сессия 6) → status=closed, exit_price=entry_price, pnl=0.00
      (позиций у брокера нет, результат выдумывать нечем), в DailyStat обеих
      сессий строка за 2026-08-05 с trades_closed=1. Открытых sandbox/real
      сделок в рабочей БД не осталось; paper-сделки #50 и #52 не трогались.

    ТРЕБУЕТ РУЧНОГО ДЕЙСТВИЯ ЗАКАЗЧИКА:
    - Ветки. Команда прошлого цикла называла ветки, которых уже нет
      (s8r/merge-to-develop-2, s8r/ci-green-2026-08,
      s8r/tax-and-commission-tail, fix/nightly-pause-resume) — заказчик
      получил на неё «branch not found». Фактически в `Develop` остались
      локальные ветки, полностью содержащиеся в develop:
      ```
      git -C Develop branch -D s8r-acceptance s8r/acceptance-fixes-2026-07-26 \
          s8r/backlog-cleanup-2026-08 s8r/backlog-fixes-2026-07-27 \
          s8r/bug-23-interpreter s8r/bug-31-unified-codegen \
          s8r/sandbox-account-reopen s8r/sandbox-review-fixes s8r/tail-fixes
      ```
      `s8r/sltp-broker-close` — удалять ПОСЛЕ мержа PR #18 (сейчас не в
      develop). `branch -D` заблокирована permission-правилом у исполнителя.

    ПОСТАНОВКА СЛЕДУЮЩЕГО ЦИКЛА: не подготовлена. Кандидаты — три карточки
    выше, начиная с S8R-EXIT-ORDER-NOT-TRACKED.

  ---
  Предыдущее (2026-08-04): цикл «хвост комиссии, налоговый модуль
  и стабильность E2E» ВЫПОЛНЕН — см. backlog, раздел от 2026-08-04.
  Все шесть вопросов постановки закрыты (Q1=a, Q2=a, Q3=b, Q4=a, Q5=a, Q6=a).
  Sprint 9 по-прежнему НЕ стартовать.

    ОТКРЫТО ПОСЛЕ ЭТОГО ЦИКЛА (новые находки, чинить отдельно):
    - S8R-SLTP-SANDBOX-NO-BROKER-ORDER (high) — RiskMonitor закрывает
      позицию только в учёте терминала; в sandbox/real она остаётся
      открытой у брокера. Предсуществующий, найден при разборе комиссии.
    - S8R-CLOSE-POSITION-NO-LOCK (medium) — нет сериализации по trade_id.
    - S8R-PAPER-TARIFF-UNREACHABLE-FROM-UI (low),
      S8R-TELEGRAM-TRADE-CLOSED-GROSS-PNL (low).

    СВЕДЕНО И ПРИМЕНЕНО 2026-08-04 (по команде заказчика):
    - PR #17 смёржен в develop (ecf5c3a). CI зелёный, backend-job реально
      прогнал 2406 passed / 1 xfailed — сверено с локальным baseline.
    - Документация: docs/backlog-006-strategy-builder → main (41beaef).
    - РАБОЧАЯ БД `Develop/backend/data/terminal.db` обновлена:
      бэкап `terminal.db.bak-2026-08-04`; накачена с b8c4d2e6f3a1 до
      c3d4e5f6a7b8 (пять ревизий, БД отставала); тариф всех трёх
      брокерских счетов выставлен 0,05 % (та же ставка, что у формы
      запуска и бэктеста); устаревшие отчёты 3-НДФЛ удалены — 21 запись
      `tax_reports`, 21 `tax_lots` и 2 файла xlsx (считались по лотам,
      база занижена; формируются заново по запросу).

    ТРЕБУЕТ РУЧНОГО ДЕЙСТВИЯ ЗАКАЗЧИКА:
    - `git -C Develop branch -D s8r/merge-to-develop-2 s8r/ci-green-2026-08 \
       s8r/tax-and-commission-tail fix/nightly-pause-resume`
      (команда заблокирована permission-правилом у исполнителя). Первые три
      содержатся в develop; fix/nightly-pause-resume в origin уже нет, а её
      единственный коммит возвращает 6 вхождений networkidle (gotcha-46) —
      сводить нельзя, только удалять.
    - Проверить nightly на develop после мержа: он падал из-за ключа
      rate-limiter, теперь должен пройти без 429.

    ПОСТАНОВКА СЛЕДУЮЩЕГО ЦИКЛА: Sprint_8_Review/prompt_s8r_sltp_and_locks.md
    (SL/TP не закрывает позицию у брокера — high; гонки close_position;
    Telegram с валовым P&L; тариф paper в UI).

  ---
  Предыдущее (2026-07-29): Sprint_8_Review закрыт содержательно.
  Раздел «⬜ ОТКРЫТО» в Sprint_8_Review/backlog.md ПУСТ — закрыты и
  S8R-SANDBOX-ACCOUNT-STALE-REOPEN, и флейк test_order_passes_when_no_violations.

  ВСЕ ВЕТКИ СВЕДЕНЫ (2026-07-30):
    - PR #9  (s8r/acceptance-fixes-2026-07-26 → s8r/bug-31) — ранее.
    - PR #10 (s8r/backlog-fixes-2026-07-27  → s8r/bug-31) — merge commit cc04ef5.
    - PR #11 (s8r/sandbox-account-reopen    → s8r/bug-31) — 3a57caf, CI 2246 passed.
    - PR #12 (s8r/bug-31-unified-codegen    → develop)    — 4c3678c, CI 2246 passed.
      208 коммитов; develop стоял на 21c3326 от 2026-05-18. Конфликт в
      frontend/e2e/s5-paper-trading.spec.ts разрешён (версия S8R + комментарий
      из PR #6). s8r/bug-31 сверх develop: 0 коммитов.
    - Репо документации: main РАЗМОРОЖЕН — merge --no-ff a4a7873
      (был 48f53f2 от 2026-04-25, Sprint 7). Актуальные доки теперь и в main.
    - p1/wave2-backend, p1/wave3-frontend, p1/auth-hardening, s8r/acceptance-fixes
      сводить НЕ потребовалось: сверка показала, что все они уже прямые предки
      S8R-ветки.

  ХВОСТ S8R ЗАКРЫТ 2026-07-30 (кроме B2) — см. блок выше и
  Sprint_8_Review/backlog.md раздел «Хвост S8R — 2026-07-30».
    - Блок A: 5/5 карточек закрыты test-first.
    - Код-ревью блока A: 2 конкурентных дефекта в свежих правках исправлены.
    - Блок B: B1/B3/B4 выполнены, B2 заблокирован доступами.
    - Блок C: worktree убраны, ветка ждёт ручного удаления.
    - Сверх объёма (по решению заказчика): /admin/metrics переведён с mock
      на живые замеры, заведён недостающий декоратор trading.signal_to_order
      и клиентский PerformanceObserver → POST /api/v1/observability/lcp.

  ХВОСТ S8R, ЧАСТЬ 2 — ЗАКРЫТ 2026-07-30, вечер (блоки D, E, F).
    - Блок D: 4/4 находки закрыты. D1 оказалась НЕ косметической —
      derive_lot_size выводит множитель ИЗ volume_rub, поэтому потеря
      lot_size занижала PnL закрытия sandbox/real в lot_size раз
      (тест: 10,50 ₽ вместо 105,00 ₽). D4 закрыта как «персистентность
      не требуется» — решение заказчика.
    - Блок E (B2): ВЫПОЛНЕН. Реальный ордер в T-Invest sandbox исполнен,
      channels_sent = in_app,telegram,email. Пароль заказчика не
      понадобился: стенд поднят на КОПИИ рабочей БД со сброшенным в копии
      паролем. ⚠️ Уточнение: три канала на событии самой сделки
      невозможны — email по событиям сделок не рассылается намеренно
      (EMAIL_ALLOWED_EVENTS). Подтверждено на all_positions_closed.
    - Блок F: все три меры внедрены. Пишущих транзакций на сигнал 2,2 → 1,1.
      Замеры «до» сняты на ОТДЕЛЬНОМ worktree с базой 81ef068, по 3 прогона:
      1 сессия p95 18,9 → 13,1 мс (−31%), p50 везде −3…−30%.
      ⚠️ Честно: p95 при 20 и 40 сессиях НЕ улучшился — разница внутри
      шума (±20% между прогонами). Потолок снимет только смена СУБД, то
      есть разделение решения замером подтверждено. Меры не откатывались:
      выигрыш подтверждён на p50, на 1 сессии и по числу транзакций.
    - Код-ревью (4 независимых ревьюера): найден и исправлен 1 реальный
      дефект в свежем коде — окно агрегата backtest jobs считалось по
      локальной зоне процесса вместо UTC (в проде TZ=Europe/Moscow это
      уводило границу окна на день). Регрессий исторических фиксов нет.
    - Гейты: pytest 2327 passed / 1 xfailed / 0 failed (было 2276),
      vitest 842/122, tsc 0, eslint 0, ruff 0, mypy Success (176 файлов),
      bandit 0 medium+, E2E 162 passed / 3 skipped / 0 failed одним
      прогоном. Stack Gotchas 50 → 51, INDEX.md version 16.
    - Уборка: свой стенд (:8140/:5190) погашен, временный worktree
      s8r-perf-base удалён, копии БД и временные конфиги удалены,
      .git/info/exclude вычищен. Стенды заказчика не поднимались.

  КОММИТЫ ЧАСТИ 2 СДЕЛАНЫ 2026-07-30 (ветки подтверждены заказчиком —
  продолжены текущие, обе НЕ ЗАПУШЕНЫ):
    - код: s8r/tail-fixes, HEAD 7053e66 (18 файлов, +2910/−166),
      worktree Develop/.claude/worktrees/s8r-tail;
    - документация: docs/backlog-006-strategy-builder, этот коммит
      (backlog, project_state, ТЗ §4, 5 скриншотов-evidence).
    Локальные prompt_s8r_*.md и s8r-evidence/ намеренно не коммитятся.

  РЕШЕНИЯ ЗАКАЗЧИКА ПО НАХОДКАМ (2026-07-30, вечер):
    - Исторический PnL sandbox-сделок (S8R-D1-HISTORICAL-PNL-UNDERSTATED)
      НЕ пересчитывать: это тестовые данные, будут зачищены при переходе
      на реальную базу. Карточка закрыта.
    - Остальные находки части 2 чинить в СЛЕДУЮЩЕМ цикле (отдельная
      сессия). Постановка — Sprint_8_Review/prompt_s8r_findings.md.
    - Обе ветки запушены.

  ПОЧИНКА НАХОДОК ЧАСТИ 2 — ВЫПОЛНЕНА 2026-07-31 (см. backlog,
  раздел «Починка находок части 2»). Sprint 9 по-прежнему НЕ стартовать.
    - A1 realized_pnl: закрытие ЛЮБЫМ способом (ручное, close-all,
      остановка сессии) теперь двигает кривую капитала на «Счёте» —
      раньше её двигало только закрытие по SL/TP. 3 failed → 3 passed.
    - A2 дата планировщика → UTC. Смежная проверка: год календаря MOEX
      оставлен БИРЖЕВЫМ (Europe/Moscow) — на UTC 1 января в 00:05 МСК
      загрузился бы уходящий год. 1 failed → 2 passed.
    - B1 оказался ДВУМЯ дефектами: подпись в футере была строкой-
      константой (врала всегда, стенд для этого не нужен), а бейдж
      «ПЕРЕПОДКЛЮЧЕНИЕ» — гонка обработчиков закрытого сокета под
      StrictMode (третий сокет через секунду, живой терялся). 4+3 теста.
      Проверено на ШТАТНОМ стенде :8000/:5173 на копии рабочей БД:
      футер «Активных сессий: 1», бейдж ONLINE, ровно 2 WS-подключения.
      Evidence: screenshots/b1_footer_active_sessions.png. gotcha-52.
    - C1 PositionTracker удалён целиком (все 3 метода мертвы, включая
      четвёртую копию расчёта unrealized). Новый baseline test_trading:
      299 passed. C2 закрыта БЕЗ фикса: и MOEX ISS, и T-Invest отдают
      для SBER lot=1 — посылка «биржевой лот 10» устарела, кэш верен.
    - Блок E (решение заказчика 2026-07-31 «чинить сейчас», 3 находки,
      вскрытые по ходу): дата daily_stats переведена на UTC (писали по
      локальной, читали по UTC — точка графика теряла сегодняшний P&L);
      lot_size из T-Invest берётся у ТОРГУЕМОГО инструмента, а не у
      первого совпадения (у SBER 6 совпадений, у двух lot=10 против
      реального 1 — риск ×10 в sizing); Circuit Breaker считает
      нереализованный P&L на лету — колонку daily_stats.unrealized_pnl
      не заполнял никто, и убыток открытой позиции в дневной лимит
      не попадал вообще.
    - D1 (S8.7 email): заказчик выбрал УТОЧНЕНИЕ ФОРМУЛИРОВКИ пункта
      приёмки, код не тронут. Правки в ui_checklist (обе копии),
      ФТ v2.9 → v3.0, ТЗ v1.9 → v2.0.
    - Код-ревью (4 независимых ревьюера): найден 1 РЕАЛЬНЫЙ дефект в моей же
      свежей правке — футер предпочитал список сессий из store, а тот не
      очищается никогда и вне /trading не обновляется, то есть подпись
      показывала бы устаревшее число. Источник сведён к одному (опрос
      /trading/dashboard), +2 теста. Опасение «N+1 в горячем пути CB»
      проверено ЗАМЕРОМ: добавка ≈1 мс (типично) и ≈2 мс (5 тикеров) при
      бюджете 500 мс. Попутно вскрылось, что нагрузочный стенд
      load_signal_to_order.py вообще не гоняет Circuit Breaker (зовёт
      process_signal без user_id) — заведено в backlog.
    - Гейты: pytest 2338 passed / 1 xfailed / 0 failed, vitest 851/124,
      tsc 0, eslint 0, ruff 0, mypy Success (177 файлов), bandit
      0 medium+, E2E одним прогоном. Stack Gotchas 51 → 52, INDEX v17.
    - Новые находки (в backlog, НЕ чинились): дневной отчёт в Telegram
      считает unrealized без множителя лота; дрейф типа TradingDashboard
      между фронтом и backend; колонка daily_stats.unrealized_pnl стала
      доказуемо мёртвой (удалять миграцией — отдельная задача).

  СВЕДЕНИЕ ВЕТОК И ОСТАТОК ЗАМЕЧАНИЙ — ВЫПОЛНЕНО 2026-08-03
  (ветка s8r/backlog-cleanup-2026-08 от develop 9fc729d; см. backlog,
  раздел «Сведение веток и остаток замечаний»). Sprint 9 НЕ стартовать.

    БЛОК A — ВСЁ СВЕДЕНО, вопрос «а всё ли сведено» закрыт.
    - PR #14 (s8r/tail-fixes → develop) смёржен --no-ff, коммит 9fc729d.
      CI ЗЕЛЁНЫЙ, backend-job реально прогнал 2338 passed / 1 xfailed —
      сверено с локальным baseline. Дерево develop после мержа побайтово
      равно дереву s8r/tail-fixes.
      ⚠️ Красный CI 31 июля был НЕ из-за кода: GitHub Actions вообще не
      стартовал job'ы («spending limit»). Лимит сбросился 1 августа.
    - Остальные 25 удалённых веток кода содержатся в develop целиком
      (проверено git merge-base --is-ancestor по origin/*).
      fix/nightly-pause-resume уже удалена из origin — сводить её было
      нельзя, она возвращала networkidle, убранный closeout'ом (gotcha-46).
    - Документация: docs/sprint-8-review свёрнута в рабочую ветку
      (7434f84, конфликт «add/add» разрешён вручную — сохранены ОБА
      блока карточек), рабочая ветка → main --no-ff (a79b11d).
      docs/s7-chart-drawings-backlog сводить НЕЧЕГО: все 219 её
      уникальных строк уже в актуальном changelog побайтово.
    - Попутно: шапки ФТ и ТЗ отстали от таблиц истории (2.9/1.9 против
      3.0/2.0) — выровнены.

    РЕШЕНИЕ ЗАКАЗЧИКА 2026-08-03: main В РЕПОЗИТОРИИ КОДА НЕ
    РАЗМОРАЖИВАТЬ. Единственная интеграционная ветка кода — develop.
    origin/main отстаёт на 377 коммитов и не используется НАМЕРЕННО.
    Вопрос закрыт, в следующих циклах не поднимать.
    (В репозитории ДОКУМЕНТАЦИИ main разморожен 2026-07-30 — там иначе.)

    БЛОК B — шесть замечаний закрыты test-first:
    - B1 дневной отчёт в Telegram занижал unrealized в lot_size раз
      (для SBER/GAZP — в 10). Переведён на общий хелпер; критерий
      приёмки — согласие ТРЁХ потребителей на одних данных (отчёт,
      get_positions, хелпер Circuit Breaker): 500 ₽ у всех, было 50 ₽
      у отчёта. Побочно исправлено: переходящая со вчера открытая
      позиция раньше в unrealized отчёта не входила вовсе.
    - B2 нагрузочный стенд теперь гоняет Circuit Breaker (раньше не звал
      его вовсе). ⚠️ ПОСЫЛКА ПОСТАНОВКИ БЫЛА НЕВЕРНОЙ, вскрыто код-ревью:
      в рантайме user_id в process_signal НЕ передаётся никогда —
      runtime.py зовёт check_before_order сам, а в process_signal шлёт
      user_id=None, чтобы 9 проверок не отработали дважды. Первая версия
      правки завела бы CB внутрь окна @timed_event, то есть мерила бы
      несуществующий путь. Стенд переписан под порядок рантайма, замеры
      пересняты. Фактическая задержка сигнал→ордер (3 повтора, медиана):
      1 сессия 23,7/24,7 мс, 5 — 51,7/79,0, 20 — 183,0/335,5,
      40 — 407,3/776,7. Вывод по бюджету ТЗ НЕ изменился: потолок ~20
      сессий. Ограничение стенда честное: все сессии одного пользователя,
      делят один per-user лок — сериализация максимальная.

      🔴 ГЛАВНОЕ ВСКРЫТОЕ — НЕ ПРОИЗВОДИТЕЛЬНОСТЬ, А СЛЕПОТА МОНИТОРИНГА.
      Метрика trading.signal_to_order в /admin/metrics ПЛОСКАЯ (6–10 мс)
      на всех уровнях 1/5/20/40, потому что очередь за локом Circuit
      Breaker выстаивается ДО декорированной функции. При 40 сессиях
      дашборд покажет 7,7 мс при фактических 407 мс (p95: 9,7 против 777).
      То есть индикатор насыщения бесполезен и создаёт ложное спокойствие
      ровно тогда, когда бюджет ТЗ уже превышен в полтора раза.
      Заведено S8R-METRIC-SIGNAL-TO-ORDER-BLIND (high) — НЕ чинилось.
    - B3 тип TradingDashboard приведён к DashboardResponse + заведена
      СВЕРКА (backend-тест читает types.ts). Мёртвый store-экшен
      fetchDashboard удалён: он не просто не использовался, а был известен
      как вредный для единственного правдоподобного вызывающего.
    - B4 колонка daily_stats.unrealized_pnl удалена миграцией
      e2f3a4b5c6d7 (идемпотентна, downgrade проверен round-trip тестом).
      deployment_guide.md §7 обновлён синхронно.
    - B5 посылка карточки оказалась НЕВЕРНОЙ и это важнее опечатки:
      в paper-торговле комиссия НЕ УДЕРЖИВАЕТСЯ ВООБЩЕ. FAQ описывал
      списание, которого никогда не происходило. Заведена новая карточка.
    - B6 float-дефолты риск-лимитов → Decimal. RED воспроизвёл ровно тот
      TypeError, что ловил микрозамер прошлого цикла.

    НОВЫЕ НАХОДКИ (в backlog, НЕ чинились):
    - S8R-METRIC-SIGNAL-TO-ORDER-BLIND (high) — см. выше, метрика не видит
      ожидание за локом CB. Кандидат на первую задачу следующего цикла:
      без неё нельзя доверять ни одному будущему замеру производительности.
    - S8R-PAPER-NO-COMMISSION (medium) — paper не удерживает комиссию,
      а бэктест её вычитает, поэтому результат paper систематически
      оптимистичнее бэктеста. Нужно решение заказчика: брать ставку из
      настроек брокера или из параметров сессии.
    - S8R-DAILY-STATS-IDLE-SESSION-HIDDEN (low) — сессия без сегодняшних
      сделок выпадает из дневного отчёта вместе с открытой позицией.
    - S8R-UNIT-TESTS-REACH-NETWORK (medium) — _resolve_lot_size без свежего
      кэша Instrument делает реальный HTTP к MOEX ISS, поэтому тесты
      test_engine_sandbox_flow.py уходят в сеть. ВОСПРОИЗВЕДЕНО: полный
      прогон дал 1 failed (test_paper_does_not_call_adapter), повтор того
      же прогона — 2352 passed, файл изолированно — 13 passed. Флейк
      порядко/таймингозависимый. Маскирует настоящие регрессии в CI.

    КОД-РЕВЬЮ (5 независимых ревьюеров): найден 1 РЕАЛЬНЫЙ дефект в моей
    же свежей правке — B2 чинился по неверной посылке постановки. Два
    ревьюера независимо показали, что runtime зовёт process_signal с
    user_id=None намеренно. Исправлено, замеры пересняты. Плюс уточнена
    неточность моего комментария про переходящую позицию.

    Гейты: pytest 2352 passed / 1 xfailed / 0 failed (было 2338, +14
    новых), vitest 850/124 (было 851 — минус удалённый тест мёртвого
    экшена, новый baseline 850), tsc 0, eslint 0, ruff 0, mypy Success
    (177 файлов), bandit 0 medium+, E2E 162 passed / 3 skipped / 0 failed
    одним прогоном. Stack Gotchas 52, INDEX v17 — новых нет.

  ЗЕЛЁНЫЙ CI, НАБЛЮДАЕМОСТЬ И ОСТАТОК НАХОДОК — ВЫПОЛНЕНО 2026-08-03
  (ветка s8r/ci-green-2026-08 от develop 7c5a718; см. backlog, раздел
  «Зелёный CI, наблюдаемость и остаток находок»). Sprint 9 НЕ стартовать.
  Ответы заказчика: Q1=b, Q2=a, Q3=a, Q4=c (ретроактивно нет), Q5=a,
  Q6=все, Q7=a, Q8=b, Q9=рекомендованные, Q10 = пуш по команде.

    БЛОК 1 — ЗЕЛЁНЫЙ CI.
    - PR #15 (s8r/backlog-cleanup-2026-08 → develop) смёржен --no-ff,
      коммит 7c5a718. CI зелёный, backend-job РЕАЛЬНО прогнал тесты:
      2352 passed / 1 xfailed — совпало с локальным baseline.
    - Q1=b: nightly ПОДНИМАЕТ backend (deps + alembic upgrade head +
      uvicorn + посев e2e_auth через /auth/setup). Две неочевидности:
      DEBUG=true обязателен (иначе auth-cookie уходят с флагом Secure и
      браузер по http их не сохраняет — противоположно ci.yml), и
      LOGIN_RATE_LIMIT_PER_MINUTE=1000 (штатные 5/мин рассчитаны на
      человека; сюита логинится 6 раз, а retries=2 умножает втрое →
      429 выглядел бы как дефект продукта). При падении job выкладывает
      лог backend'а артефактом.
    - Q2=a: autouse-фикстура режет исходящий httpx во всех unit-тестах.
      Вскрыла 22 теста в ЧЕТЫРЁХ файлах (постановка ожидала 13 в одном).
      Все закрыты посевом кэша Instrument. RED 12 failed → GREEN 0 failed.
      lot_size=1 в посеве — фактический ответ ISS (совпадает с выводом
      C2 от 2026-07-31: и ISS, и T-Invest отдают для SBER lot=1).

    БЛОК 2 — НАБЛЮДАЕМОСТЬ (Q3=a). Заведена ВТОРАЯ метрика
    trading.signal_to_order_full (полное окно, включая ожидание за локом
    Circuit Breaker); старая не тронута — исторические замеры блока F
    остаются сопоставимыми. Новый контекстный менеджер timed_block:
    декоратором эту границу задать нельзя. На /admin/metrics полное окно
    выводится ПЕРВЫМ (доп. вопрос Q3 остался без ответа — решение
    принято исполнителем).
      Замеры (3 прогона, медиана): при 40 сессиях старая метрика
      7,2 / 9,0 мс, новая 407,2 / 764,4 мс при факте 406,9 / 764,4 мс.
      Новая совпадает с секундомером стенда — граница проведена верно.
      Вывод по бюджету ТЗ §4 не изменился (потолок ~20 сессий);
      изменилось то, что это видно на дашборде.

    БЛОК 3 — ФУНКЦИОНАЛЬНЫЕ ПРАВКИ.
    - Q4: paper удерживает комиссию по ставке сессии (новое поле
      commission_pct, миграция b7c8d9e0f1a2, поле «Комиссия, %» в модалке
      запуска, дефолт 0,05 % — как у бэктеста). Удержание с КАЖДОЙ
      стороны, включая закрытие по SL/TP. Колонка live_trades.commission
      впервые получила писателя. Критерий приёмки выполнен НА ЧИСЛАХ:
      backtrader 101 949,00 ₽ против paper 101 949,00 ₽, расхождение 0,00.
      Инвариант BE-TRAD-06 уточнён: Δequity == trade.pnl − commission
      (при нулевой ставке вырождается в прежний). Ретроактивно НЕ
      удерживаем — дефолт в модели ноль.
    - Q5: дневной отчёт включает сессии с открытой позицией без
      сегодняшних сделок. Сессия без позиций строки не получает,
      итог не задваивается. RED 2 failed → GREEN 4 passed.

    БЛОК 4 — МЕЛОЧИ (Q6 = все). noqa убрана (ruff без предупреждений);
    версии actions СВЕРЕНЫ через GitHub API, а не по догадке (checkout@v7,
    setup-node@v7, setup-python@v7, cache@v6, upload-artifact@v7,
    pnpm/action-setup@v6); в ФТ сноска про удалённый PositionTracker.

    ⚠️ ДЕФЕКТ, ПОЙМАННЫЙ СОБСТВЕННЫМ ПРОГОНОМ: первая версия миграции
    получила id a1b2c3d4e5f6, уже занятый другой ревизией. Alembic молча
    завёл вторую голову — 6 failed в тестах миграций. Переименовано в
    b7c8d9e0f1a2, добавлен round-trip тест. Урок: после ручного id —
    обязательно alembic heads.

  РАНЕЕ (2026-07-30): коммиты по итогам цикла.
    - Удалить мёртвую ветку (команда агенту заблокирована permission-правилом):
      git -C Develop branch -D s8r/merge-to-develop
      Безопасность проверена: её единственный коммит вне develop — merge,
      чьё разрешение конфликта побайтово совпадает с origin/develop.
    - Worktree auth-hardening и основной чекаут Develop/ (на p1/wave2-backend)
      — решение не принималось.
    - Старт Sprint 9 — НЕ стартовать (решение заказчика).

  РЕШЕНО ЗАКАЗЧИКОМ 2026-07-30:
    - Ветка s8r/merge-to-develop удалена.
    - Коммиты сделаны: код s8r/tail-fixes 2f1a180, документация
      docs/backlog-006-strategy-builder a598e7f. НЕ запушены.
    - ПОТОЛОК ПРОИЗВОДИТЕЛЬНОСТИ РАЗДЕЛЁН НАДВОЕ. Цель ТЗ «signal→order
      p95 < 500 мс» держится до ~20 одновременных сессий, при 40
      нарушается в 1,7×. Причина архитектурная: у SQLite один писатель,
      БД в WAL с busy_timeout=30000, поэтому конкурирующие транзакции
      ЖДУТ, а не падают (деградация тихая, в виде задержки).
        * Переход на более производительную СУБД → SPRINT 9, не трогаем.
        * Сокращение пишущих транзакций внутри текущей архитектуры →
          ТЕКУЩИЙ ЦИКЛ, три меры (блок F постановки):
            F1 — схлопнуть два commit в один на paper-пути;
            F2 — DailyStat через атомарный upsert вместо read-then-write;
            F3 — убрать лишние refresh (кандидат, требует проверки).
          Требование заказчика: реализовать все три и ОЧЕНЬ ТЩАТЕЛЬНО
          проверить, что ничего не сломалось, в т.ч. Playwright и E2E.
      Не противоречит решению от 2026-06-11 «багфиксы — в цикле приёмки,
      не в S9»: миграция СУБД это развитие, сокращение транзакций —
      доведение.
      ⚠️ Обязательный порядок: замер «до» → профилирование → фиксы →
      замер «после». Раскладку по конкретным записям НИКТО не
      профилировал (вывод получен косвенно). Измерения сняты в paper —
      без gRPC к брокеру, то есть это ПОЛ, а не полное время. Если
      выигрыш не подтвердится замером — меру откатить.
      ⚠️ E2E идёт на моках и backend'ову семантику событий НЕ проверяет:
      зелёный прогон сам по себе не доказывает, что F1 ничего не сломал.
      Нужна живая проверка на стенде через Playwright.
    - Четыре новые находки чинятся в следующем цикле, не откладываются.
      Постановка — Sprint_8_Review/prompt_s8r_tail2.md, блок D.
      Порядок работы в следующем цикле: D → E → F.

  ОСТАЁТСЯ ПРОВЕРИТЬ В ПРОДЕ (не задачи цикла, уже в backlog):
    - живые p50/p95 «сигнал→ордер», «Telegram-команда», «загрузка дашборда»
      под нагрузкой — Dash сейчас на mock-данных;
    - повтор S8.7 «реальная сделка → уведомление в 3 канала» в торговые часы;
    - развёртывание с нуля по deployment_guide.md — миграция d1e2f3a4b5c6 чинила
      ровно этот сценарий, но живой прогон установки на чистой машине не делался;
    - разовый drain paper-сессий при выкатке (deployment_guide §7).

ИСТОРИЯ: Sprint 8 — 🏁 ЗАКРЫТ (2026-05-13). M4 Production-ready достигнут.

  Sprint 8 закрыт за 2 рабочих дня (12-13.05) в формате 4-волнового спринта:
    W0 ARCH-design (1 день) → W1 (4 потока) → W2 (4 потока + QA) → W3 (4 потока) → 8.R.

  ARCH 8.R вердикт: PASS WITH NOTES.
    - 0 блокеров production rollout.
    - 18 carry-over карточек для W4 (6 medium + 11 low + 2 informational).
    - Все non-blockers.

  M4 Production-ready критерии — выполнение:
    1. Coverage ≥ 80% по каждому модулю          ✅ 84.83% TOTAL + CI gate
    2. Security audit                              ✅ 3 high закрыты + bandit/safety в CI
    3. Performance testing                         ⚠️ инфра готова (@timed_event), p95 → W4 (S8R-W4-PERF-BASELINE-MEASUREMENTS)
    4. E2E регрессия + 6 missing spec'ов          ✅ 158 passed + 5 skipped → W4 (S8R-W4-E2E-ANALYTICS-UNSKIP)
    5. Закрытие S8 backlog                         ✅ medium-high 100%, medium 90%+
    6. UX финальный юзабилити-тест                 ✅ 6 сценариев + 12 скриншотов
    7. Документация                                ✅ deployment_guide v1.0 + FT v2.5 + TS v1.5
    8. 8.R финальное ARCH-ревью + sign-off         ✅ PASS WITH NOTES

  Финальные тестовые метрики:
    - Backend pytest: 1490 passed / 0 failed @ 84.83% coverage
    - Frontend vitest: 558 passed / 2 pre-existing flaky
    - Playwright nightly: 158 passed / 5 skipped / 1 flaky
    - Frontend lint: 0 errors / 0 warnings (--max-warnings 0)
    - Frontend tsc + Backend ruff + mypy: 0 issues
    - Bandit: 0 medium+ / Safety: 1 documented CVE

СЛЕДУЮЩЕЕ ДЕЙСТВИЕ: Коммит / push / тег

  1. Заказчик подтверждает финальные коммиты в обе ветки:
     - test-репо (docs/sprint-8): документация W3 + 4 W3 reports + ARCH report
       + sprint_state + changelog + project_state + ui_checklist + screenshots + ФТ/ТЗ/dev_plan.
     - Develop-репо (s8/sprint-8): W3 код (lint cleanup + status enum drift + paused filter
       + bg autocollapse + health WS + Histogram tooltip + dashboardFilters refactor) +
       OPS (Docker compose + Dockerfile + nginx + launchd + CI gate + Node 24) +
       6 stack_gotchas (+ gotcha-32 W3) + INDEX + .coveragerc + CLAUDE.md polish + INSTALL.md.
  2. Push'ы на origin (после подтверждения).
  3. Опционально: создать тег `v1.0-m4-production-ready` (по команде заказчика).

ВЕТКИ НА КОНЦЕ S8:
  - Корневой Test: docs/sprint-8 (HEAD после W3 финализации).
  - Develop/: s8/sprint-8 (HEAD после W3 финализации).

W4 ✅ ЗАВЕРШЕНО (2026-05-13): 12/18 carry-over + 1 partial.
W5 ✅ ЗАВЕРШЕНО (2026-05-13): оставшиеся 7/7 закрыты внутри текущего спринта:
  - S8R-W5-DOCKER-COMPOSE-VALIDATE — BLOCKED (нет docker CLI; смок при первом деплое).
  - S8R-W5-PLAYWRIGHT-NIGHTLY-RERUN — 160 passed / 1 flaky / 3 skipped.
  - S8R-W5-TEST-EVENT-DELIVERY-FIX-FIXTURES — passthrough fixture, 21 passed.
  - S8R-W5-COV-MARKET-DATA-SERVICE — 78% → 83%.
  - S8R-W5-COV-STRATEGY-SERVICE — 68% → 97%.
  - S8R-W5-PERF-BASELINE-MEASUREMENTS — pytest-benchmark + 4 теста.
  - S8R-W5-MULTICURRENCY-TOGGLE — Mantine SegmentedControl RUB/USD.

СЛЕДУЮЩЕЕ ДЕЙСТВИЕ: W5 push + тег update
  1. Push W5 в обе ветки (docs/sprint-8 + s8/sprint-8).
  2. Тег v1.0-m4-production-ready — либо переместить на W5-коммит (force-push),
     либо создать v1.1-m4-production-ready (по решению заказчика).
  3. Sprint_8_Review — финальная приёмка решений, без переносов.
```

## Ключевые решения (кросс-спринтовые)

_Решения, влияющие на несколько спринтов:_

| # | Дата | Решение | Влияет на | Принято кем |
|---|------|---------|-----------|-------------|
| 1 | 2026-03-24 | Sidebar сворачиваемый 240→60px | S1-S8 | Заказчик |
| 2 | 2026-03-24 | Footer с динамическим статус-баром 32px | S1-S2 | Заказчик |
| 3 | 2026-03-24 | Таблица с раскрываемыми строками (Вариант Б) | S1-S3 | Заказчик |
| 4 | 2026-03-24 | Тикеры с цветными иконками | S1 | Заказчик |
| 5 | 2026-03-27 | Бэктест нельзя запустить если: код устарел (блоки ≠ код) ИЛИ код содержит ошибки. Кнопка «Запустить бэктест» disabled + tooltip с причиной | S4-S5 | Заказчик |

## Обязательные проверки будущих спринтов

### S7 — ARCH-задача: подключение оставшихся event_type к runtime

После завершения всех DEV-задач S7 архитектор **обязан** проверить, что следующие 5 типов уведомлений подключены к реальным runtime-событиям через `create_notification`:

| event_type | Что нужно | Источник события |
|------------|-----------|-----------------|
| `trade_opened` | EVENT_MAP: маппинг на открытие позиции | `trading/runtime.py` или `engine.py` |
| `partial_fill` | Частичное исполнение ордера | `trading/engine.py` → OrderManager |
| `order_error` | Ошибка выставления ордера | `trading/engine.py` → OrderManager |
| `all_positions_closed` | Все позиции закрыты | `trading/engine.py:681` (event уже есть, нет `create_notification`) |
| `connection_lost` / `connection_restored` | Потеря/восстановление gRPC-соединения | `broker/tinvest/multiplexer.py` (reconnect loop) |

Механизм доставки (in-app + Telegram + Email) работает для всех 13 типов — подтверждено тестом `test_dispatch_all_events.py` (14 passed). Нужно только подключить источники.

### S8 Review — обязательный чеклист: верификация всех обработчиков событий

В рамках Sprint_8_Review (M4: Production) **включить** следующую проверку:

- [ ] Все 13 event_type из `NotificationSettingsPage` реально генерируют уведомления при соответствующих runtime-событиях
- [ ] Для каждого event_type: включить Telegram + Email в настройках → вызвать событие → проверить доставку во все 3 канала
- [ ] Тест `test_dispatch_all_events.py` проходит (unit — механизм доставки)
- [ ] E2E или интеграционный тест: реальный сценарий (бэктест → notification → Telegram/Email) работает

### Post-Sprint — планы на развитие

Подробные описания вынесены в `Спринты/Планы на развитие/`. Краткий реестр: [README.md](Планы на развитие/README.md).

С 2026-10-23 действующий план — **сводный план 008** (`Планы на развитие/008_unified_plan/008_unified_plan.md`):
пакет решений 007 плюс несделанное из планов 001–006 (новые пункты C5 — интерфейс Circuit Breaker, B15 — позиционные
блоки, дефект 14 — расчёты T+1); планы 001–007 перенесены в `Планы на развитие/Архив/`. Сроки и разбивка на циклы —
при планировании.

## Технический долг

_Накапливается по мере продвижения, берётся из sprint_report.md:_

| # | Спринт | Описание | Приоритет | Статус |
|---|--------|----------|-----------|--------|
| 1 | S1 | Footer со статическими данными | Low | Отложено (не критично) |
| 2 | S4 | 30+ E2E тестов S4 падают | ~~High~~ | ✅ **Закрыт S5R.4** (DEV-1 волна 2, 102 passed / 0 failed после closeout) |
| 3 | S5 | Реальные позиции/операции T-Invest | ~~Medium~~ | ✅ **Закрыт S5R.3** + S5R closeout #9 (FIGI source-правило вместо ticker) |
| 4 | S5 | Live Runtime Loop не замкнут | ~~High~~ | ✅ **Закрыт S5R.2** (DEV-2, `runtime.py:374` — единственная production-точка `process_candle`) |
| 5 | S1-S5 | CI красный 11+ дней | ~~High~~ | ✅ **Закрыт S5R.1** (DEV-1 волна 1+1b, зелёный CI, 13 Stack Gotchas) |
| 6 | S5R closeout | Schema drift в БД (forward model drift) | ~~Medium~~ | ✅ **Закрыт S5R closeout #11** (миграция `0896e228f3ed_schema_drift_sanitizer`) |
| 7 | S5R closeout | E2E зависимость от seed user `sergopipo` | ~~Medium~~ | ✅ **Частично закрыт S5R closeout #10** (5 тестов на моках, остальные ~40 — `S5R-E2E-MOCKS-EXPANSION` в S6) |
| 8 | S5R closeout wave 3 | BacktestResultsPage: кнопка «Запустить торговлю» — заглушка без onClick | ~~Medium~~ | ✅ **Закрыт S5R closeout #12** (подключён LaunchSessionModal с предзаполнением из бэктеста, CSV/PDF → disabled + tooltip про Sprint 7) |
| 9 | S5R closeout wave 3 | tinvest_stream бесконечный reconnect (`'MarketDataStreamService' object has no attribute 'candles'`) | ~~High~~ | ✅ **Закрыт S5R closeout #13** (правильный API `market_data_stream(request_iterator)` через SubscribeCandlesRequest, Gotcha 4 соблюдён) |
| 10 | S5R closeout wave 3 | iss_tail_fetch offset-naive vs offset-aware compare | ~~Low~~ | ✅ **Закрыт S5R closeout #14** (нормализация timestamps ISS к naive UTC) |

**Текущий High-долг: 0.** Все блокеры, выявленные до S5R и в ходе 3 волн closeout, закрыты полностью.

## Перенесённые задачи

_Все 4 перенесённые задачи из S4/S5 закрыты в Sprint_5_Review 2026-04-14:_

| # | Из спринта | Задача | Перенесена в | Статус |
|---|------------|--------|-------------|--------|
| 1 | S4 (техдолг #2) | E2E S4 fix | Sprint_5_Review | ✅ закрыта (S5R.4) |
| 2 | S5 (техдолг #3) | Реальные позиции T-Invest | Sprint_5_Review | ✅ закрыта (S5R.3) |
| 3 | S5 (техдолг #4) | Live Runtime Loop | Sprint_5_Review | ✅ закрыта (S5R.2) |
| 4 | — (новый 14.04) | CI cleanup | Sprint_5_Review | ✅ закрыта (S5R.1) |

## Промежуточные ревью

| Ревью | После спринтов | Milestone | Статус | Отчёт |
|-------|---------------|-----------|--------|-------|
| Sprint_2_Review | S1 + S2 | M1: Каркас | ✅ завершён | Sprint_2_Review/backlog.md |
| Sprint_4_Review | S3 + S4 | M2: Бэктест | ✅ завершён | Sprint_4_Review/backlog.md |
| **Sprint_5_Review** | S5 (внеплановое) | — (стабилизация M3) | **✅ завершён (PASS WITH NOTES)** | **Sprint_5_Review/arch_review_s5r.md** |
| **Sprint_6_Review** | S5 + S6 | **M3: Торговля + Notifications** | **✅ завершён (PASS, 2026-04-24)** | **Sprint_6_Review/code_review.md** |
| **Sprint_7_ARCH (7.R)** | **S7** | **M3 Phase 1 feature-complete** | **✅ завершён (PASS WITH NOTES, 2026-04-26)** | **Sprint_7/arch_review_s7.md** |
| **Sprint_8_Review** | S7 + S8 | **M4: Production** | **✅ завершён (PASS WITH NOTES, 2026-07-26; пять волн доведения, backlog закрыт полностью 2026-07-29)** | **Sprint_8_Review/backlog.md** + `acceptance_checklist.md` |

## Milestones

| Milestone | Спринт | Статус | Критерии |
|-----------|--------|--------|----------|
| M1: Каркас | S1 | ✅ | Auth, дашборд, CI, 68 тестов |
| M2: Бэктест | S4 | ✅ | Стратегия → бэктест → результаты. Ревью: 21/28 задач исправлено, 7 отложено |
| M3: Paper Trading + Notifications | S5 + S6 + Sprint_6_Review | ✅ (2026-04-24) | Paper+Real Trading + Circuit Breaker + Bond НКД + Tax FIFO + Notifications (Telegram/Email/In-app) + Recovery + Graceful Shutdown. 945 тестов + 119 E2E. ARCH: PASS |
| **M3 Phase 1 feature-complete** | **S7** | **✅ (2026-04-26)** | **Версионирование стратегий, Grid Search, экспорт CSV/PDF, drawing tools, дашборд-виджеты, first-run wizard, backup/restore, AI слэш-команды, аналитика бэктеста, фоновые бэктесты, WS-сессии, 5 новых event_type, Telegram callbacks. 1279 unit-тестов (885 backend + 394 frontend) + 136 E2E. ARCH 7.R: PASS WITH NOTES.** |
| **M4: Production-ready** | **S8** | **✅ (2026-05-13)** | **Coverage 84.83% + CI gate, 3 high security fixes (HEADERS/TG-XSS/Email-XSS) + bandit/safety, performance instrumentation `@timed_event`, admin role + Plotly Dash, Docker compose + launchd + Cloudflare Tunnel, deployment_guide v1.0, 1490 backend + 558 vitest + 158 Playwright. ARCH 8.R: PASS WITH NOTES, 0 блокеров.** |

---

## Ссылки

| Документ | Путь |
|----------|------|
| Функциональные требования | Документация по проекту/functional_requirements.md |
| Техническое задание | Документация по проекту/technical_specification.md |
| План разработки | Документация по проекту/development_plan.md |
| Контекст для агентов | Develop/CLAUDE.md |
| Текущий спринт (детали) | Sprint_N/sprint_state.md |

---

## Как продолжить работу (инструкция для новой сессии)

1. Прочитай **этот файл** — пойми, на каком мы спринте
2. Перейди в папку текущего спринта → прочитай **sprint_state.md** — пойми, на каком мы шаге
3. Если нужен порядок работы → прочитай **execution_order.md**
4. Если нужен контекст проекта → прочитай **Develop/CLAUDE.md**
5. Выполни следующее действие из sprint_state.md
