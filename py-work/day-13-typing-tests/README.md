# День 13. Типизация и тесты

> Раздел: [py-work](../README.md) · Курс: [Library Course](../../courses/library-course/README.md) · [Эталон дня 13](../../courses/library-course/day13/)

## Цель

Финальный день: аннотации по всему сервису и тесты на pytest, фиксирующие правила дней 9–12.

## Теория дня

| Понятие | Суть |
|---|---|
| `Аннотации` | `def issue(self, book_code: str, reader_card: str, today: date) -> Loan` — контракт метода |
| `pytest.fixture` | готовый `Library` на `MemoryStorage` с четырьмя книгами и одним читателем |
| `pytest.raises` | проверяет, что операция подняла ожидаемое исключение; `match="уже выдана"` ловит текст |
| `requirements.txt` | зависимости проекта: `pytest>=8,<10` — версия ограничена с двух сторон |

## Задание

1. Расставьте аннотации в `service.py`: `__init__(self, storage: Storage) -> None`, `add_book(...) -> None`, `search(query: str = "") -> list[Book]`, `active_loans() -> list[Loan]`, `issue/receive -> Loan`, `overdue(today: date) -> Iterator[Loan]`, `save() -> None` (импорт `from collections.abc import Iterator`).
2. Напишите `test_service.py`: фикстура `library` (книги `bk1..bk4` одного автора, читатель `r1`, `MemoryStorage`); константа `TODAY = date(2025, 2, 1)`.
3. Семь тестов: поиск игнорирует регистр и пробелы (`" пУшКин "` находит 4); `issue` даёт срок ровно в 14 дней; повторная выдача той же книги — `LendingError` `"уже выдана"`; четвёртая книга читателю — `"три книги"`; после `receive` книгу можно выдать снова (первая выдача не `active`, вторая `active`); просрочка пуста в `due_on` и не пуста на день позже; возвращённая книга исчезает из отчёта просрочки.
4. Создайте `requirements.txt` со строкой `pytest>=8,<10`.
5. Проверьте: `python -m pytest` — 7 passed.

## Как проверить

```bash
cd py-work/day-13-typing-tests          # папка задания; решение — в подпапке solution/
```

```
python -m pytest -q
7 passed
```

## Критерии приёмки

- Тесты не трогают файлы и ввод-вывод — только `MemoryStorage`
- Тексты исключений проверяются через `pytest.raises(..., match=...)`
- Все методы сервиса аннотированы, `python -m pytest` зелёный

## Подсказки

- Запуск одного теста: `python -m pytest test_service.py::test_loan_lasts_fourteen_days`.
- Проверка границ дат — «в день срока ещё не просрочена, на следующий день уже» — два вызова `overdue` в одном тесте.

## Решение

Эталон лежит в [`solution/`](solution/) — сначала решите сами, потом сверьтесь построчно. Папка с кодом курса того же дня: [`courses/library-course/day13/`](../../courses/library-course/day13/) — там те же файлы, но только код без текста задания.
