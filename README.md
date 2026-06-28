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

## Запуск

**Claude Code** — из корня репозитория вызови субагента `py-devops`
(он подхватит скилы через `.claude/skills`).

**Codex CLI** — `codex` из корня репозитория автоматически читает
`.codex/agents/` и `.agents/skills/`.

## Разработка

```bash
uv sync            # установка зависимостей
ruff check .       # линт
mypy .             # проверка типов
pytest             # тесты
```

> Команды — плейсхолдеры; синхронизируй с секцией «Команды» в `AGENTS.md` под свой стек.
