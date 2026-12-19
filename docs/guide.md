# CS-Styles: руководство

CS-Styles (`@oleh-ob/cs-styles`) — CSS-библиотека для семантической HTML-разметки. Стили применяются к элементам HTML5 и ARIA-атрибутам напрямую: правильная разметка выглядит готовой без классов и настроек. Классы и `data-*` появляются только там, где семантика не выражает намерение.

Принципы:

- **Семантика прежде всего.** Если намерение выражается элементом, `role` или `aria-*`, класс не нужен.
- **Без JavaScript.** Всё (переключатели, состояние загрузки, смена темы, открытие меню) работает на CSS; скрипт нужен только для поведения, которое HTML не умеет сам (например, переключить `aria-expanded`).
- **Состояние — в ARIA.** Отключено, занято, выбрано, нажато, ошибка — это `aria-*`, а не модификаторы.
- **Доступность по умолчанию.** Контраст WCAG AA, видимый фокус, `prefers-reduced-motion`, `forced-colors`, зона касания 3rem на сенсорных экранах.

[Демо](https://si9urd.github.io/cs-styles-demo/)

## Содержание

1. [Установка и подключение](#установка-и-подключение)
2. [Слои каскада](#слои-каскада)
3. [Базовые элементы](#базовые-элементы)
4. [Раскладка](#раскладка)
5. [Кнопки](#кнопки)
6. [Ссылки](#ссылки)
7. [Формы и поля](#формы-и-поля)
8. [Группы и поиск](#группы-и-поиск)
9. [Меню](#меню)
10. [Панель инструментов](#панель-инструментов)
11. [Индикаторы: прогресс и загрузка](#индикаторы-прогресс-и-загрузка)
12. [Темы](#темы)
13. [Иконки](#иконки)
14. [Состояния и headless UI-библиотеки](#состояния-и-headless-ui-библиотеки)
15. [CSS-переменные](#css-переменные)
16. [Настройка через SCSS](#настройка-через-scss)
17. [Справочник: что за что отвечает](#справочник-что-за-что-отвечает)

---

## Установка и подключение

```bash
npm i @oleh-ob/cs-styles
```

Готовый CSS:

```css
@import "@oleh-ob/cs-styles/dist/cs-styles.min.css";
```

или в HTML:

```html
<link rel="stylesheet" href="node_modules/@oleh-ob/cs-styles/dist/cs-styles.min.css">
```

`dist/cs-styles.css` — та же сборка без минификации.

Исходный SCSS, если нужно поменять настройки (см. [Настройка через SCSS](#настройка-через-scss)):

```scss
@use "@oleh-ob/cs-styles/scss" with (
  $brand-color: #0C7A5F,
);
```

Поддержка браузеров задаётся `browserslist` в `package.json`: современные браузеры с поддержкой `oklch`. Internet Explorer не поддерживается.

## Слои каскада

Весь CSS библиотеки лежит в каскадных слоях:

```css
@layer tokens, generic, elements, objects, components;
```

| Слой | Что внутри |
|---|---|
| `tokens` | `--cs-*` на `:root`: базовые значения, цвета темы, тени, иконки |
| `generic` | сброс стилей, изоляция корня приложения |
| `elements` | голые элементы и ARIA: документ, типографика, таблицы, `hr`, `menu` |
| `objects` | раскладка без оформления: `.container` |
| `components` | кнопки, поля, меню, переключатели и т. д. |

Любое ваше правило вне слоёв побеждает правила библиотеки независимо от специфичности. Чтобы переопределить что-то, не нужны `!important` и длинные селекторы:

```css
button { --btn-border-radius: 0; }  /* сработает, хотя у библиотеки :where(...) и [data-btn] */
```

## Базовые элементы

Без классов библиотека даёт:

- **Документ.** Фон `--cs-surface`, текст `--cs-on-surface`, системный шрифт, `line-height: 1.5`, `accent-color` в цвет бренда (нативные date-picker, `meter` и т. п.), `color-scheme` по теме, выделение текста цветом `primary`.
- **Сброс.** `box-sizing: border-box` везде, внешние отступы обнулены (кроме `dialog` и `[popover]`), `body` минимум на высоту экрана, `[hidden]` всегда скрыт, медиа блочные и не шире контейнера, SVG без `fill` красится `currentColor`, поля формы наследуют шрифт и цвет, `textarea` растягивается только по вертикали.
- **Списки.** Маркеры и отступы убраны у списков внутри `nav`, у `ul/ol` с `role="list"` и у списков с любым классом. Обычные `ul/ol` в тексте сохраняют маркеры.
- **Заголовки.** `h1`–`h6` — шкала 2.5 / 2 / 1.75 / 1.5 / 1.25 / 1 от базового размера, вес 500 (`h1` — 700), `text-wrap: balance`.
- **Текст.** `code`, `kbd`, `samp`, `pre` — моноширинный шрифт; `p`, `li`, `figcaption`, `blockquote` — `text-wrap: pretty`; `sub`/`sup` не ломают межстрочный интервал.
- **Таблицы.** `border-collapse: collapse`, `th` наследует выравнивание.
- **Разделитель.** `<hr>` — линия цвета `outline-variant`. Вертикальный: `<hr aria-orientation="vertical">`; внутри `<header>` все `hr` вертикальные.
- **Курсоры.** `not-allowed` у отключённых элементов, `progress` у занятых (`aria-busy="true"`).
- **Корень приложения.** `#app` и `#root` получают `isolation: isolate`, чтобы `z-index` внутри приложения не протекал наружу.

## Раскладка

### `.container`

Центрированная колонка с полями по краям, не шире `$container-max-width` (1440px):

```html
<main class="container">…</main>
```

### `<menu>` как ряд

`<menu>` — список команд, библиотека выкладывает его строкой с переносом и отступом `--cs-gap`:

```html
<menu>
  <li><button>Сохранить</button></li>
  <li><button data-btn="outlined">Отмена</button></li>
</menu>
```

### `<form>`

Форма — колонка с отступом `--cs-gap` между полями.

## Кнопки

Кнопкой оформляются `button`, `input[type="submit" | "reset" | "button"]`, `[role="button"]` и ссылки с атрибутом `data-btn`.

```html
<button>Сохранить</button>
<input type="submit" value="Отправить">
<a href="/new" data-btn>Создать</a>
```

По умолчанию кнопка залитая (`primary` / `on-primary`).

### Варианты: `data-btn`

Значения перечисляются через пробел и комбинируются:

| Значение | Вид |
|---|---|
| *(без значения)* | залитая, нужно только для `<a>` |
| `outlined` | контурная: прозрачный фон, рамка и текст цвета `primary` |
| `text` | текстовая: без рамки и фона, меньше отступы |
| `pill` | полностью скруглённые края |
| `fab` | плавающая кнопка действия 3.5rem с тенью `overlay` |
| `icon` | кнопка-иконка: квадратная 3.125rem, круглая, цвет `on-surface-variant` |

```html
<button data-btn="outlined">Отмена</button>
<button data-btn="text">Подробнее</button>
<button data-btn="outlined pill">Фильтр</button>
<button data-btn="fab" aria-label="Создать"><svg>…</svg></button>
```

### Иконки в кнопке

Иконка — это дочерний `svg`, `img` или `i`, размер 1.5rem. Если иконка стоит первой, левый отступ кнопки уменьшается.

```html
<button><svg viewBox="0 0 24 24">…</svg> Создать</button>
```

**Кнопка-иконка включается автоматически**, если у кнопки есть `aria-label` (или `aria-labelledby`) и она пустая либо содержит только иконку — `data-btn="icon"` не нужен:

```html
<button aria-label="Ещё"><svg viewBox="0 0 24 24">…</svg></button>
```

Иконку можно задать и без разметки, переменной `--btn-icon` (маска цвета текста):

```html
<button aria-label="Меню" style="--btn-icon: var(--cs-icon-menu)"></button>
```

### Состояния

| Состояние | Разметка | Вид |
|---|---|---|
| Наведение | `:hover` (только у устройств с hover) | слой цвета текста поверх фона, тень `raised` |
| Нажатие | `:active` | слой плотнее, рамка темнее/светлее |
| Фокус с клавиатуры | `:focus-visible` | кольцо цвета `primary` |
| Переключатель включён | `aria-pressed="true"` | тональный фон `primary` 16%, текст `primary` |
| Занята | `aria-busy="true"` | спиннер перед текстом, клики заблокированы |
| Отключена | `disabled` или `aria-disabled="true"` | приглушённые фон и текст, курсор `not-allowed` |

```html
<button aria-pressed="true">Жирный</button>
<button aria-busy="true" disabled>Сохранение…</button>
```

`aria-busy` блокирует только мышь: Enter и Space всё ещё нажимают кнопку. Чтобы форма не отправилась повторно, добавляйте `disabled` или `aria-disabled="true"`.

`disabled="false"` у элементов, где `disabled` не нативный атрибут (например, `<a>`), считается выключенным состоянием и игнорируется.

### Кнопка выбора файла

`<input type="file">` получает кнопку `::file-selector-button` в стиле основной кнопки с теми же hover/press/disabled.

### Ripple

Эффект волны при нажатии выключен; включается при сборке `$enable-ripple: true`.

## Ссылки

`<a>` и `[role="link"]`: цвет `primary`, подчёркивание 0.1em. При наведении, фокусе, нажатии и для текущей ссылки (`aria-current="page"` и любое значение кроме `"false"`) цвет смещается к цвету текста.

```html
<nav>
  <a href="/" aria-current="page">Главная</a>
  <a href="/docs">Документация</a>
</nav>
```

- Ссылка с иконкой (`svg`, `img`, `i` дочерним элементом) становится `inline-flex`, иконка выравнивается с текстом.
- Ссылки внутри `nav` на сенсорных экранах получают невидимую зону касания 3rem.
- `aria-disabled="true"` — приглушённый цвет, курсор обычный.
- Ссылка-кнопка — через `data-btn`, см. [Кнопки](#кнопки).

## Формы и поля

### Текстовые поля

`input` (кроме checkbox, radio, range, file и кнопочных типов), `textarea` и `select` — поле высотой 3rem на всю ширину, рамка `outline`, фон `surface`. При фокусе рамка и внутреннее кольцо цвета `primary`. `textarea` — двойная высота.

```html
<label for="name">Имя</label>
<input id="name" placeholder="Иван">

<textarea></textarea>

<select>
  <option>Один</option>
  <option>Два</option>
</select>
```

- `input[type="search"]` — скруглённый, с лупой слева.
- `select` — с шевроном справа; `select[multiple]` — без шеврона, высота по содержимому.
- Поля даты и времени — иконка календаря справа.
- `input[type="color"]` — с внутренними отступами.

### Валидация

Состояние поля — через `aria-invalid`:

```html
<input aria-invalid="true" aria-describedby="email-error">
<small id="email-error">Неверный адрес</small>

<input aria-invalid="false">
```

| Атрибут | Рамка и фокус | Иконка |
|---|---|---|
| `aria-invalid="true"` | `error` | восклицательный знак в круге справа |
| `aria-invalid="false"` | `success` | галочка справа |

Иконка показывается только у текстовых полей и `textarea`; у `select` справа остаётся шеврон.

### Отключённое поле

`disabled` или `aria-disabled="true"` — фон `surface-container`, текст `on-surface-variant`. `aria-disabled` меняет только вид: поле остаётся редактируемым, для блокировки ввода добавьте `readonly`.

### Автозаполнение

В готовой сборке исправлен жёлтый фон автозаполнения браузера: поле сохраняет цвета темы. В SCSS это `$enable-autofill-fix` (по умолчанию `false`, в `dist` — `true`).

### Checkbox, radio, switch

```html
<label><input type="checkbox"> Запомнить меня</label>
<label><input type="radio" name="plan" checked> Базовый</label>

<label><input type="checkbox" role="switch"> Уведомления</label>
```

- Метка, содержащая checkbox или radio, выстраивается в строку с отступом между контролом и текстом.
- Отмеченный checkbox залит `primary` с галочкой, radio — с точкой.
- `role="switch"` на checkbox превращает его в переключатель: трек и бегунок, во включённом состоянии трек `primary`.
- Отключённые — полупрозрачные; на сенсорных экранах у всех зона касания 3rem.

Вариант с меткой после поля тоже поддерживается: `<input type="checkbox" id="a"><label for="a">…</label>`.

### Range

`input[type="range"]`: трек `surface-container` с рамкой, бегунок `primary`, при перетаскивании бегунок увеличивается, кольцо фокуса — на бегунке. На сенсорных экранах вся полоса высотой 3rem принимает касание.

## Группы и поиск

`role="group"`, в котором есть кнопки, `select` или текстовые поля, склеивается в одну строку: внутренние скругления убираются, высота всех элементов выравнивается по полю. На узком экране элементы переносятся целиком.

```html
<div role="group" aria-label="Количество">
  <button aria-label="Меньше">−</button>
  <input type="number" value="1">
  <button aria-label="Больше">+</button>
</div>
```

Группы чекбоксов и радиокнопок (`role="group"` только с ними) не склеиваются.

`role="search"` склеивается так же. `<form role="search">` — строка на всю ширину со скруглёнными краями:

```html
<form role="search">
  <input type="search" aria-label="Поиск">
  <button>Найти</button>
</form>
```

## Меню

### Панель меню

`role="menu"` — панель на фоне `surface-container` с тенью `overlay`. Пункты — прямые дочерние `li` или `div`:

```html
<ul role="menu">
  <li role="menuitem" tabindex="-1">Копировать</li>
  <li role="menuitem" tabindex="-1">Вставить</li>
  <li role="separator"></li>
  <li role="menuitem" tabindex="-1" aria-disabled="true">Удалить</li>
</ul>
```

| Разметка | Вид |
|---|---|
| `svg` / `img` / `i` первым в пункте | иконка 1.5rem; если иконка есть хотя бы у одного пункта, подписи всех пунктов выравниваются в колонку |
| `aria-checked="true"`, `aria-selected="true"`, `aria-current` | выбранный пункт: тонировка `primary`, иконка `primary` |
| `aria-disabled="true"` | приглушённый текст |
| `aria-haspopup="menu"` | треугольник справа — пункт открывает подменю |
| `role="separator"` или `<hr>` | разделитель |

```html
<ul role="menu">
  <li role="menuitemradio" aria-checked="true" tabindex="-1">Список</li>
  <li role="menuitemradio" aria-checked="false" tabindex="-1">Сетка</li>
</ul>
```

### Кнопка меню

Кнопка с `aria-haspopup` и сразу за ней меню — выпадающее меню по паттерну WAI-ARIA APG. Обёртке класс не нужен: она сама становится точкой позиционирования.

```html
<div>
  <button id="actions" aria-haspopup="menu" aria-expanded="false" aria-controls="actions-menu">Действия</button>
  <ul role="menu" id="actions-menu" aria-labelledby="actions">
    <li role="menuitem" tabindex="-1">Копировать</li>
    <li role="menuitem" tabindex="-1">Вставить</li>
  </ul>
</div>
```

Меню видно, только пока у кнопки `aria-expanded="true"`; переключать атрибут и управлять фокусом — задача вашего скрипта. По умолчанию меню открывается под кнопкой у её начала. Расположение задаётся атрибутами (те же, что у Radix и Base UI):

- `data-side="top"` — над кнопкой;
- `data-align="end"` — по концу кнопки.

Меню можно отключить при сборке: `$enable-menu: false`.

## Панель инструментов

`role="toolbar"` — ряд элементов в общей рамке с прямыми внутренними углами и скруглёнными внешними. Кнопки-иконки в нём квадратные по высоте панели; на сенсорных экранах высота панели 4rem.

```html
<div role="toolbar" aria-label="Форматирование">
  <button aria-label="Жирный" aria-pressed="true"><svg>…</svg></button>
  <button aria-label="Курсив"><svg>…</svg></button>
  <hr>
  <select aria-label="Размер"><option>14</option></select>
</div>
```

- `aria-orientation="vertical"` — вертикальная панель.
- `<hr>` внутри — вертикальный разделитель (в вертикальной панели — горизонтальный).
- Панель можно собрать и на `<menu role="toolbar">` с элементами в `<li>`.
- Поля внутри сохраняют свою ширину, а не растягиваются на 100%.
- Выпадающее меню внутри панели сохраняет свои размеры и скругления.

## Индикаторы: прогресс и загрузка

### `<progress>`

Трек `surface-container` с рамкой, заполнение `primary`, переход к новому значению плавный. Без `value` — неопределённый прогресс: бегущий сегмент; при `prefers-reduced-motion: reduce` — статичные полосы.

```html
<progress value="40" max="100"></progress>
<progress></progress>
```

### `aria-busy`

`aria-busy="true"` на кнопке, ссылке, `span` или пустом элементе рисует перед содержимым спиннер цвета текста. На больших областях (секция, таблица, список) меняется только курсор, раскладка не трогается.

```html
<button aria-busy="true">Загрузка</button>
<span aria-busy="true"></span>                     <!-- только спиннер -->
<section aria-busy="true">…</section>              <!-- только курсор -->
```

При `prefers-reduced-motion: reduce` спиннер не вращается, а плавно мигает.

## Темы

### Светлая и тёмная

Тёмная тема включается атрибутом на корне:

```html
<html data-theme="dark">
```

Тот же эффект без JavaScript — отмеченный контрол с `data-theme="dark"` где угодно на странице:

```html
<label><input type="checkbox" data-theme="dark"> Тёмная тема</label>

<!-- или радио -->
<label><input type="radio" name="theme" checked> Светлая</label>
<label><input type="radio" name="theme" data-theme="dark"> Тёмная</label>

<!-- или select -->
<select aria-label="Тема">
  <option>Светлая</option>
  <option data-theme="dark">Тёмная</option>
</select>
```

Чтобы тема следовала настройке ОС, соберите библиотеку с `$enable-auto-dark: true`: пока у корня нет `data-theme`, действует `prefers-color-scheme`, а `data-theme="light"` закрепляет светлую тему. В готовом `dist` эта опция выключена.

### Кнопки переключения темы

| Атрибут | Вид |
|---|---|
| `data-theme-toggle` | кнопка-иконка: луна в светлой теме, солнце в тёмной |
| `data-theme-switcher` | переключатель-«таблетка»: солнце и луна, бегунок под текущей темой |

```html
<button data-theme-toggle aria-label="Переключить тему"></button>
<button data-theme-switcher aria-label="Переключить тему"></button>
```

Сами кнопки тему не меняют: это делает скрипт. Пример из `js/theme.js`:

```html
<head>
  <script>
    // До отрисовки: сохранённый выбор или настройка ОС
    document.documentElement.dataset.theme =
      localStorage.getItem('theme') ??
      (matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light')
  </script>
</head>
```

```js
function toggleTheme () {
  const theme = document.documentElement.dataset.theme === 'dark' ? 'light' : 'dark'
  document.documentElement.dataset.theme = theme
  localStorage.setItem('theme', theme)
}

document.querySelectorAll('[data-theme-toggle], [data-theme-switcher]')
  .forEach(btn => btn.addEventListener('click', toggleTheme))
```

### Палитра

Вся палитра вычисляется в OKLCH из одного цвета `$brand-color` (по умолчанию `#4C63D9`). Светлота каждой роли фиксирована, поэтому контраст сохраняется при любом бренде. Роли названы по Material 3, у каждой одно назначение:

| Роль | Назначение |
|---|---|
| `--cs-primary` | интерактив: ссылки, кнопки, отмеченные контролы, фокус |
| `--cs-on-primary` | текст и иконки на `primary` |
| `--cs-surface` | фон страницы и полей |
| `--cs-on-surface` | основной текст |
| `--cs-on-surface-variant` | вспомогательный текст, placeholder, иконки |
| `--cs-outline` | значимые рамки: поля, switch, треки |
| `--cs-outline-variant` | декоративные разделители |
| `--cs-surface-container` | вторичный фон: меню, выключенные поля, треки |
| `--cs-error` | ошибка, `aria-invalid="true"` |
| `--cs-warning` | предупреждение (компоненты пока не используют) |
| `--cs-success` | успех, `aria-invalid="false"` |

Пары работают через приставку `on-`: текст `on-X` кладётся на фон `X`. Подробные значения и целевой контраст — в [THEME-DESIGN.md](../THEME-DESIGN.md).

### Своя палитра

Во время выполнения — переопределите переменные (для одной темы или для поддерева):

```css
:root { --cs-primary: #0C7A5F; }
:root[data-theme="dark"] { --cs-primary: #70E0C4; }
```

При сборке — смените бренд, палитра и иконки полей пересчитаются:

```scss
@use "@oleh-ob/cs-styles/scss" with ($brand-color: #0C7A5F);
```

или задайте отдельные роли, остальные останутся вычисленными:

```scss
@use "@oleh-ob/cs-styles/scss" with (
  $theme-colors: (
    light: (primary: #0C7A5F),
    dark: (primary: #70E0C4),
  ),
);
```

Ключ, которого нет в палитре, тоже выводится как `--cs-<роль>`.

### Тени

| Переменная | Вид | Где используется |
|---|---|---|
| `--cs-shadow-raised` | маленькая, резкая | кнопка при наведении |
| `--cs-shadow-overlay` | большая, мягкая | меню, FAB, диалоги |

Цвет теней — от `on-surface`, а не чёрный, поэтому они работают в обеих темах.

## Иконки

Иконки выводятся как CSS-переменные `--cs-icon-<имя>` с SVG в data URI.

Встроенные: `dark`, `light`, `search`, `chevron`, `valid`, `invalid`, `ring-spinner`, `menu`, `close`.

Использование в своих стилях — как маска, цвет берётся из текста:

```css
.icon {
  width: 1.5rem;
  height: 1.5rem;
  background-color: currentcolor;
  mask: var(--cs-icon-close) center / contain no-repeat;
}
```

или в кнопке-иконке через `--btn-icon` (см. [Кнопки](#кнопки)).

### Дополнительный набор

`settings/_icons-extra.scss`: `add`, `minus`, `view-cards`, `view-cards-detailed`, `view-rows`, `edit`, `trash`, `github`, `dots-spinner`. В CSS не входят, подключаются при сборке:

```scss
@use "@oleh-ob/cs-styles/scss/settings/icons-extra";
@use "@oleh-ob/cs-styles/scss" with ($icons: icons-extra.$icon-set);
```

Своя иконка добавляется в ту же карту (`имя: "<svg …>"`), значение `false` удаляет встроенную. Отключить все иконки: `$enable-icons: false`.

### Ограничение: иконки в полях

Лупа поиска, шеврон `select` и значки `aria-invalid` — фоновые картинки: поле не может нести маску, поэтому цвет вшит в SVG при сборке, по варианту на светлую и тёмную тему. Следствия:

- переключение `data-theme` работает;
- переопределение `--cs-on-surface`, `--cs-error`, `--cs-success` в рантайме эти иконки **не перекрашивает**;
- у отключённого поля иконки остаются полного цвета.

Поменять цвет можно при сборке (`$brand-color` или роли в `$theme-colors`) или подменив картинку в рантайме: `--cs-icon-invalid: url("data:image/svg+xml,…")`.

## Состояния и headless UI-библиотеки

Библиотека стилизует состояния и по нативным псевдоклассам, и по атрибутам, которые выставляют headless UI-библиотеки (React Aria, Headless UI, Radix, Base UI). Это позволяет использовать их компоненты без своих стилей.

| Состояние | Нативно / ARIA | Атрибуты headless-библиотек |
|---|---|---|
| Наведение | `:hover` | `data-hovered`, `data-hover` (у кнопок) |
| Фокус с клавиатуры | `:focus-visible` | `data-focused`, `data-focus` (у кнопок) |
| Нажатие | `:active` | `data-pressed`, `data-active` (у кнопок) |
| Отключено | `:disabled`, `aria-disabled="true"` | — |
| Занято | `aria-busy="true"` | `data-pending` |
| Положение меню | — | `data-side="top"`, `data-align="end"` |

`:hover` срабатывает только на устройствах с наведением, чтобы касание не оставляло «залипшее» состояние; `data-hovered` действует везде.

## CSS-переменные

### Глобальные (`:root`)

| Переменная | По умолчанию |
|---|---|
| `--cs-font-family` | `system-ui, sans-serif` |
| `--cs-font-family-mono` | `ui-monospace, monospace` |
| `--cs-font-size-base` | `1rem` |
| `--cs-line-height-base` | `1.5` |
| `--cs-input-height` | `3rem` |
| `--cs-border-radius` | `.5rem` |
| `--cs-transition` | `.2s ease-in-out` |
| `--cs-gap` | `1rem` |
| `--cs-<роль>` | цвета темы, см. [Палитра](#палитра) |
| `--cs-shadow-raised`, `--cs-shadow-overlay` | тени |
| `--cs-icon-<имя>` | иконки |

`--cs-gap` можно переопределить на любом элементе: отступы форм, `<menu>` и полей внутри подстроятся.

### Локальные переменные компонентов

Задаются на самом элементе или его предке, удобны для точечной подстройки без SCSS.

**Кнопки:** `--btn-height`, `--btn-padding-start`, `--btn-padding-end`, `--btn-border-radius`, `--btn-color` (текст), `--btn-container-color` (фон), `--btn-border-color`, `--btn-icon` (иконка-маска).

```html
<button style="--btn-container-color: var(--cs-error)">Удалить</button>
```

**Поля:** `--inp-height`, `--inp-padding`, `--inp-border-radius`, `--inp-border-color`, `--inp-accent` (цвет фокуса), `--inp-background`, `--inp-color`.

**Группа:** `--group-border-radius`.

Имена этих переменных зависят от реализации компонента — для долговечных изменений предпочтительнее SCSS-настройки или ваши правила вне слоёв.

## Настройка через SCSS

Все настройки объявлены с `!default` в `scss/settings/_index.scss` и задаются блоком `with (...)`:

```scss
@use "@oleh-ob/cs-styles/scss" with (
  $brand-color: #E91E63,
  $border-radius: .25rem,
  $enable-auto-dark: true,
  $enable-ripple: true,
);
```

### Флаги

| Флаг | По умолчанию | Что включает |
|---|---|---|
| `$enable-icons` | `true` | `--cs-icon-*` на `:root` |
| `$enable-forms` | `true` | поля, select, checkbox/radio/switch, range, раскладку формы |
| `$enable-menu` | `true` | меню и кнопку меню |
| `$enable-autofill-fix` | `false` (`true` в `dist`) | цвета темы у автозаполненных полей |
| `$enable-auto-dark` | `false` | тёмная тема по настройке ОС |
| `$enable-landmarks` | `true` | изоляцию `#app` / `#root` |
| `$enable-ripple` | `false` | волну при нажатии на кнопки |

### Основные токены

| Группа | Переменные |
|---|---|
| Цвет | `$brand-color`, `$theme-colors`, `$prefix` (`"cs-"`, приставка CSS-переменных) |
| Типографика | `$font-family-base`, `$font-family-monospace`, `$font-size-base`, `$font-weight-normal/medium/bold`, `$line-height-base` |
| Отступы | `$spacing`, `$spacers` |
| Форма | `$border-radius`, `$border-radius-pill`, `$border-width`, `$control-border-width`, `$focus-ring-width`, `$focus-ring-offset` |
| Касание | `$touch-target-size` (3rem) |
| Слои состояний | `$state-hover`, `$state-press`, `$state-hover-soft`, `$state-press-soft`, `$state-selected`, `$state-disabled-container`, `$state-disabled-content` |
| Кнопки | `$btn-height`, `$btn-font-size`, `$btn-font-weight`, `$btn-padding-y`, `$btn-inner-gap`, `$btn-icon-size`, `$btn-busy-opacity`, `$fab-size`, `$fab-border-radius` |
| Поля | `$input-height`, `$font-size-input`, `$input-icon-size`, `$group-field-basis` |
| Переключатели | `$radio-size`, `$checkbox-size`, `$switch-size` |
| Range / progress | `$range-track-height`, `$range-thumb-size`, `$progress-height` |
| Меню | `$menu-width`, `$menu-item-height`, `$menu-padding-y`, `$menu-gap`, `$menu-icon-size`, `$menu-font-size`, `$menu-divider-margin-y`, `$menu-arrow-size` |
| Прочее | `$container-max-width`, `$transition` |

## Справочник: что за что отвечает

| Хотите | Пишите |
|---|---|
| Контурную / текстовую кнопку | `data-btn="outlined"` / `data-btn="text"` |
| Ссылку в виде кнопки | `<a href data-btn>` |
| Кнопку-иконку | `<button aria-label="…"><svg>…</svg></button>` |
| Кнопку-переключатель | `aria-pressed="true"` |
| Загрузку | `aria-busy="true"` |
| Отключённый элемент | `disabled` или `aria-disabled="true"` |
| Ошибку / успех в поле | `aria-invalid="true"` / `aria-invalid="false"` |
| Переключатель (switch) | `<input type="checkbox" role="switch">` |
| Склеенные поле и кнопку | `role="group"` или `role="search"` |
| Выпадающее меню | `button[aria-haspopup][aria-expanded]` + `[role="menu"]` |
| Выбранный пункт меню | `aria-checked="true"` / `aria-selected="true"` |
| Текущую ссылку навигации | `aria-current="page"` |
| Панель инструментов | `role="toolbar"` |
| Вертикальный разделитель | `<hr aria-orientation="vertical">` |
| Центрированную колонку | `.container` |
| Тёмную тему | `data-theme="dark"` на `<html>` |
| Кнопку смены темы | `data-theme-toggle` / `data-theme-switcher` |
