# CS-Styles

![License](https://img.shields.io/npm/l/@oleh-ob/cs-styles)
![Version](https://img.shields.io/npm/v/@oleh-ob/cs-styles)
![Node](https://img.shields.io/node/v/@oleh-ob/cs-styles)

## Назначение

CS-Styles — CSS-библиотека для семантической HTML-разметки. Ее задача — дать готовую базу для интерфейсов, где основной упор сделан на HTML5 и ARIA, а классы используются только там, где это действительно нужно.

Библиотека покрывает:

- базовую типографику и сбросы
- цветовые темы и токены
- компоненты форм, кнопок и навигационных элементов

**[Демо](https://si9urd.github.io/cs-styles-demo/)** · **[Документация](docs/guide.md)**

## Установка

```bash
npm i @oleh-ob/cs-styles
```

## Подключение

Основной файл стилей:

```css
@import "@oleh-ob/cs-styles/dist/cs-styles.min.css";
```

Если нужен исходный CSS без минификации, используйте `dist/cs-styles.css`.

## Публичный API

Публичный интерфейс библиотеки состоит из следующих точек входа и контрактов:

- `dist/cs-styles.min.css` — основной production-артефакт
- `dist/cs-styles.css` — читаемая не минифицированная сборка
- `scss/cs-styles.scss` — исходная SCSS-точка входа для сборки в собственных пайплайнах
- CSS-переменные вида `--cs-*` — токены темы, размеров и состояния; цвета — 11 ролей палитры (`primary`/`on-primary`, `surface`/`on-surface`, `on-surface-variant`, `outline`, `outline-variant`, `surface-container`, `error`, `warning`, `success`), назначение и значения описаны в [THEME-DESIGN.md](THEME-DESIGN.md); вся палитра выводится в OKLCH из одного `$brand-color`, отдельные роли переопределяются через `$theme-colors: (light: (...), dark: (...))`
- `data-theme="dark"` — публичный механизм переключения темы; с `$enable-auto-dark: true` без `data-theme` тема следует за ОС (`prefers-color-scheme`), а `data-theme="light"` закрепляет светлую; без JS тёмную тему включает отмеченный контрол с `data-theme="dark"` на странице: `<label><input type="checkbox" data-theme="dark"> Тёмная тема</label>` (или радио, `<option>`)
- семантические элементы HTML и ARIA-атрибуты — основной способ активации стилей

### Ограничение: цвет иконок в полях

Иконки внутри полей (`--cs-icon-search`, `-chevron`, `-valid`, `-invalid`: лупа у поиска, шеврон у `select`, значки `aria-invalid`) — фоновые картинки. Поле не может нести маску, поэтому цвет вшит в SVG при сборке, по одному варианту на светлую и тёмную тему: `on-surface`, `success`, `error`. Следствия:

- переключение `data-theme` работает: оба варианта уже в CSS;
- переопределение `--cs-on-surface`, `--cs-error` или `--cs-success` в рантайме (на `:root` или на поддереве) иконки полей **не перекрашивает**;
- иконки не следуют `currentColor`: у выключенного поля текст бледнеет, а шеврон и значки остаются в полном цвете.

Как поменять цвет:

- при сборке — сменить `$brand-color` или задать роли `on-surface`, `error`, `success` в `$theme-colors` (`light: (...)` и `dark: (...)`), иконки пересоберутся с ними;
- в рантайме — подставить свою картинку: `--cs-icon-invalid: url("data:image/svg+xml,…")`.

Остальные иконки (`--cs-icon-*`: спиннер `aria-busy`, переключатель темы) красятся маской и берут цвет текста, ограничение их не касается. Дополнительный набор (`menu`, `close`, `edit`, `github` и др.) в CSS не входит: подключите `settings/_icons-extra.scss` через `$icons` в `with (...)`.

## Что входит

- семантическая базовая стилизация
- темы и цветовые схемы
- компоненты форм и кнопок

## Сборка

```bash
npm run build
```

Доступные скрипты:

- `npm run build:css` — сборка SCSS в CSS
- `npm run build:autoprefix` — добавление префиксов через PostCSS
- `npm run build:minify` — минификация CSS
- `npm run watch` — пересборка при изменении `scss/`
- `npm run lint` — запуск проверок форматирования и сортировки

## Структура

- `scss/` — исходники библиотеки
- `dist/` — собранные CSS-артефакты

## Поддержка браузеров

Целевая поддержка определяется `browserslist` в `package.json` и ориентируется на современные браузеры. Internet Explorer не поддерживается.

## Лицензия

MIT
