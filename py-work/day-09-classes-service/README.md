# День 09. Классы и сервисный слой

> Раздел: [py-work](../README.md) · Курс: [Library Course](../../courses/library-course/README.md) · [Эталон дня 09](../../courses/library-course/day09/)

## Цель

Сделать первый шаг к «настоящему» приложению: данные в классах, правила в сервисе, меню отдельно.

## Теория дня

| Понятие | Суть |
|---|---|
| `Класс-модель` | `Book`, `Reader`, `Loan` описывают сущности; `Loan` помнит даты выдачи/возврата |
| `Сервис` | класс `Library` держит каталог и правила; интерфейс (main.py) только показывает меню |
| `Своё исключение` | `class LendingError(ValueError)` — ошибки правил отделены от системных сбоев |
| `Дни в timedelta` | `today + timedelta(days=14)` — срок выдачи 14 суток, без ручной арифметики |

## Задание

1. `models.py`: классы `Book(code, title, author)`, `Reader(card, name)`, `Loan(book_code, reader_card, issued_on, due_on, returned_on=None)` + функция `is_active(loan)` (`returned_on is None`).
2. `service.py`: `class LendingError(ValueError)`; `class Library` с методами `__init__(storage)`, `add_book(code, title, author)`, `search(query="")`, `active_loans()`, `issue(book_code, reader_card, today)`, `receive(book_code, today)`, `overdue(today)`, `save()`.
3. Правила `add_book`: дубль кода → `Этот код книги уже занят.`; пустое поле → `Заполните все поля книги.` (обе — через `raise LendingError`).
4. Правила `issue`: нет книги/читателя → `Нет книги или читателя с таким кодом.`; книга уже выдана → `Книга уже выдана.`; у читателя 3 активных → `У читателя уже три книги на руках.`; иначе создать `Loan` с `due_on = today + 14 дней` и вернуть его.
5. `receive(book_code, today)`: найти активную выдачу, проставить `returned_on = today`, вернуть `Loan`; не нашлась → `raise LendingError("Активная выдача не найдена.")`. `overdue(today)` — активные выдачи с `due_on < today`.
6. `storage.py`: класс `JsonStorage(path)` с `load()/save()`; каталог — файл с `books`, `readers`, `loans`; даты — ISO-строки (`date.fromisoformat` при чтении, `.isoformat()` при записи); битая ссылка в выдаче → `ValueError`.
7. `main.py`: путь к каталогу из `sys.argv` (по умолчанию `demo.json`); меню `1 - поиск, 2 - добавить, 3 - выдать, 4 - вернуть, 5 - просрочка, 0 - выход: `; ошибки правил печатать, при `OSError` на сохранении — `Изменение не сохранено: {error}` и выход.

## Как проверить

```bash
cd py-work/day-09-classes-service          # папка задания; решение — в подпапке solution/
```

```
python main.py  (демо-каталог demo.json)
3 → bk1, r1 — выдача создана, при повторе: Книга уже выдана.
5 — просрочка: bk2 - читатель r2 - до 2025-01-24 (из demo.json)
4 → bk2 — возврат: Loan с заполненным returned_on
```

## Критерии приёмки

- Модели не содержат логики, сервис не делает `input`/`print`, main не содержит правил
- Все сообщения об ошибках — `raise LendingError`, не `print` из сервиса
- Число дней выдачи описано одним местом — `timedelta(days=14)`

## Подсказки

- Счёт активных выдач читателя: `sum(loan.reader_card == reader_card for loan in active)`.
- `convert_day08.py` из эталона переносит каталог дня 8 в новый формат — посмотрите, как меняется схема данных.

## Решение

Эталон лежит в [`solution/`](solution/) — сначала решите сами, потом сверьтесь построчно. Папка с кодом курса того же дня: [`courses/library-course/day09/`](../../courses/library-course/day09/) — там те же файлы, но только код без текста задания.
