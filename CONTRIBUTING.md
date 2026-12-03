# Contributing / Как помочь

Спасибо, что хочешь помочь **RNG Enigma / AURA ISLAND**. Этот репозиторий — лицо проекта: здесь описание игры, гайды, ассеты и правила для сообщества. Помочь можно без единой строчки кода.

> **English short version:** pick an issue template (bug, aura idea, feature), fork the repo, create a branch, make a focused change, run the checks from the "Проверки" section and open a Pull Request. Keep the README in Russian and English in sync.

## Способы помочь

| Что нашёл | Куда идти |
|---|---|
| Ошибка в игре, на лендинге или в документации | [Bug report](https://github.com/Satipos/RNG-Enigma---ROBLOX/issues/new?template=bug_report.yml) |
| Идея новой ауры — название, редкость, шанс, цвета, описание | [Aura idea](https://github.com/Satipos/RNG-Enigma---ROBLOX/issues/new?template=aura_idea.yml) |
| Предложение по механике, ивенту или UI | [Feature request](https://github.com/Satipos/RNG-Enigma---ROBLOX/issues/new?template=feature_request.yml) |
| Опечатка, неточная цифра, битая ссылка | Сразу Pull Request — для мелких правок issue не нужен |

## Как оформить изменение

1. **Fork** и ветка от `main`: `docs/fix-upgrade-prices`, `assets/add-aura-chips`, `feat/xluck-banner`.
2. **Один Pull Request — одна тема.** Не смешивайте правку цен с добавлением картинок.
3. **Коммиты** — в стиле [Conventional Commits](https://www.conventionalcommits.org/ru/): `docs:`, `assets:`, `fix:`, `feat:`, `chore:`. В заголовке — что сделано, а не «исправил».
4. **Описание PR** — по шаблону: что изменилось, почему, как проверяли. Прикладывайте скриншоты, если менялась графика.
5. **Языки.** `README.md` — русский, `README.en.md` — английский. Меняя один, обновите второй: одинаковые цифры, одинаковые таблицы.

## Правила для контента

- **Цифры и шансы** берём только из игры или с лендинга. Если значение расчётное — помечайте «расчёт» и указывайте формулу, как в таблице прокачки.
- **Игровые термины** не переводим: ROLL, SELL, AUTO SELL, xLuck, Luck, Speed, Inventory, Sell Price, Golden Touch — это названия кнопок и веток прокачки, они одинаковы в обеих версиях README.
- **Картинки** кладём в `docs/assets/`, формат PNG для интерфейсов и графики, JPG для «фотографий» острова. Ширина — не больше 1600 px, вес — до 300 КБ на файл.
- **Скриншоты из игры** — без ников других игроков в кадре, если они не согласились.

## Проверки перед Pull Request

- [ ] README открывается и читается в обоих языках, картинки отображаются (пути относительные, от корня репозитория).
- [ ] Все локальные ссылки ведут на существующие файлы.
- [ ] В таблицах нет пустых ячеек там, где должно быть значение.
- [ ] Если добавляли Luau-код — он проходит `stylua --check` и `luau-lsp` без новых предупреждений.

## Стиль для Luau (когда появится код)

- Отступы — табы, как принято в Roblox Studio; имена переменных — `camelCase`, константы — `PascalCase`.
- Серверная логика — только в `ServerScriptService`, клиентская — в `StarterPlayerScripts`; общие модули — в `ReplicatedStorage`.
- Любой RNG-расчёт шансов — на сервере: клиент получает результат, а не бросает кубики сам.

## Нужна помощь?

Откройте issue по одному из шаблонов — вопрос можно задать в форме feature request, выбрав тип «Вопрос». Правила общения — в [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
