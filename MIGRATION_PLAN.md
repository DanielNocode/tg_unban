# План миграции TG-инфраструктуры ProTehnik

**Дата:** 08.04.2026
**Команда:** 2 разработчика
**Срок:** 5-6 рабочих дней до cutover + 48ч стабилизация

---

## Роли

| | Dev 1 — "Core" (Ядро) | Dev 2 — "Ops" (Интеграция) |
|---|---|---|
| **Фокус** | Оркестратор, воркеры, БД, Bridge API, ротация | Экстренный фикс, сессии, Salebot, админка, алерты, деплой |
| **Стек** | FastAPI, SQLAlchemy, asyncio, Telethon | Flask→FastAPI, Telethon, React, Docker |
| **Работает в** | `tg_orchestrator/` (новый сервис) | Корневые скрипты + Salebot + фронт админки |

---

## Почему летят баны — корневые причины

1. **`InviteToChannelRequest`** — главный spam-сигнал. PeerFloodError идёт именно отсюда
2. **2 IP на 11 аккаунтов** — Telegram видит ферму
3. **Dual-session** — одна сессия открыта несколькими процессами → AuthKeyDuplicatedError
4. **Парсер на боевых аккаунтах** — бан парсера = бан боевого
5. **Нет лимитов** — burst-создание чатов пачками

---

## ФАЗА 0 — Экстренные меры (День 1, первая половина)

> Цель: немедленно снизить риск новых банов до готовности новой архитектуры.

### Dev 2 (Ops) — делает прямо сейчас:

**Задача 0.1 — Убрать InviteToChannelRequest для клиентов**

Файлы:
- `create_chat_group1_webhook.py` — строки 250-273 (инвайт юзеров)
- `create_chat_group2_webhook.py` — строки 249-272 (то же самое)

Что сделать:
- Удалить цикл InviteToChannelRequest для клиентских юзернеймов
- Оставить только ExportChatInviteRequest (строка 159/158) — генерация ссылки
- Ссылку возвращать в Salebot как обычно (уже работает через `_send_to_salebot`)
- Salebot/TG Business бот отправляет ссылку клиенту в личку

Что НЕ трогать:
- InviteToChannelRequest для добавления **главного аккаунта** (строки 297/296) — внутренний инвайт, переделаем в оркестраторе
- `dashboard_server.py:865` — transfer owner flow, отдельная история

```python
# БЫЛО (create_chat_group1_webhook.py:250-273):
for inp_user in ok_users:
    await client(InviteToChannelRequest(channel=channel_peer, users=[inp_user]))
    await asyncio.sleep(5)

# СТАЛО:
# Клиенты получают invite_link через Salebot/TG Business
# Инвайт удалён — только ссылка
invite_link = await export_invite(client, channel_peer)
```

**Задача 0.2 — Временный rate limit на текущие скрипты**

В `create_chat_group1_webhook.py` и `create_chat_group2_webhook.py`:
- Добавить глобальный счётчик чатов за день (per account)
- Лимит: 15 чатов/день на аккаунт (консервативно до миграции)
- Минимальный интервал: 20 минут между созданиями на одном аккаунте
- Если лимит — возвращать `{"status": "error", "reason": "daily_limit_reached"}`

**Задача 0.3 — Вынести парсер на отдельный аккаунт**

- Определить какой аккаунт используется для парсинга
- Выделить отдельный аккаунт (не из боевых) под парсер
- Убедиться что парсер-сессия не пересекается с боевыми

### Dev 1 (Core) — параллельно начинает Фазу 1

Пока Dev 2 фиксит продакшн, Dev 1 начинает проектировать ядро оркестратора.

**Чекпоинт Фазы 0:**
- [ ] InviteToChannelRequest для клиентов убран из обоих create_chat скриптов
- [ ] Временный rate limit работает
- [ ] Парсер изолирован
- [ ] Проверено в логах: PeerFloodError больше не появляется на create-flow

---

## ФАЗА 1 — Схема данных + каркас оркестратора (День 1-2)

> Цель: единый источник истины по аккаунтам, лидам, заданиям.

### Dev 1 (Core):

**Задача 1.1 — Создать сервис `tg_orchestrator`**

Структура:
```
tg_orchestrator/
├── app/
│   ├── __init__.py
│   ├── main.py                 # FastAPI entry point
│   ├── config.py               # Settings из env
│   ├── db.py                   # Async engine + session factory
│   ├── models/
│   │   ├── __init__.py
│   │   ├── account.py          # TelegramAccount
│   │   ├── lead_binding.py     # LeadBinding
│   │   ├── job.py              # OutboundJob
│   │   └── event.py            # AccountEvent
│   ├── api/
│   │   ├── __init__.py
│   │   ├── bridge.py           # /bridge/* endpoints
│   │   └── admin.py            # /admin/* endpoints
│   ├── services/
│   │   ├── __init__.py
│   │   ├── account_picker.py   # Ротация и выбор аккаунта
│   │   ├── job_runner.py       # Выполнение заданий
│   │   ├── health_checker.py   # Мониторинг аккаунтов
│   │   └── alert_service.py    # Алерты в TG-группу
│   └── worker/
│       ├── __init__.py
│       ├── manager.py          # WorkerManager
│       └── account_worker.py   # AccountWorker (один на аккаунт)
├── alembic/
│   ├── env.py
│   └── versions/
├── alembic.ini
├── requirements.txt
├── Dockerfile
└── .env.example
```

**Задача 1.2 — Миграции БД (Alembic)**

Подключиться к существующему Postgres (analytics_service, порт 5433).

```sql
-- telegram_accounts
CREATE TABLE telegram_accounts (
    id              SERIAL PRIMARY KEY,
    account_key     VARCHAR(50) UNIQUE NOT NULL,     -- "akk1", "akk2"...
    phone           VARCHAR(20) NOT NULL,
    username        VARCHAR(100),
    display_name    VARCHAR(100),
    api_id          INTEGER NOT NULL,
    api_hash        VARCHAR(64) NOT NULL,
    session_path    VARCHAR(500) NOT NULL,
    proxy_url       VARCHAR(500),                    -- socks5://user:pass@ip:port
    business_bot_key VARCHAR(200),

    status          VARCHAR(30) DEFAULT 'offline',   -- warmup|active|floodwait|restricted|frozen|offline|quarantine
    warmup_until    TIMESTAMP,
    flood_wait_until TIMESTAMP,
    restricted_until TIMESTAMP,
    frozen_at       TIMESTAMP,
    quarantine_until TIMESTAMP,
    quarantine_reason TEXT,

    daily_limit     INTEGER DEFAULT 20,
    min_interval_sec INTEGER DEFAULT 1500,           -- 25 минут
    chats_created_today INTEGER DEFAULT 0,
    chats_reset_date DATE,
    last_chat_created_at TIMESTAMP,

    last_error      TEXT,
    last_health_check TIMESTAMP,
    created_at      TIMESTAMP DEFAULT NOW(),
    updated_at      TIMESTAMP DEFAULT NOW()
);

-- lead_bindings (один лид = один аккаунт = один чат)
CREATE TABLE lead_bindings (
    id              SERIAL PRIMARY KEY,
    lead_key        VARCHAR(200) UNIQUE NOT NULL,    -- client_id из GetCourse
    salebot_client_id VARCHAR(200),
    client_tg_id    BIGINT,
    client_username VARCHAR(100),

    owner_account_id INTEGER REFERENCES telegram_accounts(id),
    chat_id         BIGINT,
    invite_link     VARCHAR(500),

    state           VARCHAR(30) DEFAULT 'pending',   -- pending|chat_created|active|closed
    created_at      TIMESTAMP DEFAULT NOW(),
    updated_at      TIMESTAMP DEFAULT NOW()
);

-- outbound_jobs (очередь заданий)
CREATE TABLE outbound_jobs (
    id              SERIAL PRIMARY KEY,
    job_type        VARCHAR(50) NOT NULL,            -- create_chat|send_message|send_media
    lead_binding_id INTEGER REFERENCES lead_bindings(id),
    account_id      INTEGER REFERENCES telegram_accounts(id),

    payload         JSONB NOT NULL,
    callback_url    VARCHAR(500),
    callback_payload JSONB,

    status          VARCHAR(30) DEFAULT 'pending',   -- pending|locked|running|completed|failed|dead
    locked_at       TIMESTAMP,
    started_at      TIMESTAMP,
    completed_at    TIMESTAMP,
    attempts        INTEGER DEFAULT 0,
    max_attempts    INTEGER DEFAULT 3,
    last_error      TEXT,
    result          JSONB,

    created_at      TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_jobs_status_account ON outbound_jobs(status, account_id);
CREATE INDEX idx_jobs_lead_binding ON outbound_jobs(lead_binding_id);

-- account_events (журнал событий)
CREATE TABLE account_events (
    id              SERIAL PRIMARY KEY,
    account_id      INTEGER REFERENCES telegram_accounts(id),
    event_type      VARCHAR(50) NOT NULL,            -- floodwait|restricted|frozen|error|chat_created|quarantine_enter|quarantine_exit
    severity        VARCHAR(20) DEFAULT 'info',      -- info|warning|critical
    payload         JSONB,
    created_at      TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_events_account_created ON account_events(account_id, created_at DESC);
```

**Задача 1.3 — ORM-модели (SQLAlchemy 2.0 async)**

Создать модели в `app/models/` по схеме выше. Паттерн — как в analytics_service.

### Dev 2 (Ops) — после Фазы 0:

**Задача 1.4 — Реестр аккаунтов**

Собрать полную таблицу:
- 5 текущих (живых) + 13 новых (после закупки)
- Для каждого: phone, username, api_id, api_hash, session_path, proxy_url, status
- Формат: JSON, чтобы Dev 1 мог seed-нуть в БД

**Задача 1.5 — Скрипт авторизации через прокси**

Новый `authorize_account.py` (замена `create_sessions.py`):
- Принимает: phone, api_id, api_hash, proxy_url, session_name
- Авторизует через SOCKS5 прокси (вместо local_addr)
- Сохраняет .session файл
- Пауза 30-60 сек между аккаунтами
- Проверяет что сессия рабочая после авторизации

```python
# Ключевое изменение: proxy вместо local_addr
client = TelegramClient(
    session_name, api_id, api_hash,
    proxy=(socks.SOCKS5, proxy_host, proxy_port, True, proxy_user, proxy_pass)
)
```

**Задача 1.6 — Обновить check_all_sessions.py**

- Читает реестр аккаунтов из JSON (потом из БД)
- Проверяет каждую сессию через свой прокси
- Выводит: active / restricted / frozen / connection_error

**Чекпоинт Фазы 1:**
- [ ] Миграции применены, таблицы созданы
- [ ] ORM-модели работают
- [ ] FastAPI стартует с /health
- [ ] Реестр аккаунтов собран (хотя бы 5 текущих)
- [ ] authorize_account.py работает через прокси

---

## ФАЗА 2 — Worker Manager + Account Picker (День 2-3)

> Цель: 1 сессия = 1 процесс = 1 IP.

### Dev 1 (Core):

**Задача 2.1 — AccountWorker**

`app/worker/account_worker.py` — один воркер на один аккаунт:

```python
class AccountWorker:
    """
    Один воркер = один аккаунт = один процесс = один TelegramClient.
    Запускается как subprocess от WorkerManager.
    Забирает только свои задания из outbound_jobs.
    """

    async def start(self):
        # 1. Загрузить данные аккаунта из БД
        # 2. TelegramClient с proxy
        # 3. Подключиться к Telegram
        # 4. Запустить poll-цикл заданий

    async def _create_chat(self, job) -> dict:
        # 1. CreateChannelRequest(megagroup=True)
        # 2. TogglePreHistoryHiddenRequest(enabled=False)
        # 3. ExportChatInviteRequest → invite_link
        # 4. НЕТ InviteToChannelRequest для клиента
        # 5. Вернуть {chat_id, invite_link}

    async def _send_message(self, job) -> dict:
        # Проверка: чат принадлежит ЭТОМУ аккаунту
        # Отправить текст

    async def _send_media(self, job) -> dict:
        # Проверка: чат принадлежит ЭТОМУ аккаунту
        # Отправить медиа

    async def _handle_error(self, error, job):
        # FloodWaitError → flood_wait_until, вернуть job в очередь
        # UserRestrictedError → restricted_until, quarantine
        # AuthKeyError → frozen, алерт
```

**Задача 2.2 — WorkerManager**

`app/worker/manager.py`:

```python
class WorkerManager:
    """Поднимает subprocess на каждый активный аккаунт."""

    async def start(self):
        # Загрузить аккаунты со статусом active/warmup
        # Для каждого запустить subprocess
        # Мониторить health каждые 30 сек
        # Перезапускать упавшие (с backoff)

    async def health_check_loop(self):
        # Каждые 30 сек проверить subprocess жив
        # Обновить last_health_check в БД
        # 3+ падений подряд → quarantine
```

**Задача 2.3 — AccountPicker**

`app/services/account_picker.py`:

```python
class AccountPicker:
    async def get_available(self, job_type: str = "create_chat") -> Optional[TelegramAccount]:
        """
        1. status == 'active' (не warmup/frozen/quarantine)
        2. chats_created_today < daily_limit
        3. last_chat_created_at + min_interval_sec < NOW()
        4. flood_wait_until < NOW()
        5. Из оставшихся: наименьший chats_created_today
        6. При равенстве: random (jitter)
        7. Никого нет → None → 503
        """

    async def reset_daily_counters(self):
        """Cron в 00:00 MSK — обнуляет chats_created_today."""
```

### Dev 2 (Ops) — параллельно:

**Задача 2.4 — Закупка и настройка инфраструктуры**

Операционная задача (не код):
- Купить 13 TG-аккаунтов (с историей 3+ мес)
- Докупить 16 IP у хостинга
- Настроить SOCKS5 прокси на каждом IP
- Подключить TG Business Premium
- Авторизовать сессии через authorize_account.py
- Заполнить реестр

**Задача 2.5 — Docker-конфигурация оркестратора**

Добавить в docker-compose.yml:

```yaml
  tg-orchestrator:
    build:
      context: ../tg_orchestrator
      dockerfile: Dockerfile
    container_name: tg-orchestrator
    restart: unless-stopped
    ports:
      - "8200:8200"
    environment:
      - DATABASE_URL=postgresql+asyncpg://analytics:${POSTGRES_PASSWORD}@analytics-postgres:5432/analytics
      - REDIS_URL=redis://analytics-redis:6379/1
      - ALERT_BOT_TOKEN=${ALERT_BOT_TOKEN}
      - ALERT_CHAT_ID=${ALERT_CHAT_ID}
    volumes:
      - ../sessions:/app/sessions
    depends_on:
      - analytics-postgres
      - analytics-redis
    networks:
      - analytics-net
```

**Чекпоинт Фазы 2:**
- [ ] AccountWorker создаёт чат через прокси (тест на 1 аккаунте)
- [ ] WorkerManager запускает/останавливает воркеры
- [ ] AccountPicker выбирает наименее загруженный
- [ ] Docker работает
- [ ] 2-3 новых аккаунта авторизованы

---

## ФАЗА 3 — Bridge API + идемпотентность (День 3-4)

> Цель: единый вход для Salebot, дедупликация по lead_key.

### Dev 1 (Core):

**Задача 3.1 — Bridge API endpoints**

`app/api/bridge.py`:

```
POST /bridge/create-chat
  Вход: {lead_key, client_username, client_tg_id, salebot_client_id, title, callback_url}
  Логика:
    1. Проверить lead_key в lead_bindings
       → уже есть с chat_id → вернуть существующий (идемпотентность)
       → есть но pending → вернуть "in_progress"
    2. Redis lock по lead_key
    3. AccountPicker.get_available()
       → нет доступных → 503 "no_accounts_available"
    4. Создать lead_binding (state=pending, owner_account_id)
    5. Создать outbound_job (type=create_chat)
    6. Вернуть 202 {bridge_request_id, assigned_account_key, status: "queued"}

  Callback после выполнения:
    {bridge_request_id, status, td_chat_id, invite_link, assigned_account_key,
     assigned_business_bot_key, chat_owner_username}

POST /bridge/send-message
  Вход: {lead_key или chat_id, text, callback_url}
  Логика:
    1. Найти lead_binding
    2. Определить owner_account_id
    3. Owner в карантине → ошибка + алерт (НЕ failover!)
    4. Создать outbound_job
    5. Вернуть 202

POST /bridge/send-media
  Аналогично send-message + media payload

GET  /bridge/admin/accounts         — список аккаунтов и статусы
POST /bridge/admin/accounts/{id}/quarantine/release — ручной вывод
```

**Задача 3.2 — Job Runner**

`app/services/job_runner.py`:

```python
class JobRunner:
    """Каждый AccountWorker запускает свой JobRunner."""

    async def poll_loop(self, account_id: int):
        while self.running:
            job = await self._lock_next_job(account_id)
            if job:
                await self._execute(job)
            else:
                await asyncio.sleep(2)

    async def _lock_next_job(self, account_id) -> Optional[OutboundJob]:
        # SELECT ... WHERE account_id=$1 AND status='pending'
        # ORDER BY created_at ASC LIMIT 1 FOR UPDATE SKIP LOCKED
        # → UPDATE status='locked'

    async def _execute(self, job):
        # 1. status → 'running'
        # 2. worker.process_job(job)
        # 3. Успех → status='completed', result, callback
        # 4. Ошибка → attempts+=1, attempts>=max → 'dead'
        # 5. FloodWait/Restricted/Frozen → обновить аккаунт

    async def _send_callback(self, job):
        # POST на callback_url с результатом
```

**Задача 3.3 — Дедупликация**

- Redis: `SETNX tg:lock:lead:{lead_key}` TTL 60 сек
- БД: `UNIQUE(lead_key)` в lead_bindings
- Двойная защита: Redis (быстрая) + БД (надёжная)

### Dev 2 (Ops) — параллельно:

**Задача 3.4 — Salebot интеграция**

Текущий flow:
```
Salebot → POST :5070/create_chat (группа 1)
Salebot → POST :5071/create_chat (группа 2)
Salebot → POST :5002 / :5038 / :5039 (отправка)
```

Новый flow:
```
Salebot → POST :8200/bridge/create-chat
Salebot → POST :8200/bridge/send-message
Salebot → POST :8200/bridge/send-media
```

Что нужно:
- Маппинг полей: client_id → lead_key, username → client_username
- Salebot сохраняет assigned_account_key в переменные лида
- Все последующие действия используют привязанный аккаунт

**Задача 3.5 — Legacy bridge (переходный период)**

Тонкий прокси на старых портах → преобразует → Bridge API:
```python
# legacy_bridge.py
# Принимает запросы в старом формате на портах 5070/5071/5002/5038/5039
# Преобразует в формат Bridge API
# Удаляется после полного переключения Salebot
```

**Чекпоинт Фазы 3:**
- [ ] create-chat создаёт чат через воркер
- [ ] Повторный запрос с тем же lead_key → тот же чат
- [ ] send-message маршрутизирует на owner
- [ ] Callback приходит в Salebot
- [ ] Salebot контракт согласован

---

## ФАЗА 4 — Админка + алерты + state machine (День 4-5)

> Цель: видимость состояния пула без SSH.

### Dev 2 (Ops):

**Задача 4.1 — Админка backend**

GET /bridge/admin/accounts возвращает:
```json
{
    "accounts": [{
        "account_key": "akk1",
        "status": "active",
        "chats_created_today": 12,
        "daily_limit": 20,
        "next_allowed_at": "2026-04-10T14:55:00",
        "flood_wait_until": null,
        "proxy_status": "ok",
        "worker_status": "running"
    }],
    "queue_length": 3,
    "recent_events": [...]
}
```

**Задача 4.2 — Админка frontend**

Добавить в analytics_service/frontend/:
- Таблица аккаунтов с цветовой индикацией
  - Зелёный = active, Жёлтый = floodwait/warmup, Красный = restricted/frozen
- Счётчик чатов / лимит
- Cooldown таймер
- Длина очереди
- Кнопка "Вывести из карантина"
- Журнал событий (10-20 записей)
- Авто-обновление каждые 30 сек

**Задача 4.3 — Алерт-бот**

`app/services/alert_service.py`:
- FloodWait > 1 час
- restricted / frozen
- AuthKeyDuplicatedError
- Worker down (2+ мин)
- Proxy down
- Все аккаунты на лимите (очередь встала)
- Формат: `[CRITICAL] akk3: FloodWait 3600s. Аккаунт в карантине.`
- Дедупликация алертов (не спамить)
- Использовать PROTEHNIK_ALERT_BOT_TOKEN (уже есть)

### Dev 1 (Core) — параллельно:

**Задача 4.4 — Rate limiter с jitter**

- Random jitter ±2 мин к min_interval (25 мин → 23-27 мин)
- Warmup: первые 24ч только read, без create_chat
- Автосброс daily counters в 00:00 MSK

**Задача 4.5 — State machine аккаунтов**

```
offline → active          (воркер подключился)
active → floodwait        (FloodWaitError, auto)
floodwait → active        (flood_wait_until истёк, auto)
active → restricted       (UserRestrictedError, auto)
restricted → active       (через 24ч или ручной вывод)
active → frozen           (AuthKeyError, auto, TERMINAL)
active → quarantine       (ручной или 3+ ошибок подряд)
quarantine → active       (только ручной через /admin)
* → warmup               (новый аккаунт, первые 24ч)
warmup → active           (warmup_until истёк, auto)
```

**Задача 4.6 — Тесты ядра**

- AccountPicker: выбирает наименее загруженный
- AccountPicker: не выбирает cooldown/quarantine/frozen
- Дедупликация: повторный create → тот же чат
- Job Runner: FloodWait → quarantine
- Bridge API: 503 если нет доступных аккаунтов

**Чекпоинт Фазы 4:**
- [ ] Админка показывает все аккаунты
- [ ] Алерт-бот работает
- [ ] Rate limiter с jitter
- [ ] State machine полностью реализована
- [ ] Тесты проходят

---

## ФАЗА 5 — Тестирование и Shadow (День 5)

> Цель: проверить новый контур на реальных кейсах.

### Dev 1 + Dev 2 вместе:

**Задача 5.1 — E2E тест**

1. Поднять оркестратор рядом со старыми скриптами
2. Использовать 2-3 тестовых аккаунта
3. Сценарии:
   - Создать чат → проверить invite_link
   - Повторный запрос с тем же lead_key → тот же чат
   - Отправить текст и медиа
   - Имитировать FloodWait → карантин
   - Проверить алерт в TG-группе
   - Вывести из карантина через админку
   - Owner-routing: сообщение через владельца чата

**Задача 5.2 — Smoke Salebot**

- Тестовый лид в Salebot
- Webhook на /bridge/create-chat
- Callback с invite_link
- DM клиенту через TG Business бота

**Задача 5.3 — Нагрузочный тест**

- 20+ запросов create-chat подряд
- Ротация распределяет по аккаунтам
- Лимиты не превышаются
- Очередь не теряет задания

**Чекпоинт Фазы 5:**
- [ ] E2E пройден
- [ ] Salebot работает
- [ ] Нагрузка пройдена
- [ ] Нет утечек сессий
- [ ] Алерты работают

---

## ФАЗА 6 — Cutover (День 5-6, нерабочее время)

> Цель: переключить продакшн одним окном.

### Dev 1 + Dev 2 вместе:

**Порядок:**

```
[T-30мин]  Заморозить изменения в Salebot и на сервере
[T-15мин]  Проверить что оркестратор и воркеры работают
[T-0]      supervisorctl stop create_chat_group1 create_chat_group2
           supervisorctl stop send_text send_text_2 send_media_2 send_image
           Проверить: ps aux | grep -E "(create_chat|send_text|send_media)" → пусто
[T+1мин]   Переключить Salebot webhooks на /bridge/* эндпоинты
[T+2мин]   Smoke: 2-3 тестовых лида через Salebot
[T+5мин]   Проверить: чат создан, invite_link получен, сообщение отправлено
[T+10мин]  Мониторинг: очередь, health, callbacks, алерты
[T+2ч]     Всё ок → подтвердить переключение
```

**Fallback (если сломалось):**
```
1. Остановить оркестратор
2. Вернуть Salebot webhooks на старые порты
3. supervisorctl start старые скрипты
4. Разобраться с проблемой
5. Повторить cutover
```

**48 часов наблюдения:**
- Мониторить floodwait/restricted/frozen
- Распределение чатов по аккаунтам
- Дедупликация работает
- Новые аккаунты без burst-активности

**После 48ч без инцидентов:**
- Архивировать старые .session файлы (не удалять!)
- Деактивировать legacy скрипты
- Оркестратор = единственный владелец сессий

---

## Таймлайн по дням

```
ДЕНЬ 1 (первая половина)
├── Dev 2: [ФАЗА 0] Убрать InviteToChannelRequest, rate limit, парсер
└── Dev 1: [ФАЗА 1] Каркас оркестратора, миграции БД, ORM

ДЕНЬ 1 (вторая половина) + ДЕНЬ 2
├── Dev 2: [ФАЗА 1] Реестр аккаунтов, authorize_account.py, Docker
└── Dev 1: [ФАЗА 2] AccountWorker, WorkerManager, AccountPicker

ДЕНЬ 3
├── Dev 2: [ФАЗА 2] Закупка/авторизация аккаунтов, Docker
├── Dev 2: [ФАЗА 3] Salebot интеграция, legacy bridge
└── Dev 1: [ФАЗА 3] Bridge API, Job Runner, дедупликация

ДЕНЬ 4
├── Dev 2: [ФАЗА 4] Админка (backend + frontend), алерт-бот
└── Dev 1: [ФАЗА 4] Rate limiter, state machine, тесты

ДЕНЬ 5
├── Dev 1 + Dev 2: [ФАЗА 5] E2E, smoke Salebot, нагрузка
└── Dev 1 + Dev 2: [ФАЗА 6] Cutover (нерабочее время)

ДНИ 6-7
└── Наблюдение, мониторинг, стабилизация
```

---

## Ключевые правила новой архитектуры

1. **Один session = один процесс = один IP. Навсегда.**
2. **Нет InviteToChannelRequest для клиентов** — только invite-link
3. **Один lead_key = один owner-аккаунт = один чат. Навсегда.**
4. **Нет cross-account failover** — owner в карантине = ошибка + алерт
5. **Новые аккаунты — 24ч warmup** без создания чатов
6. **FloodWait > 1ч — автокарантин + алерт**, ручной вывод
7. **Дедупликация по lead_key из GetCourse**, не по title
8. **Старые скрипты работают до cutover** — переключение одним действием

---

## Что решить до старта

1. **Кто Dev 1, кто Dev 2?**
2. **Канонический lead_key** = client_id из GetCourse? Подтвердить.
3. **Реестр аккаунтов** — кто даёт финальный список 18 акк, IP, proxy?
4. **Можно ли стартовать на меньшем пуле** (8-10 акк), если не все готовы?
5. **Salebot контракт** — какие поля обязательны, где хранить assigned_account_key?
