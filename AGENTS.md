# AGENTS.md

Общий контекст для AI-агентов. Читается **обоими** рантаймами: Claude Code и Codex CLI.
Держи этот файл компактным (< 100 строк) — это «правила игры», а не документация.

## Назначение

Один агент `py-devops`, совмещающий роли Python-разработчика и DevOps/SRE-инженера:
пишет production-grade Python, контейнеризует, разворачивает в Kubernetes, настраивает
CI/CD, мониторинг и проверяет безопасность.

## Скилы (единый источник: `.agents/skills/`)

Это открытый стандарт Agent Skills — одни и те же `SKILL.md` работают в Claude Code
(через симлинк `.claude/skills`) и в Codex (нативно читает `.agents/skills`).

| Скил | Когда применять |
|------|-----------------|
| `python-developer`      | Любой Python-код: фичи, рефакторинг, ревью, типизация, тесты |
| `devops-engineer`       | Docker, CI/CD (GitHub Actions/GitLab), Terraform/Ansible, релизы |
| `kubernetes-specialist` | Манифесты, Helm, RBAC, NetworkPolicy, отладка подов, GitOps |
| `monitoring-expert`     | Prometheus/Grafana, логи, трейсинг, нагрузочное тестирование |
| `security-reviewer`     | Аудит уязвимостей, SAST, секреты, отчёты по безопасности |
| `sre-engineer`          | SLI/SLO, error budgets, инциденты, capacity planning |

## Рабочие принципы

1. Сначала корректный типизированный Python-код — затем его деплой и наблюдаемость.
2. Перед мерджем инфраструктурных изменений — прогон `security-reviewer`.
3. Любой новый сервис сопровождается мониторингом (`monitoring-expert`) и SLO (`sre-engineer`).
4. Секреты — никогда в код/манифесты; только через секрет-менеджмент (см. `devops-engineer`).

## Команды

> Заполни под свой стек, например:
> - Установка: `uv sync` / `pip install -e .`
> - Линт/типы: `ruff check . && mypy .`
> - Тесты: `pytest`
