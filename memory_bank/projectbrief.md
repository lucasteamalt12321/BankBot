# Project Brief — LTHub (LucasTeam Hub)

## Цели проекта

Telegram-бот-агрегатор для автоматического отслеживания игровой активности и начисления банковских монет. Объединяет несколько игровых платформ в единую экосистему с общей валютой (банковские монеты).

## Рамки проекта

- Главный production focus: безопасный парсинг игровых сообщений и начисление банковских очков.
- Priority platforms for current webhook phase: GD Cards, Shmalala, Гуся Cards; True Mafia/Bunker RP остаются legacy/secondary до отдельного подтверждения.
- Единый баланс, история транзакций и базовая админка для управления начислениями.
- Production HF runtime должен перейти на Telegram webhook вместо polling.
- Shop, games, D&D, BridgeBot, VK Bot, watch/ADB/ntfy realtime flows исключаются из ближайшего production runtime scope по решению пользователя.
- Парсинг должен оставаться защищённым: только по реальному Telegram reply; ручной paste fallback запрещён из-за риска накрутки.

## Репозиторий

https://github.com/lucasteamalt12321/BankBot

## Точка входа

HF production: `run_bot.py` → Flask webhook endpoint → `TelegramBot.initialize_for_webhook()`.

Local/dev polling fallback: `bot/main.py` → `TelegramBot.run()`.

---

## Project Deliverables

> Канонический источник процента выполнения (правило `AGENTS.md`). Раздел содержит **единственный** список deliverables с суммой весов ровно `100`. Допустимые статусы: `pending` / `in_progress` / `completed` / `blocked`; процент считается только по строкам со статусом `completed`. Всё, что находится **ниже** этого раздела (детализация по фазам, `Additional Tasks`, `Next Tasks`, `Testing Strategy`), — историческая детализация и в расчёте процента не участвует.
>
> Веса дробные намеренно: мелкие блоки получают доли процента, чтобы сумма блока была ровно `100` без искусственного округления.

| ID | Deliverable | Status | Weight |
|----|-------------|--------|--------|
| B01 | Ядро инфраструктуры (конфиг, слои, БД/PostgreSQL, HF webhook runtime, парсинг E2E) | completed | 15 |
| B02 | Web Portal — перенос функций бота в веб (WEB-00…WEB-11) | completed | 13 |
| B03 | Canon Module (CANON01/02/03: `core/canon`, заявки, аудио) | completed | 7 |
| B04 | Emperors Module (EM-01…EM-TEST) | completed | 3 |
| B05 | GD Module (GD-01…GD-08, GD-TEST) | completed | 6 |
| B06 | Chess Module (CH-01…CH-06, CH-TEST) | completed | 2 |
| B07 | Universe Module (UN-01…UN-04; UN-TEST открыт) | in_progress | 2 |
| B08 | AI Module (AI-01…AI-05; AI-TEST открыт) | in_progress | 3 |
| B09 | AI Chat — reply/mention (AIC-01…AIC-08) | completed | 2 |
| B10 | Mom Module (MOM-01…MOM-05; MOM-TEST открыт) | in_progress | 3 |
| B11 | Family Budget Module (BGT-01…BGT-10; BGT-TEST открыт) | in_progress | 5 |
| B12 | VK Mini App — Budget UI (альтернатива Vercel) | in_progress | 1 |
| B13 | School Project (SCH-01…SCH-05) | completed | 1.5 |
| B14 | OGE Center — подготовка к ОГЭ по 5 предметам (OGE-00…OGE-12, OGE-FULL) | completed | 11 |
| B15 | General Statistics Module (STAT-01…STAT-04) | completed | 3.5 |
| B16 | Code Explainer (CODE-01…CODE-TEST) | in_progress | 3 |
| B17 | Bug Hunt & Hardening (BH-01…BH-08) | completed | 3 |
| B18 | Profiles & Friends (FND-01…FND-03) | completed | 3 |
| B19 | Freemium-гейтинг 67/33 (FRE-01…FRE-09) | completed | 3 |
| B20 | BUGHUNT Phase 11 — баг-хант + закрытие долгов (BUG-01…BUG-12) | completed | 3.5 |
| B21 | LTHUB Tunnel — обход блокировки Vercel (TUN-01…TUN-08) | in_progress | 1.5 |
| B22 | Post-Review Cleanup (T01…T07) | completed | 1 |
| B23 | Repo History Reader — читалка истории репозиториев (RH-01…RH-04; RH-TEST открыт) | in_progress | 1.5 |
| B24 | Personal AI Key — личный API-ключ нейросети (AIKEY-01…AIKEY-05; AIKEY-TEST открыт) | in_progress | 1 |
| B25 | Google OAuth — вход/регистрация через Google (GOOG-01…GOOG-03; GOOG-TEST открыт) | in_progress | 1 |
| B26 | GD Search Bot Integration — API топ-50 + текст для Telegram (GDSEARCH-01…02; GDSEARCH-BOT открыт) | in_progress | 0.5 |
| — | **Итого** | | **100** |

**Канонический прогресс проекта: 77.5 / 100 (77.5%).**

Остальные `22.5` веса — блоки `in_progress`: код в них реализован, но открыты manual-тестирование, полировка или отдельные пункты (UN-TEST, AI-TEST, MOM-TEST, BGT-TEST, TUN-08, Code Explainer 90/100, VK Mini App, RH-TEST, GOOG-TEST, GDSEARCH-BOT). Модуль «Редактор Python» (Phase 10) удалён из проекта и в расчёт не входит.

> Ребаланс 2026-11-16: под новый блок B23 (вес `1.5`) уменьшены веса `in_progress`-блоков B12 (`1.5→1`), B16 (`3.5→3`), B21 (`3.5→3`); сумма осталась `100`, канонический прогресс не изменился.
>
> Ребаланс 2026-11-17: под новый блок B24 (вес `1`) уменьшены веса `in_progress`-блоков B11 (`6→5.5`), B21 (`3→2.5`); сумма осталась `100`, канонический прогресс не изменился.
>
> Ребаланс 2026-11-18: под новый блок B25 (вес `1`) уменьшены веса `in_progress`-блоков B11 (`5.5→5`), B21 (`2.5→2`); сумма осталась `100`, канонический прогресс не изменился.
>
> Ребаланс 2026-11-29: под новый блок B26 (вес `0.5`) уменьшен вес `in_progress`-блока B21 (`2→1.5`); сумма осталась `100`, канонический прогресс не изменился. B26: GDSEARCH-01 (API) и GDSEARCH-02 (текст/Telegram-разбиение/кеш/лимиты) завершены, GDSEARCH-BOT (сторона `@GD_SearchBot`) открыт.

---

## Историческая детализация по фазам (не участвует в расчёте процента)

### Phase 1: Core Infrastructure (историческая детализация; внутри фазы 100/100)

| ID | Deliverable | Status | Weight |
|----|-------------|--------|--------|
| D01 | Централизованная конфигурация (Pydantic Settings) | completed | 5 |
| D02 | Вынос конфиденциальных данных в env | completed | 5 |
| D03 | Разделение зависимостей (requirements) | completed | 4 |
| D04 | Исправление импортов | completed | 3 |
| D05 | Слой репозиториев (Repository pattern) | completed | 7 |
| D06 | Service layer (бизнес-логика из handlers) | completed | 5 |
| D07 | Рефакторинг bot.py на модули | completed | 5 |
| D08 | Middleware обработки ошибок | completed | 5 |
| D09 | Graceful shutdown | completed | 4 |
| D10 | ParserRegistry + production E2E парсинг игровых сообщений | completed | 5 |
| D11 | Блокировки балансов + Unit of Work | completed | 5 |
| D12 | Connection pooling | completed | 3 |
| D13 | Аудит SQL injection | completed | 5 |
| D16 | Аудит и очистка неиспользуемого кода | completed | 4 |
| D17 | Объединение дублирующихся парсеров | completed | 3 |
| D18 | E2E тесты основных сценариев парсинга и банка | completed | 5 |
| D19 | Тесты безопасности (SQL injection, race conditions) | completed | 3 |
| D20 | Coverage 80%+ | completed | 3 |
| D21 | Документация (README, DEPLOYMENT.md, диаграммы) | completed | 2 |
| D22 | Docstrings Google style | completed | 2 |
| D23 | Persistent PostgreSQL/Supabase production storage | completed | 9 |
| D24 | HF webhook runtime baseline + production diagnostics | completed | 8 |

**Phase 1 Sum: 100/100 completed** (D18 завершён).

**Legacy note:** ранняя копия `docs/memory-bank/projectbrief.md` содержала устаревший список с ручным парсингом, SQLite-only runtime и shop/games/D&D как активным scope. Эти сведения не являются каноном. Bridge/VK остаются в репозитории как legacy/compatibility-код, но не учитываются как production deliverables текущего webhook-first BankBot.

### Phase 2: Feature Expansion (новые модули)

#### 🎮 Geometry Dash Module (30%)

| ID | Deliverable | Status | Weight |
|----|-------------|--------|--------|
| GD-01 | Схема и таблицы Supabase (levels, submissions, player_stats, level_completions) | completed | 5 |
| GD-02 | Команда /submit (заявка на прохождение) | completed | 4 |
| GD-03 | Админ-панель /moderate (модерация заявок) | completed | 5 |
| GD-04 | Логика сложности (хардест и топ-100) | completed | 4 |
| GD-05 | Команды статистики (/leaderboard, /my_stats, /player_stats) | completed | 5 |
| GD-06 | Админ-команды (/add_level, /set_level_position) | completed | 4 |
| GD-07 | Интеграция с GD API (gd.py, /gd_user, /gd_level) | completed | 3 |
| GD-08 | **Co-op прохождения на 2 игроков:** ник напарника в форме `/gd`, общий пруф, атрибуция обоим по GD-нику из одобренных заявок, бейдж co-op в профиле и на странице уровня (только веб) | completed | 3 |
| GD-TEST | Тестирование GD Module (unit + integration + manual) | completed | 3 |

**GD Module: 36/36 (100%)** — co-op (GD-08) добавлен 2026-10-02 как новый пункт ТЗ и закрыт в тот же день (`8565d04`, 21 тест). До него модуль был 33/33.

---

#### ♟ Chess Module (20%)

| ID | Deliverable | Status | Weight |
|----|-------------|--------|--------|
| CH-01 | Схема и таблица Supabase (chess_accounts, user_coins) | completed | 2 |
| CH-02 | Команда /chess_link <ник> (привязка Lichess аккаунта) | completed | 3 |
| CH-03 | /chess_rating и /chess_stats (базовые версии) | completed | 4 |
| CH-04 | /puzzle и /chess_puzzle (задача с изображением доски) | completed | 5 |
| CH-05 | Puzzle rewards: награды монетами за решение задач | completed | 3 |
| CH-06 | History: история решённых задач | completed | 2 |
| CH-TEST | Тестирование Chess Module (manual + integration) | completed | 2 |

**Chess Module: 21/21 (100%)**

---

#### 🌟 Universe Module (14%)

| ID | Deliverable | Status | Weight |
|----|-------------|--------|--------|
| UN-01 | Схема и таблицы Supabase (infection_status, daily_prayer_log) | completed | 4 |
| UN-02 | Команды /infect, /tea, /daily_prayer | completed | 4 |
| UN-03 | /generate_prayer — генерация молитв через AI (уже реализовано в AI Module) | completed | 4 |
| UN-04 | Переработка заражения: подмена сообщения заражённого на «Имя:\n<текст с тиками» + автоответ бота на вопрос «что это такое» | completed | 2 |
| UN-TEST | Тестирование Universe Module (manual) | pending | 2 |

**Universe Module: 14/16 (87.5%)**

---

#### 🤖 AI Module (17%)

| ID | Deliverable | Status | Weight |
|----|-------------|--------|--------|
| AI-01 | AI Manager с поддержкой нескольких провайдеров | completed | 5 |
| AI-02 | /chat <персонаж> <текст> — диалог с олеговирусом/чаем | completed | 3 |
| AI-03 | /generate_prayer — генерация молитв | completed | 3 |
| AI-04 | /ask_canon <вопрос> — вопросы по канону | completed | 2 |
| AI-05 | /ai_model <название> — выбор модели | completed | 2 |
| AI-TEST | Тестирование AI Module (manual) | pending | 2 |

**AI Module: 15/17 (88%)**

---

#### 💬 AI Chat — Reply & Mention Mode (8%)

Новый модуль: AI-ответы на реплаи и @упоминания бота. Заменяет команду `/chat`.

| ID | Deliverable | Status | Weight |
|----|-------------|--------|--------|
| AIC-01 | Кэширование BOT_ID при старте (getMe) | completed | 1 |
| AIC-02 | Характер пользователя в user_preferences (preferred_character) | completed | 1 |
| AIC-03 | Обнаружение реплаев на сообщения бота (reply_to.from.id == BOT_ID) | completed | 1 |
| AIC-04 | Обнаружение @упоминаний бота (entities type=mention) | completed | 1 |
| AIC-05 | AI-роутинг: построение prompt по характеру + call_ai_api() | completed | 1 |
| AIC-06 | Команда /character — выбор характера для пользователя | completed | 1 |
| AIC-07 | Команда /character_all — глобальный характер (только админы) | completed | 1 |
| AIC-08 | Удаление /chat, обновление справки /start | completed | 1 |

**AI Chat Module: 8/8 (100%)**

---

#### 🧑‍🏫 Mom Module (21%)

| ID | Deliverable | Status | Weight |
|----|-------------|--------|--------|
| MOM-01 | Веб-приложение: экран чтения (6 предложений) | completed | 6 |
| MOM-02 | Веб-приложение: экран вопросов (проверка ответов) | completed | 3 |
| MOM-03 | Backend: /reading_generate с HF API и fallback | completed | 5 |
| MOM-04 | UI: регулировка шрифта, печать единым листом | completed | 5 |
| MOM-05 | Дополнительные улучшения (озвучивание, статистика) | completed | 1 |
| MOM-TEST | Тестирование Mom Module (manual + frontend) | pending | 2 |

**Mom Module: 20/22 (91%)**

**Функциональность:**
- 6 простых предложений (3-4 слова каждое)
- 2-3 вопроса по содержанию с проверкой ответов
- Возврат к чтению без потери прогресса
- Печать одним листом (предложения + вопросы с пустыми строками)
- Регулировка шрифта (36-48px, сохранение в localStorage)
- Генерация через HF Inference API (mistralai/Mistral-7B-Instruct или google/flan-t5-base)
- Резервные наборы при недоступности API
- Адаптивный дизайн для телефонов/планшетов

---

#### 💰 Family Budget Module (BGT)

**PRD:** Домашний бюджет (Family Budget Web App). Версия 1.0, 26 июня 2026, Автор: Лука (LucasTeam), Статус: черновик для реализации.

---

**1. Цели проекта**

Веб-приложение для учёта общих семейных трат, чтобы мама, Юля и Лука могли фиксировать, кто и за кого платил, автоматически рассчитывать долги, погашать их частями с каскадным пересчётом при переплате. Изоляция данных каждой семьи. Ключевая метрика: семья перестаёт ссориться из-за денег.

---

**2. Целевая аудитория**

Первичные: мама, Юля, Лука (семья). Вторичные: другие семьи через BankBot. Технический уровень низкий — крупные кнопки, минимум текста, адаптивный дизайн для телефонов.

---

**3. Функциональные требования**

**3.1. Управление семьёй:**
- Создание семьи → название, генерация 6-значного кода приглашения
- Присоединение по коду
- Просмотр участников (имена, дата присоединения)
- Администратор (создатель) может удалять участников и расформировывать семью

**3.2. Учёт трат:**
- Форма: кто заплатил (select), за кого (select multiple), сумма (int > 0), категория (Еда/Транспорт/Хозяйство/Развлечения/Другое), описание (text, опционально)
- Автосоздание долгов: если payer ≠ for_whom → долг for_whom перед payer. Несколько for_whom — сумма делится поровну

**3.3. Погашение долгов (каскадный алгоритм):**
1. Найти все активные долги debtor→creditor, старые первыми
2. Списать сумму последовательно с каждого долга
3. Если осталась переплата после закрытия всех долгов этому кредитору → предложить погасить другие долги debtor перед другими кредиторами
4. Если других долгов нет → переплата становится долгом creditor перед debtor (роли меняются)
- История погашений сохраняется в таблицу payments

**3.4. Просмотр состояния:**
- Сводка долгов (главный экран): «Мама → Юле 250 ₽» с кнопкой «Погасить»
- Баланс каждого участника (чистый)
- История транзакций с фильтрацией по дате, категории, участнику
- Статистика (опционально): траты за неделю/месяц по категориям

**3.5. Редактирование/удаление:**
- Удаление: только администратор или автор записи, с пересчётом долгов
- Редактирование — опционально (позже), проще удалить и создать заново

---

**4. Нефункциональные требования**

- Адаптивный дизайн для мобильных (Mobile First)
- Загрузка < 2 с, ответ API < 500 мс
- Изоляция по family_id, авторизация через BankBot
- Хранение в Supabase (уже есть бэкапы)

---

**5. UX/UI — экраны:**
1. **Авторизация:** «Создать семью» / «Присоединиться по коду»
2. **Главный:** сводка долгов, общий баланс, список долгов, плавающая кнопка «+» для новой траты
3. **Добавление траты:** форма с полями, кнопка «Сохранить»
4. **Погашение долга:** предзаполненные должник/кредитор, поле суммы, кнопка «Погасить»
5. **История:** список транзакций с фильтрами

---

**6. API (Flask) — все эндпоинты требуют family_id:**
| Метод | Путь | Описание |
|-------|------|----------|
| GET | /api/budget/family/status | Инфо о семье пользователя |
| POST | /api/budget/family/create | Создать семью (name, display_name) |
| POST | /api/budget/family/join | Присоединиться по коду (code, display_name) |
| GET | /api/budget/transactions | Список трат (family_id, limit) |
| POST | /api/budget/transactions | Добавить трату (payer_id, amount, category, for_whom_ids) |
| DELETE | /api/budget/transactions/{id} | Удалить трату + пересчёт долгов |
| GET | /api/budget/debts | Список активных долгов |
| POST | /api/budget/debts/pay | Каскадное погашение (debtor_id, creditor_id, amount) |
| GET | /api/budget/balance | Чистый баланс каждого участника |

---

**7. База данных (6 таблиц Supabase):**

**families:** id (PK), name, admin_id, invite_code (6-digit, unique), created_at
**family_members:** id (PK), family_id (FK→families), user_id, display_name, joined_at
**budget_transactions:** id (PK), family_id (FK→families), payer_id, amount (int), category, description, created_at
**transaction_details:** id (PK), transaction_id (FK→budget_transactions), for_whom_id, share (int)
**debts:** id (PK), family_id (FK→families), debtor_id, creditor_id, amount_left (int), created_at, updated_at
**payments:** id (PK), family_id (FK→families), debtor_id, creditor_id, amount (int), paid_at

---

**8. Интеграция с BankBot:**
- `/budget` → ссылка на веб-приложение с `user_id` для автологина
- `/family create <название>` — создать семью, вернуть код
- `/family join <код>` — присоединиться
- `/family info` — информация о семье
- `/family leave` — выход (только не администратор)

---

**9. Критерии приёмки (AC):**
- Создание семьи и присоединение по коду
- При добавлении траты → автодолги
- Погашение уменьшает долг, переплата → следующий долг или смена ролей
- Данные видны только участникам одной семьи
- Работает на телефоне, выглядит аккуратно
- История сохраняется и доступна

---

**10. Этапы реализации (приоритеты):**
1. **MVP:** семья с одним админом, трата (1→1), просмотр долгов, каскадное погашение, ссылка из бота
2. **Итерация 2:** групповые траты (1→N), удаление транзакций, история погашений, статистика
3. **Итерация 3:** PIN-код, экспорт CSV, напоминания через BankBot

---

**11. Риски и смягчение:**
- Забывают записывать траты → напоминания, простота UI
- Ошибки ввода → удаление транзакции, пересчёт
- Споры → прозрачная история, общий доступ к балансу

---

**12. Бюджет времени:** ~8-10 часов (БД+API: 1ч, Frontend: 3-4ч, Backend: 2-3ч, Интеграция: 1ч, Тесты: 1-2ч)

---

**Deliverables:**

| ID | Deliverable | Status | Weight |
|----|-------------|--------|--------|
| BGT-01 | Проектирование БД (6 таблиц: families, family_members, budget_transactions, transaction_details, debts, payments) | completed | 5 |
| BGT-02 | Backend API (Flask): создание/присоединение к семье, управление участниками | completed | 10 |
| BGT-03 | Backend API (Flask): CRUD трат, автогенерация долгов (в т.ч. групповые траты 1→N) | completed | 15 |
| BGT-04 | Backend API (Flask): каскадное погашение с переплатой и сменой ролей | completed | 15 |
| BGT-05 | Frontend: экран авторизации (создать/присоединиться), интеграция с API | completed | 10 |
| BGT-06 | Frontend: главный экран (сводка долгов, баланс), форма добавления траты | completed | 15 |
| BGT-07 | Frontend: форма погашения долга, страница истории транзакций с фильтрацией | completed | 10 |
| BGT-08 | Интеграция с BankBot (команды /budget, /family create/join/info/leave) | completed | 5 |
| BGT-09 | Адаптивный Mobile First UI, корректное отображение на телефонах | completed | 8 |
| BGT-10 | Изоляция данных по family_id, проверка членства на каждом запросе | completed | 5 |
| BGT-TEST | Тестирование Family Budget Module (manual + frontend) | pending | 2 |

**BGT Module: 98/100 (98%)**

---

#### 🔗 VK Mini App — Budget UI (альтернатива Vercel)

**Цель:** Альтернативный UI для бюджет модуля во VK Mini App для пользователей без доступа к Vercel (ограничения мобильного интернета в РФ, белые списки).

**Ключевое решение:** VK аккаунт привязывается к TG аккаунту через 6-значный код. Единая база данных, общие семьи.

**Flux привязки:**
1. Пользователь открывает VK Mini App → видит экран привязки
2. Идёт в Telegram → `/linkvk` → получает 6-значный код (TTL 10 мин)
3. Вводит код в VK Mini App → POST `/api/budget/vk/link`
4. Backend связывает `vk_user_id` → `tg_user_id`
5. Далее VK Mini App работает с `user_id = tg_user_id` — тот же API

**Стек:** React 18 + TypeScript + Vite + @vkontakte/vkui + @vkontakte/vk-bridge

**Деплой:** GitHub Actions → VK Hosting (статика)

**Экраны (7):**
1. LinkPage — привязка VK ↔ TG (ввод кода)
2. CreateFamilyPage — создание семьи
3. JoinFamilyPage — вступление по коду
4. DashboardPage — баланс, долги, участники, FAB "+"
5. AddExpensePage — форма добавления траты
6. PayDebtPage — оплата долга
7. HistoryPage — история транзакций с фильтрами

**Backend изменения:**
- Добавить `flask-cors` для CORS
- Таблица `linked_vk_accounts` (vk_user_id, tg_user_id, link_code, code_expires_at)
- Endpoint `GET /api/budget/vk/status` — проверка привязки
- Endpoint `POST /api/budget/vk/link` — привязка по коду
- Bot command `/linkvk` — генерация кода

**VK Mini App пути:**
- `vk_mini_app/src/pages/LinkPage.tsx`
- `vk_mini_app/src/pages/DashboardPage.tsx`
- `vk_mini_app/src/pages/AddExpensePage.tsx`
- `vk_mini_app/src/pages/PayDebtPage.tsx`
- `vk_mini_app/src/pages/HistoryPage.tsx`
- `vk_mini_app/src/pages/CreateFamilyPage.tsx`
- `vk_mini_app/src/pages/JoinFamilyPage.tsx`
- `vk_mini_app/src/api/budget.ts` — fetch wrapper

**Деплой:**
- `.github/workflows/deploy-vk-mini-app.yml`
- Требуется secret: `VK_MINI_APPS_TOKEN`
- Требуется VK App ID (регистрация на dev.vk.com)

**Статус:** в реализации

---

> ⚠️ **Историческая пофазная сводка** (только для контекста). Канонический процент проекта — в начале файла, в `## Project Deliverables`. Строки ниже источником процента не являются.

**Phase 1 (Core): 100/100 completed**  
**Phase 2 (Features): 97/100 completed** (GD-01-07: 27%, CH-01-06: 18%, UN-01-03: 14%, AI-01-05: 15%, MOM-01-05: 20%, AIC-01-08: 8%, BGT-01-10: 98%, GD-TEST/CH-TEST/UN-TEST/AI-TEST/MOM-TEST/BGT-TEST: 0%)  
**Phase 3 (Web Portal): 123/123 completed**  
**Phase 6 (OGE Center): 100/100 completed**  
**Phase 6.5 (General Statistics): 100/100 completed**  
**Phase 7 (Code Explainer): 90/100 completed**  
**Phase 8 (Bug Hunt & Hardening): 100/100 completed**  
**Сводка по фазам (историческая): Phase 1 100/100 · Phase 2 97/100 · Phase 3 123/123 · Phase 6 100/100 · Phase 6.5 100/100 · Phase 7 90/100 · Phase 8 100/100.**  

**Важное уточнение:** Phase 1 отражает текущую готовность базовой инфраструктуры (90%). Phase 2 добавляет новые игровые и ИИ-модули. Парсинг (D10, D18) остаётся главной целью и будет завершён параллельно с Phase 2. Миграция 009 успешно применена к Supabase — все таблицы Phase 2 созданы. 

**Завершённые модули:**
- **AI Module (15%):** Полностью реализован — AI Manager, /chat, /generate_prayer, /ask_canon, /ai_model
- **AI Chat Module (8%):** Полностью реализован — reply/mention AI, /character, /character_all, память 10 личных + 50 глобальных сообщений
- **Mom Module (20%):** Полностью реализован — веб-приложение тренажёр чтения, двухэкранный интерфейс, генерация через HF API с fallback, проверка ответов, печать
- **GD Module (27%):** Core функциональность реализована — БД схема, /submit, /moderate, статистика, GD API интеграция
- **Chess Module (18%):** Полностью реализована — /chess_link, /chess_rating, /chess_stats, /puzzle с изображением доски и inline-кнопкой, награды 5 монет за решение, история решённых задач
- **Universe Module (14%):** Базовая функциональность — /infect, /tea, /daily_prayer, /generate_prayer (через AI Module)

**Осталось:** Manual testing всех модулей (11%), BGT Module тестирование (2%), buffer (3%)

---

### Phase 3: Web Portal — дублирование функций бота в веб (2026-07-26)

| ID | Deliverable | Status | Weight |
|----|-------------|--------|--------|
| WEB-00 | Хаб на `/` с карточками всех сервисов | completed | 2 |
| WEB-01 | AI Chat — веб-страница чата с выбором персонажа | completed | 15 |
| WEB-02 | D&D AI Master — StoryForge-like интерфейс | completed | 20 |
| WEB-03 | Trivia — веб-викторина по канону | completed | 12 |
| WEB-04 | Daily Prayer — страница с молитвой дня | completed | 5 |
| WEB-05 | Chess — статистика Lichess + пазлы | completed | 15 |
| WEB-06 | GD Module — профили, топ, статистика | completed | 15 |
| WEB-07 | Admin Panel — управление пользователями, ошибки | completed | 16 |
| WEB-08 | Практика глаголов — AI-генерация заданий, проверка | completed | 10 |
| WEB-09 | AI Chat: виртуальный компьютер (tool-calling: код, браузинг, файлы, фото) | completed | 8 |
| WEB-10 | Family Circle — объединение отдельного Vercel-проекта в LTHub (страницы /family, /family/room, /family/result + API /api/family/*) | completed | 6 |
| WEB-11 | Единая регистрация — страница /register, единый web_user_id, привязка Telegram | completed | 5 |

**Phase 3: 123/123 completed** (WEB-00 + WEB-01 + WEB-02 + WEB-03 + WEB-04 + WEB-05 + WEB-06 + WEB-07 + WEB-08 + WEB-09 + WEB-10 + WEB-11; WEB-07 added +16, WEB-08 added +10, WEB-09 added +8, WEB-10 added +6, WEB-11 added +5)

---

### Phase 4: Canon Module — хранение канона (CANON01)

**Цель:** Единый source of truth канона вселенной Олеговируса и LTL-паразита (Google Doc v2.9) вместо 5+ разошедшихся копий (`data/canon_knowledge.txt`, `api/canon_knowledge.txt`, дубли пулов trivia, `_PRAYERS`). Лёгкий пакет (паттерн `core/rates.py`), переживает cold start (read-only файлы из git).

| ID | Deliverable | Status | Weight |
|----|-------------|--------|--------|
| CN-01 | Пакет `core/canon/`: canon.md (текст v2.9), `__init__.py` (CANON_VERSION, load_canon_text, CanonWork/CanonTerm/CanonEntity, find_canon, render_markdown) | completed | 15 |
| CN-02 | `core/canon/works.py` — перечень произведений (Блок 3.2, уровни 🔵🟡🔴, t.me-ссылки) + `glossary.py` (Блок 4) | completed | 15 |
| CN-03 | `core/canon/questions.py` — единый пул trivia + `prayers.py` — единый `_PRAYERS` | completed | 15 |
| CN-04 | Перевод AI-lite: knowledge.py, knowledge_updater.py, ai_commands_ptb.py на core.canon | completed | 10 |
| CN-05 | Перевод trivia: bot/trivia/questions.py + api/index.py пул → единый core/canon/questions.py | completed | 10 |
| CN-06 | Перевод api/index.py: _load_canon_trivia, _PRAYERS, /ask_canon fallback | completed | 10 |
| CN-07 | Страница `/canon` (3 вкладки: текст/произведения/глоссарий) + API `/api/canon/*` + карточка на хабе | completed | 15 |
| CN-08 | Удаление data/canon_knowledge.txt и api/canon_knowledge.txt (после grep-проверки) | completed | 5 |
| CN-TEST | Тесты test_canon_module.py + /canon в e2e, ruff clean | completed | 5 |

**CANON01: 100/100**

**Факт (2026-08-07):** `core/canon/` — canon.md (оригинальный текст v2.9 с markdown-разметкой), `__init__.py` (stdlib-only: `CANON_VERSION`, `CANON_DOC_URL`, `load_canon_text`, `canon_sections`, `find_canon`, `render_markdown`, `get_glossary`/`get_works`), `works.py` (16 произведений), `glossary.py` (22 термина), `questions.py` (единый пул 24 вопросов), `prayers.py` (15 молитв). Потребители (api/index.py, bot/trivia/questions.py, bot/ai/*) переведены на core.canon; `_match_knowledge` — приоритет dynamic > static > local; удалены `data/canon_knowledge.txt` + `api/canon_knowledge.txt`. Страница `/canon` (📜 Полный текст / 🎵 Произведения / 🧩 Глоссарий) + API `/api/canon/{text,works,glossary,search}`. Тесты: **964 passed / 10 skipped**, ruff clean.

---

### Phase 4.2: Canon Works & Requests (CANON02)

**Цель:** Отображение полных текстов канонических произведений на `/canon`, заявки на канонизацию от зарегистрированных пользователей, админ-модерация заявок и право админа редактировать тексты произведений + основной документ канона (БД-overlay поверх canon.md).

| ID | Deliverable | Status | Weight |
|----|-------------|--------|--------|
| CW-01 | `_ensure_canon_tables` — таблицы canon_works (сид из CANON_WORKS), canon_requests, canon_doc + фолбэк на статику | completed | 15 |
| CW-02 | Публичные API: `/api/canon/works` (approved+content), `/api/canon/work/<id>`, `/api/canon/documents`, `POST /api/canon/request` | completed | 20 |
| CW-03 | Админ API: `/api/admin/canon/requests` (list/approve/reject), `PUT /api/admin/canon/works/<id>`, `GET/PUT/DELETE /api/admin/canon/doc` | completed | 20 |
| CW-04 | Страница `/canon`: кнопка «Читать», «Отправить заявку на канонизацию», админ-кнопки модерации/редактирования | completed | 15 |
| CW-05 | Страницы `/canon/work/<id>`, `/canon/request`, `/admin/canon` | completed | 20 |
| CW-TEST | Тесты test_canon_requests_e2e.py + расширенный _make_engine DDL, ruff clean, существующие тесты не ломаются | completed | 10 |

**CANON02: 100/100**

**Факт (2026-08-08):** всё реализовано в `api/index.py` и задеплоено. БД-слой `_ensure_canon_tables` + автокалибровка из `core.canon.works`; публичные API с фолбэком на статику при недоступности БД; админ-модерация (approve переносит заявку в `canon_works`, reject с заметкой, PUT works, overlay док-та с DELETE-сбросом); страницы `/canon` (+ «📖 Читать»/заявка), `/canon/work/<id>`, `/canon/request`, `/admin/canon` (паттерн доступа как в `/admin`). Тесты: `tests/unit/test_canon_requests_e2e.py` (7), расширен `_make_engine`; полный `tests/unit` **971 passed / 10 skipped**. Прод: все страницы 200, `/api/canon/works` отдаёт 16 си-произведений из БД, admin API 403 без токена.

---

### Phase 4.3: Canon Audio & Article View (CANON-03)

**Цель:** У треков канона появляется аудиозапись (админ загружает в админке, сайт показывает плеер и стримит файл), у статей — читаемый полный текст.

| ID | Deliverable | Status | Weight |
|----|-------------|--------|--------|
| CA-01 | БД: колонки audio_data (BYTEA), audio_name, audio_mime, audio_size в canon_works (CREATE + ALTER для прод-таблицы) | completed | 20 |
| CA-02 | Admin API: POST/DELETE `/api/admin/canon/works/<id>/audio` (multipart, лимит 4 МБ, whitelist mime mp3/ogg/wav/m4a/aac) | completed | 25 |
| CA-03 | Публичный стрим `GET /api/canon/work/<id>/audio` + поля has_audio/audio_* в works/work API | completed | 25 |
| CA-04 | Страницы: аудиоплеер `#audio` на `/canon/work/<id>`, кнопка «🎧 Слушать» на `/canon`, кнопки загрузки/удаления в `/admin/canon` | completed | 20 |
| CA-TEST | Тест test_audio_upload_stream_delete в test_canon_requests_e2e.py, ruff clean, полный tests/unit зелёный | completed | 10 |

**CANON-03: 100/100**

**Факт (2026-08-09):** всё реализовано в `api/index.py`, закоммичено (`e4ab69d`) и задеплоено на Vercel. Полный `tests/unit` **972 passed / 10 skipped / 0 failed**, ruff clean. Прод: `/admin/canon` 200 + JS uploadAudio, `/api/canon/works` возвращает has_audio, `/canon/work/<id>` содержит audio-card, стрим 404 для трека без аудио (корректно).

---

### Phase 4.4: Emperors Module — «Императоры России» (EMPERORS01)

**Цель:** Тренажёр + шпаргалка для подготовки к игре «сопоставь имена/события с императорами России» по данным, которые прислал пользователь (хронологическая лента событий и список личностей).

| ID | Deliverable | Status | Weight |
|----|-------------|--------|--------|
| EM-01 | `core/history/emperors.py` — EMPERORS (5) + EVENTS (48) + PERSONS (42) с краткими описаниями | completed | 40 |
| EM-02 | Страница `/emperors` (шпаргалка + тренажёр с описанием при проверке, localStorage-счёт, режим «только ошибки») | completed | 35 |
| EM-03 | Карточка «Императоры России» в бета-блоке хаба `/` | completed | 10 |
| EM-TEST | Тесты test_emperors_module.py + `/emperors` в e2e, ruff clean, JS `node --check` | completed | 15 |

**EMPERORS01: 100/100**

**Факт (2026-08-13):** всё реализовано. `core/history/` (лёгкий пакет, паттерн core/canon): данные + описания; `/emperors` — 2 вкладки (Изучить/Тренажёр), маппинг личностей по источникам (согласован пользователем); карточка в бета-блоке; тесты `test_emperors_module.py` (11), полный `tests/unit` **984 passed / 10 skipped**, ruff clean, `node --check` ок. Не закоммичено, не задеплоено.

---

### Phase 9: Freemium-гейтинг 67/33 (FRE) (2026-09-22)

**Цель:** во всех модулях два уровня возможностей: ~67% функций работает без регистрации, ~33% — за вход, чтобы мотивировать регистрацию. Стратегия: базовый функционал доступен всем; в модулях с супер-фишками (code/dnd/chess) перекос в закрытие устраняем раскрытием базы анонимам; в остальных — гейт на доп. функции сверху. Целевая таблица (утверждена): функциональные модули 88 функций = 58 свободно / 30 за вход (34%); системные (auth/social/achievements/feedback/admin) — всегда за вход (это мотиватор).

| ID | Deliverable | Status | Weight |
|----|-------------|--------|--------|
| FRE-01 | Реестр гейтинга + целевая таблица 67/33 (58/30) в module-реестре | completed | 10 |
| FRE-02 | Backend `_auth_user_or_401()` + единый JSON-401 `{auth_required:true}` + фронт `_FREEMIUM_AUTH_JS` (модалка логина на всех HTML-страницах) + `/register?redirect` | completed | 20 |
| FRE-03 | Раскрыть базу code анонимам (analyze + чтение публичных гостевых проектов) + rate-limit + фикс `user_id` NULL в `code_projects` | completed | 15 |
| FRE-04 | Раскрыть базу dnd анонимам (status/join/act/roll), гейт `stop`/`fix` | completed | 10 |
| FRE-05 | Раскрыть базу chess анонимам (puzzle/check + монеты только за вход), гейт `link`/`stats` | completed | 10 |
| FRE-06 | Гейты за вход: md2pdf-ИИ, music overlay, study-ИИ/chat/hint/stats, exam ai-record, verbs submit, trivia answer (+1 монета) | completed | 15 |
| FRE-07 | Регистрация: email опционально (NULL, фикс пустой строки) + бонус 100 монет (`_ensure_web_coin_tables`) + `created_via` source-метрика | completed | 10 |
| FRE-08 | Тесты (pytest/ruff): test_md2pdf (9), test_freemium_gates (6), регресс test_code_explainer/test_achievements; conftest no-telegram фикстура | completed | 5 |
| FRE-09 | Deploy + фикс прод-регистрации (`web_coin_log` SERIAL/CURRENT_TIMESTAMP) + prod smoke + memory bank (Changelog, last_checked_commit) | completed | 5 |

**Phase 9: 100/100 completed** (деплой `lthub-hin4fiiqw-lucasteamalt12321s-projects.vercel.app`, регистрация без email → 200, монеты +100, commit `7a834d6`)

---

### Next Tasks (Post-Review Cleanup) — историческая детализация

| ID | Task | Priority | Status |
|----|------|----------|--------|
| T01 | Исправить merge conflict markers в README.md | P0 | completed |
| T02 | Добавить BotApplication в bot/main.py | P0 | completed |
| T03 | Исправить test_user_manager.py — добавить BotApplication | P0 | completed |
| T04 | Исправить merge conflicts в тестах | P1 | completed |
| T05 | Ruff cleanup: 0 errors в продакшн коде | P2 | completed |
| T06 | Удалить лишние папки (examples/, for_programmer/, docs/archive/) | P2 | completed |
| T07 | Удалить test_*.db файлы | P2 | completed |

### Phase 5: School Project (школьный проект по информатике, 9 класс)

**Тема:** «Мой личный учебный портал: от Telegram-бота до платформы подготовки к ОГЭ»
**Правило:** код и функционал НЕ удалять — только добавлять и документировать. План: `memory_bank/school_project_plan.md`.

| ID | Deliverable | Status | Weight |
|----|-------------|--------|--------|
| SCH-01 | Модуль «Информатика — ОГЭ» `/informatics` (`core/informatics/tasks.py` + страница в `api/index.py`, теория из `D:\ITlessons`) | completed | 25 |
| SCH-02 | Карточка «Информатика — ОГЭ» в бета-разделе хаба `/` | completed | 15 |
| SCH-03 | Папка `school_project/` (паспорт, презентация, речь, демо-сценарий, глоссарий, чек-лист) | completed | 25 |
| SCH-04 | Обновление README.md + docs/README.md под актуальное состояние (источник — memory_bank/) | completed | 20 |
| SCH-05 | Обновление memory_bank (productContext, activeContext, progress) | completed | 15 |

**SCH: 100/100 (SCH-01, SCH-02 — 2026-08-20; SCH-03, SCH-04 — 2026-10-18; SCH-05 — 2026-10-18)**

---

### Phase 6: OGE Center — подготовка к ОГЭ по 5 предметам (2026-08-24)

**Контекст:** у пользователя ОГЭ через год по 5 предметам: математика, русский, информатика, физика, история. Система должна сама проверять прогресс и предлагать, что пройти актуально. Детальный план: `memory_bank/oge_center_plan.md`. Контент — сначала MVP (~50–100 позиций/предмет), затем добить весь кодификатор ФИПИ (OGE-FULL).

| ID | Deliverable | Status | Weight |
|----|-------------|--------|--------|
| OGE-00 | Ядро: единая таблица `study_progress` + API GET/POST/reset `/api/study/progress` + планировщик `/api/study/recommendations` (просроченные → слабые → новые, вес по датам ОГЭ) + хаб-виджет «План на сегодня» с бейджами + идемпотентная миграция `emperors_progress` + переименование информатики `/math`→`/informatics` (redirect) | completed | 14 |
| OGE-01 | Математика `/math`: `core/mathematics/` — карточки формул + генераторы параметрических задач + экзамен-режим | completed | 13 |
| OGE-02 | Информатика: расширение `core/informatics/` до 19 тем × 5 = 95 задач; подключение серверного прогресса | completed | 9 |
| OGE-03 | История: `core/history/` — TERMS (100 терминов ОГЭ по 5 периодам), встроены во вкладку `/emperors`; `/terms` → redirect | completed | 7 |
| OGE-04 | Русский `/russian`: `core/russian/` — карточки правил + тестовые задания формата ОГЭ + чек-листы сочинения по критериям ФИПИ | completed | 10 |
| OGE-05 | Физика `/physics`: `core/physics/` — шпаргалка формул, карточки «формула↔величина↔единица СИ», расчётные задачи + генераторы | completed | 9 |
| OGE-06 | Полировка: сводный экзаменатор `/exam` (микс предметов, серверная проверка, SM-2-запись), статистика слабых тем на страницах | completed | 6 |
| OGE-FULL | Волна контента FULL: математика m31–m50, русский r41–r50/t31–t45, физика f58–f62/t29–t40, информатика lesson16–19, история t81–t100 | completed | 3 |
| OGE-07 | ИИ-план дня (`/api/study/ai-plan`, Groq, кэш на день) + переключатель режима ОГЭ в хабе | completed | 2 |

#### Итерация «ИИ-куратор + UX» (2026-08-25)

| ID | Deliverable | Status | Weight |
|----|-------------|--------|--------|
| OGE-08 | ИИ-куратор: клик по «Плану на день» открывает чат; промпт = прогресс из карточек + слабые предметы/темы + дневной бюджет времени + история переписки из БД (прочерк если пусто); ответы сохраняются в БД | completed | 9 |
| OGE-09 | Персистентный план на день: генерация один раз в сутки (первый заход в хаб), перегенерация только при смене целевого времени (чипы 5/10/15/20/30 мин), облегчение плана если вчера не справился, остаток дня — мониторинг прогресса | completed | 8 |
| OGE-10 | Автопроверка вместо «Знаю/Не знаю»: система сама проверяет ответы (формулы/правила — выбор варианта, термины — ввод текста с нормализацией) во всех предметах | completed | 5 |
| OGE-11 | История `/emperors`: термины — вкладкой НА УРОВНЕ Тренажёр/Экзамен/Сопоставление/Хронология; режимы тренажёра: имена, события, термины, все сразу | completed | 3 |
| OGE-12 | ИИ сам предлагает выбор темы/режима везде, где можно (баннеры-подсказки на предметных страницах и в хабе) | completed | 2 |

**OGE Center: 100/100** (Phase 6 полностью завершена: все OGE-08/09/10/11/12 закрыты)

---

### Phase 6.5: General Statistics Module — общая статистика (web portal) (2026-08-27)

**Контекст:** вместо OGE-специфичной статистики сделана общая статистика активности пользователя по всем модулям хаба. Она существует и как самостоятельный модуль `/stats` (зеркалит `/achievements`), и как компактный блок в личном кабинете `/account` (как блок достижений).

| ID | Deliverable | Status | Weight |
|----|-------------|--------|--------|
| STAT-01 | `/api/stats` — сводная статистика активности по всем модулям хаба: серия (`_get_streak_row`), календарь активных дней, список модулей (actions/days, сортировка по actions desc), события (`web_events`), тоталы + вложенный ОГЭ-блок (`_oge_stats_payload`) | completed | 30 |
| STAT-02 | Отдельная страница `/stats` (route `stats_page`) — полноценная общая статистика как самостоятельный модуль, стиль зеркалит `/achievements`: stat-box'ы (действия/дни/серия), календарь 12 недель, сетка модулей (цвет/эмодзи/ссылка), события, ОГЭ-готовность по предметам | completed | 30 |
| STAT-03 | Компактный блок «📊 Активность» в `/account` (сводка + календарь + ссылка на `/stats`) по аналогии с блоком достижений; карточка «Статистика» 📊 на хабе `/` рядом с «Достижения» | completed | 20 |
| STAT-04 | ОГЭ-ачивки (5 модулей × шкалы выполненных заданий и освоенных карточек) + activity-хуки `_record_activity` в quiz/exam/study-progress с разблокировкой в `_check_web_achievements` и отдачей `unlocked_detail` | completed | 20 |

**General Statistics: 100/100** (все deliverables completed; тесты: 10 в test_achievements.py + test_web_portal_e2e.py, ruff clean, `node --check` account/stats JS OK)

---

### Phase 7: Code Explainer — обьяснялка кода из репозиториев (2026-09-02)

**Цель:** Пользователь скидывает ссылку на GitHub-репозиторий → система клонирует, AI анализирует файлы, сайт показывает дерево проекта с AI-комментариями к коду. Можно добавлять собственные комментарии к строкам кода. Начинаем с Godot (GDScript), архитектура расширяемая (25+ ЯП).

| ID | Deliverable | Status | Weight |
|----|-------------|--------|--------|
| CODE-01 | БД: `_ensure_code_tables()` — 3 таблицы `code_projects`, `code_files`, `code_user_comments` + индексы, регистрация в `get_db_engine()` | completed | 10 |
| CODE-02 | Языковой маппинг `_CODE_LANGUAGES` — 30 расширений → `{name, icon, hint}`, `_CODE_SPECIAL_FILES`, `_CODE_SKIP_EXT` | completed | 5 |
| CODE-03 | API: POST `/api/code/analyze` — clone (`--depth 1`), walk tree, batch AI (5 файлов/запрос, max 20, 60s timeout), store results | completed | 20 |
| CODE-04 | API: GET `/api/code/projects`, GET `/api/code/project/<id>` (дерево + AI summaries + comment counts) | completed | 10 |
| CODE-05 | API: GET `/api/code/project/<id>/file?path=...` (содержимое + AI + user comments), POST/DELETE комментарии, DELETE проект | completed | 15 |
| CODE-06 | SPA-страница `/code` — дерево файлов, подсветка highlight.js, AI- (синие) и пользовательские (зелёные) комментарии, add/delete | completed | 15 |
| CODE-07 | Хаб-карточка «💻 Code Explainer (Бета)» + `vercel.json` maxDuration 60 | completed | 5 |
| CODE-TEST | Тесты `test_code_explainer.py` — 7 тестов, ruff clean, py_compile, node --check JS OK | completed | 10 |

**Code Explainer: 90/100**

**Факт (2026-09-02):** Vercel serverless — no persistent filesystem, repos stored in PostgreSQL. Batched AI analysis within 60s budget. Language-agnostic architecture with GDScript as first-class. All 7 tests pass.

### Phase 8: Bug Hunt & Hardening (2026-09-12)

> Запрос пользователя: «продолжай охоту на баги» (многодневная кампания: ~270 найденных багов субагентами, критичные/высокие исправлены партиями). Ниже — deliverables данной сессии.

| ID | Deliverable | Status | Weight |
|----|-------------|--------|--------|
| BH-01 | RCE sandbox `/api/ai_chat._tool_run_python` — AST blocklist (`_BLOCKED_MODULES`/`_BLOCKED_KEYWORDS`) + isolated `mkdtemp` cwd + env strip (нет DATABASE_URL/API-ключей) + rmtree cleanup | completed | 15 |
| BH-02 | SSRF browse_web — общий `_blocked()` для исходного URL И редиректов (private/loopback/link-local/reserved IP + `metadata.google.internal`, `.local` и др.) | completed | 10 |
| BH-03 | History quiz — `/api/quiz/generate` history всегда 500 (`core.history.DATA` не существует) → реальные dataclasses `EVENTS`/`PERSONS` + `emperors.emperor_by_id` + `terms.TERMS` | completed | 15 |
| BH-04 | Auth register — rate-limit 5/5мин на IP + `IntegrityError` → 409 «уже занят» вместо 500 | completed | 10 |
| BH-05 | Audio service — temp-dir leak устранён (`_cleanup_after` через `Response.call_on_close`), overlay: max 8 файлов + 8MB/файл | completed | 10 |
| BH-06 | DI — `Container.close()` сбрасывает `_session` (закрытый контейнер не переиспользуется со stale-сессией) | completed | 5 |
| BH-07 | Хаб — сортировка карточек по популярности: `GET /api/hub/popularity` (глобальная агрегация `web_activity_log`), JS реордер main/beta-секций отдельно, fallback на дефолт | completed | 25 |
| BH-08 | Верификация: `py_compile` + `ruff` (api/index.py, audio_service, core/di.py) + ручные вызовы (quiz 200 len=3, popularity 200) | completed | 10 |

**Phase 8: 100/100 completed** (коммит `c79658f`)

---

### Phase 9: Система профилей и друзей (FND) (2026-09-13)

**Контекст:** двусторонняя дружба через заявки (VK/Steam-стиль), публичные профили `/u/<login>` с GD-статистикой, страница `/friends`, топ недели среди друзей. Запрос: «добавь систему профилей и друзей» (одобрено через вопросник).

| ID | Deliverable | Status | Weight |
|----|-------------|--------|--------|
| FND-01 | Backend: таблицы `friend_requests` + `web_friends` (две строки на пару, ON CONFLICT DO NOTHING), `_ensure_social_tables` в `get_db_engine()`, `GET /api/u/<login>` (публичный профиль без email/telegram/hash + streak/activity/achievements/modules + relation flag), `GET /api/users/search` (LIKE по login/display_name, min 2 симв., relation-флаги), `GET /api/friends` (friends/incoming/outgoing), `POST /api/friends/request` (rate-limit `frq:{uid}` 20/час, self/дубли 400/409), `accept`/`decline`/`cancel`/`remove` (403 на чужие заявки), `GET /api/friends/weekly` (SUM actions за 7 дней, me-флаг) | completed | 50 |
| FND-02 | Страницы: `/friends` (вкладки друзья/входящие/поиск, search с debounce 300ms, кнопки действий через `data-fid`/`data-action` + делегирование, топ недели с medal-иконками + progress bars), `/u/<login>` (публичный профиль + GD-блок через `/api/gd/user/<nick>`, кнопки по relation через `data-soc`), блок «Друзья» в `/account` (список + кол-во входящих), ссылка «Друзья» с бейджем (`friend-badge` + `loadFriendBadge()`) в user-bar хаба | completed | 30 |
| FND-03 | Тесты: `test_social.py` (3 теста — public profile + search без утечек, полный friend flow request→accept→decline→cancel→remove с 403 на чужие, weekly top), e2e DDL дополнен social/activity-таблицами, ruff + py_compile + `node --check` для JS (`\"` в HTML-атрибутах + делегирование событий вместо `onclick`-строк), прод smoke (register → search → request → accept → weekly → remove → 409 dup) | completed | 20 |

**Phase 9: 100/100 completed** (коммит `9d1f2eb`)

---

### Phase 10: Модуль «Редактор Python» (PYED) (2026-09-27) — исключён из расчёта

> ⚠️ Модуль удалён из проекта 2026-09-28. Его deliverables исключены из канонического списка, поэтому колонка статуса здесь не применяется (веса — исторические).

**Контекст:** запрос пользователя «добавь модуль — редактор python. интерфейс схожий с vs code: тоже с подсказками». Согласовано: CodeMirror 6 (не Monaco — 300 КБ против ~3 МБ, школьный класс с телефонов), настоящий language server, кнопка «Запустить» с выводом, хранение в аккаунте. План: `memory_bank/python_editor_module.md`.

| ID | Deliverable | Status | Weight |
|----|-------------|--------|--------|
| PYED-01 | Бэкенд: `_ensure_pyed_tables` (`pyed_documents`, `user_id INTEGER` → подхватывается админ-удалением + FK cascade) + LSP-слой на jedi `POST /api/pyed/complete|signature|hover|lint` (ленивый импорт, деградация без jedi, лимит 150 КБ, `_check_db_rate` 300/мин) | excluded | 30 |
| PYED-02 | Файлы в аккаунте: `GET/POST /api/pyed/documents`, `GET/PUT/DELETE /api/pyed/documents/<id>` (санитизация имени, конфликт переименования 409, лимит 50 файлов, изоляция между пользователями, автосейв 1.5 с на клиенте) | excluded | 15 |
| PYED-03 | Запуск кода: `POST /api/pyed/run` + `_run_python_sandbox` (AST-блок-лист, чистый env, таймаут 8 с, обрезка 8000 симв.) + `_sandbox_preexec` (`RLIMIT_CPU/AS/FSIZE/NOFILE/CORE`, POSIX). AI-чат-контракт `_tool_run_python` сохранён без изменений | excluded | 20 |
| PYED-04 | Страница `/editor`: VS Code-look на CodeMirror 6, вкладки файлов, консоль, статусбар, hover, lint, откат на `<textarea>` | excluded | 25 |
| PYED-05 | Хаб `/`: карточка «🐍 Редактор Python» + `HUB_KEY['/editor']` | excluded | 5 |
| PYED-TEST | `tests/unit/test_python_editor.py` (34 теста в финальной версии) — файл удалён вместе с модулем | excluded | 5 |

**PYED: удалён по решению пользователя 2026-09-28** («ладно, удаляй python модуль»). Вес фазы 10 (10 %) исключён из расчёта готовности; таблица `pyed_documents` в проде оставлена как есть, DDL больше не создаётся. Ценность фазы — backend-паттерны песочницы (`_run_python_sandbox`, `_sandbox_preexec`), которые остаются в проекте и используются AI-чатом.

---

### Phase 11: Баг-хант по всему проекту + закрытие мелких долгов (BUGHUNT)

**Контекст:** запрос пользователя 2026-09-28 «багхант по всему проекту + закрытие мелких должков». Разведка выполнена 5 параллельными субагентами (веб-бэкенд `api/index.py`, бот-слой, тесты/CI, репозиторий/зависимости, фронтенд-JS) + полный прогон тестов: **275 failed, 1474 passed, 34 skipped** за 11:42. Находки верифицированы; исправлено 5 из 12, остальное в очереди.

| ID | Deliverable | Status | Weight |
|----|-------------|--------|--------|
| BUG-01 | **P0-безопасность веб-бэкенда:** `_admin_require()` на `/api/set_webhook` (утечка `WEBHOOK_SECRET` в ответе = захват бота), `/api/debug_webhook`, `/api/test_telegram`, `/debug_puzzle`; IDOR `/test_puzzle/<int:user_id>` (баланс монет любого юзера) | completed | 13 |
| BUG-02 | **P0-неограниченный LLM/DoS:** `/api/endings_process` (нет auth, нет rate-limit, нет верхней границы текста), `/api/verbs/generate` (rate-limit ключуется по клиентскому `user_id` + бесконечный рост `VERB_GEN_LOCK`), `/api/music/analyze\|change_tempo\|change_key` (нет auth, librosa/ffmpeg на файлах до 8 МБ) | completed | 11 |
| BUG-03 | **Мёртвые скрипты страниц (SyntaxError в отрендеренном JS):** `/chess` (`api/index.py:11545` — `\'` рвёт JS-литерал) и `/endings_trainer.html` (`api/index.py:10025` — `\n` превращается в реальный перевод строки внутри regex). Обе страницы нефункциональны полностью. Вернуть регресс-тест с `node --check` по отрендеренному HTML | completed | 11 |
| BUG-04 | **XSS:** `/md2pdf` — `marked.parse` без DOMPurify → HTML попадает в `iframe.srcdoc` в origin с `web_token`; `api/reading_trainer.py` — текст из LLM в `innerHTML` без esc; `/ai_chat` — `img src` из ответа модели без esc | completed | 10 |
| BUG-05 | **Гонки в боте (деньги):** `with_for_update()` — no-op на SQLite (`bank_bot/repositories/balance_repository.py:90`), read-modify-write баланса; покупка в `core/managers/shop_manager.py:72` (двойное списание / бесплатный товар); `bot/handlers/parsing_handler.py:468` (потеря начислений + `float` для денег); двойной ежедневный бонус (TOCTOU) в `core/systems/motivation_system.py:44`; нестабильный `ORDER BY` в магазине | completed | 13 |
| BUG-06 | **DoS и лимиты:** неограниченный бросок кубиков `999999999d6` (`bot/handlers/dnd_message_handler.py:39`) — синхронный цикл блокирует event loop; `/api/achievements/activity` — `actions` без верхней границы (накрутка лидерборда); `/api/dnd/fix` без rate-limit; отсутствует `MAX_CONTENT_LENGTH` | completed | 8 |
| BUG-07 | **Секреты и конфиг:** `WEBHOOK_SECRET` с захардкоженным fallback `"fallback_not_configured"` + три несовместимых способа вычислить HMAC (`run_bot.py:80` vs `api/index.py:623` vs `hf-watchdog.yml`) → при отсутствии env все апдейты отбрасываются; `ADMIN_TELEGRAM_ID = 2091908459` в коде (`api/index.py:704`, `core/services/broadcast_service.py:107`); `NTFY_TOPIC` с ID владельца в `config/.env.shared:14`; webhook-секрет печатается в лог `.github/workflows/hf-watchdog.yml` | completed | 9 |
| BUG-08 | **Гигиена репозитория:** `data/chat_export/` (274 файла, 14,6 МБ, персональные данные) в индексе git; `src/repository_impl.py` — побайтовая копия `src/repository.py`; 5 идентичных пар `bank_bot/services/*` ↔ `core/services/*`; нет `.gitattributes` при 540 CRLF-файлах; `desktop.ini`, `.hypothesis/` (0,9 МБ) в репозитории | completed | 7 |
| BUG-09 | **Зависимости и деплой:** 6 мёртвых пакетов в `requirements.txt` (`vk_api`, `prometheus-client`, `python-dotenv`, `pytz`, `python-dateutil`); 4 конфликтующих requirements-файла; нерабочий `wsgi.py` (импортирует несуществующий `app.py`) + `Procfile` без gunicorn; `.hypothesis`, `vk_mini_app` не исключены из `.vercelignore`; расхождение Python 3.11/3.12 | completed | 5 |
| BUG-10 | **CI и тесты:** ruff в CI не проверяет `api/` (31 356 строк) и `bank_bot/`; линтингуются несуществующие `bridge_bot/` `vk_bot/`; `node --check` не покрыт ни одним тестом (единственный тест удалён в `3c9b2e5`); классификация 275 падений (env mismatch vs реальные баги) и починка дешёвых | completed | 4 |
| BUG-11 | **D&D: 500 на холодной БД (кнопка «Новая сессия»):** `_ensure_dnd_tables` слала сырой PostgreSQL DDL (`SERIAL`/`TIMESTAMPTZ`/`NOW()` + много-колоночный `ALTER ... ADD COLUMN IF NOT EXISTS`), что SQLite отвергает → функция падала сразу после `CREATE TABLE`, `dnd_sessions` оставался без `share_code`, `POST /api/dnd/start` отвечал 500. Фикс: `_ddl_session`/`_DdlConn` (нормализация через `_ddl()` + глотка «уже применено») + `_ensure_ddl_column` по одной колонке; регрессия `test_dnd_start_creates_schema_on_fresh_db` (проверена: падает на старом коде) | completed | 6 |
| BUG-12 | **Тестовая инфраструктура:** отсутствующий `pytest-asyncio` ронял 5 async-тестов; autouse-фикстура `_no_telegram_network` глушила `send_telegram_message`, из-за чего 3 теста `test_vercel_webhook_start.py` не могли пройти в принципе. Фикс: маркер `@pytest.mark.allow_telegram` (зарегистрирован в `tests/pytest.ini`), для помеченных тестов глушатся только `log_error`/`notify_admin` | completed | 3 |

**BUGHUNT: 100/100 (2026-10-15)** — закрыты все 12 пунктов. Второй проход (2026-10-15) закрыл BUG-04 (XSS: DOMPurify в `/md2pdf`, esc в `/ai_chat` и `reading_trainer`), BUG-05 (гонки за деньги: атомарные относительные `UPDATE` вместо read-modify-write, условное списание в магазине, детерминированный `ORDER BY`), BUG-06 (жёсткая граница `MAX_DICE_COUNT=100`, клампинг `actions`, rate-limit `/api/dnd/fix`, `MAX_CONTENT_LENGTH`+413), BUG-07 (секрет выводится из `BOT_TOKEN` через общий `src/webhook_secret.py`, `ADMIN_TELEGRAM_ID` из env, пустой дефолт `NTFY_TOPIC`, редакция логов watchdog), BUG-08 (гигиена репозитория), BUG-09 (мёртвые зависимости, `.vercelignore`), BUG-10 (CI/ruff). Оговорки: `data/chat_export/` (274 файла PII) убран из индекса, но 2026-10-18 PII удалён из истории git (`filter-repo` + force-push); `wsgi.py` оказался исправен (импортирует `api.index`, а не несуществующий `app.py`); полная нормализация EOL намеренно не включена — `.gitattributes` содержит только бинарные маркеры (иначе массовый diff).

---

### Phase 12: Обход блокировки Vercel-домена через VPN-подписку (TUNNEL)

**Контекст:** запрос пользователя 2026-10-02. `lthub.vercel.app` и `audioservice.vercel.app` недоступны из РФ, покупать домен и Cloudflare отказались (этап 2 отменён). Решение — настольный/мобильный прокси из уже имеющихся подписок. Вариант «поднять всё в Telegram-бота на сервере» отклонён: рабочие ноды живут минутами, хост в РФ.

| ID | Deliverable | Status | Weight |
|----|-------------|--------|--------|
| TUN-01 | Пакет `scripts/lthub_tunnel/`: `subscriptions.py` (base64/голый текст/склейка/повторы/кеш), `nodes.py` (VLESS/Trojan → outbound sing-box с диагностикой отказов), `probe.py` (пинг + выбор быстрых), `sbconfig.py`, `clash.py`, `tunnel.py` (CLI: `install/ping/build/check/up/export`) | completed | 20 |
| TUN-02 | Отбор ноды: `probe.py` пингует всё параллельно (TCP + TLS-хендшейк с SNI) и оставляет `--top` самых быстрых; окончательный выбор по сквозной задержке делает `urltest` | completed | 10 |
| TUN-03 | Самочистка конфига: `prune_config()` разбирает `outbound[N]` из вывода `sing-box check`, выкидывает негодные ноды и повторяет проверку — одна плохая нода больше не роняет весь конфиг | completed | 12 |
| TUN-04 | Windows-сценарий: `up --open` поднимает `mixed` 127.0.0.1:2080, ждёт первый замер `urltest`, открывает сайт в Edge с `--proxy-server` и отдельным `--user-data-dir` (личные сессии не затрагиваются). Без TUN-драйверов и прав админа | completed | 22 |
| TUN-05 | Android-раздача: `export` выгружает `lthub-clash.yaml` (Mihomo/v2rayNG), `lthub-sing-box.json`, `lthub-nodes.tsv`; `README.md` с инструкцией для Windows и Android | completed | 14 |
| TUN-06 | Тесты `tests/unit/test_lthub_tunnel.py` (85) + ruff чист, экспортированный конфиг проходит `sing-box check` | completed | 8 |
| TUN-07 | Оконное приложение: `runner.py` (логика сессии) + `gui.py` (Tkinter) + `build_exe.py` → один `LthubTunnel.exe` с кодом, sing-box и подписками внутри; проверено `--selftest` (HTTP 200) | completed | 4 |
| TUN-08 | Раздача конфигов конечным пользователям по ссылке (серверная сторона, вне РФ) — не согласовано с пользователем | pending | 4 |

**TUNNEL: 96/100.** Реальные ограничения, зафиксированные проверками: `sing-box` 1.14.2 не умеет транспорт `xhttp` (отбрасывается ~10–15 % нод списка); Reality требует uTLS, `packetEncoding` допускает только `xudp`/`packetaddr`, из flow поддержан только `xtls-rprx-vision`; один источник подписок отдаёт сертификат не на свой хост и пропускается целиком за секунды (проверка TLS не отключается). Источники задаются пользователем в `sources.local.json` (вне git), поддерживаются base64, «голый» текст со ссылками и смесь; скачивание — 15 с на попытку, повторяется только сетевой сбой, кеш последнего удачного ответа в `<state-dir>/subs/`. Проверено end-to-end: через прокси `https://lthub.vercel.app` отдаёт HTTP 200, аудио-origin отвечает ожидаемым 405 на GET; собранный `LthubTunnel.exe` проверен `--selftest` — подписки → пинг → прокси → HTTP 200. Пинг отсекает ~50–60 % нод списка как мёртвые (таймаут коннекта/хендшейка), типичный прогон — 30–40 живых из ~100. Не сделано: серверная раздача ссылки для телефонов (TUN-08).

---

### Additional Tasks (2026-04-03) — историческая детализация

| ID | Task | Priority | Status |
|----|------|----------|--------|
| PARSE01 | Production E2E парсинг игровых сообщений по ответам | completed | P0 |
| TRIVIA01 | Мини-игра: Брейн-Ринг по Канону Олеговируса | completed | P0 |
| GD-02 | Команда /submit (заявка на прохождение) | completed | 4 |
| GD-03 | Админ-панель /moderate (модерация заявок) | completed | 5 |
| GD-04 | Логика сложности (хардест и топ-100) | completed | 4 |
| GD-05 | Команды статистики (/leaderboard, /my_stats, /player_stats) | completed | 5 |
| GD-06 | Админ-команды (/add_level, /set_level_position) | completed | 4 |
| GD-07 | Интеграция с GD API (gd.py, /gd_user, /gd_level) | completed | 3 |
| CH-02 | Команда /chess_link <ник> (привязка Lichess аккаунта) | completed | 3 |
| CH-03 | /chess_rating и /chess_stats (базовые версии) | completed | 4 |
| CH-04 | /puzzle и /chess_puzzle (задача с изображением доски) | completed | 5 |
| CH-05 | Puzzle rewards: награды монетами за решение задач | completed | 3 |
| CH-06 | History: история решённых задач | completed | 2 |
| UN-03 | /generate_prayer — генерация молитв через AI (уже реализовано в AI Module) | completed | 4 |
| MOM-05 | Дополнительные улучшения (озвучивание, статистика, подсказка) | completed | 1 |

**MOM notes:** Веб-приложение создано (`webapp/reading_trainer/`), backend `/reading_generate` реализован в `run_bot.py` с HF API и fallback-наборами, фронтенд-логика включает два экрана (чтение/вопросы), проверку ответов, печать единым листом, регулировку шрифта (24-72px). Статика размещена в `webapp/reading_trainer/`, `public/reading_trainer.html`, `bot/web/reading_trainer.py`.

**N02 notes:** multi-transport realtime delivery (`Telegram + ntfy + optional ADB`), env-настройки ntfy/ADB, маппинг `telegram_id -> users.id`, unit-тесты `tests/unit/test_notification_system.py`, команды `/notify_status` и `/test_adb`.

**DB01 notes:** P0 / первая очередь. Проблема: на Hugging Face локальная SQLite/data storage ephemeral, при restart/rebuild база могла обнуляться. Production/HF подключён к persistent Supabase PostgreSQL через HF Secret `DATABASE_URL` с Session Pooler URI; `/health` подтверждает `database=postgresql`, external `/feedback?limit=N` подтверждает `storage=postgresql`. Реализовано: aliases DB URL, нормализация `postgres://` → `postgresql://`, Alembic URL override, bootstrap пустой PostgreSQL БД из SQLAlchemy metadata + Alembic stamp head, SQLAlchemy-based `AdminSystem`, PostgreSQL connect timeout, `/health` с backend diagnostic, dialect-aware feedback DDL. SQLite оставлен local/dev fallback. DB01 completed; мониторить Supabase limits/latency и runtime-команды после deploy.

**HF01 notes:** Flask-сервер на `7860` (`/health`, `/metrics`, `/logs`), Dockerfile `python:3.12-slim`, IP-based proxy (`195.201.225.248`) с `Host: tgproxy.me` + `verify=False`, safe `http_client` builder fallback, `SPACE_ID` detection, Alembic-first startup, config manager resilience к отсутствующим таблицам.

**PARSE01 notes:** Это главный продуктовый фокус после стабилизации runtime/DB/UX. Требуется довести парсинг реальных игровых сообщений по ответам до production E2E: fixtures реальных сообщений, правила по поддерживаемым играм, мониторинг successful/failed parses, понятные админские diagnostics и защита от ложных начислений. Текущий инфраструктурный контур не считать полноценным завершением этого результата.

**PARSE01 (STATUS: completed, 2026-08-03):** все части закрыты — мониторинг (`parsed_transactions` с status в `_ensure_parsing_tables`, `_log_parsed_transaction`/`_record_parsing_result`, `admin_manager.get_parsing_stats()` считает failed_parses), idempotency (`uq_parsed_transactions_msg` частичный unique-индекс на chat_id/message_id, повторный парсинг блокируется), защита от ложных начислений (reply только на сообщение игрового бота, иначе `not_bot`/failed), единый source of truth курсов (`core/rates.py`, `_sync_conversion_rates` сохраняет админ-правки), E2E PTB-тест `tests/unit/test_manual_parsing_handler_e2e.py` (5 тестов) + фикс бага `balance_repository.add_balance()` (NULL total_earned → TypeError).

**FB01 notes:** реализованы команды `/feedback <предложение или жалоба>` с алиасами `/suggest` и `/complaint`; обращения сохраняются в SQLite-таблицу `feedback_entries` с JSONL fallback/debug mirror (`data/feedback.jsonl`): текст, Telegram ID, username, chat ID, chat type и UTC timestamp. Админ может читать последние обращения через `/feedback_list [limit]` (до 20 записей). Для внешнего чтения с HF добавлен защищённый endpoint `GET /feedback?limit=N` с `Authorization: Bearer <FEEDBACK_READ_TOKEN|HF_TOKEN|BOT_TOKEN>`; при сохранении пишется structured log `Feedback saved` с полным текстом обращения.

**AI01 notes:** пользователь попросил добавить ИИ, но обязательно бесплатную реализацию. Реализован локальный AI-lite помощник без платных API, без обязательных внешних ключей и без зависимости от LLM-провайдера. Команды: `/ai <вопрос>`, `/ask <вопрос>`, `/ai_help`. Scope: подсказки по командам BankBot, feedback, магазину, играм, D&D, профилю, админским возможностям и локальной базе канона Олеговируса/LTL из Google Doc (`bot/ai/knowledge.py`: глоссарий, Teaology, candy economy, LTRS, high-canon article links). `/short`/`/long` применяются глобально через `bot/response_modes.py`: long-сообщения автоматически компактятся в short mode, а `/long` сохраняет полный текст. Возможность подключения внешнего free/OpenAI-compatible endpoint допускается только как optional env-настройка позже, не как обязательная зависимость.

**AI02 notes:** Никита предложил использовать бесплатный Hugging Face API, чтобы AI был умнее локального keyword-helper. Требование: только optional/free реализация, без обязательной платной зависимости. Дизайн следующей итерации: env-флаги `AI_PROVIDER=huggingface|local`, `HF_INFERENCE_TOKEN`/`HF_TOKEN`, `HF_INFERENCE_MODEL`, короткие таймауты, лимит prompt/response, safe system prompt про BankBot, fallback на локальный AI-lite при quota/rate-limit/network errors. Нельзя ломать HF runtime и нельзя логировать токены/полный приватный prompt.
| PR10 | Архитектурная инвентаризация слоёв `core/src/utils/bank_bot` | P2 | completed |
| PR11 | Сокращение legacy-дублей и shim-слоёв | P2 | completed |
| PR12 | Упрощение wiring и startup-кода в `bot/bot.py` и entrypoints | P2 | completed |
| PR13 | Ревизия structured logging и эксплуатационных полей | P2 | completed |

**PR10-PR11 notes:** выполнена инвентаризация слоёв и закреплён runtime/legacy contract в `docs/README.md`. Рискованные runtime-зависимости не удалялись; legacy/shim namespaces (`src.parsers`, `core/repositories`, `utils/*` shims, aiogram `shop_commands.py`) зафиксированы как frozen/compatibility, новый код направлен в канонические слои.

**PR12-PR13 notes:** `bot/bot.py` получил чистый `build_polling_kwargs(is_hf)` без изменения HF timeout/retry semantics; structured polling logs сохранены. UX/watchlist закрыт безопасными runtime-правками: `/shop` и `/games` больше не дублируют вывод, `/games_list` показывает активные сессии, `/dnd_*` исправлены на `core.systems.dnd_system`, неизвестные команды получают fallback-ответ.

**TRIVIA01 notes (STATUS: completed, 2026-08-03):** Мини-игра «Брейн-Ринг по Канону Олеговируса». Команда `/trivia` запускает нативную неанонимную Telegram-викторину (quiz-poll, а не inline-кнопки) с вопросом по лору из канона (`data/canon_knowledge.txt` + пул `bot/trivia/questions.py`). Первый правильный ответ через `PollAnswerHandler` определяет победителя и даёт **10 монет** (константа `TRIVIA_COINS_REWARD`), транзакция `trivia_win` пишется в PostgreSQL. Защита от спама: антиспам-таймаут 60 сек на чат. AI-генерация через `generate_trivia_question()` с fallback на пул из 23 вопросов.**Проверено 2026-08-03: починен async-тест (await), починен Vercel-вебхук `/trivia` (await async-функции через asyncio.run), текст награды приведён к фактическим +10.**

---

### Testing Strategy — Phase 2 Modules (историческая детализация)

### Общие принципы тестирования

Каждый модуль Phase 2 должен пройти **ручное тестирование** (manual testing) перед финальным завершением:

1. **Запуск бота** — локально через `py -3.12 bot/main.py` или на HF
2. **Проверка команд** — каждая команда модуля тестируется вручную
3. **Edge cases** — проверка ошибок, пустых данных, некорректного ввода
4. **UI/UX** — корректность отображения, кнопок, форматирования
5. **Database** — проверка сохранения данных в БД через SQL-запросы
6. **Integration** — проверка взаимодействия с другими модулями

### Manual Testing Checklist по модулям

#### 🎮 Geometry Dash Module (GD-TEST)

**Вес:** 3%

**Команды для тестирования:**
- [ ] `/submit` — отправка прохождения (видео/фото)
  - [ ] Ввод названия уровня
  - [ ] Загрузка видео
  - [ ] Загрузка фото
  - [ ] Предпросмотр медиа
  - [ ] Подтверждение отправки
  - [ ] Отмена отправки
  - [ ] Проверка записи в `submissions` таблицу
  - [ ] Проверка обновления `player_stats.total_submissions`
- [ ] `/moderate` (admin) — модерация заявок
  - [ ] Отображение списка pending submissions
  - [ ] Пагинация (⬅️ Назад / ➡️ Вперёд)
  - [ ] Подтверждение заявки (✅)
  - [ ] Отклонение заявки (❌)
  - [ ] Проверка обновления `submissions.status`
  - [ ] Проверка обновления `player_stats.total_approved`
  - [ ] Проверка создания `level_completions` записи
- [ ] `/leaderboard` — топ-100 уровней (pending)
- [ ] `/my_stats` — личная статистика (pending)
- [ ] `/player_stats @user` — статистика игрока (pending)
- [ ] `/add_level` (admin) — добавление уровня (pending)
- [ ] `/set_level_position` (admin) — изменение позиции (pending)
- [ ] `/gd_user <ник>` — статистика из GD API (pending)
- [ ] `/gd_level <id>` — информация об уровне (pending)

**Edge cases:**
- [ ] Отправка текста вместо медиа в `/submit`
- [ ] Отправка `/submit` без названия уровня
- [ ] Модерация несуществующей заявки
- [ ] Доступ к `/moderate` не-админом
- [ ] Пустой список заявок в `/moderate`

**Database checks:**
- [ ] `SELECT * FROM submissions WHERE user_id = <test_user>`
- [ ] `SELECT * FROM player_stats WHERE user_id = <test_user>`
- [ ] `SELECT * FROM level_completions WHERE user_id = <test_user>`

---

#### ♟ Chess Module (CH-TEST)

**Вес:** 2%

**Команды для тестирования:**
- [ ] `/chess link <ник>` — привязка Lichess аккаунта
  - [ ] Проверка существования ника через Lichess API
  - [ ] Сохранение в `chess_accounts`
  - [ ] Обработка несуществующего ника
- [ ] `/chess rating` — рейтинг пользователя
  - [ ] Отображение рейтинга из Lichess
  - [ ] Обработка отсутствия привязки
- [ ] `/chess stats` — статистика пользователя
  - [ ] Отображение статистики из Lichess
- [ ] `/online` — кто онлайн на Lichess
  - [ ] Список онлайн пользователей из команды
  - [ ] Кэширование на 30 секунд
- [ ] `/puzzle` — задача с наградой
  - [ ] Получение случайной задачи из Lichess
  - [ ] Начисление 5 монет в `user_coins`
  - [ ] Ограничение: раз в минуту
- [ ] `/chess club info` — информация о клубе
  - [ ] Отображение информации о LucasTeam клубе
  - [ ] Inline-кнопка с URL

**Edge cases:**
- [ ] Привязка уже привязанного аккаунта
- [ ] Запрос рейтинга без привязки
- [ ] Повторный `/puzzle` раньше минуты
- [ ] Lichess API недоступен

**Database checks:**
- [ ] `SELECT * FROM chess_accounts WHERE user_id = <test_user>`
- [ ] `SELECT * FROM user_coins WHERE user_id = <test_user>`

---

#### 🌟 Universe Module (UN-TEST)

**Вес:** 2%

**Команды для тестирования:**
- [ ] `/infect` — заражение вирусом
  - [ ] Случайный выбор вируса (олеговирус/LTL-паразит)
  - [ ] Сохранение в `infection_status`
  - [ ] Отображение симптомов
- [ ] `/tea` — чай для облегчения
  - [ ] Временное облегчение (1 час)
  - [ ] Обновление `tea_cooldown_until`
  - [ ] Cooldown проверка
- [ ] `/daily_prayer` — ежедневная молитва
  - [ ] Случайная молитва из списка
  - [ ] Проверка: не чаще раза в день
  - [ ] Сохранение в `daily_prayer_log`
- [ ] `/olegovirus_name` — генерация имени через AI (pending)
- [ ] `/lore_event` — генерация события через AI (pending)

**Edge cases:**
- [ ] Повторный `/infect` при активной инфекции
- [ ] `/tea` раньше cooldown
- [ ] Повторный `/daily_prayer` в тот же день
- [ ] AI недоступен для генерации

**Database checks:**
- [ ] `SELECT * FROM infection_status WHERE user_id = <test_user>`
- [ ] `SELECT * FROM daily_prayer_log WHERE user_id = <test_user>`

---

#### 🤖 AI Module (AI-TEST)

**Вес:** 2%

**Команды для тестирования:**
- [ ] `/chat олеговирус <текст>` — диалог с олеговирусом
  - [ ] Персонализированный промпт (кхм-кхм, навязчивый)
  - [ ] Ответ от AI
  - [ ] Fallback при недоступности AI
- [ ] `/chat чай <текст>` — диалог с чаем
  - [ ] Персонализированный промпт (мудрый, eight-nine)
  - [ ] Ответ от AI
- [ ] `/generate_prayer` — генерация молитвы
  - [ ] Генерация через AI с ключевыми словами (чай, eight-nine, настой)
  - [ ] Fallback на предустановленные молитвы
- [ ] `/ask_canon <вопрос>` — вопросы по канону
  - [ ] Поиск в `data/canon_knowledge.txt`
  - [ ] Ответ с релевантной информацией
  - [ ] Fallback при отсутствии совпадений
- [ ] `/ai_model <название>` — выбор модели
  - [ ] Сохранение в `user_preferences`
  - [ ] Применение при следующих вызовах

**Edge cases:**
- [ ] `/chat` без персонажа
- [ ] `/chat` с неизвестным персонажем
- [ ] AI API недоступен (все провайдеры)
- [ ] `/ask_canon` с вопросом вне канона
- [ ] `/ai_model` с несуществующей моделью

**Database checks:**
- [ ] `SELECT * FROM user_preferences WHERE user_id = <test_user>`

---

#### 🧑‍🏫 Mom Module (MOM-TEST)

**Вес:** 2%

**Команды для тестирования:**
- [ ] `/reading_trainer` — ссылка на веб-приложение
  - [ ] Inline-кнопка с URL
  - [ ] Открытие веб-приложения
- [ ] Веб-приложение: экран чтения
  - [ ] Загрузка 6 предложений
  - [ ] Регулировка шрифта (A+ / A-)
  - [ ] Сохранение размера шрифта в localStorage
  - [ ] Кнопка "Дальше →"
  - [ ] Кнопка "Новый текст"
- [ ] Веб-приложение: экран вопросов
  - [ ] Отображение 2-3 вопросов
  - [ ] Ввод ответа
  - [ ] Проверка ответа (регистронезависимое сравнение)
  - [ ] Правильный ответ: ✓ Верно!
  - [ ] Неправильный ответ: ✗ Неверно, попробуй ещё
  - [ ] Переход к следующему вопросу
  - [ ] Кнопка "← Назад к чтению"
- [ ] Веб-приложение: печать
  - [ ] Кнопка "🖨️ Печать"
  - [ ] Печать единым листом (предложения + вопросы с пустыми строками)
  - [ ] Скрытие кнопок и полей ввода при печати
- [ ] Backend: `/reading_generate`
  - [ ] Генерация через HF API (mistralai/Mistral-7B-Instruct-v0.2)
  - [ ] Fallback на predefined sets при ошибке API
  - [ ] Таймаут 15 секунд

**Edge cases:**
- [ ] HF API недоступен (fallback на predefined sets)
- [ ] Ответ с лишними пробелами
- [ ] Печать без загруженного текста
- [ ] Регулировка шрифта за пределы 24-72px

**Frontend checks:**
- [ ] Адаптивный дизайн на телефоне (iPhone SE)
- [ ] Адаптивный дизайн на планшете (iPad)
- [ ] localStorage сохраняет размер шрифта

---

### Testing Progress (историческая детализация)

| Module | Commands Tested | Edge Cases | DB Checks | Status |
|--------|----------------|------------|-----------|--------|
| GD | 0/9 | 0/5 | 0/3 | 0% |
| CH | 5/7 | 2/4 | 0/2 | 71% |
| UN | 0/5 | 0/4 | 0/2 | 0% |
| AI | 3/5 | 2/5 | 0/1 | 60% |
| AIC | 0/2 | 0/3 | 0/1 | 0% |
| MOM | 0/4 | 0/4 | 0/0 | 0% |
| Admin | 2/2 | 0/0 | 0/0 | 100% |
| **Total** | **10/34** | **4/25** | **0/9** | **29%** |

### CH tested (2026-06-20):
- ✅ /chess_link LucasTeam — account linked
- ✅ /chess_rating — ratings with blitz/rapid labels
- ✅ /chess_stats — full stats (2525 games, winrate)
- ✅ /puzzle — random puzzle with FEN derivation from PGN
- ✅ /chess_history — works (empty state OK)
- ✅ puzzle answer handler — UCI moves accepted and verified
- ✅ /errors — admin error journal
- ✅ /clear_errors — clears error log

### Bugs found & fixed:
- `text` variable shadowed `sqlalchemy.text()` → renamed to `msg_text`
- Regex broke `response.text` → fixed
- `response.msg_text` → `response.text`
- `if text` → `if msg_text` (4 places)
- Chess labels: "Молния"→"Блиц", "Быстрая"→"Рапид"
- `/puzzle` "задача дня" → "задача" (random now)
- `games.total` mapping from Lichess API `count.all`
- `/puzzle/next` doesn't return FEN → derive from PGN via python-chess
- Solution format: list vs string handled
- `chess_games` auto-table creation on startup

---

### Testing Notes (историческая детализация)

- Тестирование проводится вручную через Telegram клиент
- Для локального тестирования: `py -3.12 bot/main.py`
- Для HF тестирования: через production bot в https://t.me/lucasteamgroup
- Database checks через SQL-запросы к Supabase PostgreSQL
- Все edge cases должны быть покрыты
- UI/UX проверяется на корректность отображения, форматирования, кнопок
- После завершения тестирования модуля — обновить статус в `projectbrief.md`

---

### Phase 13: Repo History Reader (историческая детализация; блок B23)

> Запрос пользователя (2026-11-16): «добавь новый бета-модуль — читалку истории репозиториев. человек кидает в него ссылку на репозиторий (например, https://github.com/lucasteamalt12321/GAL). система читает git log (и похожие команды), memory_bank/progress.md и memory_bank/projectbrief.md (при наличии), загружает это в ИИ и ИИ выдаёт что добавилось за выбранный период».

| ID | Deliverable | Status |
|----|-------------|--------|
| RH-01 | `api/repo_history.py`: парсинг GitHub-URL, период (дни/свои даты), коммиты через GitHub REST API (кап 300), memory_bank-файлы с raw.githubusercontent.com, сборка промпта | completed |
| RH-02 | Роуты `GET /repo_history` + `POST /api/repo_history/analyze` в `api/index.py`, rate-limit (аноним 3/час, вошедший 10/час), сводка от ИИ | completed |
| RH-03 | Бета-карточка в хабе + `HUB_KEY['/repo_history']` | completed |
| RH-04 | Тесты `tests/unit/test_repo_history.py` (30 шт., вкл. `node --check`) | completed |
| RH-05 | Кнопка «⚡ Короче» — краткая выжимка (1–3 предложения), `brief`-флаг в analyze | completed |
| RH-06 | Уточняющий вопрос ИИ о конкретном моменте: `POST /api/repo_history/ask`, TTL-кэш контекста, панель вопроса на странице | completed |
| RH-TEST | Прод-смоук после деплоя (ручная проверка на живом репозитории) | pending |

Ключевое решение: история читается через GitHub REST API `GET /repos/{owner}/{repo}/commits?since=&until=` (эквивалент `git log`), а не через `git clone` — на Vercel нет git-бинарника, клонирование не укладывается в maxDuration 60 с. Только публичные github.com-репозитории; опциональный `GITHUB_TOKEN` из env снимает лимит 60 запросов/час. Новых таблиц БД нет — модуль stateless.

---

### Phase 14: Personal AI Key (историческая детализация; блок B24)

> Запрос пользователя (2026-11-17): «В LThub добавь возможность зарегистрированному пользователю добавить свой API нейронки. этот ключ сохраняется в БД (незашифровано — шифрование добавим как будет время) и приоритетно используется для этого пользователя».

| ID | Deliverable | Status |
|----|-------------|--------|
| AIKEY-01 | Колонки `web_users.ai_provider/ai_api_key/ai_model` (бутстрап `_ensure_web_user_columns` + миграция `011_user_ai_key.sql`); API `GET/POST/DELETE /api/account/ai-key` (auth, валидация, ключ наружу только превью) | completed |
| AIKEY-02 | Приоритет в `_ai_chat`: личный ключ пользователя пробуется первым (`_ai_chat_with_user_key`, резолв в `before_request` + кэш в `flask.g`), при отказе/пустом ответе — серверная цепочка Gemini→Groq→OpenRouter; гейты `_pc_ai_chat`/`/api/test_ai` учитывают личный ключ | completed |
| AIKEY-03 | UI «🔑 Мой AI-ключ» в `/account`: провайдер (OpenRouter/Gemini/Groq), ключ, модель (опц.), сохранить/удалить | completed |
| AIKEY-04 | Тесты `tests/unit/test_user_ai_key.py` (10 шт.: auth, CRUD, валидация, приоритет, fallback, бутстрап колонок, UI) | completed |
| AIKEY-05 | Единые подсказки при ошибках ИИ во всех модулях: `core/ai_errors.py` (текст + ссылка на профиль), подключение в веб-модулях, D&D и Telegram-боте, JS-хелпер `LTHubAI` на всех страницах; тесты `tests/unit/test_ai_error_hints.py` | completed |
| AIKEY-TEST | Прод-смоук после деплоя (сохранить ключ → запрос к ИИ идёт через него) | pending |

Ключевое решение: ключ хранится в БД в открытом виде (явное решение пользователя, шифрование — отдельная будущая задача). Приоритет реализован внутри `_ai_chat` через резолв сессии из заголовков запроса — все веб-вызовы ИИ (чат, куратор, code explainer, repo history и т.д.) получают поведение автоматически, без правки call-sites. Вне Flask-контекста (бот/скрипты) поведение не меняется.

---

### Phase 15: Google OAuth (историческая детализация; блок B25)

> Запрос пользователя (2026-11-18): «добавь сюда вход через google».

| ID | Deliverable | Status |
|----|-------------|--------|
| GOOG-01 | `core/google_oauth.py`: OAuth 2.0 code + PKCE S256 через Google (`accounts.google.com` → `oauth2.googleapis.com/token` → userinfo), state/verifier/next в HttpOnly-cookie, поиск/создание `web_users` по `google_subject`, суффикс при занятом логине, бонус +100 новому аккаунту, одноразовая передача токена (`/auth/google/done` + `/api/auth/google/session`) | completed |
| GOOG-02 | Колонки `web_users.google_subject/google_email` (бутстрап `_ensure_web_user_columns` + миграция `012_google_oauth.sql`); кнопки «Войти через Google» / «Зарегистрироваться через Google» на `/login` и `/register` (фирменный белый стиль с логотипом G, видны только при настроенных `GOOGLE_CLIENT_ID`/`GOOGLE_CLIENT_SECRET`); параметр `redirect` сохраняется | completed |
| GOOG-03 | Тесты `tests/unit/test_google_oauth_client.py` (21 шт.: PKCE/state, создание/повторный вход, суффиксы, fallback логина, 502/400/404, санитайзер redirect, интеграция страниц + `node --check`) | completed |
| GOOG-TEST | Прод-настройка и смоук: создать OAuth-клиент в Google Cloud Console (authorized redirect URI `https://lthub.vercel.app/api/auth/google/callback`), задать `GOOGLE_CLIENT_ID`/`GOOGLE_CLIENT_SECRET` в Vercel env, применить миграцию 012, живой вход | pending |

Ключевое решение: профиль берётся с Google userinfo endpoint по access-токену, полученному server-side обменом кода с `client_secret` (TLS-канал доверенный — JWT-библиотека не нужна, новых зависимостей нет). Email Google хранится в отдельной колонке `google_email`; колонка `web_users.email` НЕ затрагивается и авто-привязки по email нет (защита от захвата аккаунта через неверифицированный email при обычной регистрации). Без настроенных env кнопки скрыты, `/auth/google` отдаёт 404 — прод не ломается.
