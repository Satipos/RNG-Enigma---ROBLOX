# День 11. Датаклассы

> Раздел: [py-work](../README.md) · Курс: [Library Course](../../courses/library-course/README.md) · [Эталон дня 11](../../courses/library-course/day11/)

## Цель

Убрать «бойлерплейт»: классы-модели в шесть строк каждый.

## Теория дня

| Понятие | Суть |
|---|---|
| `@dataclass` | генерирует `__init__`, `__repr__` и `__eq__` из аннотаций полей |
| `Свойство` | `@property active` — вычисляемое поле `Loan`, читать как атрибут |
| `asdict` | `dataclasses.asdict(loan)` превращает датакласс в словарь для JSON |
| `date | None` | аннотация `returned_on: date | None = None` — поле может отсутствовать |

## Задание

1. Перепишите `models.py`: `@dataclass class Book` (`code: str`, `title: str`, `author: str`, плюс `__str__` → `Название - Автор (код)`), `@dataclass class Reader` (`card: str`, `name: str`), `@dataclass class Loan` (`book_code: str`, `reader_card: str`, `issued_on: date`, `due_on: date`, `returned_on: date | None = None`).
2. Функцию `is_active(loan)` замените свойством `@property active` у `Loan`.
3. В `service.py` все обращения `is_active(loan)` → `loan.active`.
4. В `storage.py` сериализацию `vars(obj)` замените на `asdict(obj)` (импорт `from dataclasses import asdict`).
5. Поведение всей программы должно остаться прежним — это рефакторинг без изменения функциональности.

## Как проверить

```bash
cd py-work/day-11-dataclasses          # папка задания; решение — в подпапке solution/
```

```
python main.py  (поиск: капитан)
bk3: Капитанская дочка - Александр Пушкин
--- в REPL: Loan(...).active == True, после receive(...) == False ---
```

## Критерии приёмки

- В `models.py` нет рукописных `__init__` — только аннотации полей
- `loan.active` читается как атрибут, без скобок вызова
- JSON-каталог до и после рефакторинга одинаков

## Подсказки

- `@property` превращает метод в вычисляемое поле — точка между «данными» и «поведением».
- `asdict` рекурсивен: вложенные датаклассы тоже развернутся в словари.

## Решение

Эталон лежит в [`solution/`](solution/) — сначала решите сами, потом сверьтесь построчно. Папка с кодом курса того же дня: [`courses/library-course/day11/`](../../courses/library-course/day11/) — там те же файлы, но только код без текста задания.
