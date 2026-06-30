# py-devops agent

Один AI-агент, совмещающий роли **Python-разработчика** и **DevOps/SRE-инженера**,
работающий в двух рантаймах — **Claude Code** и **Codex CLI** — из одного источника правды.

## Архитектура

| Сущность | Claude Code | Codex CLI |
|----------|-------------|-----------|
| Агент (персона + тулы) | `.claude/agents/py-devops.md` | `.codex/agents/py-devops.toml` |
| Скилы (способности) | `.claude/skills/` → симлинк | `.agents/skills/` (нативно) |
| Общий контекст | `AGENTS.md` + `CLAUDE.md` | `AGENTS.md` |

Скилы — это [открытый стандарт Agent Skills](https://developers.openai.com/codex/skills):
один и тот же `SKILL.md` работает в обоих инструментах. Реальный источник —
`.agents/skills/`; Claude Code видит его через симлинк `.claude/skills`.
Правишь скил один раз — меняется везде.

> 🪟 **Windows.** Симлинк `.claude/skills` хранится в git как симлинк (mode `120000`)
> и корректно работает на Linux/macOS. При `git clone` на Windows без поддержки
> симлинков он развернётся в текстовый файл-заглушку, и Claude Code не найдёт скилы.
> Включи поддержку один раз: Developer Mode (или запуск от админа) + `git config --global core.symlinks true`,
> затем заново клонируй репозиторий. Реальные файлы скилов лежат в `.agents/skills/`
> и от платформы не зависят — на Windows можно работать с агентом через Codex
> (он читает `.agents/skills/` напрямую) или пересоздать симлинк вручную:
> `mklink /D .claude\skills ..\.agents\skills`.

## Скилы

| Скил | Назначение |
|------|------------|
| `python-developer`      | Python-код: фичи, рефакторинг, ревью, типизация, тесты |
| `devops-engineer`       | Docker, CI/CD, Terraform/Ansible, релизы, секреты |
| `kubernetes-specialist` | Манифесты, Helm, RBAC, NetworkPolicy, отладка подов, GitOps |
| `monitoring-expert`     | Prometheus/Grafana, логи, трейсинг, нагрузочное тестирование |
| `security-reviewer`     | Аудит уязвимостей, SAST, секреты, отчёты |
| `sre-engineer`          | SLI/SLO, error budgets, инциденты, capacity planning |

## Структура

```
agents/
├── AGENTS.md                       # общий контекст (оба рантайма)
├── CLAUDE.md                       # тонкий пойнтер → AGENTS.md
├── README.md
├── pyproject.toml
├── .agents/skills/                 # ★ единый источник скилов
├── .claude/
│   ├── agents/py-devops.md
│   └── skills → ../.agents/skills  # симлинк
└── .codex/
    └── agents/py-devops.toml
```

## Установка

Агент состоит из трёх частей: **персона агента** (`.md`/`.toml`), **скилы**
(`.agents/skills/`) и **общий контекст** (`AGENTS.md`). Скилы — единый источник правды,
поэтому при копировании важно сохранять симлинк `.claude/skills`, а не разворачивать его в копию.

> ⚠️ `cp -r` по умолчанию разыменовывает симлинки. Используй `cp -a` (или `cp -rL`
> только если осознанно хочешь две независимые копии). `git`, `rsync -a` и `tar`
> симлинки сохраняют.

### В проект

Скопировать структуру агента в корень целевого проекта:

```bash
TARGET=/path/to/your-project

# скилы (реальные файлы) + персоны агента, симлинк сохраняется через cp -a
cp -a .agents          "$TARGET"/
cp -a .claude          "$TARGET"/   # .claude/skills останется симлинком → ../.agents/skills
cp -a .codex           "$TARGET"/
cp -a AGENTS.md CLAUDE.md "$TARGET"/

# проверка, что симлинк не «расплылся» в копию
ls -la "$TARGET"/.claude/skills      # ожидаем: skills -> ../.agents/skills
```

Только Claude Code (без Codex) — достаточно `.agents/`, `.claude/`, `AGENTS.md`, `CLAUDE.md`.
Только Codex — достаточно `.agents/`, `.codex/`, `AGENTS.md`.

Альтернатива — подключить репозиторий как git submodule/subtree, чтобы тянуть обновления:

```bash
git submodule add <repo-url> .agents-src
ln -s ../.agents-src/.agents/skills .claude/skills
ln -s ../.agents-src/.claude/agents/py-devops.md .claude/agents/py-devops.md
```

### Глобально (в `~`)

Глобальная установка делает агента доступным во **всех** проектах пользователя.
Чтобы не плодить копии, держим этот репозиторий в одном месте и симлинкуем из домашних
конфигов на него (единый источник правды сохраняется):

```bash
SRC="$(pwd)"            # корень этого репозитория

# --- Claude Code (~/.claude) ---
mkdir -p ~/.claude/agents
ln -sfn "$SRC/.claude/agents/py-devops.md" ~/.claude/agents/py-devops.md
ln -sfn "$SRC/.agents/skills"              ~/.claude/skills

# --- Codex CLI (~/.codex) ---
mkdir -p ~/.codex/agents
ln -sfn "$SRC/.codex/agents/py-devops.toml" ~/.codex/agents/py-devops.toml
ln -sfn "$SRC/.agents/skills"               ~/.codex/skills
```

> Глобальный путь скилов Codex (`~/.codex/skills`) уточни под свою версию CLI
> в [документации Codex](https://developers.openai.com/codex/skills) — он мог
> измениться между релизами.

Обновление — `git pull` в `$SRC`; симлинки сразу видят новую версию.

Если нужны **самостоятельные копии** (без привязки к репозиторию), замени `ln -sfn` на
`cp -a` соответствующих путей. Тогда обновлять придётся вручную.

> Глобальный `AGENTS.md`/`CLAUDE.md` не ставим в `~` — общий контекст живёт рядом с кодом
> конкретного проекта. Глобально переносим только персону агента и скилы.

## Запуск

**Claude Code** — вызови субагента `py-devops`
(он подхватит скилы через `.claude/skills` — проектные или `~/.claude/skills`).

**Codex CLI** — `codex` автоматически читает `.codex/agents/` и `.agents/skills/`
(проектные либо глобальные из `~/.codex`).

## Разработка

```bash
uv sync            # установка зависимостей
ruff check .       # линт
mypy .             # проверка типов
pytest             # тесты
```

> Команды — плейсхолдеры; синхронизируй с секцией «Команды» в `AGENTS.md` под свой стек.
