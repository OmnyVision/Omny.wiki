<!-- Generated from OmnyDocs. Edit the source via pull request. -->
# Omny

**Omny** — система мониторинга ИТ-инфраструктуры, написанная на Go с микросервисной
архитектурой, API-first-дизайном и веб-интерфейсом на React. Совместима с агентами
Zabbix (`zabbix_agent` / `zabbix_agent2`) без переустановки — существующие агенты
просто перенаправляются на Omny.

---

## Что умеет Omny

- **Сбор метрик** — агенты (пассивный/активный режим), simple checks (TCP-порт), trapper (`zabbix_sender`).
- **Хранение** — PostgreSQL (конфигурация) + TimescaleDB (история/тренды, гипертаблицы).
- **Журналы ВМ** — OmnyLogs хранит записи в отдельной PostgreSQL. В карточке хоста доступны фильтр по источнику и постраничное чтение. [Настройка OmnyLogs](https://github.com/OmnyVision/Omny/wiki/settings-11-OmnyLogs)
- **Триггеры и проблемы** — выражения, жизненный цикл OK → PROBLEM → OK, подтверждение.
- **Алертинг** — действия, медиа-типы (webhook/SMTP/script), уведомления с повторами,
  maintenance-подавление и suppression-правила.
- **Обнаружение** — сетевое сканирование (TCP), авторегистрация агентов (`host_metadata`).
- **Шаблоны** — переиспользуемые наборы, привязка к хостам.
- **Миграция с Zabbix** — импорт шаблонов (XML), конфигурации и истории.
- **Безопасность** — JWT + RBAC (admin/user/guest), аудит изменений.
- **Веб-интерфейс** — тёмный UI: объекты, графики, проблемы.

---

## Какие объекты можно мониторить

Текущая реализация мониторит **хосты** (серверы, ВМ, контейнеры) через агентов
(`omny-agent` или существующие `zabbix_agent`/`zabbix_agent2`).

Доступные метрики (через агент):

| Группа | Метрики |
|--------|---------|
| CPU | загрузка (%), количество ядер |
| Память | всего / доступно / занято / использование (%) |
| Диск | размер / свободно / занято / свободно (%) |
| Система | uptime, hostname, ОС, версия агента, ping |
| Процессы | количество процессов по имени (`proc.num`) |

Также сервер выполняет **simple checks** (проверка TCP-порта) и собирает **internal**
метрики самого Omny.

Поддерживаемые типы элементов описаны в [руководстве по мониторингу](https://github.com/OmnyVision/Omny/wiki/monitoring).

---

## Нагрузочные характеристики

Ориентировочные требования (без формального нагрузочного тестирования; зависят от
количества элементов, интервалов опроса и объёма истории).

| Сервис | Ресурсы | Примечание |
|--------|---------|-----------|
| `omny-server` | ~100–200 МБ RAM, 1 vCPU | для воркеров требуется постоянный журнал опроса |
| `omny-agent` | < 20 МБ RAM, пренебрежимо CPU | один бинарник на хост |
| `omny-proxy` | ~50 МБ RAM | буфер на диске, at-least-once |
| `omny-gateway` | ~50 МБ RAM | JMX + SNMP traps |
| `omny-webservice` | ~50 МБ RAM | PDF-генерация |
| `PostgreSQL + TimescaleDB` | основной потребитель; зависит от объёма | пакетная запись, гипертаблицы |
| `omny-frontend` | статика (nginx) | минимальный расход |

**Рабочая конфигурация (проверено на практике):** 1 vCPU / 2 ГБ RAM на каждой ВМ,
сервер + полный стек в Docker на одной ВМ, агенты — на остальных.

Ограничения текущей реализации, влияющие на нагрузку: опрос выполняется периодическим
циклом (тик), запись истории — пакетная (по таймеру/порогу), тренды — почасовая
агрегация. Для высоконагруженных сценариев (десятки тысяч элементов) рекомендуется
отдельный БД-хост. При добавлении реплик учитывайте [требования к воркерам и журналу опроса](https://github.com/OmnyVision/Omny/blob/main/OmnyServer/README.md).

---

## Архитектура (микросервисы)

| Сервис | Назначение |
|--------|-----------|
| **OmnyServer** | Ядро: сбор, хранение, триггеры, API, RBAC |
| **OmnyAgent** | Нативный агент (совместим с `zabbix_agent2`) |
| **OmnyLogs** | Приём, хранение и чтение журналов ВМ |
| **OmnyProxy** | Распределённый сбор в удалённых сетях, буферизация |
| **OmnyGateway** | Шлюзы JMX и SNMP traps |
| **OmnyWebservice** | PDF-отчёты, webhook-интеграции |
| **OmnyMigrate** | CLI миграции с Zabbix |
| **OmnyFrontend** | Веб-интерфейс (React) |
| **OmnyPkg** | Общие Go-пакеты (протокол, конфигурация) |
| **OmnyProto** | gRPC-контракты |
| **OmnyDeploy** | docker-compose + Helm |

---

## Технологический стек

| Слой | Технология |
|------|-----------|
| Язык | **Go** (server, agent, proxy, gateway, webservice, migrate) |
| БД конфигурации | **PostgreSQL** (JSONB, транзакции) |
| БД метрик | **TimescaleDB** (гипертаблицы, сжатие, retention) |
| Шина событий | **NATS JetStream** (at-least-once) |
| Внутренний API | **gRPC** (server ↔ proxy ↔ gateway) |
| Внешний API | **REST/JSON** (`/api/v1`), JWT Bearer |
| Реальное время | **WebSocket** |
| Фронтенд | **React + TypeScript + Vite + Tailwind CSS** |
| Агент | **Go**, плагинная архитектура |
| Миграции БД | встроенные (goose-совместимые) |
| Деплой | **Docker + docker-compose + Helm** |
| Аутентификация | **JWT** + RBAC (admin/user/guest) |

---

## Компоненты Omny

| Каталог | Описание |
|-------------|----------|
| [OmnyServer](https://github.com/OmnyVision/Omny/tree/main/OmnyServer) | Ядро системы |
| [OmnyAgent](https://github.com/OmnyVision/Omny/tree/main/OmnyAgent) | Нативный агент |
| [OmnyProxy](https://github.com/OmnyVision/Omny/tree/main/OmnyProxy) | Распределённый сбор |
| [OmnyLogs](https://github.com/OmnyVision/Omny/tree/main/OmnyLogs) | Хранение журналов |
| [OmnyGateway](https://github.com/OmnyVision/Omny/tree/main/OmnyGateway) | JMX + SNMP traps |
| [OmnyWebservice](https://github.com/OmnyVision/Omny/tree/main/OmnyWebservice) | Отчёты, интеграции |
| [OmnyMigrate](https://github.com/OmnyVision/Omny/tree/main/OmnyMigrate) | Миграция с Zabbix |
| [OmnyFrontend](https://github.com/OmnyVision/Omny/tree/main/OmnyFrontend) | Веб-интерфейс |
| [OmnyPkg](https://github.com/OmnyVision/Omny/tree/main/OmnyPkg) | Общие Go-пакеты |
| [OmnyProto](https://github.com/OmnyVision/Omny/tree/main/OmnyProto) | gRPC-контракты |
| [OmnyDeploy](https://github.com/OmnyVision/Omny/tree/main/OmnyDeploy) | Развёртывание |
| [OmnyDocs](https://github.com/OmnyVision/Omny/tree/main/OmnyDocs) | Документация |

---

## Документация

### Общая

- [Текущая архитектура](https://github.com/OmnyVision/Omny/wiki/Architecture) — компоненты и потоки данных.
- [Дорожная карта](https://github.com/OmnyVision/Omny/wiki/roadmap) — этапы развития и сценарии проверки.
- [Публикация документации в Wiki](https://github.com/OmnyVision/Omny/wiki/publication) — добавление страниц и локальная проверка.
- [Целевая архитектура](https://github.com/OmnyVision/Omny/wiki/target-architecture) — распределённый сбор, хранение и анализ инцидентов.
- [docs_server](https://github.com/OmnyVision/Omny/wiki/server) — ядро: планировщик, предобработка, триггеры, алертинг.
- [docs_agent](https://github.com/OmnyVision/Omny/wiki/agent) — нативный агент, плагины, конфигурация.
- [docs_agent_protocol](https://github.com/OmnyVision/Omny/wiki/agent-protocol) — протокол агентов Zabbix (ключ к совместимости).
- [docs_proxy](https://github.com/OmnyVision/Omny/wiki/proxy) — прокси, буферизация.
- [docs_monitoring](https://github.com/OmnyVision/Omny/wiki/monitoring) — объекты мониторинга, типы элементов.
- [docs_triggers_events](https://github.com/OmnyVision/Omny/wiki/triggers-events) — триггеры, проблемы, уведомления.
- [docs_discovery](https://github.com/OmnyVision/Omny/wiki/discovery) — сетевое обнаружение, авторегистрация, LLD.
- [docs_database](https://github.com/OmnyVision/Omny/wiki/database) — схема БД, TimescaleDB.
- [docs_api](https://github.com/OmnyVision/Omny/wiki/api) — REST/gRPC API, аутентификация, RBAC.
- [docs_migration](https://github.com/OmnyVision/Omny/wiki/migration) — миграция с Zabbix.
- [docs_frontend](https://github.com/OmnyVision/Omny/wiki/frontend) — веб-интерфейс.

### Код по сервисам (doc-as-code)

- [Индекс](https://github.com/OmnyVision/Omny/wiki/doc-as-code-00-index)
- [OmnyServer](https://github.com/OmnyVision/Omny/wiki/doc-as-code-01-OmnyServer)
- [OmnyAgent](https://github.com/OmnyVision/Omny/wiki/doc-as-code-02-OmnyAgent)
- [OmnyProxy](https://github.com/OmnyVision/Omny/wiki/doc-as-code-03-OmnyProxy)
- [OmnyGateway](https://github.com/OmnyVision/Omny/wiki/doc-as-code-04-OmnyGateway)
- [OmnyWebservice](https://github.com/OmnyVision/Omny/wiki/doc-as-code-05-OmnyWebservice)
- [OmnyMigrate](https://github.com/OmnyVision/Omny/wiki/doc-as-code-06-OmnyMigrate)
- [OmnyFrontend](https://github.com/OmnyVision/Omny/wiki/doc-as-code-07-OmnyFrontend)
- [OmnyPkg](https://github.com/OmnyVision/Omny/wiki/doc-as-code-08-OmnyPkg)
- [OmnyProto](https://github.com/OmnyVision/Omny/wiki/doc-as-code-09-OmnyProto)
- [OmnyDeploy](https://github.com/OmnyVision/Omny/wiki/doc-as-code-10-OmnyDeploy)

### Настройка и развёртывание

- [Обзор](https://github.com/OmnyVision/Omny/wiki/settings-00-overview)
- [OmnyDeploy](https://github.com/OmnyVision/Omny/wiki/settings-01-OmnyDeploy)
- [OmnyServer](https://github.com/OmnyVision/Omny/wiki/settings-02-OmnyServer)
- [OmnyAgent](https://github.com/OmnyVision/Omny/wiki/settings-03-OmnyAgent)
- [OmnyProxy](https://github.com/OmnyVision/Omny/wiki/settings-04-OmnyProxy)
- [OmnyGateway](https://github.com/OmnyVision/Omny/wiki/settings-05-OmnyGateway)
- [OmnyWebservice](https://github.com/OmnyVision/Omny/wiki/settings-06-OmnyWebservice)
- [OmnyMigrate](https://github.com/OmnyVision/Omny/wiki/settings-07-OmnyMigrate)
- [OmnyFrontend](https://github.com/OmnyVision/Omny/wiki/settings-08-OmnyFrontend)
- [Развёртывание на ВМ](https://github.com/OmnyVision/Omny/wiki/settings-09-OmnyDeploy-VM)
- [Алертинг и шаблоны](https://github.com/OmnyVision/Omny/wiki/settings-10-Alerting-Templates)
- [OmnyLogs](https://github.com/OmnyVision/Omny/wiki/settings-11-OmnyLogs)

---

## Быстрый старт

Выберите [локальный запуск](https://github.com/OmnyVision/Omny/blob/main/README.md#локальный-запуск) или [установку на стенде](https://github.com/OmnyVision/Omny/blob/main/OmnyDeploy/README.md#запуск-на-стенде). Перед запуском задайте собственные `POSTGRES_PASSWORD` и `JWT_SECRET`. Затем [создайте администратора](https://github.com/OmnyVision/Omny/blob/main/OmnyDeploy/README.md#первый-запуск).

Для установки на нескольких машинах см. [развёртывание на ВМ](https://github.com/OmnyVision/Omny/wiki/settings-09-OmnyDeploy-VM).
