# Установка MemPalace (по официальным источникам)

Инструкция собрана из первоисточников — при расхождениях верить им, а не этой копии:

- Репозиторий: https://github.com/MemPalace/mempalace (MIT)
- Доки: https://mempalaceofficial.com/guide/getting-started.html и `/guide/mcp-integration.html`
- Пакет: https://pypi.org/project/mempalace/

⚠️ Не ставить с доменов-клонов (например `mempalace.tech`) — только PyPI / официальный GitHub.

Требования: Python 3.10+; `chromadb>=0.5.0` и `pyyaml>=6.0` подтянутся сами. GPU не обязателен (ядро работает на CPU). API-ключ для базового локального сценария не нужен.

## 1. Установка

Рекомендуется через uv (изолированно, `mempalace` попадает в PATH):

```bash
uv tool install mempalace
```

Либо через pip:

```bash
pip install mempalace
```

Android/Termux — только через Debian/PRoot-контейнер, см. https://mempalaceofficial.com/guide/termux.html

Из исходников (разработка):

```bash
git clone https://github.com/MemPalace/mempalace.git
cd mempalace
uv sync --extra dev      # или: pip install -e ".[dev]"
```

## 2. Инициализация palace (один раз)

```bash
mempalace init ~/projects/myapp     # путь к проекту; можно `.` изнутри проекта
```

`init` сканирует каталог, вытаскивает людей/проекты из файлов, создаёт rooms
по структуре папок и заводит `~/.mempalace/`.

## 3. Наполнение памятью

```bash
mempalace mine ~/projects/myapp                      # код и доки (режим projects)
mempalace mine ~/chats/ --mode convos                # экспорты переписок
mempalace mine ~/chats/ --mode convos --extract general   # + классификация: решения/предпочтения/…
```

## 4. Поиск

```bash
mempalace search "why did we switch to GraphQL"
```

Дальше вручную почти не нужно: ИИ ходит в память сам через MCP.

## 5. Подключение к агенту (MCP)

Помощник печатает готовую конфигурацию под твоё окружение:

```bash
mempalace mcp
```

Ручное подключение (примеры из доков):

```bash
claude mcp add mempalace -- python -m mempalace.mcp_server
codex mcp add mempalace -- python -m mempalace.mcp_server
```

Свой путь к palace: `--palace /path/to/palace`.

Для Hermes (`~/.hermes/config.yaml`) локальный вариант выглядит так:

```yaml
mcp_servers:
  mempalace:
    command: python
    args: ["-m", "mempalace.mcp_server"]
    timeout: 180
```


## 6. Проверка

Агент вызывает `mempalace_status` — должен вернуть обзор palace. Дальше спроси
«что мы решили по <теме>?» — агент должен сходить в palace, а не сочинять.

## Обновление

```bash
uv tool upgrade mempalace      # или: pip install -U mempalace
```

Клиентские обновления делает клиентская сторона; сервер palace обновляет владелец.
Периодически спрашивать `mempalace_status` → блок updates; серверную часть не
обновлять без подтверждения владельца сервера palace.
