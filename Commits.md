История коммитов должна быть понятной, предсказуемой и читаемой для всех участников команды.  
Для этого используется стандарт **Conventional Commits**.

Официальная спецификация:  
https://www.conventionalcommits.org/

---

## Основные правила

Коммиты пишутся:

- на английском языке
- без использования транслита
- без смешивания языков
- кратко и по смыслу изменения

> [!NOTE]
> Коммит должен отражать **что изменено**, а не процесс работы.

---

## Формат коммита


type(scope): description


Где:

- **type** — тип изменения
- **scope** — область проекта (необязательно, но желательно)
- **description** — краткое описание изменения

---

## Примеры

```
feat(dashboard): add user statistics widget
fix(auth): resolve token refresh issue
refactor(api): simplify validation logic
docs(readme): update installation instructions
chore(ci): update workflow configuration
```

---

## Типы коммитов

### feat

Новая функциональность.

```
feat(payments): add stripe integration
```

---

### fix

Исправление ошибки.

```
fix(profile): correct avatar upload validation
```

---

### refactor

Изменение кода без изменения поведения.

```
refactor(core): extract helper functions
```

---

### docs

Изменения документации.

```
docs(convention): update commit rules
```

---

### chore

Технические изменения, не влияющие на функциональность.

```
chore(deps): update dependencies
```

---

### style

Изменения форматирования, не влияющие на логику.

```
style(ui): format component styles
```

---

### test

Добавление или изменение тестов.

```
test(api): add user service tests
```

---

## Scope (область)

Scope помогает понять, к какой части проекта относится изменение.

Примеры:

- dashboard
- api
- auth
- ui
- core
- config
- ci
- db

---

## Рекомендации

- использовать глагол в настоящем времени (add, fix, update, remove)
- не писать заглавными буквами весь текст
- не добавлять точку в конце
- избегать слишком длинных описаний

---

## Примеры плохих коммитов

```
обновил шаблоны приложения
fix bug
changes
feat(dashboar): добавил новые виджеты
```

Такие коммиты не отражают смысл изменений и неправильно составлены.

---

## Подпись коммитов

Все коммиты должны быть подписаны (GPG).

Это подтверждает авторство изменений и повышает безопасность репозиториев.