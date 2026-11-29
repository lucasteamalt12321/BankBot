# Active Context

## 📋 Задачи от пользователя (живой список, сессия 2026-08-31)

> Стоящее указание пользователя: **«все задания, которые я тебе пишу, записывай в mb»**. Каждая новая задача из чата ДОПИСЫВАЕТСЯ сюда. Перед деплоем собрать все незакоммиченные правки и прогнать `ruff` + `pytest`.

### 🔍 В работе (2026-11-29): интеграция топ-50 LTHub с @GD_SearchBot (B26 / GDSEARCH)

> Запрос: «давай сначала сделаем всё на нашей стороне. потом скажем ему, что ему надо сделать». В `@GD_SearchBot` появится inline-кнопка «Топ LucasTeam»; по нажатию бот должен вывести топ текстом, 50 уровней.

- **Наша сторона (GDSEARCH-01…02):** публичный `GET /api/integrations/gd-search/top` в `api/index.py`; JSON содержит `items`, готовый `text` и массив `messages`, разбитый по лимиту Telegram 4096. Топ фиксирован на 50, кеш 5 минут, rate-limit 60 запросов/мин на IP, 429 с `Retry-After`, 503 при реальной ошибке БД (`get_gd_leaderboard(..., raise_on_error=True)`).
- **Контракт и документация:** `docs/API.md` (полный JSON/ошибки/заголовки) и `docs/README.md` (архитектурная сводка). Новые unit-тесты в `tests/unit/test_web_portal_e2e.py`: контракт, кеш, пустой топ, 429/503 и разбиение сообщений.
- **Проверки:** целевые тесты интеграции — **5 passed**; полный GD-набор (`test_web_portal_e2e`, `test_gd_coop`, `test_gd_commands`, `test_gd_player_stats`, `test_gd_models`) — **114 passed / 1 skipped**. Ruff `0.15.15` и `compileall` — чисто.
- **Сторона друга (GDSEARCH-BOT, открыто):** добавить inline-кнопку, по callback запросить endpoint, отправить каждый элемент `messages` обычным текстом, обработать 429/503/таймауты. Инструкцию передать после завершения нашей стороны.
- **Публикация:** коммиты `971437f` и `a2d72b7` запушены в `origin/main` (`19ad494..a2d72b7`); Vercel Git-интеграция завершила production-деплой успешно (`4GrGqQ4MrKiAhAVAVnEyroHivwbX`). Прод-смоук `GET /api/integrations/gd-search/top` → **200 JSON**: `count=16` (в БД сейчас 16 уровней из лимита 50), `messages=1`, `X-Integration-Name: GD-Search`; Vercel нормализовал `Cache-Control` до `public, max-age=60`. До деплоя endpoint возвращал 404 — на скриншоте друга в 15:55 кнопка «Топ LucasTeam» уже была, но бот показывал «Топ временно недоступен»; теперь можно повторить запрос.

### ✅ Закрыто (2026-11-18): единые подсказки «добавьте свой ключ» при ошибках ИИ (B24 / AIKEY-05)

> Запрос: «сделай, чтобы во всех модулях при ошибках ИИ предлагалось добавить свой ключ и даёт ссылку на вставление ключа в профиле».

- **Единый источник текстов:** новый `core/ai_errors.py` — `ai_error(reason, prefix=…, with_hint=True)`, `ai_error_payload()`, `ai_key_hint()`, `ai_key_url()` (адрес сайта из `SITE_URL`/`PUBLIC_URL`, иначе `https://lthub.vercel.app`), `ai_key_js()`. Подсказка: «🔑 Можно подключить свой API-ключ ИИ — тогда запросы пойдут через него: <сайт>/account#ai-key».
- **Legacy-контракт сохранён:** строковые функции (`call_ai_api`, `call_ai_with_memory`) определяют отказ по префиксу «❌» — поэтому `ai_error(..., prefix="❌")`; иначе вызывающий код принял бы ошибку за ответ ИИ.
- **Подключено во всех модулях:** веб (`/api/ai_chat` 429, `_pc_ai_chat`, code explainer, md2pdf, repo history ask, family chat/report, тренажёр окончаний, план и куратор ОГЭ, `/api/test_ai`), D&D (`api/dnd_runtime.py`), Telegram-бот (`bot/commands/ai_commands_ptb.py`, `bot/ai/service.py` AI-lite, `core/systems/dnd_ai_master.py`) и веб-обработчики команд бота (`/ask_canon`, `/generate_prayer` — покрыты через `call_ai_api`).
- **JS-хелпер на всех страницах:** `inject_theme()` (`core/theme.py`) добавляет `<script id="app-ai-key-hint">` с `LTHubAI.hint()/hintMd()/hintHtml()`; страница `/repo_history` (вне темы) вставляет его сама. В JSON-ошибках приходит готовый текст со ссылкой, в inline-JS — кликабельная ссылка (`hintHtml`) или markdown-ссылка (`hintMd` для `mdLite`).
- **Правдивость подсказки в D&D:** `api/dnd_runtime.py` шёл по собственной цепочке провайдеров и игнорировал личный ключ — добавлена первая попытка `_call_ai_with_user_key()` (ленивый импорт `api.index`; вне Flask-контекста ключа нет → серверная цепочка). Без этого обещание «добавьте свой ключ» было бы пустым.
- **Переход по ссылке:** `/account#ai-key` подсвечивает блок «🔑 Мой AI-ключ» и ставит фокус в поле ввода.
- **Проверки:** `tests/unit/test_ai_error_hints.py` — **12 passed**; полный `tests/unit` — **1662 passed / 11 skipped / 0 failed** (140 с); `ruff check` по `core/`, `api/`, `bot/` — чисто. `docs/README.md` — раздел «Единые подсказки при ошибках ИИ». `projectbrief.md` — AIKEY-05 completed; B24 остаётся `in_progress` (AIKEY-TEST — прод-смоук личного ключа), прогресс проекта **77.5 %** без изменений.

### 🔍 В работе (2026-11-18): вход через Google (B25 / GOOG)

> Запрос: «добавь сюда вход через google». Реализовано по образцу утверждённого GAL OAuth-клиента.

- **Код:** новый `core/google_oauth.py` (OAuth code + PKCE S256, `prompt=select_account`, scope `openid email profile`; обмен кода с `client_secret` server-side, профиль через Google userinfo — без JWT-библиотек и новых зависимостей). Роуты `GET /auth/google`, `GET /api/auth/google/callback`, `GET /auth/google/done`, `GET /api/auth/google/session` (одноразовая передача токена в `localStorage.web_token`, как у GAL). Проводка в конце `api/index.py`.
- **БД:** колонки `web_users.google_subject` (уникальный индекс) / `google_email` через `_WEB_USER_OPTIONAL_COLUMNS` + миграция `database/migrations/012_google_oauth.sql`. `web_users.email` НЕ затрагивается, авто-привязки по email нет (email при обычной регистрации не верифицируется → вектор захвата аккаунта). Логин из local-part email/имени, суффиксы при занятости, `created_via='google_oauth'`, бонус +100.
- **UI:** кнопки «Войти через Google» (`/login`) и «Зарегистрироваться через Google» (`/register`) — белый фирменный стиль с SVG-логотипом G; видны только при заданных `GOOGLE_CLIENT_ID`+`GOOGLE_CLIENT_SECRET` (плейсхолдер `__GOOGLE_OAUTH_ON__` → true/false в inline-JS); `redirect` сохраняется. Без env `/auth/google` → 404, прод не ломается.
- **Проверки:** `tests/unit/test_google_oauth_client.py` — 21 тест; целевые Google+GAL — **28 passed**; полный `tests/unit` — **1651 passed / 11 skipped / 0 failed** (87 с); ruff check/format чист. Браузерный смоук на локальном сервере + мок-Google (отдельный Flask на 5098): кнопки рендерятся, href с redirect, 302 на Google с PKCE/state/HttpOnly-cookie; полный цикл клик→мок→callback→done→`/account` (токен в localStorage, аккаунт `smoke_user`/`Smoke User`, +100 монет); повторный вход переиспользует аккаунт (1 user, 1 бонус); консоль без ошибок. Смоук-БД и мок удалены, серверы остановлены.
- **Память:** `projectbrief.md` — B25 (GOOG-01…03 completed, GOOG-TEST pending), ребаланс B11 `5.5→5` / B21 `2.5→2`, прогресс **77.5 %** без изменений; `docs/README.md` — раздел «Google OAuth».
- **Публикация (по «продолжай»):** коммит `35d93f9` → `origin/main` → Vercel production `dpl_Bzy8U9Ga6N2xC1GxuE5apecgZ9A6` ● Ready, alias обновлён. Прод-смоук (deployment-URL): `/login`, `/register` → 200, `GOOGLE_OAUTH_ON=false` (кнопка скрыта — env нет), `/auth/google` → 404, GAL-кнопка на месте. `vercel env ls production`: Google-переменных нет.
- **Открыто (нужен пользователь):** GOOG-TEST — создать OAuth-клиент в Google Cloud Console (redirect URI `https://lthub.vercel.app/api/auth/google/callback`), задать `GOOGLE_CLIENT_ID`/`GOOGLE_CLIENT_SECRET` в Vercel env, применить миграцию 012 в Supabase (креды-блокер тот же, что у 011), живой прод-вход.

### 🔍 В работе (2026-11-18): пуш + деплой B24/RH; миграция 011 — блокер на прод-кредах

> Запрос: «делай это» — подтверждение двух ранее предложенных действий: запушить `0c47920`+`523c73c` в `main` (→ Vercel-деплой) и применить миграцию `011_user_ai_key.sql` к проду Supabase.

- **✅ Пуш + деплой выполнены.** `origin/main` был `6398d59` (behind=0/ahead=2, чистый FF). `git push` → `6398d59..523c73c`. Vercel продакшен `dpl_HxWiKfPDgtrGKCca3CSnGUB4f8Wa` ● Ready, alias `lthub.vercel.app` обновлён. Смоук прода: `/`, `/repo_history`, `/account` → **200**. Прод теперь = `523c73c` (B24 «личный AI-ключ» + RH negative-кэш/точные сообщения лимитов; ранее прод=`6398d59` без них).
- **⚠️ Миграция 011 НЕ применена — блокер.** Прод-строка Supabase недоступна: `config/.env.local` пароль устарел (`password authentication failed`, pooler `aws-0-eu-west-1`, ref `xrrdliznuyausiutxqwv`); Vercel `DATABASE_URL` — секрет (`env pull` → `[SENSITIVE]`); дашборд Supabase в браузере → sign-in (нет авторизации). Повторные auth-попытки не делал. Других реальных прод-кредов локально нет.
- **Прод стабилен без миграции.** Колонки `ai_*` авто-добавляются только при регистрации (`_ensure_web_user_columns`). `GET /api/account/ai-key` + `before_request`-резолв гасят ошибку молча → существующие фичи работают; **`POST /api/account/ai-key` для существующего пользователя → 500**, пока колонки не добавлены.
- **Как закрыть (нужен пользователь):** применить `011_user_ai_key.sql` в Supabase Dashboard → SQL Editor → Run; ИЛИ дать актуальный прод-`DATABASE_URL` / обновить `config/.env.local`; ИЛИ авторизовать браузер в Supabase (тогда применю сам). После — AIKEY-TEST прод-смоук (сохранение ключа → превью → приоритет в `_ai_chat`).
- **Память:** `progress.md` Changelog 2026-11-18 + `last_checked_commit`→`523c73c`. Код не менялся.

### 🔍 В работе (2026-11-17): личный AI-ключ пользователя (B24 / AIKEY)

> Запрос: «В LThub добавь возможность зарегистрированному пользователю добавить свой API нейронки. этот ключ сохраняется в БД (незашифровано — шифрование добавим как будет время) и приоритетно используется для этого пользователя».

- **Хранение:** колонки `web_users.ai_provider/ai_api_key/ai_model` через `_WEB_USER_OPTIONAL_COLUMNS` (бутстрап `_ensure_web_user_columns`) + миграция `database/migrations/011_user_ai_key.sql`. Ключ в БД в открытом виде — явное решение пользователя; шифрование — будущая отдельная задача.
- **API:** `GET/POST/DELETE /api/account/ai-key` (сессия обязательна; провайдеры openrouter/gemini/groq; ключ ≤255, модель ≤128; GET отдаёт только маскированное превью, полный ключ наружу не уходит).
- **Приоритет:** `_ai_chat` → `_request_user_ai_config()` (резолв сессии из заголовков запроса, кэш в `flask.g`) → `_ai_chat_with_user_key()` пробует ключ пользователя первым (модель из профиля или дефолт провайдера, retry 429, reasoning-off attempt); отказ/пустой 200 → серверная цепочка Gemini→Groq→OpenRouter. Все веб-модули получают поведение автоматически; вне Flask-контекста цепочка не меняется. Гейты `_pc_ai_chat` и `/api/test_ai` теперь учитывают личный ключ. **Резолв вынесен в `@app.before_request`**: полный прогон поймал баг — резолв внутри `_ai_chat`, вызванного из `log_error` в открытой транзакции хендлера, открывал вложенное соединение и на SQLite/StaticPool откатывал внешнюю транзакцию (падал `test_exam_center`, записи study_progress терялись). `_get_user_ai_config` не зовёт `log_error` (рекурсия log_error→AI→резолв).
- **UI:** блок «🔑 Мой AI-ключ» в `/account` (провайдер-select, ключ password-input, модель опц., сохранить/удалить, статус с превью).
- **Тесты:** новый `tests/unit/test_user_ai_key.py` — 10 тестов; целевые (exam/study/fallback) — **35 passed**; полный `tests/unit` — **1629 passed / 11 skipped / 0 failed** (96 с); `node --check` JS `/account` — ок; ruff check чист (format — только свои куски, чужие незакоммиченные участки не трогал).
- **Браузерный смоук (локальный сервер + sqlite):** блок рендерится; сохранение через UI → маскированное превью `sk-o…cdef` + кнопка «Удалить»; приоритет вживую — `/api/test_ai` с токеном ушёл в OpenRouter с ключом пользователя (401 на фейковый ключ), без токена «ключи не настроены»; удаление через UI работает. Сервер остановлен, смоук-БД удалена, временный worktree убран.
- **Коллизия с параллельным сеансом:** в дереве лежат его незакоммиченные правки (`api/index.py` RH-фикс, `test_repo_history_fallback.py`, mb-файлы). Мои правки аддитивные/локальные; коммит+деплой смешает оба блока — решение за пользователем, unilateral push не делал.
- **Память:** `projectbrief.md` — B24 (AIKEY-01…04 completed, AIKEY-TEST pending), ребаланс B11 `6→5.5` / B21 `3→2.5`, прогресс **77.5 %** без изменений; `docs/README.md` — раздел «Personal AI Key».
- **Открыто:** AIKEY-TEST — прод-смоук после деплоя; коммит (после решения по WIP параллельного сеанса).

### 🔍 В работе (2026-11-16): бета-модуль — читалка истории репозиториев (B23 / RH) + «Короче» и Q&A

> Запрос 1: «добавь новый бета-модуль - читалку истории репозиториев. человек кидает в него ссылку на репозиторий (например, https://github.com/lucasteamalt12321/GAL). система читает git log (и похожие команды), memory_bank/progress.md и memory_bank/projectbrief.md (при наличии), загружает это в ИИ и ИИ выдаёт что добавилось за выбранный период». План утверждён пользователем («Утверждаю, делай»).
> Запрос 2: «добавь возможность спросить у ИИ конкретный момент, а также краткую кнопку "Короче"». Выполнено.

- **Решение:** история через GitHub REST API `commits?since=&until=` (эквивалент git log), без git clone — на Vercel нет git-бинарника и лимит 60 с. Только публичные github.com-репо; `GITHUB_TOKEN` из env опционально (лимит 60 запросов/час без него).
- **Код:** новый `api/repo_history.py` (парсинг URL/периода, fetch коммитов кап 300, memory_bank-файлы с raw.githubusercontent.com, промпт, HTML страницы); роуты `GET /repo_history` + `POST /api/repo_history/analyze` в `api/index.py` (аноним 3/час на IP, вошедший 10/час); бета-карточка «История репозитория» + `HUB_KEY['/repo_history']`. Stateless, без новых таблиц БД.
- **Расширение (запрос 2):** кнопка «⚡ Короче» (`brief:true` → max_tokens 250, выжимка 1–3 предложения) и Q&A-панель после анализа (`POST /api/repo_history/ask`, вопрос ≤500 символов, ответ только по коммитам; вошедший 20/час, аноним 5/час). In-memory TTL-кэш контекста `get_context()` (600 с, кап 200) — brief/ask не дёргают GitHub повторно; на cold start кэш пуст → повторный fetch.
- **Тесты:** `tests/unit/test_repo_history.py` — 44 теста (вкл. `node --check`); полный `tests/unit` — **1611 passed / 11 skipped / 0 failed**; ruff чист. Попутно пойман и исправлен баг `days=0` → молча становился 7. Фронтенд-смоук через подмену fetch (локальных AI-ключей нет): brief/полный анализ/Q&A рендерятся корректно; реальные 400/429 проверены на локальном сервере.
- **Память:** `projectbrief.md` — блок B23 (RH-01…RH-06 completed, RH-TEST pending), ребаланс весов B12/B16/B21 под сумму 100, прогресс 77.5 % без изменений; `docs/README.md` — раздел «Repo History Reader» (вкл. get_context/brief/ask).
- **Открыто:** RH-TEST — прод-смоук после деплоя; коммит модуля не сделан. В дереве также лежат незакоммиченные правки багханта 2026-11-14 (параллельный сеанс) — коммитить раздельно.

### ✅ Закрыто (2026-11-16): фикс отказа ИИ 429 в /repo_history («исправь» + логи бота)

> Запрос: скриншот прода `lthub.vercel.app/repo_history` (GAL, «Последние 30 дней») с ошибкой «ИИ недоступен, попробуйте позже» + «исправь». Затем пользователь приложил логи: `[REPOHIST] AI summary failed, status=429` (18:16–18:29, многократно) — рейт-лимит всех AI-провайдеров подтверждён.

- **Причина:** `_ai_chat` → не-200/None (Gemini/Groq/OpenRouter на 429); базовый analyze (HEAD `38da01d`) отдавал 502. Усилители: у OpenRouter не было retry 429; промпт ~36 КБ; повторные запросы того же репо/периода снова били по ИИ (кэшировался только GitHub-контекст, не сводка); `log_error` при отказе ИИ сам зовёт ИИ за «💡 рекомендацией» (в проде ограничен 1/300с на модуль — НЕ трогал, вне scope).
- **Фикс (незакоммичен):** `api/repo_history.py` — `build_fallback_summary()` (детерминированная сводка по префиксам коммитов, пометка «ИИ недоступен»), бюджеты промпта 30000→12000 / 15000→6000 (~36→~13 КБ), кэш готовой сводки `get_cached_summary()`/`put_cached_summary()` (TTL 600 с, кап 200, только успешный ответ). `api/index.py` — analyze: кэш-проверка до `get_context`, при отказе ИИ → fallback (HTTP **200**, `ai:false`) вместо 502, успех → в кэш; `_ai_chat`: retry 429 OpenRouter (`for retry in range(3)`, `sleep(2*(retry+1))`). Фронтенд не менялся (DOMPurify/textContent — XSS нет; ошибка больше не показывается). Q&A `ask` не тронут (WIP параллельного сеанса).
- **2-й скриншот («Слишком много запросов… после пятиминутного перерыва»):** это НЕ отказ ИИ, а наш rate-limit analyze (вошедший: 10/час `_check_db_rate` + 5/мин `_check_ai_rate`; оба инкрементируются на каждом запросе, включая упавшие с 502). Повторные клики во время AI-429 шторма на проде сожгли часовой лимит → 5 минут не сбрасывают часовое окно. **Фикс:** точные сообщения (часовой/минутный лимит разделены на отдельные `if`, семантика инкрементов сохранена — DB-first short-circuit; текст называет лимит и окно). Сами лимиты/поведение НЕ менял (защищены тестом параллельного сеанса). Текущее часовое окно на проде очистится само в течение часа; деплой предотвратит будущие штормы, но не сбросит уже сожжённый лимит.
- **Проверки:** `tests/unit/test_repo_history_fallback.py` (9 тестов: группировка/brief/truncated/пустой ответ→fallback/retry 429/кэш успеха/negative-кэш fallback/negative-кэш обходит лимит/сообщение часового лимита/сообщение минутного лимита); `test_repo_history.py::test_analyze_ai_unavailable` → 200/`ai:false`; autouse-фикстуры чистят `_SUMMARY_CACHE`/`_FALLBACK_CACHE`. Целевые **53 passed**; полный `tests/unit` — **1630 passed / 11 skipped / 0 failed** (93 с, вкл. +10 тестов фичи `user_ai_key` параллельного сеанса); `ruff` чист.
- **Статус деплоя / коллизия (2026-11-17):** HEAD `origin/main` = `6398d59` (запушен → деплой). Параллельный сеанс подхватил в коммит мою базовую часть (fallback/retry/кэш успеха) — **она уже на проде** (красная ошибка → graceful-сводка). **Незакоммичены:** negative-кэш fallback (`get_cached_fallback`/`put_cached_fallback`, TTL 60 с, проверка до лимитов) + точные сообщения rate-limit. Лог `[REPOHIST] status=429` и админ-«💡 …» в боте остаются и после деплоя fallback — это `log_error`→`notify_admin` на каждый отказ ИИ (страница деградирует gracefully); negative-кэш уменьшит число отказов → меньше спама. В дереве новая фича параллельного сеанса `user_ai_key` (B24, миграция 011) — не моя, не трогал. Коммит+деплой незакоммиченной части смешан с их WIP → решение за пользователем, unilateral push не делал.
- **Открыто / предложено:** коммит+деплой фикса (после решения по WIP); RH-TEST прод-смоук. Канонический прогресс **77.5 %** без изменений (багфикс не добавляет weighted deliverable).

### ✅ Закрыто (2026-11-14): багхант по всем модулям сайта и бота LTHub

> Запрос: «сделай багхант по всем модулям сайта и бота LThub. по мере нахождения багов сразу их фикси». Метод: 4 параллельных субагента-разведчика (веб-бэкенд `api/`; бот/домен `bot/ bank_bot/ core/ src/ utils/ database/`; фронтенд inline-JS + `vk_mini_app/`; инфраструктура `scripts/lthub_tunnel audio_service relay run_bot wsgi migrations`), фиксы по мере подтверждения находок, целевые регрессы + полный `tests/unit` + `ruff`. Старт: дерево чистое, HEAD `c5010f7`. **Итог: `tests/unit` — 1567 passed / 11 skipped / 0 failed; `ruff` чисто по всем изменённым `.py`; `tsc --noEmit` VK mini-app — exit 0. Изменения НЕ закоммичены (коммит/деплой предложен пользователю).**

- **Веб-бэкенд (`api/index.py`):** усилена AST-песочница `_run_python_sandbox` (+блок `_BLOCKED_MODULES`) и tar-slip в клонере кода — регресс `tests/unit/test_python_sandbox.py`; закрыта утечка ответа квиза — `/api/quiz/generate` больше не отдаёт `correct_idx` клиенту (хранится только в серверной сессии, `/api/quiz/check` возвращает `answer` после ответа), тест `test_quiz_generate_and_check` приведён к безопасному поведению; `_canon_url_ok` (allowlist URL канона); атомарные деньги `_award_web_coins`/`purchase_item`/`add_user_balance`; **F5** — `X-Auth-Token` добавлен в inline-JS авторизованных эндпоинтов (dnd post/refreshStatus, chess `authHdr` loadStats/link/force-link/puzzle/check, trivia answer, verbs submit); music НЕ тронут (фронт ходит во внешний `AUDIO_SERVICE_URL`, токен туда утёк бы cross-origin).
- **Бот/домен (деньги — канон атомарного относительного UPDATE):** `utils/admin/admin_system.py::update_balance` переведён с read-modify-write на атомарный `UPDATE balance = balance + :amount` + rowcount; овердрафт-guard сделан **opt-in** (`allow_negative=False`) — покупки (`shop_commands.py`, `shop_commands_ptb.py`) передают False, админ-корректировки допускают минус (дефолт True). `admin_commands_ptb.py`: F823 (`text`→`sql_text`), атомарные `admin_adjust/addcoins/removecoins`, guard на списание, мёртвый импорт `shop.enhanced_shop`→`core.systems.shop_system`, убран двойной `commit`. Инвентарь магазина: `UserPurchase.user_id` = внутренний `users.id`, резолв через `telegram_id`. `games_system`: `flag_modified(used_cities)` (JSON-мутация не сохранялась → повторные ходы тем же городом), `_award_points` ищет по `telegram_id` + атомарное начисление. `social_system`: `accept_friend_request` принимает username; подарок coins — атомарное списание с guard + атомарное начисление + единый commit. `user_manager.identify_user`: точное `lower()`-совпадение вместо `ilike %…%` (подстрока могла выбрать не того пользователя). `motivation_commands_ptb`: ежедневный бонус — streak без `+1` (уже включает сегодня). `trivia/service`: атомарное начисление + `COALESCE(total_earned,0)`. `bot.py`: `get_db_session()` возвращает `SessionLocal()` (не `next(get_db())`), amount `float`→`int`, лог префикса `BOT_TOKEN` убран. `family_budget.py`: `_vk_launch_verified()` — HMAC подписи запуска VK Mini App, fail-closed гейт на `api_vk_status`/`api_vk_link` (IDOR). `parsing_service.py`: `with_for_update()` на ресурсе; ошибочный `b=1` для кармы откачен (ломал тест и давал 0 очков при курсе 0.5).
- **VK mini-app (`budget.ts`/`App.tsx`/`LinkPage.tsx`):** parity подписи запуска VK; `tsc --noEmit` — exit 0.
- **Инфраструктура:** правки `scripts/lthub_tunnel/`, `relay/app.py`, `run_bot.py`, `audio_service/`, `.github/workflows/hf-watchdog.yml`, `.dockerignore` по находкам инфра-разведки.
- **Вне скоупа багханта (НЕ трогал):** в дереве есть незакоммиченная **фича** `/repo_history` (`api/repo_history.py`, `tests/unit/test_repo_history.py`, проводка в `api/index.py` — карточка хаба «История репозитория Бета», страница, `/api/repo_history/analyze`). Это новая функциональность, не багфикс; вероятно параллельный сеанс. Решение о коммите — за пользователем.
- **Открыто / предложено пользователю (см. конец отчёта):** коммит+деплой блока багханта; `WEBHOOK_SECRET` в GitHub Actions secrets; `VK_APP_SECRET` env в деплое (без него VK mini-app fail-closed); ротация subscription UUID `sources.local.json`; B23 dead-code (`_w`-обёртки и пр.). Канонический прогресс проекта **77.5 %** без изменений (багхант не добавляет weighted deliverable — прецедент 2026-10-28).

### ✅ Закрыто (2026-11-13): переработка системы олеговируса — подмена сообщений + автоответ

> Запрос: «переработай систему олеговируса: при заражении бот удаляет сообщение зараженного и посылает следующее сообщение: `<имя зараженного>: \n <текст оригинального сообщения с добавленными кхм-кхм и т.п.>`. если кто-то спросит бота, что это такое, он должен ответить». Уточнения: триггер ответа — по ключевым фразам; ответ — готовый канонический текст, без AI.

- **Подмена сообщений:** вместо голого искажённого текста бот публикует `Имя:\n<текст с тиками>` — видно, кто говорит. Тики случайны с весами: «кхм-кхм» 60 %, «бум-бум» 25 %, «тыц-тыц» 15 %; изредка добавляется каноническая реплика («Ты не Олег, ты вирус в зале»). В личке бот отвечает на исходное сообщение реплаем (удалить чужое нельзя).
- **Автоответ:** явный вопрос о вирусе («кто такой олеговирус», «что за вирус», «почему кхм-кхм», «что это за вирус») → канонический ответ в любом чате; общее «что это?» → только в чате с активным вирусом или в реплае на сообщение бота. Проверка вопроса идёт **до** подмены, иначе вопрос заражённого съедался бы тиками.
- **Код:** `api/universe_runtime.py` (тики, `format_infected_message()`, `display_name()`, `question_strength()`/`is_virus_question()`, `virus_explainer()`, `mark_chat_activity()`/`chat_activity()`), `api/index.py` (блок автоответа, новая подмена, таблица `virus_chat_activity` через `CREATE TABLE IF NOT EXISTS` — миграция не нужна), `tests/unit/test_universe_runtime.py` (30 тестов).
- **Проверки:** целевые — **30 passed**; полный `tests/unit` — **1547 passed / 11 skipped / 0 failed** (118 с); `ruff check`/`format` чисто. `docs/README.md` — раздел «Universe Module». `projectbrief.md` — добавлен UN-04 (completed), B07 остаётся `in_progress` (UN-TEST manual), прогресс проекта **77.5 %** без изменений.
- **Публикация:** коммит `76ae68e` → `origin/main` → авто-деплой Vercel production `dpl_Gx66eRMFfXTkGXJqzZePvWhyAqvB` (`lthub-biuiwl0zy-…vercel.app`) **READY**, SHA подтверждён через Vercel API; смоук `/health` 200 и `/` 200 (apex `lthub.vercel.app` с этой машины заблокирован — известная гео-блокировка). Добавлена миграция `database/migrations/010_virus_chat_activity.sql` (fallback, если у runtime-роли Supabase нет прав на DDL).
- **Открыто:** UN-TEST — ручная проверка в живом чате; при необходимости применить миграцию 010 в Supabase SQL Editor.

### ✅ Закрыто (2026-11-10): регистрация и вход в LTHub через GAL (OAuth)

> Запрос: «при регистрации добавь возможность импорта данных из "D:\VariousProjects\GAL"». Уточнения: импортировать только поля, нужные регистрации LTHub; механизм — OAuth «Вход через GAL».

- **GAL (провайдер):** `app/services/oauth_provider.py`, `app/routers/oauth.py` — authorization code + PKCE S256, одноразовые коды (TTL 5 мин), opaque-токены (30 дней), в БД только SHA-256-хеши. Эндпоинты `/oauth/authorize`, `/oauth/token`, `/oauth/userinfo`, `/.well-known/oauth-authorization-server`; consent-страница; `next` на логине. Клиент `lthub` — статический реестр в коде (без `client_secret` и без таблицы `oauth_clients`). Миграция `021_oauth_provider.sql` **к проду не применена**.
- **LTHub (клиент):** `core/gal_oauth.py`. `GET /auth/gal` → GAL authorize; `GET /api/auth/gal/callback` — проверка state, обмен кода, `/oauth/userinfo`, поиск/создание `web_users` по `gal_subject`; `GET /auth/gal/done` + `GET /api/auth/gal/session` — одноразовая передача токена в `localStorage.web_token` (callback не может писать localStorage). Импортируются логин (`preferred_username`) и display name; занятый логин получает суффикс; OAuth-only аккаунт — случайный неиспользуемый хеш пароля; email не импортируется. Кнопки на `/register` и `/login`, параметр `redirect` сохраняется. Новые колонки `web_users.gal_subject` (уникальная) и `gal_username`.
- **Parity обратного входа (GAL ← LTHub):** обратный поток уже существовал (`app/routers/lthub_auth.py`, `app/services/lthub_accounts.py`, миграция 015); доработан, а не переписан. GAL хранит `next` в HttpOnly-cookie (`gal_lthub_next`) с санитайзером (только same-origin путь), callback возвращает на него; `POST /auth/register` тоже сохраняет `next` и редиректит после успешной регистрации; кнопки login/register передают `next`, кнопка регистрации — ещё и `intent=register`. LTHub `core/oauth.py` читает `intent`: незалогиненного пользователя `/oauth/authorize` ведёт на `/register?redirect=<authorize URL>` вместо `/login`. Open redirect в JS `doRegister` LTHub закрыт (только same-origin путь). Новые тесты: GAL `test_lthub_oauth.py` (+3: next/intent/sanitize/saved-next) и `test_auth.py` (+3: next на странице/после регистрации/unsafe), LTHub `test_oauth_provider.py` (+2: intent=register и неизвестный intent → login).
- **Проверки:** GAL — **202 passed**; целевые после parity — `test_lthub_oauth.py + test_auth.py + test_oauth_provider.py` **52 passed**; LTHub — `test_oauth_provider.py + test_gal_oauth_client.py` **13 passed**, регресс `test_web_portal_e2e` — **39 passed**; ruff check/format чисты; smoke `/register` и `/login` — 200 с кнопками GAL. Полный `tests/unit` — **1531 passed / 11 skipped / 3 failed**; падения не связаны с OAuth (2 в `test_universe_runtime.py` — WIP `api/universe_runtime.py`, 1 pre-existing в `test_vercel_parsing_e2e`).
- **Публикация:** BankBot `dbb72e5` → Vercel production **Ready**; GAL `079d5e9` → Vercel production **Ready**, CI GAL зелёный. CI BankBot поймал старый scratch-F821, 4 устаревших/флейких теста олеговируса/parsing — исправлено отдельными коммитами; локально `tests/unit` — **1536 passed / 11 skipped / 0 failed** (см. `progress.md`).
- **Открыто:** применить GAL-миграцию `021_oauth_provider.sql` к Supabase (общая инфраструктура — нужно подтверждение владельца) и выполнить прод-E2E входа.

### ✅ Закрыто (2026-10-18, вечер): живость своего sing-box в `up`/`runner` + зелёный CI на `main`

> Запрос: «делай дальше». Взят последний открытый пункт `memory_bank/todo.md`: туннель считал успехом любой отвечающий порт. Коммит `57b0d9d` (запушен в `origin/main`).

- **Проблема:** `cmd_up` (`scripts/lthub_tunnel/tunnel.py`) и `TunnelSession.start` (`scripts/lthub_tunnel/runner.py`) ждали только `wait_port()` — «по порту 2080 кто-то отвечает». Чужой sing-box от прошлого запуска (или осиротевший процесс) выглядел как рабочий туннель, смерть нашего sing-box сразу после старта — как успешный запуск, а крах во время `urltest` — как «сайт недоступен».
- **Фикс:** `listening_pids(host, port)` (владельцы сокета через `psutil.net_connections(kind="tcp")`; `None` = «определить нельзя» — нет psutil, `AccessDenied`, сокеты без видимого pid → тогда судим только по живости процесса, ложных тревог нет) + `own_tunnel_problem(process, host, port)` (код `poll()` или порт слушает не наш pid). Проверка идёт после `wait_port` и повторно после `urltest`-settle. CLI печатает причину и хвост `sing-box.log` (код 1), `runner`/GUI бросают `RuntimeError`.
- **Тесты:** `tests/unit/test_lthub_tunnel.py` **+11** (моки `psutil`/`Popen`): порт занят чужим pid, чужой pid не виден (Linux без root), процесс умер, `ESTABLISHED` не считается, провода `cmd_up` и `TunnelSession.start`. Руками на реальном psutil: свой порт → `{pid}`, закрытый → `set()`, мёртвый процесс → «завершился сразу после старта (код 9)».
- **Проверки:** `pytest tests/unit` — **1491 passed / 11 skipped / 0 failed** (106 с); `ruff check` по изменённым путям — чисто.
- **CI на `main` (`774e797`) — зелёный целиком** (Lint / Test / Integration Tests / Coverage, run 39135293160) — открытый пункт «проверить CI» закрыт. Попутно исправлен ярлык хеша в `progress.md`: `3a82ced` — коммит синхронизации memory_bank, а не BUGHUNT (`1fdaa62`).
- **Открыто:** TUN-08 (серверная раздача конфигов — не согласовано); продукты с незакрытыми deliverables (B07, B08, B10, B11, B12, B16); опционально — удалить бэкап старой истории и `%TEMP%\bb_*`.

### ✅ Закрыто (2026-10-18): study-chat WIP, долги баг-ханта и школьный проект SCH-03…SCH-05

> Запрос: «Продолжай разработку» → «всё это». Порядок: зелёный `main` → долги баг-ханта → школьный проект → переписывание истории git (PII). Коммиты: `f756160` (study-chat), `eef4773` (детерминизм тестов), `2569ec9` (GD-03/05), `e729452` (CH-TEST), `ada0a49` (SCH-03/04), `be6dd2e` (memory_bank SCH-05), `0041376` (fix: `/api/study/stats` открыт анонимам), `c334e38` (fix(deps): `requests`). CI на `c334e38` — **зелёный** (Lint / Test / Integration / Coverage).

- **WIP study-chat:** переименование `api_study_chat_send` → `api_study_chat_post` (WIP автора) убрало из ответа `prompt`/`ok`/`actions` → 5 падений (`test_curator`, `test_freemium_gates`). В `api_study_chat_post` возвращена прежняя реализация; база `/api/study/today` и `GET /api/study/chat` — открыты анонимам, персонализированные `POST /api/study/chat` и `GET /api/study/hint` — под авторизацией (согласовано с `test_freemium_gates.py`).
- **Детерминизм:** `tests/conftest.py` патчит `api.index._load_bot_id` (нет реальных `getMe`); `test_user_manager` держит генератор `get_db()` живым (`self._db_gen`); `test_register_rate_limits` патчит `api.index._check_ai_rate`.
- **GD-03/GD-05:** сироты `get_moderate_handler()` / `get_stats_handlers()` включены в `get_gd_handlers()` (правка `bot/bot.py` не потребовалась).
- **CH-TEST:** `tests/unit/test_chess_web.py` — puzzle/check (награда +5 только владельцу, решение не утекает) и stats (401) — 11 passed.
- **SCH-03/04:** `school_project/` (8 файлов: README, паспорт, timeline, глоссарий, презентация, речь, демо, чек-лист) + разделы «Школа» в `README.md` и `docs/README.md`.
- **SCH-05:** `projectbrief.md` — B06/B13 → completed, пересчёт **74.0 → 77.5 %**; GD-02…GD-07, CH-05/CH-06 → completed; путь SCH-01 исправлен на `/informatics` (`core/informatics/tasks.py`).
- **История git переписана (PII):** зеркальный клон → `git filter-repo --invert-paths --path data/chat_export` → `push --force` (`main` + тег `lthub-tunnel-v1`; ветка `deploy-clean` не переписывалась — PII в ней нет). Дерево `HEAD` до/после идентично (653 файла), 3 PII-коммита отфильтрованы; **все хеши с 2026-05-23 пересчитаны**, ссылки в memory_bank переразмечены по `memory_bank/other/commit-map-pii-rewrite.txt`. Бэкап старой истории: ветка `backup/pre-pii-rewrite` (`245ab4f`) + `%TEMP%\bb_backup_245ab4f.bundle`.
- **CI-фиксы (был красный):** (1) `requests` не был объявлен в `requirements.txt` — прямой импорт в `api/index.py:26` и `api/dnd_runtime.py:16`, до BUG-09 приходил транзитивно через `vk_api`; без него джоба «Integration Tests» падала на collection (все 259 тестов) → пин `requests==2.34.2`; (2) устаревший кейс `/api/study/stats` в `tests/unit/test_freemium_gates.py` → удалён (`0041376`). Воспроизведено в чистом venv по `requirements.txt` + `requirements-dev.txt` → `pytest tests/integration` = **259 passed**.
- **Проверки:** `pytest tests/unit` — **1470 passed / 11 skipped / 0 failed**; `pytest tests/integration` в CI-подобном venv — **259 passed**; `ruff` чист; **CI на `main` (`c334e38`) зелёный целиком** (Lint/Test/Integration/Coverage). Чужие файлы (`AGENTS.md`, корневые `dbg*/fchat*/t*/fix*/dchat.py`) не тронуты.
- **Открыто:** TUN-08; опционально — удалить локальный бэкап старой истории и каталоги `%TEMP%\bb_*`.

### ✅ Закрыто (2026-10-15): BUGHUNT Phase 11 — BUG-04…BUG-10 (закоммичено `1fdaa62`, запушено 2026-10-18)

> Запрос пользователя: продолжение `memory_bank/todo.md`; на выбор объёма — **«Всё подряд BUG-04..BUG-10»**. Каждый баг закрыт с целевым регрессом. Подробности — `progress.md` → `## Changelog 2026-10-15`.

- **BUG-04 (XSS):** DOMPurify + `sanitizeHtml()` в `api/index.py` (`/md2pdf`, fail-closed при отсутствии CDN), esc для `img src` в `/ai_chat`, `escHtml` в `api/reading_trainer.py`.
- **BUG-05 (гонки за деньги, главный):** причина — `with_for_update()` no-op на SQLite + read-modify-write. Фикс — везде один **атомарный относительный `UPDATE`**: `bank_bot/repositories/balance_repository.py`, `bank_bot/repositories/user_repository.py`, `core|bank_bot/services/balance_service.py::deduct` (условный `WHERE balance >= :amount`), `core/managers/shop_manager.py::process_purchase` (атомарное списание + `flush` вместо частичного `commit` в `_activate_sticker_item`), `bot/handlers/parsing_handler.py`, `core/systems/motivation_system.py` (блокировка до проверки). Новый `tests/unit/test_money_races.py` (+ потоковый lost-update тест) — **37 passed**.
- **BUG-06 (границы/DoS):** `MAX_DICE_COUNT=100` + валидация `999999999d6`; клампинг `actions`, rate-limit `/api/dnd/fix`, `MAX_CONTENT_LENGTH`+413.
- **BUG-07 (секреты):** новый общий `src/webhook_secret.py` (секрет из `BOT_TOKEN`), `ADMIN_TELEGRAM_ID` из env, пустой дефолт `NTFY_TOPIC`, редакция логов `hf-watchdog.yml`.
- **BUG-08 (гигиена):** `data/chat_export/*` (274 PII) + `desktop.ini` убраны из индекса (`--cached`), удалён мёртвый `src/repository.py`, 5 дублей `core/services/*` → shim'ы, добавлен `.gitattributes` (только бинарные маркеры). **PII удалён из истории git** 2026-10-18 (filter-repo + force-push, см. запись выше).
- **BUG-09 (зависимости/деплой):** убраны мёртвые `vk_api`/`prometheus-client`/`pytz`/`python-dateutil` (НЕ `python-dotenv` — он нужен `pydantic-settings`), `.vercelignore` дополнен. `wsgi.py` оказался исправен.
- **BUG-10 (CI):** ruff в `requirements-dev` → `0.15.15`; `bridge_bot/`/`vk_bot/` в `.gitignore`; восстановлен отсутствующий `_chat_insert()` в `api/index.py` (был `NameError`/`F821`).
- **Проверки:** `ruff` по изменённым путям чист; `ruff check .` даёт ошибки **только** в чужих untracked-скриптах корня (не в git → CI зелёный); `tests/unit` — **1461 passed, 9 failed**; из 9 падений: 4 `test_curator` + 1 `test_freemium_gates` — от **незакоммиченного WIP пользователя в `api/index.py`** (переименование `api_study_chat_send`→`api_study_chat_post` убрало ключи `prompt`/`ok`/`actions`; тесты `test_curator.py` не правились), `test_vercel_parsing_e2e::test_webhook_parsing_no_reply_ignored` воспроизводится и на чистом HEAD (сетевой таймаут Telegram); `test_user_manager` (2 из 5) — предсуществующий баг изоляции (`ResourceClosedError`, те же 2 кейса падают и на HEAD `f7235c9`); `test_web_portal_e2e::test_register_rate_limits` — флейк (файл в изоляции: 32 passed)
- **Осталось (предложено пользователю):** коммит блока туннеля + BUGHUNT; решение по переписыванию истории git для `data/chat_export/`; разбор WIP `api/index.py` (study-chat) — он ломает 5 тестов.



> Запрос пользователя: «продолжай» (к `memory_bank/todo.md`). Пункты 1–3 выполнены в рабочей копии (не закоммичено).

- **Прогресс пробы нод:** `probe.py` — `ping_node`/`probe_nodes` принимают `progress_cb`; `runner.TunnelSession` печатает «Проверяю ноды: N/M». CLI прогресс не печатает (он в GUI) — осознанно.
- **`proxy.py` (новый, stdlib-only):** по умолчанию напрямую (системный/env-прокси игнорируется), через прокси — только по `--proxy` / `LTHUB_TUNNEL_PROXY` / полю `proxy` в `sources.local.json`; поддержаны `http`, `socks5`, `socks5h`. Загрузка подписок, пинги, build/install и CLI пробрасывают `proxy` через `open_url`.
- **E2E-тест 127.0.0.1:2080:** туннель поднимается и локально проксирует (в логе ошибки outbound), но `lthub.vercel.app` недоступен из-за публичных нод: whitelist-ноды (SNI `vk.ru`/`ok.ru`) до Vercel не доходят, голландская `37.139.42.221` не отвечает по TCP, а доступные по TCP ноды `githack` падают на REALITY (`nil ecdheKey`). Это свойство подписок, не кода.
- **Проверки:** `test_lthub_tunnel.py` **120 passed**, `ruff` чист; `README.md` дополнен разделом про прокси. Косвенно подтверждена заявленная фича: `load_all`/`build` ходят напрямую, минуя системный прокси.
- **Побочная находка (вне скоупа):** `cmd_up` проверяет только «порт слушает», а не живость своего sing-box — при чужом процессе на `2080` работает поверх чужого бэкенда. Кандидат в отдельный фикс.
- **Дальше (нужен план/одобрение):** BUGHUNT Phase 11 — BUG-04..BUG-10 (web-XSS/PII, гонки в банке, DoS, секреты, гигиена репо, CI) — крупная рискованная задача, Режим А; и решение по зеркалу RelaxDev.

### ✅ Закрыто (2026-10-13): memory bank приведён к правилам AGENTS.md (в рабочей копии, не закоммичено)

> Запрос пользователя: «приведи memory bank к состоянию, как говорит AGENTS.md»; уточнение — «разрешим дробные deliverables для мелких пунктов». Согласованный подход: **сводная таблица по блокам** (пользователь выбрал из трёх вариантов).

- **Проблема:** `projectbrief.md` содержал `## Project Deliverables`, но внутри — 12+ фаз, каждая со своей таблицей на `100` весов; канонический список обязан иметь общую сумму `100`. Также были недопустимый статус `removed`, противоречие «Phase 1: 90/100» vs «100/100» и отсутствие единого процента.
- **Решение:** канонический `## Project Deliverables` = одна сводная таблица блоков `B01…B22`, сумма весов ровно `100` (дробные веса у мелких блоков), статусы только `pending`/`in_progress`/`completed`/`blocked`, канонический прогресс **70.5/100 (70.5%)** (сумма только `completed`). Прежние пофазные таблицы сохранены как `## Историческая детализация по фазам` и в расчёт не входят. Модуль `/editor` (Phase 10) исключён из расчёта.
- **Прочие правки памяти:** `progress.md` — `last_checked_commit` → `f7235c9` + Changelog 2026-10-13; `activeContext.md` — эта запись; `todo.md` — отметка о синхронизации. `docs/README.md` уже соответствовал коду, не менялся.
- **Открытый вопрос:** в дереве остались чужие/черновые файлы (`fchat*.py`, `t*.py`, `dbg*.py` в корне) и незакоммиченные правки `scripts/lthub_tunnel/`, `api/index.py` — это НЕ трогалось.
- **Дальше:** по указанию пользователя — предложить коммит памяти (само задание коммит не запускает).

### ✅ Закрыто (2026-10-08): туннель «зависал на подписках» + прод-DeadlockDetected (запушено `e5da38d`, `3145cb9`)

**Обращения пользователя:** (1) «продолжай» к фиксу окна, которое показывало последней строкой `Скачиваю подписки...` и стояло; (2) паста из TG с двумя падениями — `DND Table init error: DeadlockDetected` (16:57) и `UNIVERSE daily_prayer_log unique index warn: DeadlockDetected` (17:43), с просьбой «но сначала пересобери exe».

- **Туннель, `e5da38d`:** причина — последовательная загрузка источников с полным циклом ретраев (`RETRIES × 4 агента × 15 с` → до 145 с на 3 источника), плюс `fetch_cached` не смотрел в кеш до конца ретраев, плюс прогресс шёл в `print`, которого в `--windowed` окне нет. Стало: бюджет ретраев явный (`fetch(retries=...)`), при наличии кеша одна попытка, источники параллельно (`ThreadPoolExecutor`), прогресс через `log=` → `runner.build()` передаёт `self.log`. Замер 145 → **10–26 с**.
- **Пересборка .exe:** PyInstaller падал с `PermissionError` на `dist\LthubTunnel.exe` — файл держали два зависших процесса приложения (PID 13832/15972), убиты. Новый билд 37.3 МБ, `--selftest` exit 0, в логе виден построчный прогресс и `Туннель: ДОСТУПЕН (HTTP 204)`.
- **Прод, `3145cb9`:** в `_ensure_dnd_tables` advisory-lock отсутствовал, в `_ensure_universe_tables` брался **после** DDL на той же таблице — ровно отсюда взаимное ожидание «relation lock ↔ advisory lock». Теперь `_pg_advisory_lock` — первой командой соединения, ключи `_LOCK_UNIVERSE=729102` / `_LOCK_DND=729103`, порядок фиксирован порядком вызовов. Попутно дедуп `daily_prayer_log` (`DELETE ... USING`, только Postgres) переписан в форму `MIN()`-per-group — на SQLite он падал, и уникальный индекс там не создавался.
- **Проверки:** регрессия туннеля **142 passed**, `test_ddl_portability.py` **9 passed** (+5 новых), полный `tests/unit` — 1416 passed / 9 failed, **все 9 воспроизводятся на базовом коде** (через `git stash`) и не связаны с правкой. ruff чист.
- **Деплой:** Git-интеграция Vercel сама подняла прод от `3145cb9` (`vercel inspect`: `Cloning … Commit: 3145cb9`, Ready 54s), смоук `/` и `/login` → 200. **Важно для будущего:** ручной `vercel --prod --yes` сейчас отвечает `Error: Not authorized` (OIDC-сессия CLI), но деплой и так проходит через пуш в `main` — править ничего не нужно.
- **Что осталось открытым (решить со следующей задачей):** CI красный на всех последних ~15 прогонах (`ci.yml` ставит последний ruff против `requirements-dev.txt` = `0.8.4`); в дереве лежат чужие незакоммиченные правки `.gitignore` (добавлен `.vercel`) и удалённый `.vercel/project.json`; потеряны ~255 строк чужого кода в `api/index.py`; в README/docs нет прямой ссылки на ассет `LthubTunnel.exe`.

### ✅ Закрыто (2026-10-07): GD-08 итерация 2 — видимость co-op, чекбокс 2p, поиск напарника, предложенная сложность (запушено `28082ea`)



> Три запроса пользователя: (1) «co-op с hikiktosik отображается только у меня»; (2) «ник напарника предлагать вводить только после выбора режима 2 player mode»; (3) «сложность в заявке должна добавляться как предложенная сложность» (первоначально прочитано как «в зарядке» — уточнено пользователем: **в заявке**).

- **Причина бага №1 найдена:** `get_gd_players` (топ `/gd/players`) агрегирует только `level_completions`, а у co-op-партнёра там строки нет **по дизайну** → напарник показывался с 0 очков и мог не попасть в топ вообще. Профиль при этом работал: `/api/gd/player/Hikiktosik` отдавал уровень с `is_coop=True` (проверено локально).
- **Фикс №1:** `_gd_coop_leaderboard_rows(conn)` — approved-заявки с `partner_nick`, и в `get_gd_players` они добавляются в те же группы с дедупом по `level_id` (соло-строка не задваивает уровень). **Важная деталь:** аккаунт напарника резолвится join'ом по **его собственному нику** (`LOWER(TRIM(pwu.gd_nickname)) = LOWER(TRIM(s.partner_nick))`), а не по `s.user_id` — иначе карточка напарника получила бы `web_login` отправителя и вела бы на чужой профиль.
- **Запрос №2 — чекбокс + поиск:** поле напарника теперь спрятано за чекбоксом **«2p completion»** (`sub-coop-toggle` → `toggleCoopFields()`); при включении появляется поле с debounce-поиском (`searchPartner`, 250 мс) по `GET /api/gd/players/search` (auth обязателен, иначе 401 — индекс ников не отдаём анонимам). Источники: owners/partners из approved-заявок + `web_users.gd_nickname`. Ручной ввод ник не засчитывает — отправляется только ник из скрытого `sub-partner-nick`, заполненного по клику `pickPartner`. Ник возвращается с **исходным регистром** (группировка по casefold, выбор написания через `_nick_search_display`: mixed-case предпочтительнее ALL-CAPS).
- **Запрос №3 — предложенная сложность:** в форме submit уже был `sub-difficulty`, значение сохранялось в `submissions.difficulty`, но при approve оно **игнорировалось**: `api_gd_moderate_approve` жёстко писал `add_gd_level(..., "Unknown")`. Попутно найден второй баг: `add_gd_level` при существующем уровне **перезаписывает** сложность, то есть раньше каждый повторный approve сбрасывал выставленную админом сложность в `Unknown`. Теперь: новый уровень → предложенная игроком; существующий с реальной сложностью → не трогаем; существующая `unknown` → апгрейд по предложению. Подпись в карточке модерации стала «⭐ Предложенная сложность: …».
- **Инцидент с потерей кода:** параллельный сеанс (туннель) сделал `checkout`/перезапись `api/index.py` — все мои правки этой итерации исчезли из рабочего дерева, остались только тесты. Восстановлено из контекста сессии и перепроверено прогонами. **Вывод на будущее:** коммитить свою работу сразу после зелёных прогонов, не копить.
- **Проверки:** `tests/unit/test_gd_coop.py` — **32 passed** (было 28, +4 на сложность), `test_web_portal_e2e.py` — 32 passed, `ruff` чист, `node --check` по 4 inline-скриптам отрендеренного `/gd` — без ошибок.
- **Коммит:** `28082ea` (только `api/index.py`, `tests/unit/test_gd_coop.py`, `memory_bank/activeContext.md`, `memory_bank/progress.md`), запушен. Чужая работа (туннель) автором уже закоммичена ранее.

### ✅ Закрыто (2026-10-05): оконное приложение и один .exe (TUN-07)

- **Запрос:** «почему оно в edge а не в приложении» → сделано настоящее окно (Tkinter) и один файл `LthubTunnel.exe` под двойной клик, Python не нужен.
- **Разделение:** `runner.TunnelSession` — вся логика (build/start/check_site/stop), `gui.py` — только виджеты и поток с очередью. Так логика тестируется обычными тестами, а окно не приходится кликать.
- **Главная находка при сборке .exe:** файлы, которые PyInstaller распаковывает во временную папку `_MEI*`, на этой машине **не читаются** (`PermissionError`) — первый запуск `.exe` падал на `sources.local.json`. Поэтому подписки зашиваются **кодом** (`_bundled.py`), а свой `sources.local.json` можно положить рядом с `.exe`. По той же причине скачанный sing-box кладётся рядом с `.exe`, а не во временную папку.
- **Проверка:** `--selftest` прогоняет подключение без окна и пишет лог — именно он показал настоящую причину падения, которую не видно ни в тестах, ни без кликов. Итог: `LthubTunnel.exe` (37 МБ) → подписки → пинг → прокси → **HTTP 200**. Окно открывается.
- **Тесты:** 87 в `test_lthub_tunnel.py`, целевой регресс **130 passed**, ruff чист.
- **Дописано после коммита:** гонка кнопки — `busy` сбрасывался по таймеру, а не по факту завершения потока, из-за чего повторный клик запускал второй `sing-box` на занятый порт; теперь кнопку отпускает только сообщение `done` из `finally`. Плюс `--selftest` возвращает ненулевой код при ошибке.

### 🔧 В работе (2026-10-04): таймауты загрузки и третий источник подписок

- **Жалоба была не про «тупит сеть», а про три конкретных дефекта — все исправлены:**
  1. `main()` теперь `line_buffering=True` — раньше при перенаправлении вывода прогресс не был виден до конца, и запуск выглядел зависшим.
  2. Повторы больше не умножаются на User-Agent: **сетевой сбой** → повтор того же запроса, **смена агента** → только если ответ не похож на подписку, **ошибка сертификата** → сразу финальная (`_is_fatal`). Таймаут 30 → 15 с. Было до 6 минут на источник, стало секунды на битый сертификат и ~45 с на сетевой сбой.
  3. `--open` ждёт `process.wait()` и не зависит от stdin, поэтому туннель не умирает на EOF и нормально живёт при запуске через `Start-Process`/`--open`.
- **Третий источник подключён** (публичный гитхак-фид от пользователя): 7 ссылок, 5 разобрано, **все 5 живые** (422–515 мс, `62.152.58.90:443`). Формат — голый текст со ссылками, не base64; парсер такое уже умел, код менять не пришлось.
- **Проверки:** 70 тестов в `test_lthub_tunnel.py` (было 67), целевой регресс **113 passed**, ruff чист.
- **Ложная тревога, зафиксированная:** «sing-box умер» — на самом деле это были внешние `Stop-Process`; в `sing-box.log` штатная работа `urltest` (перебор нод при `wsarecv: forcibly closed`).
- **Не сделано и требует решения (TUN-07):** раздача конфигов пользователям — `.exe` через PyInstaller и/или серверная ссылка для Android. Своего APK нет и не планируется: пользователь ставит клиент из Play Market и открывает ссылку.

### ✅ Закрыто (2026-10-02): обход блокировки Vercel-домена через VPN-подписку (TUNNEL, Phase 12)

> Запрос пользователя: `lthub.vercel.app` и `audioservice.vercel.app` недоступны из РФ; этап «свой домен + Cloudflare» отменён (платно). Сделать доступ из Windows и раздачу на Android. Deliverable: `projectbrief.md` Phase 12 (TUN-01..TUN-07), **90/100**.

- **Что сделано:** пакет `scripts/lthub_tunnel/` (stdlib-only, без новых зависимостей) — `install` (качает sing-box 1.14.2 в gitignored `bin/`), `ping`, `build`, `check`, `up`, `up --open`, `export`.
- **Выбор ноды — двухступенчатый (по требованию пользователя «пинговать и брать наименьший пинг»).** `probe.py` меряет TCP-коннект + TLS-хендшейк с SNI параллельно (~100 нод за секунды, ни один туннель не поднимается), отсекает мёртвые и оставляет `--top` (по умолчанию 10) самых быстрых. Окончательный выбор по **сквозной** задержке делает `urltest` внутри sing-box — он же удерживает победителя и уходит на другую ноду, когда текущая умирает. Одного пинга недостаточно: адрес может принимать соединения, а прокси через него — нет. Если не ответил никто — конфиг собирается из всех нод (чужая сеть не должна ломать запуск).
- **Windows:** `mixed`-инбаунд `127.0.0.1:2080` (никаких TUN-драйверов и прав админа) + запуск Edge с `--proxy-server` и отдельным `--user-data-dir`. Через тот же прокси автоматически идёт аудио-origin.
- **Android:** `export` → `lthub-clash.yaml` (Mihomo/v2rayNG), `lthub-sing-box.json`, `lthub-nodes.tsv`. В выгрузку идут только живые и быстрые ноды. APK не собирается.
- **Главная находка про валидацию:** sing-box валидирует fail-fast — одна плохая нода рушит весь конфиг. Отсюда `prune_config()`: разбирает индекс `outbound[N]` из вывода `sing-box check`, выкидывает ноду и повторяет проверку до валидного конфига.
- **Найдено и починено по ходу:** транзиентный reset от Vercel (`WinError 10054` на холодном старте) молча выкидывал **всю** подписку — добавлены повторы (`RETRIES=3`) и кеш последней удачной загрузки в `<state-dir>/subs/`. Имя файла кеша — хост + хеш URL, токен на диск не пишется. Повторы потом ещё уточнены 2026-10-04: сетевой сбой не умножается на перебор User-Agent, см. секцию выше.
- **Грабли, на которые напороли:** (1) sing-box пишет индекс по-разному — `outbound[22]:` при инициализации и `outbounds[6].transport:` при разборе схемы; (2) индекс — позиция во **всём** массиве `outbounds`, где `0` занимает сама группа `urltest` (легко выкинуть не ту ноду); (3) sing-box красит лог ANSI-кодами даже не в TTY — `strip_ansi()` срезает их перед парсингом; (4) `--top` обрезает список **до** печати статистики, из-за чего отчёт врал («ответили 6 из 85» вместо «живых 33 из 82») — считать надо до обрезки; (5) `WinError 1455` (файл подкачки мал) — это тестовое окружение, а не код.
- **Проверки:** 67 тестов `tests/unit/test_lthub_tunnel.py` + регресс canon/web_portal = **110 passed**, ruff чист, экспортированный конфиг проходит `sing-box check` (exit 0). End-to-end: `https://lthub.vercel.app -> ДОСТУПЕН (HTTP 200)`, `/`, `/health`, `/login`, `/api/canon/works` — 200; аудио-origin — ожидаемый 405 на GET. Кеш проверен вживую: при лежащем источнике подписка поднялась из кеша и пинг нашёл 36 живых нод.
- **Секреты:** подписки лежат только в `scripts/lthub_tunnel/sources.local.json` (в `.gitignore`, как и `bin/` и `dist/`); личные хосты вычищены из кода, docstring и README.
- **Известно про среду:** из песочницы Vercel-домены периодически сбрасывают соединение (DNS отдаёт рабочий edge-IP .195, но соединение рвётся; с явным `--resolve` на .195 сайт отвечает 200 за 0.38 с). Это внешняя проблема сети тестовой машины, а не кода — лечится hosts-записью.
- **Открыто:** TUN-07 — как именно раздавать конфиги пользователям (ссылка с хоста или команда в боте) — не согласовано с пользователем.

### 🔨 В работе (2026-10-02): GD co-op — прохождение уровня на 2 игроков (GD-08)

> Запрос пользователя: «для гд модуля добавь функцию прохождения уровней на 2 игроков». План утверждён. Deliverable: `projectbrief.md` Phase 2 → GD-08 (weight 3), GD Module 33/36 (94%).

- **Продуктовые решения (уточнены у пользователя):** второй игрок подтверждается **GD-ником + один общий пруф**; функция **только веб** (`/gd/level/<id>`), Telegram `/submit` не трогаем; уровень и очки засчитываются **обоим** с меткой co-op.
- **Ключевой факт модели:** GD-игроки атрибутируются **по нику из одобренных заявок** (`_gd_persona_lookup` смотрит `submissions.username`), а не по аккаунту. Отсюда решение не плодить таблицы.
- **Схема:** одна аддитивная колонка `submissions.partner_nick TEXT NULL`. Co-op **не** пишется в `level_completions` — там `UNIQUE(user_id, level_id)`, два разных напарника на одном уровне сломали бы констрейнт (это миграция на проде). Вместо этого атрибуция напарника **выводится** из `submissions.partner_nick` при чтении профиля: отклонённая заявка автоматически ничего не начисляет, второго источника истины нет.
- **Риск низкий:** аддитивная колонка, `submissions` остаётся единственным источником истины для модерации, существующие `level_completions` и лидерборд не трогаем.

### ✅ Выполнено 2026-10-02: GD co-op — прохождение уровня на 2 игроков (GD-08)

> Запрос пользователя: «для гд модуля добавь функцию прохождения уровней на 2 игроков». План утверждён, реализовано и запушено в `8565d04`. Deliverable `projectbrief.md` → GD-08 `completed`, GD Module снова 36/36 (100%).

- **Продуктовые решения (уточнены у пользователя):** второй игрок подтверждается **GD-ником + один общий пруф**; функция **только веб** (форма на `/gd`, Telegram `/submit` не трогаем); уровень и очки засчитываются **обоим** с меткой co-op.
- **Ключевое решение против «очевидного»:** co-op **не** пишется в `level_completions` — там `UNIQUE(user_id, level_id)`, и два разных напарника на одном уровне сломали бы констрейнт (миграция на проде). Вместо этого атрибуция партнёра **выводится при чтении** из `submissions.partner_nick` (`_gd_persona_lookup`, `UNION ALL` двух ролей). Отсюда бесплатно: отклонённая заявка не засчитывает никого, единственный источник истины для модерации.
- **Два неочевидных следствия, которые пришлось починить:** (1) у чисто-co-op партнёра `persona["uid"]` = `None` (заявку подавал не он) — `_gd_admin_player_uid` обязан падать обратно на резолв аккаунта, иначе ломаются админ-кнопки на его карточке; (2) `get_gd_player_profile` теперь сливает персону со строками `level_completions` аккаунта — иначе игрок, который одновременно партнёр и владелец аккаунта, потерял бы свои соло-уровни.
- **Проверка:** `tests/unit/test_gd_coop.py` — **21 passed**, тесты проверены в обе стороны (сломанная ветка партнёра → 4 failed). Все 11 существующих GD-тестов проходят, объединённый прогон затронутого — **64 passed**, `ruff` чист.
- **Побочная находка про состояние репозитория:** в дереве была **чужая незакоммиченная работа другого сеанса** (canon: staged `api/index.py` +286 и `tests/unit/test_canon_requests_e2e.py`; новый модуль `scripts/lthub_tunnel/`, `.gitignore`). По решению пользователя canon закоммичен вместе с co-op (`8565d04`); **туннель оставлен автору** — на тот момент `test_lthub_tunnel.py` падал 3 тестами, и код ещё правился.

### 🔍 В работе (2026-09-28): баг-хант по всему проекту + закрытие мелких долгов (BUGHUNT)

> Запрос пользователя: «багхант по всему проекту + закрытие мелких должков». План — `memory_bank/projectbrief.md` → Phase 11 (BUG-01..BUG-12). Статус: **разведка завершена, исправлено 5 из 12 (BUG-01, BUG-02, BUG-03, BUG-11, BUG-12) = 44/100**.

- **Метод:** 5 параллельных субагентов (веб-бэкенд `api/index.py`; бот-слой `bot/ bank_bot/ core/ src/ utils/ database/`; тесты+CI; репозиторий/зависимости/секреты; фронтенд-JS) + полный прогон `pytest tests` → **275 failed, 1474 passed, 34 skipped, 11:42**.
- **Открытие фронтенд-разведки (главное):** рендер 35 страниц с inline-JS + `node --check` по отрендеренному HTML нашли **2 настоящих SyntaxError → страницы мертвы целиком**: `/chess` (`api/index.py:11545` — `\'` внутри не-raw Python-строки рвёт JS-литерал) и `/endings_trainer.html` (`api/index.py:10025` — `\n` в не-raw строке превращается в реальный перевод строки внутри `/…/g` → `Invalid regular expression: missing /`). Это **ровно тот класс граблей, что убил модуль `/editor`**: Python-escape ломает JS молча, а `node --check` по исходнику (а не по отрендеренному HTML) ошибку не видит. **В репозитории не осталось ни одного теста с `node --check`** (единственный был удалён в `3c9b2e5`).
- **P0-безопасность (`api/index.py`):** `before_request` в приложении **отсутствует**, поэтому дыры настоящие: `/api/set_webhook` (27197) без auth возвращает полный webhook-URL с `WEBHOOK_SECRET` → захват бота, включая impersonation `ADMIN_TELEGRAM_ID`; `/api/endings_process` (27374) — неограниченный вызов LLM без auth и без rate-limit; `/api/verbs/generate` (24594) — rate-limit по клиентскому `user_id` (обходится) + бесконечный рост `VERB_GEN_LOCK`; `/api/music/analyze|change_tempo|change_key` — без auth, хотя соседний `/api/music/overlay` требует вход; IDOR `/test_puzzle/<int:user_id>` (9516) отдаёт баланс монет любого юзера. SQL-инъекций в проверенных местах нет (всё параметризовано, `PRAGMA table_info({table})` — из whitelist), Stored XSS в проверенных рендерерах нет (`esc()` применяется последовательно).
- **P0-деньги (бот):** `with_for_update()` — **no-op на SQLite** (`bank_bot/repositories/balance_repository.py:90`), а без `DATABASE_URL` backend = SQLite → `user.balance = balance + amount` обычный read-modify-write во всём проекте; покупка в магазине (`core/managers/shop_manager.py:72`) читает баланс в Python → двойное списание/бесплатный товар; `bot/handlers/parsing_handler.py:468` теряет начисления при гонке + `float` для денег; двойной ежедневный бонус (TOCTOU, `core/systems/motivation_system.py:44`); `999999999d6` в `dnd_message_handler.py:39` — синхронный цикл ~10 мин блокировки event loop (весь бот встаёт).
- **Секреты/гигиена:** `data/chat_export/` — 274 файла, 14,6 МБ персональных данных в индексе git (24 e-mail, телефоны, скриншоты с admin-ID); `ADMIN_TELEGRAM_ID = 2091908459` в коде в 4 местах; `NTFY_TOPIC` с ID владельца в `config/.env.shared:14`; webhook-секрет печатается в лог `hf-watchdog.yml`; полных токенов (sk-/ghp_/private key) в репозитории **не найдено**, `.env.local` перехватывается `.gitignore`.
- **Долги:** `src/repository_impl.py` — побайтовая копия `src/repository.py`; 5 идентичных пар `bank_bot/services/*` ↔ `core/services/*`; `bridge_bot/` `vk_bot/` — в индексе пусто (только `__pycache__`), но описаны в `docs/README.md` и линтуются в CI; `audio_service/` — ноль импортов; 6 мёртвых зависимостей; `wsgi.py` импортирует несуществующий `app.py`; `docs/README.md` — **8 из 12 проверенных утверждений неверны**.
- **Порядок работ:** BUG-01..04 (безопасность + мёртвые страницы) → BUG-05..06 (гонки/DoS) → BUG-08..10 (долги, CI, доки).

### ✅ Исправлено 1: баг «Новая сессия» в D&D — 500 на холодной БД (2026-09-30)

> Пользовательский баг: кнопка «Новая сессия» на `/dnd` падала. Воспроизведено и исправлено с регрессионным тестом.

- **Симптом:** `POST /api/dnd/start` → 500, `sqlite3.OperationalError: table dnd_sessions has no column named share_code`.
- **Корень:** `_ensure_dnd_tables` выполняла DDL напрямую через `conn.execute(text(...))`, минуя `_ddl()`. Использовались `SERIAL` / `TIMESTAMPTZ` / `NOW()` и **один много-колоночный** `ALTER TABLE ... ADD COLUMN IF NOT EXISTS`. SQLite отвергает и то, и другое → исключение прерывало **всю** функцию сразу после `CREATE TABLE` (который как раз проходил) → таблица оставалась без `share_code`, и `cmd_dnd_start` падал на `INSERT`. То есть баг бил **только по холодной БД** — на прогретой/Postgres-схеме всё работало, поэтому в проде баг мог проявляться только на первом запросе после деплоя.
- **Фикс:** добавлен `_ddl_session(engine)` — context-manager с обёрткой `_DdlConn`, которая (1) нормализует DDL через существующий `_ddl()` для любой диалекты, (2) глотает «уже применено» (`duplicate column name` / `already exists`) — повторный cold start норма, (3) всё остальное пробрасывает в штатный обработчик. Много-колоночный `ALTER` заменён на цикл `_ensure_ddl_column()` по одной колонке (уже существующий хелпер, корректно работает с обоими диалектами).
- **Проверка:** чистая SQLite → 4 таблицы, `dnd_sessions` 18 колонок; повторный вызов `_ensure_dnd_tables` — no-op; `POST /api/dnd/start` → **200** + `share_code`. Регрессия `test_dnd_start_creates_schema_on_fresh_db` **проверена на старом коде** — падает (`no such table: dnd_sessions`), на новом проходит. Существующий `test_dnd_session_sharing_flow` мокает `cmd_dnd_start` и баг не ловил — поэтому тест новый и реальный.
- **Побочная польза:** `_ddl_session` предназначен для остальных ~17 `_ensure_*`, которые по-прежнему шлют сырой PostgreSQL DDL — это отдельная задача, автоматическая замена не сделана (часть функций содержит DML, где `_ddl()` неуместен).

### ✅ Исправлено 2: тестовая инфраструктура (2026-09-30)

- **8 «зелёных» тестов падали без причины:** отсутствовал `pytest-asyncio` (он есть в `requirements-dev.txt`, но не был установлен локально), из-за чего 5 async-тестов `test_template_coder.py` падали с «async def functions are not natively supported». Установил `pytest-asyncio` (локальный env отставал от пиннов: pytest 9.0.3 вместо 8.3.4) → 5 тестов починились без правок кода.
- **3 теста `test_vercel_webhook_start.py` не могли пройти в принципе:** autouse-фикстура `_no_telegram_network` глушит `api.send_telegram_message` — ровно то поведение, которое эти тесты проверяют через `api.index.requests.post`. Добавил маркер `@pytest.mark.allow_telegram` (зарегистрирован в `tests/pytest.ini`); для помеченных тестов фикстура глушит только служебные каналы `log_error` / `notify_admin`, оставляя `send_telegram_message` под моком теста. Первый вариант (полностью отключить фикстуру) был неверным — приводил к реальным сетевым вызовам и 10-секундным таймаутам.
- **Итог по целевому набору:** `73 passed`, `ruff` чист.

### ✅ Исправлено 3: P0-безопасность веб-бэкенда (BUG-01) — 2026-09-30

> В `api/index.py` нет глобального `before_request`, поэтому «забытый» auth на маршруте — это и есть дыра.

- **`/api/set_webhook` — самая опасная находка.** Эндпоинт был полностью публичным и **возвращал полный webhook-URL вместе с `WEBHOOK_SECRET`**. Знание секрета = возможность перехватить все апдейты бота и отправлять сообщения от его имени (в т.ч. impersonation `ADMIN_TELEGRAM_ID`). Фикс: `_web_admin_session()`-гейт; в ответе путь `/telegram/webhook/***`, сам секрет не echoed ни в успешном, ни в ошибочном ответе; из ответа Telegram убран сырой `result` (там echo'ится url), остались только `ok` / `description`.
- **IDOR `/test_puzzle/<int:user_id>`** — публично отдавал баланс монет и состояние пазлов **любого** пользователя. Теперь admin-only (как уже был `/test_send/<chat_id>`).
- **`/api/debug_webhook`, `/api/test_telegram`, `/debug_puzzle`** — были без auth; добавлен admin-гейт.

### ✅ Исправлено 4: неограниченный LLM/DoS (BUG-02) — 2026-09-30

- **`/api/endings_process`** — вызывал LLM без auth, без rate-limit и без верхней границы текста (один запрос мог унести мегабайты в prompt). Добавлены `_auth_user_or_401()`, `_check_ai_rate` + `_check_db_rate` (3/мин, 20/час на IP) и лимит `_ENDINGS_MAX_TEXT = 4000` символов. **Фронтенд `/endings_trainer.html` тоже поправлен** — он слал `fetch` без `X-Auth-Token` и после гейта просто сломался бы; теперь шлёт токен и при его отсутствии уводит на `/login?redirect=...`.
- **`/api/verbs/generate`** — кулдаун 10 секунд ключевался по **клиентскому** `user_id`, поэтому смена значения в теле запроса полностью обходила лимит. Теперь ключ — адрес вызывающего плюс web-сессия, если она есть; добавлен DB-backed rate limit (5/мин, 60/час на IP). Отдельно: `VERB_GEN_LOCK` рос бесконечно (одна запись на каждого «пользователя» до перезапуска) — добавлен хелпер `_verb_gen_locked()`, который чистит протухшие записи при превышении `_VERB_GEN_LOCK_MAX = 5000`. Тип ключа в аннотации исправлен с `dict[int, float]` на `dict[str, float]`.
- **`/api/music/analyze|change_tempo|change_key`** — без auth, хотя соседний `/api/music/overlay` требует вход. Добавлен `_auth_user_or_401()` (это тяжёлые CPU-операции librosa/ffmpeg на файлах до 8 МБ).

### ✅ Исправлено 5: мёртвые страницы `/chess` и `/endings_trainer.html` (BUG-03) — 2026-09-30

- Обе страницы были **полностью нефункциональны**: inline-JS — это Python-строки, поэтому escape-последовательности съедались Python до попадания в браузер.
  - `/endings_trainer.html`: `.replace(/\n/g,'<br>')` в не-raw строке → `\n` стал **настоящим переводом строки** прямо внутри регулярки → `SyntaxError: Invalid regular expression: missing /`.
  - `/chess`: `onclick="...showLtLogin(\'Войдите...\')"` → `\'` в Python закрывает JS-литерал → `SyntaxError: Unexpected identifier`.
- Исправлено на `\\n` и на `&quot;` соответственно. Проверено рендером + `node --check`: все 4 script-блока обеих страниц парсятся.
- **Возвращён регресс-тест `test_rendered_pages_have_no_js_syntax_errors`**, который прогоняет `node --check` по inline-скриптам **отрендеренного** HTML на 8 страницах (включая обе сломанные). Проверен в обе стороны: с откаченным фиксом падает с `SyntaxError`, с фиксом проходит. Скипается, если `node` не установлен.

### 🗑 Удалено по решению пользователя (2026-09-28): модуль «Редактор Python» `/editor` (PYED)

> Запрос пользователя: «ладно, удаляй python модуль». Модуль был реализован (`99dbba1`), починен (`7c05c7a` — клампинг line/column для jedi, `cdf25a5` — `jedi.api.errors.SyntaxError` без `.message`), задеплоен и прожил в проде один день.

- **Что удалено:** секция `# ── Python Editor ──` в `api/index.py` (весь блок: `_PYED_*`-константы, `_pyed_*`-хелперы, 9 эндпоинтов, страница `pyed_editor_page()`), `_ensure_pyed_tables` + её вызов из `get_db_engine()`, карточка «🐍 Редактор Python» из хаба, `HUB_KEY['/editor']`, `tests/unit/test_python_editor.py`, `jedi` из `api/requirements.txt`, раздел в `docs/README.md`.
- **Что НЕ тронуто:** таблица `pyed_documents` в проде осталась (данные = один-два файла smoke-аккаунтов), DDL больше не создаётся; удалить таблицу можно отдельно по запросу. Админ-удаление пользователя (`a89704e`) работает как раньше — оно обходит таблицы динамически.
- **Главная грабли модуля (записано, чтобы не повторить):** мета-пакет `codemirror@6.0.1` экспортирует **только** `EditorView`, `basicSetup`, `minimalSetup`. Обращения `cm.EditorState`, `cm.lineNumbers`, `cm.autocompletion`, `cm.placeholder` и т.д. дают `undefined` → `EditorState.create()` бросает TypeError → страница **молча** уходит в `<textarea>`-фолбэк, и снаружи это выглядит как «простой режим», а не как ошибка. `node --check` эту ошибку не ловит (проверяет только синтаксис) — проверено, что экспорты есть у `@codemirror/state` (`Compartment`, `EditorState`) и `@codemirror/lint` (`linter`, `lintGutter`), у всех импортов должен быть одинаковый `?deps=codemirror@6.0.1`, иначе esm.sh отдаст два экземпляра `@codemirror/state` и сломается `instanceof` в `Extension`.
- **История модуля:** `memory_bank/python_editor_module.md` (переведён в статус `removed`).

### 🏁 Выполнено (2026-09-26): 🗑 Админка — удаление пользователя вместе с данными (коммит `a89704e`)

> Указание пользователя: «давай» (к варианту «добавить постоянную фичу удаления пользователя» вместо временного guarded-эндпоинта). Закрывает задачу чистки тестовых/спам-аккаунтов.

- **Проблема:** постоянного способа удалить веб-аккаунт не было — только временный ручной SQL. Плюс после прод-смоука остались `smokeprobe9x`/`smokeprobe9y`.
- **Фикс:** `DELETE /api/admin/users/<int:user_id>` (`_admin_require`, нельзя удалить себя, 404 на несуществующего) + `_admin_user_ref_columns()` — динамический обход всех колонок `user_id` / `from_user` / `to_user` / `friend_id` через `information_schema` (или `PRAGMA table_info` для SQLite) с учётом типов. Удаляются и строки по сырому `web_users.id`, и по хешу `_web_user_id("u<id>")` (монеты/шахматы).
- **Защита от collateral damage:** Telegram-ключевые таблицы (`_ADMIN_TG_KEYED_TABLES`: `submissions`, `player_stats`, `level_completions`, `game_states`, `user_preferences`, `infection_status`, `daily_prayer_log`) исключены — там `user_id` это id телеграма. Транзакция **на таблицу** (урок из DDL-бага: падение одной команды внутри общего `begin()` даёт `InFailedSqlTransaction` на Postgres и роняет весь блок). В ответе — карта `removed: {"table.column": N}`.
- **UI:** кнопка «Удалить» в таблице пользователей `/admin` с confirm; после успеха перезагрузка списка и статистики.
- **Тесты:** `test_admin_delete_user` — регистрация админа + жертвы, вставка строк в `web_activity_log` / `web_friends` (в обе стороны) / `friend_requests` / `web_feedback`, удаление, проверка что аккаунта и всех зависимых строк нет, что сессия жертвы отвалилась (401), повторное удаление → 404, удаление себя → 400, без админа → 403. Регресс 42 passed (`test_web_portal_e2e` + `test_code_explainer`) и 31 passed / 2 pre-existing падения (`test_canon_*`), ruff чист.

### 🏁 Выполнено (2026-09-26): 🔐 Регистрация — школьный класс за NAT больше не блокируется (коммит `09060b4`)

> Закрыт последний пункт бэклога-продуктовых кандидатов (лимит регистрации 5/IP за 300 с). Указание пользователя: «да» → продолжать по memory bank.

- **[BUG] лимит регистрации 5/IP за 300 с блокировал школьный класс за одним NAT-IP** (6-й ученик получал 429). `api_auth_register` использовал только in-memory `_check_ai_rate("register:<ip>", 5, 300)` — счётчик к тому же ещё и обнуляется на каждом холодном старте Vercel, т.е. реальной защиты почти не давал, а легитимным пользователям мешал.
- **Фикс (двухуровневый лимит):** burst `_REGISTER_BURST = 30` регистраций с IP за 5 минут (in-memory, весь класс проходит) + `_REGISTER_DAILY = 200` за 24 часа через `_check_db_rate("reg_day:<ip>", …, 86400)` — жёсткий backstop, переживает холодные старты и режет массовые регистрации ботов. Уникальность login/email осталась как раньше.
- **Тесты:** `test_register_rate_limits` в `test_web_portal_e2e.py` — 30 регистраций подряд с одного IP → все 200, 31-я → 429 (burst); заполненный `rate_limits` на 200 записей → 429 с текстом «…за сутки…» даже при чистом burst-счётчике. Регресс 64 passed (+ 2 pre-existing падения `test_canon_requests_e2e`, подтверждены на чистом HEAD), ruff чист.

### 🏁 Выполнено (2026-09-26): 💻 Code Explainer — «Анализировать всё» доводит анализ до 100% + содержательные комментарии (коммит `dfa4b7c`)

> Закрыт бэклог-пункт из «не сделано в этой сессии» (стр. ниже). Коммит code+tests `dfa4b7c`, далее память → push → деплой (`lthub-…`) → прод-смоук.

- **[BUG] кнопка «🚀 Анализировать всё» не работала** — два корня в `api_code_reanalyze`:
  1. `files` грузился БЕЗ `ai_chunks_done` (index.py), но `done_map` строился из `f.get("ai_chunks_done") or 0` → resume всегда = 0, каждый повтор перечитывал файлы с нуля;
  2. `analyze_pool = files[: _CODE_MAX_FILES]` всегда брал ПЕРВЫЕ 35 по приоритету → после их покрытия повторные серии ничего нового не делали → `analyzed_count` замирал → JS падал в «Прогресс не растёт (лимит ИИ?)».
  - **Фикс:** `ai_chunks_done` включён в dict файла; пул = только файлы с `ai_chunks_done < _code_chunks_total(line_count)` (до `_CODE_MAX_FILES` шт.); `analyzed_count` считается по текущему набору файлов (в т.ч. гостевой фильтр). Каждая серия продвигается дальше по важности, цикл JS сходится к `analyzed_count == file_count`.
  - **Rate-limit:** `code_reanalyze_{uid}` 10 → `_CODE_REANALYZE_RATE_LIMIT = 30`/час (серии ≤ 20 в JS), чтобы «Анализировать всё» не упиралось в лимит; `_check_ai_rate` (10/мин) остался реальным бюджетом.
- **[BUG] комментарии «Файл html, 20 строк»** — `_code_heuristic_summary` знал только GDScript-паттерны (class/func/signal). Новый `_code_infer_summary`: Python (def/class), JS/TS (const/function/class/export), HTML (`<title>`→заголовок сводки, иначе h1-h6/форм/инпутов/скриптов), JSON (ключи/массив), CSS (правила/селекторы), Markdown/текст (#-заголовки), YAML/TOML (разделы), GDScript как раньше. Fallback `_code_analyze_file_ai` при пустом summary тоже переведён на эвристику.
- **Тесты:** `test_code_explainer.py` +3 → 16/16: `test_reanalyze_advances_past_first_35_files` (36 файлов: 35 готовых + 1 недокрытый в хвосте приоритета → `analyzed_count == file_count == 36`, старый код застревал на 35), `test_reanalyze_resumes_chunked_file` (1000 строк, resume с чанка 2/3 — prompt без «фрагмент 1/3», `ai_chunks_done→3`), `test_infer_summary_languages` (6 кейсов: html-title/py-funcs/py-classes/json-keys/js-export/md-heads). Регресс 29 passed (code_explainer 16 + ddl_portability 4 + error_logging + ai_chat_fallback), ruff чист.
- **Статус: code+tests закоммичены (`dfa4b7c`). Следующий шаг: память → push → деплой → прод-смоук.**

### 🏁 Выполнено (2026-09-25): 🔧 Фикс TG-спама на холодных стартах — DDL-портируемость `_ddl` (коммит `7680dae`)

- **[BUG] TG-чат спамился «Table init error» на каждый холодный старт** (батчи 17:27…18:49). Корень: `_ddl()` безусловно переписывал DDL под SQLite даже для Postgres → AUTH/SOCIAL `SyntaxError near "AUTOINCREMENT"` (SERIAL→AUTOINCREMENT), CODE/PARSING `DuplicateColumn` (strip `ADD COLUMN IF NOT EXISTS`) → `try/except pass` без rollback → каскад `InFailedSqlTransaction` на `code_user_comments`/`ix_parsed_transactions_parsed_at`.
- **Фикс:** `_ddl(sql, engine=None)` — Postgres (dialect != sqlite) получает SQL без изменений; `_ensure_ddl_column(conn, table, col_sql, engine)` (проверка наличия колонки + `conn.rollback()` при ошибке) заменил сырые ALTERы (code_files×2, parsed_transactions×3, AUTH optional-cols); `engine` продет во все 11 `text(_ddl("""...""", engine)))` (family 5, AUTH 4, SOCIAL 2). Грабли: первая правка давала `conn.execute(text(_ddl("""..."""))), engine)` (кортеж, engine=None) — правильное закрытие `""", engine)))`.
- **Тесты:** `test_ddl_portability.py` 4/4 (postgres-noop, sqlite-rewrite, idempotent ×2, ensure_ddl_column no-op). Регресс 38+73 passed; 5 падений `test_manual_parsing_handler_e2e` — pre-existing (нет pytest-asyncio, подтверждено на HEAD). ruff чист.
- **Статус: code+tests закоммичены (`7680dae`). Следующий шаг: память → push → деплой → прод-смоук.**
- **Доп. фикс `3b4237c` (15:05→19:51):** прод `DeadlockDetected` в dedupe `daily_prayer_log` (`_ensure_universe_tables`) на двух параллельных холодных стартах → `pg_advisory_xact_lock(729102)` (Postgres-only) + `conn.rollback()` в except. Задеплоено `lthub-l45k7k3bm` (Ready), смоук /login /code /family /md2pdf / → 200, логов-ошибок нет. Спам 18:49/19:25/19:30 в пасте — от старого деплоя (в SQL видна реврайт-форма старого `_ddl`). **Ожидание: нового спама AUTH/SOCIAL/CODE/PARSING/UNIVERSE нет.**

### 🏁 Выполнено (2026-09-25): 🔍 Багхант Family — Circle (веб+медиатор) и Budget (бот+веб) — код готов

> Полный багхант family-модуля (high+med+low, пользователь выбрал «Всё, включая средне/низкое»). `api/index.py` (~1180 строк) + `family_budget.py` + `budget_commands.py` + тесты. ruff чист; `test_family_mediator.py` 9/9, `test_family_budget.py` (новый, IDOR/валидации) 13/13. **Коммит/деплой/прод-смоук — следующий шаг** (см. `progress.md` Changelog).
>
> **✅ Деплой сделан, прод-смоук прошёл** (коммиты `e68e673` основной, `8c4dbfe` фикс DELETE-500). Локальный прогон `test_family_budget.py` + `test_family_mediator.py` — 22/22, ruff чист, push в GitHub (`8dae0d2..a01db20`). На проде проверено: `/family`-страницы 200, IDOR-фикс (голый `X-User-Id` → 401), create/join/chat/history/GET OK, DELETE комнаты 200 (отыгран после фикса на прод-смоуке; осиротевшие smoke-комнаты `79466BB0`/`465ED597` удалены).

- **Family Circle (веб + AI-медиатор, Batch A/B):**
  - Приватность: в ИИ-историю попадают ТОЛЬКО сообщения текущего участника (`_family_room_messages(..., member_id)`); свод needs анонимный. Needs — из структурированного JSON-блока ответа ИИ (`_family_pop_json_block`), фолбэк regex по реплике пользователя; промпт медиатора дополнен.
  - Единый вход `POST /api/family/rooms/join` (login+join): неверный пароль → 403, нет комнаты → 404, `UNIQUE(room_id, display_name)` + гонка через IntegrityError; GET комнаты без `members`.
  - Новый `POST /api/family/chat/history` (пароль) для истории при F5; `spoke_count = COUNT(DISTINCT sender)` (`_family_recount_spoken`), `rooms.status='finished'`, `final_reports` UNIQUE(room_id) + идемпотентная генерация отчёта.
  - Шифрование need_text/report_text (fail-open + warn-once `_family_cipher`); валидации (имя ≤100, пароль 4..72, сообщение ≤2000); rate-limits (create 10/ч, join/finish 10/мин, delete 10/ч, report 2/мин/комната, chat 4/мин).
  - Фронт переписан: `_FAMILY_JS_UTILS` (api() таймаут 60с, saveSession, toast), `_FAMILY_INDEX_JS`/`_FAMILY_ROOM_JS`/`_FAMILY_RESULT_JS` (plain-строки, без экранирования брейсов), единые ключи `fc_*`, авто-логин по сессии, state-машина send/finish, поллинг отчёта 15с, гейт «Отчёт готов», новый парсер отчёта.
- **Family Budget (бот + веб, Batch C):**
  - **IDOR закрыт**: `_get_user_id()` больше НЕ доверяет голым `X-User-Id`/`?user_id=` — принимает их только с HMAC-подписью `BUDGET_API_SECRET` (заголовок `X-Budget-Sig` / query `sig`); session-token-first сохранён. Подпись выдаёт бот (URL `/budget`, self-HTTP) и `api_vk_status`/`api_vk_link` для VK mini-app; SPA получает sig через `/* BUDGET_SIG_SERVER_INJECT */` и шлёт заголовком.
  - `api_transaction_create`: фикс бага `data.get("amount", type=int)` (→ 500) — безопасный `int()`; валидация payer_id/for_whom_ids на членство (403); лимиты description 500/category 50.
  - `api_debt_pay`: только свои долги (или админ семьи), debtor/creditor обязательно члены, `debt_id` скаффолден по семье+должнику, безопасный `int(amount)`.
  - `api_vk_status`/`api_vk_link`: генератор `get_db()` → живая сессия `next(get_db())`; идемпотентный парс ISO-строк expiry; возвращают `sig`. `linkvk_command`: мёртвый `get_db_engine` → ORM `LinkedVKAccount`+`get_db_session`, полноценный `datetime` (был ISO-string), уникальный place-holder `vk_user_id` ("tg"+id).
  - Вебхук api/index.py: `/family create|join|info|leave` (+signed `budget_url`), self-HTTP (`_fetch_family_info_via_api`/`_create_transaction_via_api`) с `X-Budget-Sig`. `/test_send` под admin-gate, `/api/set_webhook` — только Vercel-домены (Host-header hijack закрыт).
- **Тесты:** `test_family_mediator.py` 9/9 (обновлён 2-tuple→3-tuple под новый `_family_chat_dialog`, +паринг/чистка needs/валидации); новый `test_family_budget.py` 13/13 (подпись-округ, отклонение forging, 400/403 валидации транзакций и долгов, own-debt success).

### ✅ Выполнено (2026-09-24/25): 🛠 GD/EMPERORS — DuplicateColumn на проде спамил TG (коммит `2c8ff2e`)

- **[TASK] «боте спамит в тг ошибками: GD / error Table init error: (psycopg2.errors.DuplicateColumn) column "difficulty" of relation "levels" already exists»:** причина — `_ddl()` из рефактора `547d909` вырезает `IF NOT EXISTS` из `ADD COLUMN` (SQLite не понимает), а `_ensure_gd_tables` остался на старой форме `ALTER ... ADD COLUMN IF NOT EXISTS` без try-обёртки → на Postgres колонка уже есть → исключение каждый холодный старт → `log_error` → TG-спам. У PARSE/code ALTER-ы были в `try/except pass` → не падали.
- **Фикс:** GD-ALTER-ы (levels.difficulty, submissions.difficulty/attempts, player_stats.points/demons_count, level_completions.player_name) переведены на идемпотентный `_ddl_add_column(...)` (проверяет `information_schema.columns`/PRAGMA до ALTER, возвращает None когда колонка есть — ALTER вообще не выполняется); то же самое для `emperors_progress.counter` (тот же латентный баг). `_ddl_add_column` определяется выше (стр. ~244), Доступен в `_ensure_gd_tables`.
- **Проверка:** ruff clean; sqlite-прогон `_ensure_gd_tables/_ensure_emperors_tables/_ensure_parsing_tables/_ensure_code_tables` дважды каждый → idempotent OK (аналог «уже мигрировано» на проде); регресс code_explainer + freemium + error_logging 58 passed. 10 падений в `test_gd_commands.py` — **pre-existing**, не связаны: async-тесты, не установлен `pytest-asyncio` («async def functions are not natively supported»).
- Коммит `2c8ff2e` запушен (`b369733..2c8ff2e`), деплой `lthub-f5xqmu1bf-...` (Ready).

- **[TASK] «сделай чтобы при уведомлениях требуется регистрация была кнопка войти» → решение пользователя: «вместо некрасивого системного уведомления большой прямоугольник в верхней части экрана».** В `_FREEMIUM_AUTH_JS` (api/index.py): (1) fetch-патч — JSON-401 без `auth_required` → `window.ltBanner(js.error)` (модалка осталась для `{auth_required}`); (2) `ltBanner()` — большой фикс-топ баннер (тема `--bb-*`, кнопка **«Войти»** → открывает модалку входа, крестик закрытия, один переиспользуемый элемент); (3) `window.alert`-перехват для маркеров «авторизац/войдите/регистрац/требуется вход/нужно войти» → баннер (остальные alert() сохранены). Покрывает `showErr() + alert()` на /code (401 `/api/code/project/<id>/comment`) и любые `alert("Требуется авторизация…")`. Коммит `2a11246`, деплой `lthub-7uptqdpe2-...` (Ready, на алиасе). Верификация: ruff clean, 37/37 тестов, `node --check` отрендеренного JS. **⚠️ Прод-смоук баннера блокирован**: песочница начала сбрасывать TCP к Vercel (TLS recv failure ~19,5с) — повторить из рабочей сети.
- **[TASK] «Предложения на потом» из прошлой GD-сессии — выполнены:**
  - **Освобождение аккаунтов:** удалены осиротевшие тестовые аккаунты проде `smoke2026fb/fc/fd/fe/fg/fh` (6 шт.) временным guarded-эндпоинтом (`CLEANUP_NONCE` env + header `X-Cleanup-Nonce`); падающая команда в общем `begin()` = `InFailedSqlTransaction` на Postgres (первый прогон 500) → раздельные транзакции по таблицам. Эндпоинт и env удалены после очистки.
  - **Фиксы `_ai_chat` (коммит `584fe3b`):** «patience-breach» — фильтр `"gpt-oss" not in candidate` применялся к ВСЕМ провайдерам и молча пропускал Gemini-primary; `_groq_active_model` читался и для Gemini. Groq-специфика изолирована в ветку Groq; не-Groq зовётся одиночным POST (ретрай 429, пустой content → fallback Groq). Новые тесты `tests/unit/test_ai_chat_fallback.py` (5/5). На проде `GEMINI_API_KEY` не установлен — активируется добавлением ключа.
- Коммиты: `584fe3b` (ai_chat fix + тесты + удаление cleanup-эндпоинта), `2a11246` (UI-баннер) — **НЕ ЗАПУШЕНЫ** (pull --rebase перед push). Changelog + last_checked_commit → `2a11246` в progress.md обновлены.

### ✅ Выполнено (2026-09-25): багхант — DDL, безопасность uid, рекурсия log_error, медиатор
- **[TASK] пользователя: глобальный багхант (акцент — family/друзья), медиатор, Code Explainer.** Сделано и запушено (`547d909`): переносимый DDL (`_ddl`/`_ddl_add_column`/`_table_columns`/`_ensure_web_user_columns`, INSERT по фактическим колонкам) — закрыты 500 регистрации; **сессионный uid в dnd/chess** вместо доверия `user_id` из тела (анонимная имперсонация); **рекурсия `log_error → notify_admin → send_telegram_message → log_error`** при недоступном Telegram (зависание запроса) — thread-local guard + rate-limit ИИ; **медиатор короче** (max_tokens 400, 2–4 предложения) и без ложного «звоните 112» на бытовых конфликтах. Тесты: +`test_error_logging.py` (4), +`test_family_mediator.py` (5), conftest чистит rate-лимиты; 86 тестов зелёные, ruff clean.
- **Осталось в очереди (не сделано в этой сессии):** баг Code Explainer — (1) кнопка «Анализировать всё» не работает: ложный «Прогресс не растёт (лимит ИИ?)» из-за сравнения `analyzed_count`, жёсткий `_CODE_MAX_FILES = 35`, rate-limit 10/час против `series >= 12`; (2) качество комментариев — «Файл html, 20 строк» вместо содержательных (`_code_analyze_file_ai` prompt + fallback-комментарии `_code_analyze_batch`). Также продуктовый кандидат: лимит регистрации 5/IP за 300 с блокирует школьный класс за одним NAT-IP.
  - **→ [BUG 1+2 закрыты коммитом `dfa4b7c` (2026-09-26), см. запись вверху. Продуктовый кандидат «лимит регистрации 5/IP за 300 с» закрыт коммитом `09060b4` (burst 30/5мин + суточный 200/IP), см. запись вверху.]**

### ✅ Выполнено (2026-09-24): 💻 Code Explainer — гостевой скан без больших файлов (коммит `be30d55`)

- **[TASK] «в code explainer без регистрации можно загрузить проект, но нельзя просканировать. Может разрешим просканнировать, но без больших файлов?»:** анонимам разрешён «🚀 Анализировать всё» ТОЛЬКО для гостевых проектов (user_id NULL), **без больших файлов**. `_api_code_reanalyze`: для гостей из пула исключаются файлы `line_count > _CODE_GUEST_SCAN_MAX_LINES=800` (`skipped_large` в ответе), rate-limit `code_scan_anon_{ip}` 3/час + `_check_ai_rate`; авторизованные анализируют как раньше. UI `/code`: если `skipped_large > 0` → «(большие файлы пропущены — войдите, чтобы сканировать всё)».
- Тесты `test_code_explainer.py` +3 → 13/13; регресс 49 зелёных, ruff clean. Коммит `be30d55` **запушен** (`fe06938..be30d55`). Деплой `lthub-dsesijizn-lucasteamalt12321s-projects.vercel.app` (Ready).
- **Прод-смоук OK** (через `--resolve lthub.vercel.app:443:64.29.17.195`): аноним loadGit octocat/Hello-World → 200; аноним reanalyze → **200** (раньше 401); lodash → `{file_count:40, skipped_large:15, analyzed_count:3}` — большие файлы исключены реально.
- **Диагноз сети (откл. песочницы к Vercel):** локальный DNS отдаёт edge-IP `.67` (недоступны, TCP/TLS reset), рабочие `.195`; в WinHTTP мёртвый прокси `127.0.0.1:10801` (SYN_SENT). Сама страница жива (200). Подсказка для пользователя: hosts-pin `.195` + снять/перезапустить прокси.


### ✅ Выполнено (сессия 2026-09-22): 🎛 Freemium-гейтинг 67/33 во всех модулях — 100%
- **[TASK] «во всех модулях сделать 2 уровня возможностей: ~67% работает без регистрации, ~33% требуют регистрации, чтобы мотивировать регистрироваться».** Решения пользователя: **стратегия смешанная** — база всем; где супер-фишек много (code/dnd/chess) — выпиливаем треть у анонимов, где мало — добавляем гейт на доп фичи сверху. **Целевая таблица 88/58/30 утверждена** (функц. модули = 34% за вход; системная часть auth/social/achievements — всегда за вход). Email при регистрации → **опционально**.
- План в `memory_bank/projectbrief.md` → Phase 9 (FRE-01..FRE-09), **закрыта полностью: Phase 9: 100/100**. Итог: `_auth_user_or_401()` + единый 401 `{auth_required}` + глобальный фронт-патч `_FREEMIUM_AUTH_JS` (модалка логина, SUPPRESS-список); раскрыта база code (analyze+гостевые проекты), dnd, chess анонимам с rate-limit; гейты md2pdf-ИИ, music-overlay, study-ИИ/chat/hint/stats, exam ai-record, verbs submit, trivia answer (+1 монета); регистрация без email (NULL) + бонус 100 монет + `created_via`.
- **Прод-фиксы по ходу:** `code_projects.user_id` NOT NULL → nullable (гостевой analyze 500); email `''` → NULL; `log_error` вешал тесты (Telegram без сети) → conftest autouse no-op; **прод-регистрация 500** из-за SQLite-синтаксиса (`AUTOINCREMENT`/`DEFAULT NOW()`) в `_ensure_web_coin_tables` → каноническая Postgres-DDL `SERIAL + DEFAULT CURRENT_TIMESTAMP` (портабельна и для SQLite-тестов) → **prod register без email → 200, login 200, монеты +100**.
- Коммиты: `f8e9b14` (фичи/gates/тесты), `8a5d7c6` (docs(mb)), `7a834d6` (фикс DDL регистрации) — все запушены; деплой `lthub-hin4fiiqw-lucasteamalt12321s-projects.vercel.app`. Регрессия 32/32, ruff clean. Changelog + last_checked_commit обновлены.

### ✅ Выполнено (в этой сессии, 2026-09-21): 🔍 Багхант md2pdf — fix non-JSON AI errors
- **Найден и исправлен UX-баг** (коммит `5cf3b36`): `improveMd()` при не-JSON ответе (Vercel 504 HTML при таймауте ИИ) — «Unexpected token '<'». Теперь `r.text()` + try-catch JSON.parse → русские сообщения: 429 → «Слишком много запросов…», 502/504 → «ИИ временно недоступен…», сеть → «сервис недоступен (проверьте сеть)». Тесты 8/8 (+сообщение «ИИ временно недоступен»), jsdom подтверждает.
- **Проверено (багов НЕТ):** inline font-size на `#pdfPage` переживает `render()`; шрифт из localStorage восстанавливается; A+/A− clamp; printCss() с текущим размером (px); черновик сохраняется после ИИ-подстановки.

### ✅ Выполнено (в этой сессии, 2026-09-21): 🔤 md2pdf — изменение размера шрифта
- **[TASK] «добавь возможность изменить размер шрифта»** (коммит `9a3fc36`, задеплоено). В тулбаре `/md2pdf`: кнопки **A− / A+** + **селект** (11–24). Размер применяется к превью и к PDF/print (`printCss()`/`PRINT_CSS_SKEL`), заголовки/код/таблицы масштабируются через em; выбор сохраняется в localStorage (`md2pdf_fontsize`, дефолт 14.5). Исправлен баг `applyFontSize()` (читал глобал вместо значения select → теперь `applyFontSize(this.value)`). Тесты `test_md2pdf.py` 8/8, code-explainer 10/10.

### ✅ Выполнено (в этой сессии, 2026-09-21): ✨ md2pdf — ИИ-улучшение форматирования
- **[TASK] «сделай в md2pdf функцию (добавить форматирование), где ии будет сам улучшать md»** (коммит `7eafa3c`, задеплоено). Кнопка **«✨ Улучшить форматирование»** в тулбаре `/md2pdf` → POST `/api/md2pdf/format` (`api/index.py`): ИИ перестраивает Markdown (заголовки/списки/таблицы/цитаты/код/`---`/жирный) без изменения смысла, возвращает готовый MD, фронт подставляет его в редактор и перерисовывает превью. Публичный, `_check_ai_rate` 8/60с на IP; лимит 20000 символов. Тесты: `test_md2pdf.py` 7/7 (+3), code-explainer 10/10, ruff/node --check чисто.

### ✅ Выполнено (в этой сессии, 2026-09-21): 📄 Markdown → PDF — упрощение до 2 окон + фикс рендера/темы
- **[TASK] «короче сделай там экран поделенным на 2 окна: в одно человек вставляет гипертекст, в другом в реальном времени показывается превью пдф. есть кнопки скачать pdf и печать»** (коммиты `8268d4e`, `9f664c4`, задеплоено). Убрана промежуточная панель настроек (шрифты/цвета/размер) — осталось чистое разделение `workspace` grid `1fr 1fr`: слева `#mdInput`, справа живое превью `.pdf-page#pdfPage`; кнопки «🖨️ Печать» (`printPage()`) и «⬇️ Скачать PDF» (`downloadPdf()`) через общий `openPrintDialog()` (скрытый iframe `#printFrame`).
- **🐛 Фикс (коммит `9f664c4`):** жалобы «не работает переключение светлая/тёмная тема» и «превью pdf всегда белый прямоугольник». Причины: 1) превью было пустым — в inline-JS Python-строка `html = """..."""` превращала `join('\n')`/`split('\n')` в РЕАЛЬНЫЙ перевод строки внутри JS-литерала → `SyntaxError` ломал весь скрипт; исправлено экранированием `'\\n'` (проверка: extraction через `test_client` + `node --check`); 2) страница сама задавала `:root{--bb-*}` поверх `inject_theme` (равная специфичность, но позже в документе) → светлая тема не применялась; переопределение удалено, хардкод-цвета (textarea/фон превью) переведены на `var(--bb-*)`.
- Тесты: `test_md2pdf.py` 4/4 + `test_code_explainer.py` 10/10; ruff чист; `node --check` отрендеренного JS — OK; прод-смоук: `GET /md2pdf` 200, маркеры (mdInput/pdfPage/Скачать PDF/Печать/printFrame/printPage) на месте.

### ✅ Выполнено (в этой сессии, 2026-09-20): 📄 Markdown → PDF (`/md2pdf`)
- **[TASK] «новый модуль: md to pdf. экран разделен на 2 части: с одной стороны человек вставляет гипертекст, а с другой он же но pdf. и кнопка скачать. типа markdowntopdf.com»** (коммит `516bb0b`, задеплоено, прод-смоук прошёл). SPA `/md2pdf`: слева textarea Markdown, справа живое превью «PDF-лист A4» (marked.js + highlight.js с CDN, GFM+breaks, задача-чекбоксы, подсветка кода); кнопка «⬇️ Скачать PDF» = браузерный print-to-PDF через скрытый same-origin iframe со своими print-CSS (`@page A4`), фолбек `window.print()` (механизм выбран пользователем). localStorage-автосохранение черновика, кнопки «Пример»/«Очистить», счётчик строк/слов, карточка в beta-хабе. Тесты: 4/4 (`test_md2pdf.py`), code-explainer 10/10, ruff+node --check чисто. 🐛 Нюанс реализации: `core/theme.py::inject_theme` подменяет первую строку `</body>` в HTML-ответе → JS-строка с литералом `</body>` внутри была загрязнена THEME_TOGGLE; обходится сборкой тега через конкатенацию `'<' + '/body>'`.

### ✅ Выполнено (в этой сессии, 2026-09-17): 💻 Code Explainer — анализ больших репозиториев (коммит `61b1022`, задеплоено)
- **[TASK] «фикси code explainer пока он не сможет грамотно просмотреть https://github.com/lucasteamalt12321/BankBot (добавить комментарии ко всем основным файлам и функциям)»** — Changelog-запись и детали фиксов в `progress.md`:
  - **Что было сломано на реальном репо (885 файлов, `api/index.py` = 29442 строк / 1.5MB):** главный файл вообще пропускался (лимит 400KB), анализировались только первые 500 строк файла, в БД попадали только top-35 файлов, `data/chat_export/*.html` (1MB каждый) съедали AI-бюджет, re-analyze не имел прогресса.
  - **Фиксы (состав):** лимиты увеличены (`_CODE_MAX_STORE_BYTES=3MB`, `_CODE_MAX_STORE_LINES=60k`), Skip-листы артефактов (`data/`, min.js/css, lock-файлы), **чанкованный анализ** больших файлов (шаг 450 строк, бюджет `_CODE_CHUNKS_PER_RUN=20` чанков/вызов, реальные номера строк комментариев), персист ВСЕХ файлов с heuristic-сводками для non-AI пула, колонки `ai_chunks_done`/`ai_chunks_total` (+ idempotent ALTER), `api_code_reanalyze` с **resume** (повторные «🤖 Разобрать» дожимают анализ), UI-бейдж «🔍 N%» в дереве/шапке файла, подсказка «нажмите Разобрать ещё раз».
  - Тесты: 10/10 code-explainer (в т.ч. +`test_artifacts_skipped_and_all_files_stored`, +`test_large_file_chunking_and_resume`), ruff+py_compile чисто, `node --check` `/code` OK. Прод-дым: `/code` 200 с новыми маркерами; E2E Spoon-Knife → 3 файла `done/total 0/1`, reanalyze → 3/3 AI (RU-summary + line-comments). Смоук-проекты удалены.
  - 🟡 **Known blocker (pre-existing):** полный синхронный анализ самого BankBot не влезает в Vercel maxDuration 60с (клон ~51с даже без AI → 504). Для средних репо работает. **Следующий шаг (предложи пользователю):** фоновый клон/анализ (background task/отдельная функция с бОльшим таймаутом или очередь), чтобы BankBot анализировался целиком.
- 🐛 Открытый хвост прошлой GD-сессии: **медиа nikiktos → Acid factory** (`media_file_id=NULL`) — ждём от пользователя ссылку/файл для `POST /api/gd/admin/player/nikiktos/level/6/media`.

### ✅ Выполнено (2026-09-15): 🎮 GD — case-insensitive merge персон в топе (коммит `e55c13b`, задеплоено)
- **[TASK] «nikiktos почемуто в топе в 2 экземплярах. оставь того, кто с большой буквы»:** причина — `get_gd_players` группировал персоны по точному регистру (`nikiktos` ≠ `Nikiktos`). Группировка переведена на `casefold()`; каноническое отображение через `_gd_persona_display_name()`: приоритет — вариант с заглавной первой буквой (=> «Nikiktos»), затем совпадение с `web_users.gd_nickname`, затем первый порядок. `get_gd_level_completions` дедупликация тоже casefold.
- Прод-смоук: топ = LucasTeam12321 2129 / ShadowRaven 500 / Nikiktos 325 (2 проходжения: Maethrillian + Acid factory) / EnidBlaiton 143 / Ololo112 111 — дубликата нет.

### ✅ Выполнено (2026-09-15): 🎮 GD — убрана «Top X» лестница сложностей + фикс кнопок редактирования на /gd (коммит `b279ba7`, задеплоено)
- **[TASK] «убери сложности со словом топ»:** из `GD_DIFFICULTY_TIERS`/`_COLORS`/`_RAW_MAP` и клиентских `DIFF_COLORS`/`DIFF_TIERS` удалены тиры `top_1000`..`top_10`. `_gd_tier_from_position()` всегда → `"unknown"`; legacy `"Top N"`/`top_*` в БД и авто-деривация по позиции убраны; unknown-бейдж серый (#94a3b8). Демоны считаются ТОЛЬКО для явных демон-тиров (unknown больше не демон → `demons_count` мог уменьшиться у уровней добавленных с Unknown). `/gd` page: `var IS_ADMIN` boot-fetch теперь пере-рисует лидерборд при апгрейде (`if (IS_ADMIN && !was && LB_LEVELS.length) loadLeaderboard()`) — фикс гонки, из-за которой пропадали кнопки ✏️/🗑️ если таблица рендерилась раньше `/api/auth/me`. Прод-смоук: топ = 1 Supersonic InsaneDemon / 2 TVoL Insane / 3 GreyTrap HardDemon / 4 Ultra EasyDemon / 5 Kororinpa EasyDemon / 6 Electroman Insane / 7 AcidFactory Hard / 8 CantLetGo Hard — «Top 10» больше нет; тесты 10/10, ruff clean, node --check OK.

### ✅ Выполнено (в этой сессии, 2026-09-14, 4-я часть): 🎮 GD — атрибуция по нику из заявки + админ «+» в профиле
- ✅ [TASK] **«LucasTeam это Лука, nikiktosik не помню, shadowraven привяжи к тестовому»** — **памятка**: LucasTeam = Лука; ShadowRaven = «тестовый» аккаунт (только TVOL); nikiktos = Acid factory (какой TG — пользователь не помнит). Атрибуция прохождений `submissions.username` (подробно в `progress.md` Changelog, коммит `bb6e78a`, задеплоено, прод-дым: топ = LucasTeam 1333 / ShadowRaven 500 / LucasTeam12321 450 / nikiktos 200, is_first верен).
- ✅ [TASK] **«Кнопка + в профиле игрока: выбрать уровень как пройденный/удалить, при добавлении — медиа/ссылка»** — админ-панель на `/gd/player/<nick>`: кнопка «＋ Добавить уровень» → выпадающий список уровней (leaderboard) + поле «Ссылка на медиа» + `file`-инпут → POST `/api/gd/admin/player/<nick>/completions`; «✕» у каждого completion → DELETE (confirm). Детали/тест `test_gd_admin_completion_add_remove` в `progress.md` Changelog.
- ✅ [TASK] **«LucasTeam — на самом деле LucasTeam12321» + «хочу менять ник вручную — пишет нет прав администратора»**:
  - **Памятка:** GD-ник Луки = **LucasTeam12321** (персона 'LucasTeam' переименована и слита: Supersonic + Grey Trap + Ultra + Acid; ожидаемый топ после деплоя: LucasTeam12321 1783 / ShadowRaven 500 / nikiktos 200).
  - **Фикс 403:** все админ-fetch'и слали запросы БЕЗ `X-Auth-Token` → добавлен `admAuthHdr()` (токен из `localStorage.web_token`) в add/delete/rename.
  - **Переименование:** `_gd_rename_persona` + **PUT `/api/gd/admin/player/<nick>/nick`** (`new_nick`) + кнопка «✏️ Сменить ник» в карточке; авто-миграция `LucasTeam→LucasTeam12321` в `_ensure_gd_tables` (idempotent).
  - **Кнопки только у админа:** флаг `IS_ADMIN` рендерится СЕРВЕРНО (замена `__ADMIN_FLAG__` в `gd_player_page`), клиент лишь апгрейдит через `/api/gd/me` — не-админы не получают админ-кнопки даже в исходнике HTML.
- ✅ [TASK] **«чтобы из топа игроков переходило на карточку игрока, и в профиле был виджет карточки игрока»** — `/gd/players`: имя → всегда `/gd/player/<nick>` + «профиль →» при web_login; `/u/<login>`: виджет локальной карточки GDL (очки/демоны/уровни/hardest/список) + «Открыть карточку →», внешний GD-блок ниже. Проверено тестами + `node --check`.
- ⚠️ **Модель аккаунтов после восстановления данных:** один виртуальный аккаунт (1597272920) = две персоны (LucasTeam12321 за Supersonic + ShadowRaven за TVOL); gd_aliases удалены.
- 🐛 **[BUG] медиа nikiktos/Acid factory пропало в БД** (`media_file_id=NULL, media_type="manual"`, потеряно при восстановлении данных; исходной медиа нигде нет). Добавлен админ-эндпоинт `POST /api/gd/admin/player/<nick>/level/<level_id>/media` + кнопка «🖼 Заменить медиа» в карточке игрока. **Нужно от пользователя медиа (ссылка/файл) для nikiktos → Acid factory, чтобы прикрепить обратно.**
- 👤 **Аккаунты на проде (пароль `LucasTeam1`):** `shadowraven` (user_id 23, gd=ShadowRaven, персона привязана: web_login=shadowraven), `enidblaiton` (24, gd=EnidBlaiton), `ololo112` (25, gd=Ololo112). Emails `*@lthub.local`.
- 📨 **PENDING-заявки на проде (ожидают ручного одобрения админом):** #27 EnidBlaiton→Electroman Adventures (yt `Pg6KyewC_Vg`, позиция 7), #26 Ololo112→Cant Let Go (yt `nTlOljFl3Bw`, позиция 8). Уровней в топике ещё нет.

### ✅ Выполнено (в этой сессии, 2026-09-14): 🎮 GD — прохождения уровня + внешние ссылки медиа
- ✅ [TASK] **«Усовершенствовать систему прохождений в ГД»** (коммит `fe5c1be`, задеплоено, прод smoke прошёл):
  - Страница `/gd/level/<id>` (lazy-fetch) + `GET /api/gd/level/<id>/completions`: approved-прохождения с дедупом по игроку (`COALESCE(web_login, username)`), meta уровня (позиция/сложность), «профиль →» для web-игроков, медиа-ссылка + inline-превью, бирка «🔗 внешняя ссылка».
  - Имя уровня в лидерборде → ссылка на страницу прохождений (admin-edit жив).
  - Сабмит: переключатель «📎 Файл / 🔗 Ссылка» (`mode-file-btn`/`mode-link-btn`); http(s)-ссылка → `media_type="link"` (`media_file_id`=URL, urlparse-валидация, ≤2048, блок javascript/data/file/vbscript); файл ИЛИ ссылка (оба → 400); файл ≤16 МБ (413 + клиентская проверка).
  - Модерация: единый `gdMediaHtml(mediaId, mediaType)` — ссылка + превью прямых URL/`data:`-URL.
  - Тесты: +2 e2e (ddl-таблицы `levels`/`level_completions`/`player_stats`), 6/6 зелёные; ruff; `node --check` gd.js/gdlevel.js. Прод: link-submit `submission_id=24`, `javascript:`→400.
  - 🟡 **[BACKLOG, pre-existing]** `/api/gd/leaderboard` висит в проде на уровнях со сложностью `Unknown` (внешний gdbrowser без таймаута) — добавить timeout/кэш в `get_gd_difficulty_name`, проверить скорость ответа. Telegram-викторам `media_file_id` = Tg file_id (на вебе не открывается) — pre-existing.

### ✅ Выполнено (в этой сессии, 2026-09-14, 2-я часть): 🏆 GD демонлист — нормализованная сложность, очки, топ игроков
- ✅ [TASK] **Нормализованная сложность по реальному GDL + очки + топ игроков + карточка игрока + «⚡ Первый виктор» + фикс leaderboard** (код внесён, не задеплоен):
  - **Нормализация сложности:** `GD_DIFFICULTY_TIERS` (18 тиров easy→top_10 с weight/color/label); `_gd_norm_difficulty(value, position)` для маппинга произвольного текста; для `Unknown`/пусто — авто-тир по позиции (`top_X`). `get_gd_difficulty_name` с кэшем (TTL 1ч, timeout 5с), возвращает tier-key. Везде где пишется difficulty — нормализация; leaderboards/UI показывают цветные бейджи с label. Admin select из 18 тиров. Known issue FIXED: leaderboard больше не блокируется внешним API.
  - **Очки:** `player_stats.points`/`demons_count`, formula `round(1000/position)`. `_gd_sync_player_stats(conn, uid)` пересчитывает из level_completions. Вызывается при approve/PUT/DELETE позиции/уровня.
  - **Топ игроков:** `GET /api/gd/players` + `/gd/players` (ранг/ник/очки/демоны/хардест→карточка). Ссылки викторов → `/gd/player/<nick>`. Ссылка «🏆 Топ игроков» на `/gd`, `/gd/level/<id>`, хабе.
  - **Карточка игрока:** `/gd/player/<nick>` + `/api/gd/player/<nick>` (резолв web gd_nickname→tg username→s.username), очки/демоны/хардест, пройденные уровни с цветными бейджами + дата, внешние данные gdbrowser (stars/demons/creator), «профиль →».
  - **⚡ Первый виктор:** `get_gd_level_completions` → `is_first` по MIN(submitted_at); жёлтый бейдж на странице уровня.
  - Тесты: +3 e2e (`test_gd_normalized_difficulty`, `test_gd_players_page_and_api`, `test_gd_first_completion_badge`); DDL +points/demons_count. 9/9 зелёные (gd×6 + social×3); ruff + `node --check` (gd/gdlevel/gdplayers/gdplayer) чисто.
  - Задеплоено (de2d671 + fix d80ab4d lazy-backfill старых player_stats). Прод smoke: `/gd`+`/gd/players`+`/gd/player/LucasTeam`+`/api/gd/player/LucasTeam` 200, `/api/gd/players` → 4 игрока с очками (рейтинг filled), `/api/gd/leaderboard` 0.84s — ханг ушёл, `/api/gd/level/1/completions` → виктор с `is_first: true`, бейдж/ссылки в шаблонах страниц есть.
  - 🟢 **[BACKLOG] Known issue FIXED:** leaderboard больше не блокируется (энричмент только если позиция+тир оба неизвестны). Прод smoke pending. → закрыт, проверено.
  - ⚠️ Прод-нюанс данных: два tg-аккаунта с отображаемым именем «LucasTeam» — ники-ссылки ведут на резолв по `users.username`; при желании добавить учёт `first_name` в `_gd_resolve_player_uid` (коллизия имён останется).

### ✅ Выполнено (в этой сессии, 2026-09-14, 3-я часть): 🔗 gd_aliases — объединение аккаунтов в одного игрока
- ✅ [TASK] **«оба lucasteam — это я. shadowraven нет в топе»** — пользователь подтвердил «объедини 2»:
  - Таблица **`gd_aliases(user_id, alias)`**; бутстрап в `_ensure_gd_tables` (idempotent): `1597272920` и `2091908459` → `ShadowRaven`. Web-аккаунт `lucasteam` (uid 8) — отдельная запись (НЕ объединял).
  - Топ `/api/gd/players` + `/gd/players`: группировка по алиасу (сумма очков/демонов, hardest = min-позиция), LIMIT после группировки.
  - Карточка `/gd/player/<nick>`: алиас → объединённые члены (суммарные статы, union прохождений через `_gd_group_player_completions`).
  - Викторы на странице уровня + completers в лидерборде — дедуп/имя через алиас (alias-подзапрос).
  - Тест `test_gd_alias_merge`; 10/10 зелёные; ruff/py_compile чисто. Задеплоено; прод: «ShadowRaven» rank1 с суммой очков (1500+333) — готово для проверки пользователем.
  - ⚠️ Чтобы дальше управлять объединением без правки кода — позже можно добавить админ-эндпоинт/UI для `gd_aliases`.

### ✅ Выполнено (в этой сессии, 2026-09-13): 👥 Система профилей и друзей
- ✅ [TASK] **«добавь систему профилей и друзей»** (коммит `9d1f2eb`, задеплоено, прод smoke прошёл):
  - Backend: `friend_requests` + `web_friends` (две строки на пару), `_ensure_social_tables`; роуты `/api/u/<login>`, `/api/users/search`, `/api/friends` (list/request/accept/decline/cancel/remove), `/api/friends/weekly`. Rate-limit заявок `frq:{uid}` 20/час; 403 на чужие заявки; 409 на дубли/self 400. Публичный профиль без email/telegram/hash.
  - Страницы: `/friends` (вкладки + поиск с debounce + топ недели), `/u/<login>` (профиль + GD-блок через `/api/gd/user/<nick>`, кнопки по `relation`), блок «Друзья» в `/account`, ссылка с бейджем заявок в user-bar хаба. JS через `data-*` + делегирование событий (без `onclick`-строка-конфликтов).
  - Тесты: `test_social.py` 3 теста зелёные; e2e DDL дополнен; ruff/py_compile/`node --check` чисто. Прод smoke: register→search→request→accept→weekly→remove→409 OK.

### ✅ Выполнено (в этой сессии, 2026-09-12 Bug Hunt + фича хаба)
- ✅ [TASK] **Охота на баги продолжена (коммит `c79658f`, до/после pull `ccd6dd2`):**
  - **RCE: `_tool_run_python`** (/api/ai_chat) — AST blocklist `_BLOCKED_MODULES`/`_BLOCKED_KEYWORDS` + isolated `mkdtemp` cwd + sanitized env (PATH/HOME/TMP/TMPDIR/LC_ALL/PYTHONPATH; без DATABASE_URL/API-ключей) + rmtree в finally. Auth-гейт на чат отложен (фича «виртуальный ПК» анонимная).
  - **SSRF: browse_web** — единый `_blocked()` применяется и к исходному URL, и к редиректам (в т.ч. доменные имена внутренних ресурсов, не только литеральные IP).
  - **History quiz (всегда 500)**: `/api/quiz/generate` history переведён на реальные dataclasses `core.history.EVENTS/PERSONS` + `emperors.emperor_by_id` + `terms.TERMS`. Проверено 200 для history/informatics/math/russian/physics.
  - **Register**: rate-limit 5/5мин на IP → 429; `IntegrityError` → 409 «Логин или email уже заняты».
  - **audio_service**: temp-каталоги чистились до отправки → `_cleanup_after()` через `Response.call_on_close` для analyze/change_tempo/change_key/normalize/reverse/echo/trim; overlay — cap 8 файлов, 8MB/файл.
  - **core/di**: `close()` сбрасывает `_session = None`.
- ✅ [TASK] **Хаб: сортировка карточек по популярности:**
  - `GET /api/hub/popularity` — глобальная агрегация `web_activity_log` (SUM(actions), COUNT(DISTINCT user_id) по модулям).
  - JS `sortModulesByPopularity()` — reorder `.cards` и `#beta-cards` раздельно, score = actions*1000+users, fallback на дефолтный порядок. Endpoint 200, `node --check` OK.
- ✅ [AUDIT] **Переклассификация findings (см. progress.md 2026-09-12):** DnD/Chess auth = by-design (анонимная bearer-идентичность, НЕ IDOR); chess `force` = by-design/low; Family Budget IDOR — **исправлен remote** в `ccd6dd2`; TransactionService = by-design; XSS `'` в esc() — нет эксплуатируемых single-quote интерполяций (`_gdEsc` DOM-based).

### ✅ Выполнено (в этой сессии)
- ✅ [TASK] **Code Explainer Module** — обьяснялка кода из репозиториев (2026-09-02):
  - POST `/api/code/analyze` → clone + AI-анализ файлов с комментариями
  - GET `/api/code/projects` — список проектов пользователя
  - GET `/api/code/project/<id>` — дерево файлов с AI-сводками
  - GET `/api/code/project/<id>/file?path=...` — содержимое файла + AI/пользовательские комментарии
  - POST `/api/code/project/<id>/comment` — добавить свой комментарий к строкам кода
  - DELETE `/api/code/project/<id>/comment/<cid>` — удалить свой комментарий
  - DELETE `/api/code/project/<id>` — удалить проект
  - GET `/code` — SPA с деревом файлов + подсветкой кода + AI- и пользовательскими комментариями
  - Расширяемый mapping 25+ ЯП (GDScript, Python, JS, TS, C#, Go, Rust и др.)
  - 3 таблицы PostgreSQL: `code_projects`, `code_files`, `code_user_comments`
  - AI-бюджет: батчи по 5 файлов за запрос, max 20 файлов, timeout 60s на Vercel
  - Rate limit: 5 анализов/час, 10 проектов/пользователь
  - Тесты: `tests/unit/test_code_explainer.py` — 7 тестов (analyze flow, comment flow, project delete, auth required, validation, other-user block, AI degraded fallback)
  - `ruff` чисто, `py_compile` чисто, `node --check` JS чисто
  - Карточка добавлена в бета-секцию хаба `/`
- ✅ [TASK] **Code Explainer AI Chat** — ИИ-ассистент в боковой панели (2026-09-02):
  - POST `/api/code/project/<id>/chat` — отправить вопрос ИИ с инструментами
  - ИИ умеет: читать файлы проекта, добавлять комментарии к строкам, отвечать на вопросы
  - Инструменты: read_file, add_comment, list_files, search
  - Использует ту же архитектуру, что и OGE-куратор (tool-calling)
  - История сохраняется в БД (таблица `code_chat_messages`)
  - Боковая панель чата в SPA /code
  - Кнопка «🤖 Разобрать» = ИИ анализирует весь проект и комментирует ключевые места
  - 7/7 тестов + ruff + py_compile чисто

### ✅ Выполнено (ранее)
- ✅ [BUG] Admin panel 403 fix — убрана серверная проверка в хендлере `/admin` (браузер не шлёт заголовки при навигации; клиентский auth gate уже работает корректно).
- ✅ Загрузка 10 канонических аудио-треков в Supabase Storage (canon-audio bucket), добавление `audio_url` колонки в `canon_works`, redirect из `/api/canon/work/{id}/audio` на Storage URL. Все 10 треков работают (`has_audio: true`).
- ✅ Перенос Истории и Geometry Dash из бета-секции в основной раздел хаба.
- ✅ **Массовый аудит и фикс бета-модулей (3 раунда, ~29 багов):** (см. progress.md Changelog 2026-08-31)
- ✅ [TASK] Добавлено 7 новых tools для ИИ-куратора: achievements, coins, activity, daily_log, textbooks, history_detail, trivia_stats (12→19 tools).
- ✅ [TASK] Глубокий аудит + 10 фиксов безопасности (2 critical, 8 high): user_id spoofing, room ID brute-force, answer leaks, XSS, error leaks, crashes.
- ✅ [TASK] Архитектурные фиксы: Family SHA-256→bcrypt, Exam in-memory→DB, Admin серверный auth gate, 147 print()→log_error().
- ✅ [AUDIT] Глубокий аудит безопасности + удаление мёртвого кода (4 коммита: `4053ed0`, `0c617fa`, `9e4f65c`, `d232511`).
- ✅ [SECURITY] XSS fix family_budget (uid экранирован), Webhook secret hardcoded fallback заменён на `"fallback_not_configured"`, log_error spam fix, DnD UniqueViolation dedup.
- ✅ [TASK] **Phase 6 OGE полностью завершена (100/100):**
  - **OGE-08** Куратор-чат (completed)
  - **OGE-09** Персистентный план дня (completed)
  - **OGE-10** Автопроверка вместо «Знаю/Не знаю» — текстовый ввод + checkAnswer() в study+trainer tabs информатики (commits `5e0c2fd`)
  - **OGE-11** История: термины-вкладка + фильтр типов (имена/события/термины/все) в панели «Изучить» (commit `3a93e98`)
  - **OGE-12** ИИ-подсказки везде (уже реализовано: `/api/study/hint` + floating banner на 5 страницах)

### 🔲 Осталось (бэклог, по приоритету)
- ✅ [SEC] Family budget user_id spoofing — фикс: `_get_user_id()` теперь проверяет `X-Auth-Token` → web session → `telegram_id`, frontend шлёт `X-Auth-Token` (commit pending).
- ✅ [SEC] AI chat user_id spoofing — фикс: `_get_session_user(token)` из `X-Auth-Token` перед fallback на POST body (commit pending).
- ✅ [ARCH] except Exception audit — 55 блоков найдено: 0 CRITICAL, 2 HIGH + 13/13 MEDIUM исправлены (log_error добавлен), ~40 LOW — acceptable defensive code (commit `5b123d7`).
- ✅ [AI-1] `_tool_run_python` RCE sandboxing — regex blocklist + restricted env (commit `fddaee5`).
- ✅ [AI-2] DnD `build_prompt` prompt injection — `_sanitize_for_prompt()` для user-supplied полей (commit `fddaee5`).
- ✅ [FIX] In-memory rate limiting — DB-backed `_check_db_rate()` + таблица `rate_limits` для DnD/AI chat (commit `e1aaefb`).
- ✅ [DB-3] Dual connection pool — `get_db_engine()` теперь переиспользует shared engine из `database.database` (commit `e1aaefb`).

## Previous Context (from earlier sessions)

### ✅ AI через OpenRouter работает на проде (2026-08-25, вечер)
- **Итог цепочки:** Gemini → Groq → **OpenRouter** (ключ добавлен в Vercel env). Gemini так и не получен (AI Studio недоступен из РФ даже с VPN), Groq мёртв — реально отвечает OpenRouter: `nvidia/nemotron-3-super-120b-a12b:free` и др.
- **Прод проверен:** `/api/test_ai` → 200 «Hello» чисто; локально `_ai_chat` на русском → «Париж».
- **Ключевые грабли:** free-модели — reasoning, лечится `reasoning:{enabled:false}`; пулы :free часто 429 → перебор списка моделей из `OPENROUTER_MODEL`.

### ✅ ИИ-алгоритм: куратор выбирает вопрос из БД (2026-08-26, коммит `481b17c`)
- **`/api/quiz/ai-generate`**: куратор видит каталог всех вопросов модуля + слабые карточки ученика → выбирает лучший.
- Кнопка "ИИ (генерация)" во всех 5 модулях. Informatics получил algo-selector.
- 53 tests, ruff clean. Deployed ✓ Ready.

### ✅ Максимальная прокачка OGE-системы (2026-08-26)
- **SM-2 стандартный**: ease растёт +0.1 при правильном, −0.2 при ошибке (пол 1.3, потолок 3.0).
- **`/api/study/stats`**: per-module readiness, streak, today summary, forecast 14 дней.
- **`/api/study/due-cards`**: список карточек на повторение.
- **`/api/quiz/generate` + `/api/quiz/check`**: серверный квиз-движок для всех 5 модулей.
- **Тесты**: 53 passed. В проде.
