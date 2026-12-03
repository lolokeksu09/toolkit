# toolkit — карта репозитория

Монорепозиторий Sentry CLI, MCP-сервера и общих пакетов. Карта охватывает основные точки входа ветки `main`.

## Где искать по задаче

| Задача | С чего начать |
|---|---|
| CLI и правила пакета | [AGENTS.md](packages/cli/AGENTS.md) → [src/](packages/cli/src) → [test/](packages/cli/test) |
| MCP-сервер и общие модули | [mcp-server/](packages/mcp-server) → [mcp-core/](packages/mcp-core) → [mcp-server-evals/](packages/mcp-server-evals) |
| Документация и Docs MCP | [README.md](docs/README.md) → [README.md](apps/docs-mcp/README.md) → [cli-docs/](apps/cli-docs) |

## Дерево ключевых файлов

- [.github/workflows/](.github/workflows)
- [apps/](apps)
  - [cli-docs/](apps/cli-docs)
  - [docs-mcp/README.md](apps/docs-mcp/README.md)
- [CLAUDE.md](CLAUDE.md)
- [docs/README.md](docs/README.md)
- [packages/](packages)
  - [cli/](packages/cli)
    - [AGENTS.md](packages/cli/AGENTS.md)
    - [src/](packages/cli/src)
    - [test/](packages/cli/test)
  - [mcp-core/](packages/mcp-core)
  - [mcp-server/](packages/mcp-server)
  - [mcp-server-evals/](packages/mcp-server-evals)
- [README.md](README.md)

## Как продолжить работу

Чтобы посмотреть остальные отслеживаемые файлы выбранной части проекта, выполните из корня:

```sh
git ls-files -- packages/cli
```

Структура сверена с коммитом `57ce2e0fd0df`. Чтобы найти добавленные, перенесённые и удалённые файлы после этой ревизии:

```sh
git diff --name-status --diff-filter=ADR -M 57ce2e0fd0df HEAD
```

При переносе указанного файла или появлении нового основного модуля обновите его маршрут в карте вместе с изменением.
