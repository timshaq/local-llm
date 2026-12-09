# Local LLM Team

Локальная автономная команда разработки на сервере Mercury.

**Стек:** Docker Compose, Hermes Agent v0.23.6, Ollama 0.40.21, GLM-4.7-Flash Q4_K_M.

**Сервер:** Ubuntu Server 26.04, Intel Core i3 12-го поколения, RTX 3050 8 GB, 32 GB RAM, NVMe 500 GB.

**Dashboard:** `http://mercury:9119` (или IP сервера). Авторизация из `.env`.

## Управление системой

Все команды выполняются из `~/local-llm`:

```bash
cd ~/local-llm
docker compose up -d              # Запустить / применить изменения compose.yaml
docker compose stop               # Остановить всё
docker compose restart hermes      # Перезапустить Hermes
docker compose restart ollama      # Перезапустить Ollama
docker compose ps                 # Статус контейнеров
docker compose logs -f hermes      # Логи Hermes
docker compose logs -f ollama      # Логи Ollama
```

Контейнеры настроены на автоматический запуск после перезагрузки сервера.

## Hermes

```bash
docker compose exec hermes hermes profile list           # Профили агентов
docker compose exec hermes hermes -p developer          # Ручной чат с агентом
docker compose exec hermes hermes doctor                # Диагностика
docker compose exec hermes hermes kanban list           # Список задач
docker compose exec hermes hermes kanban show TASK_ID   # История задачи
docker compose exec hermes hermes kanban archive TASK_ID # Архивировать задачу
docker compose exec hermes hermes kanban unblock TASK_ID # Разблокировать задачу
docker compose exec hermes hermes kanban boards list    # Список досок
```

Для немедленной остановки всех агентов: `docker compose stop hermes`. При последующем запуске незавершённые задачи могут быть автоматически повторены.

### Работа с командой

В Dashboard создай карточку, назначь `teamlead`, выбери Workspace type `Directory`, укажи `/opt/data/workspace/PROJECT` и переведи в `Ready`. Директорию проекта предварительно создай на хосте в `workspace/`.

- **teamlead** — планирует работу и создаёт задачи.
- **developer** — реализует код, запускает тесты, передаёт задачу QA.
- **qa** — проверяет результат, возвращает дефекты или завершает задачу.

Новая команда: создай отдельные профили, их SOUL.md и доску Kanban. Provider: Custom, URL: `http://ollama:11434/v1`, модель: `glm-4.7-flash:q4_K_M`, контекст: `65536`. Дополнительные профили не должны запускать собственный диспетчер (`kanban.dispatch_in_gateway: false`). Лимит одной задачи на доску и одного параллельного запроса Ollama не гарантирует отсутствия пересечения рабочих процессов между досками.

## Ollama и мониторинг

```bash
docker compose exec ollama ollama list                           # Модели на диске
docker compose exec ollama ollama ps                             # Модели в памяти
docker compose exec ollama ollama pull glm-4.7-flash:q4_K_M        # Скачать модель
docker compose exec ollama ollama run glm-4.7-flash:q4_K_M         # Ручной чат
docker compose exec ollama ollama stop glm-4.7-flash:q4_K_M        # Выгрузить модель
nvidia-smi                                                        # GPU / VRAM
free -h                                                           # RAM / swap
df -h                                                             # Диск
docker stats                                                      # Ресурсы контейнеров
```

## Git

В репозитории храним `compose.yaml`, `README.md`, `.gitignore`, `.env.example` и при необходимости проверенные копии SOUL.md в `agents/`. Модели, базы Hermes, секреты и рабочие проекты остаются локально. Для проектов можно создавать отдельные репозитории.

```bash
# Первый push в пустой удалённый репозиторий
git init -b main
git add README.md .gitignore compose.yaml .env.example
git status --short
git diff --cached --stat
git commit -m "Initial local LLM stack"
git remote add origin <URL_РЕПОЗИТОРИЯ>
git push -u origin main
```

Перед `git add` создай `.env.example` без настоящих паролей (переменные `HERMES_VERSION`, `HERMES_USERNAME`, `HERMES_PASSWORD`). Проверь staged-файлы перед коммитом. `.gitignore` не исключает уже отслеживаемые файлы. Резервное копирование runtime-данных не настроено.
