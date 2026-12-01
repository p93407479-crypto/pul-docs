# Pul — документация

Этот репозиторий содержит функциональные требования (ФТ / Feature Spec) и общие правила разработки проекта **Pul**.

## Структура

- [`features/`](features/) — функциональные требования (Feature Spec)
- [`guidelines/features.md`](guidelines/features.md) — правила написания Feature Spec
- [`guidelines/commits.md`](guidelines/commits.md) — правила написания коммитов
- [`guidelines/branches.md`](guidelines/branches.md) — правила именования веток

## Формат и процесс

- Документация хранится в Markdown-файлах (`.md`).
- Схемы и диаграммы рисуются внутри `.md`-файлов в синтаксисе **Mermaid** (` ```mermaid `).
- Работа в этом репозитории ведётся напрямую в основной ветке (`main`) без создания отдельных веток и Pull Request (правила веток из [`guidelines/branches.md`](guidelines/branches.md) применяются к кодовым репозиториям).
- Для рендеринга Markdown, подсветки кода и диаграмм подключены `markdown-it`, `highlight.js` и `mermaid` ([`package.json`](package.json)).
