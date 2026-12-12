# Осваиваем Биткоин, 3-е издание — мультиязычное издание

[English (original)](README.md) | [Русский](README.ru.md)

Бесплатная онлайн-версия книги **Mastering Bitcoin, 3rd Edition** на русском языке,
собранная из исходников [bitcoinbook/bitcoinbook](https://github.com/bitcoinbook/bitcoinbook)
(AsciiDoc + gettext) и опубликованная на
**[GitHub Pages](https://alexpozdnyakof.github.io/mastering-bitcoin)**.

**[Читать онлайн](https://alexpozdnyakof.github.io/mastering-bitcoin/ru/)**

| Язык | Код | Статус |
|---|---|---|
| [🇷🇺 Русский](https://alexpozdnyakof.github.io/mastering-bitcoin/ru/) | `ru` | опубликован |

Язык публикуется, когда его каталог переведён на ≥10% (контролируется в CI).

Перевод выполнен с помощью [BookBabel](https://github.com/alexpozdnyakof/bookbabel). Если вы нашли ошибки или неточности — присылайте pull request. Если вам понравился перевод — поддержите автора: [Fuel my AI](https://alexpozdnyakof.github.io/mastering-ethereum-2/donate.html).

## Авторы

- [Andreas M. Antonopoulos](https://github.com/aantonop)
- [David A. Harding](https://github.com/harding)

## Пайплайн

1. Исходный текст AsciiDoc извлекается в gettext-каталог `po/messages.pot`
   через [BookBabel](https://github.com/alexpozdnyakof/bookbabel).
2. Непереведённые сегменты переводит LLM с учётом тематического глоссария
   `glossaries/glossary.ru.toml`:
   `bookbabel translate --model grok-4.6 --reasoning-effort low --cache-pad`.
3. Сборка подставляет переводы через `po4a` и рендерит HTML через `asciidoctor`.
4. Обновления апстрима подтягиваются из ветки `develop` репозитория
   [bitcoinbook/bitcoinbook](https://github.com/bitcoinbook/bitcoinbook);
   изменившиеся сегменты помечаются `fuzzy`, и заново переводится только дельта.

## Локальная сборка

```bash
# требуются po4a, asciidoctor и bookbabel
cargo install --git https://github.com/alexpozdnyakof/bookbabel --tag v0.5.7 --locked

bookbabel extract --src . --out po/messages.pot --format asciidoc
bookbabel build --src . --po-dir po --lang ru --out site/ru --format asciidoc
```

Синхронизация с апстримом:

```bash
git fetch upstream
git merge upstream/develop
```

## Лицензия

Третье издание Mastering Bitcoin распространяется по лицензии
[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
Перевод в этом репозитории распространяется по той же лицензии
с указанием авторов оригинала, перечисленных выше.
