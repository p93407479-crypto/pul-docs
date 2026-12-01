# Правила написания коммитов

Единый формат commit message для всех репозиториев проекта **Pul**.

---

## 1. Формат

```
[type](PUL-<№>): <short description>
```

- `[type]` — тип изменения в квадратных скобках, в нижнем регистре.
- `(PUL-<№>)` — номер задачи из Issues в круглых скобках (например, `(PUL-42)`). Круглые скобки дают точный поиск по истории (`git log --grep="(PUL-1)"` не цепляет `PUL-10`).
- `<short description>` — краткое описание того, что сделано, **на английском языке**.

### Примеры

```
[feat](PUL-12): add user login by email and password
[fix](PUL-27): prevent duplicate token refresh
[hotfix](PUL-31): restore payment webhook signature check
[contract](PUL-18): add pagination fields to recipes response
[docs](PUL-5): add feature spec for password reset
[refactor](PUL-19): extract auth validation into middleware
[test](PUL-22): add unit tests for ingredient search
[chore](PUL-8): update eslint and prettier configs
```

---

## 2. Типы коммитов (`type`)

| Тип | Когда использовать |
| --- | --- |
| `feat` | Новая функциональность |
| `fix` | Исправление бага |
| `hotfix` | Срочное исправление критической проблемы (обычно в продакшене) |
| `contract` | Изменение API-контрактов, схем, DTO, событий или протоколов взаимодействия |
| `docs` | Документация: Feature Spec, README, гайды, схемы |
| `refactor` | Рефакторинг кода без изменения внешнего поведения |
| `test` | Добавление или обновление тестов |
| `chore` | Инфраструктура и обслуживание: зависимости, конфиги, сборка, CI/CD, скрипты |
| `perf` | Оптимизация производительности без изменения поведения |

---

## 3. Требования к описанию

- **Язык:** английский.
- **Наклонение:** повелительное (imperative) — `add`, `fix`, `update`, `remove`, а не `added`, `fixes`, `updating`.
- **Регистр:** со строчной буквы, без точки в конце.
- **Длина:** старайся укладываться в ~72 символа для всей первой строки.
- **Суть:** описывай, *что* делает коммит, а не перечисляй имена файлов.

### Хорошо и плохо

```
Хорошо: [feat](PUL-14): add rate limiting for login endpoint
Плохо:  [feat](PUL-14): Added changes to auth.ts.

Хорошо: [docs](PUL-9): document commit message rules
Плохо:  [docs](PUL-9): обновил доку
```

---

## 4. Тело коммита и связь с GitHub Issues (опционально)

Если изменение неочевидное, добавь пояснение через пустую строку после заголовка.
В теле объясняй **почему** принято такое решение, а не *что* изменилось в коде.

Для автоматической привязки или закрытия задачи в GitHub Issues можно добавить в конец тела `Refs #<№>` или `Closes #<№>` (из других репозиториев — `p93407479-crypto/pul-docs#<№>`).

```
[fix](PUL-27): prevent duplicate token refresh

Concurrent API requests could trigger multiple refresh calls at once,
invalidating the newly issued token. Added a shared in-flight promise.

Closes #27
```

---

## 5. Коммиты без задачи

Если правка совсем мелкая и для неё нет смысла заводить issue (например, опечатка в README или минорный апдейт конфига), блок `(PUL-<№>)` можно опустить:

```
[docs]: fix typo in readme
[chore]: bump node version in ci
```

Для любых задач, которые ведутся в Issues, указание `(PUL-<№>)` обязательно.

---

## 6. Атомарность

- Один коммит — одно логическое изменение.
- Не смешивай в одном коммите `feat`, `refactor` и `docs` (если документация не относится напрямую к этой фиче).
