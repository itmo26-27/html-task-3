# Отчёт по заданию 3

## Условия проверки

- Браузер: Chromium 158.0.8127.36.
- Область страницы: 1280 x 1000 CSS-пикселей, DPR 1, масштаб 100 %.
- CPU и сеть не были нагружены. Измеримые задержки задаются только сервером.
- Для серии замеров Layout кеш отключён. Каждая запись начинается с новой загрузки страницы. Screenshots в записи Performance отключены.

Сводные результаты по сценариям лежат в [browser-results.json](docs/evidence/browser-results.json): там сохранены тайминги Resource Timing (аналог вкладки Network), результаты проверок DOM (аналог вкладки Elements), состояния кнопок и тексты ошибок. Полные записи Performance лежат в JSON-файлах каталога [docs/evidence](docs/evidence).

| Сценарий | `data-init-count` | Карточек в DOM | Ошибок в Console | Максимальный сдвиг блоков |
| --- | ---: | ---: | ---: | ---: |
| normal | 1 | 1000 | 0 | 0 CSS px |
| slow | 1 | 1000 | 0 | 0 CSS px |
| race | 1 | 1000 | 0 | 0 CSS px |
| reverse | 1 | 1000 | 0 | 0 CSS px |


## 1. Начальная загрузка

В режиме `slow` страница оставалась пустой до завершения запросов. `analytics.js` подключался в `<head>` обычным синхронным тегом `<script src="...">`. Такой скрипт является parser-blocking: браузер останавливает разбор HTML и построение DOM, пока не скачает и не выполнит его. В `slow` сервер задерживает `analytics.js` на 8000 мс, поэтому до этого момента не разбирался даже `<body>`, и заголовок с вводным текстом не могли отрисоваться.

В [public/index.html](public/index.html) к `analytics.js` добавлен `async`:

```html
<script async src="/js/analytics.js?scenario={{scenario}}"></script>
```

Скрипты `tools.js` и `app.js` уже были асинхронными. Статистика продолжает загружаться и регистрировать `page-view`, но больше не блокирует парсинг и первую отрисовку.

В сценарии `slow` первый кадр с читаемым текстом снят, когда `window.newsAnalytics` ещё не создан, `document.fonts.status === "loading"`, а `img.complete === false`: [slow-first-frame.png](docs/evidence/slow-first-frame.png). После загрузки ресурсов снят [slow-after-load.png](docs/evidence/slow-after-load.png). По Resource Timing запросы завершились так: `analytics.js` - 8005 мс, `campus.svg` - 3806 мс, `PTSerif-Regular.ttf` - 2300 мс, `app.js` - 169 мс. То есть текст был виден примерно за 8 секунд до окончания статистики. В `reverse` текст также виден, когда иллюстрация уже загружена (304 мс), а шрифт (2099 мс) и статистика (2604 мс) ещё нет: [reverse-first-frame.png](docs/evidence/reverse-first-frame.png).

## 2. Скачки страницы

Поздняя загрузка иллюстрации и шрифта сдвигала ленту и первый экран. У `<img class="lead-image">` не было зарезервировано место. До загрузки SVG его высота была близка к нулю, после загрузки появлялась высота 312 px (при 1040 px ширины при соотношении 1200 : 360). Дополнительно у заголовка был задан `line-height: normal`, поэтому высота строк зависела от метрик фактически применённого шрифта. Запасной `monospace` и PT Serif имеют разные `normal`-метрики, и при `font-display: swap` после подмены шрифта высота двух строк менялась, сдвигая вводный текст, панель и карточки.

В [public/css/site.css](public/css/site.css) `.lead-image` получил `aspect-ratio: 1200 / 360` - пропорции и место под иллюстрацию известны до её загрузки, а `.lead-title` получил явный `line-height: 1.3` вместо `normal` - высота строки теперь равна `60 px x 1.3 = 78 px` независимо от шрифта и не меняется после подмены. Значение 1.3 соответствует размерам PT Serif.

До и после загрузки всех ресурсов измерялись прямоугольники `#lead-title`, `.lead-intro`, `.archive-toolbar` и первой `.news-card`. Максимальная разница по `x`, `y`, ширине и высоте составила 0 CSS px во всех четырёх сценариях. Пары снимков: [slow до](docs/evidence/slow-first-frame.png) и [slow после](docs/evidence/slow-after-load.png), [reverse до](docs/evidence/reverse-first-frame.png) и [reverse после](docs/evidence/reverse-after-load.png). На снимках видно, что серый прямоугольник иллюстрации уже занимает нужное место, а положение заголовка, вводного текста, панели и первой карточки не меняется.

## 3. Нестабильная работа скриптов

В [public/js/app.js](public/js/app.js) функция `init` вызывалась дважды: по `DOMContentLoaded` и повторно по `load`. Каждый вызов заново навешивал обработчики на кнопки, поэтому один клик выполнял несколько переключений, а `data-init-count` становился равен 2.

Кроме того, `app.js` обращался к `window.NewsTools` сразу во время инициализации. В сценарии `race` `tools.js` задерживается на 2400 мс, а `app.js` приходит через 20 мс. Если приложение выполнялось раньше библиотеки, `window.NewsTools` был `undefined`, вызов `formatCount` падал с `TypeError`, и обработчики кнопок вообще не устанавливались. Та же проблема возникла бы при клике до загрузки `tools.js` из-за вызова `viewLabel`.

Теперь инициализация защищена флагом `initialized` и выполняется ровно один раз. Повторный запуск по `load` удалён, `DOMContentLoaded` подписан с `{ once: true }`.
Была Убрана жёсткая зависимость от порядка скриптов. `formatCount` и `viewLabel` используют `window.NewsTools`, если библиотека уже загружена, иначе применяют эквивалентный встроенный вариант. `tools.js` остаётся частью сайта и загружается как раньше.
`changeView` по-прежнему пишет `news:view-change` через `performance.measure`, поэтому один клик создаёт ровно одну новую запись.

Во всех четырёх режимах `data-init-count === "1"`, а в консоли не появляется ошибок. В `race` кнопки нажимались сразу, до загрузки `tools.js` (2400 мс), и переключение работало без ошибок. В каждом сценарии первый клик увеличивал число записей `news:view-change` на единицу, второй - ещё на единицу. Вид менялся на `compact` и обратно на `detailed`, а число карточек оставалось 1000.

## 4. Структура описаний

Шаблон карточки [public/card.html](public/card.html) содержал `<div class="summary-details">` внутри `<p class="story-summary">`. Элемент `div` недопустим внутри `p`: по правилам HTML-парсера абзац автоматически закрывается перед блочным элементом. В результате в DOM `.story-summary` содержал только `.summary-lead`, а `.summary-details` и `.summary-ending` оказывались его соседями. Поэтому в компактном виде описание не скрывалось целиком, а проверка вложенности для трёх частей не проходила.

Теперь `<div class="summary-details">` заменён на `<span class="summary-details">`. Теперь `.summary-lead`, `.summary-details` и `.summary-ending` - строчные элементы внутри одного `.story-summary`.

Для всех 1000 карточек проверено:

```js
cards.every(card => ['.summary-lead', '.summary-details', '.summary-ending']
  .every(selector => card.querySelector('.story-summary')
    ?.contains(card.querySelector(selector)))) // true
```

В подробном виде все три части видимы, в компактном у `.story-summary` вычисленный `display: none`, то есть скрыто всё описание целиком. Заголовок, дата, время чтения и ссылка остаются видимыми и принадлежат своей карточке. Внешний вид зафиксирован на снимках [detailed.png](docs/evidence/detailed.png) и [compact.png](docs/evidence/compact.png). Текст ленты в DOM не меняется при переключениях: его длина во всех режимах остаётся 258015 символов.

## 5. Ускорение переключения вида

Старый `changeView` в цикле по 1000 карточек переключал класс `is-compact`, записывал каждой карточке `card.style.width`, сразу читал `card.getBoundingClientRect().width`, а затем записывал `card.querySelector('.card-title').style.maxWidth`.

Чередование записи в стили и синхронного чтения геометрии вызывает forced synchronous layout / layout thrashing. Браузер обязан немедленно пересчитать layout после каждой записи, чтобы вернуть актуальный размер. В итоге один клик порождал около 2002 событий `Layout`.

JavaScript теперь меняет только класс на контейнере:

```js
feed.classList.toggle('is-compact', compact);
```

В [public/css/site.css](public/css/site.css) компактный вид задан селекторами `#news-feed.is-compact .news-card`. Геометрия отдельных карточек больше не читается и не записывается. Все 1000 карточек остаются в DOM, порядок и тексты не меняются.

Для каждой версии сделано по пять независимых записей Performance при переходе "Подробно -> Компактно". Интервал замера - от метки `audit-start` перед кликом до второго `requestAnimationFrame` после смены вида. Layout self-time получен как сумма `dur` событий `Layout` в этом интервале (категория `devtools.timeline`); значения дополнительно сверены с приращением `LayoutDuration` из CDP `Performance.getMetrics` - расхождение менее 1 %. Записи сохранены в [docs/evidence](docs/evidence): `starter-layout-1...5.json` и `fixed-layout-1...5.json`.

| Прогон | Исходная версия, Layout self-time, мс | Исправленная версия, Layout self-time, мс |
| --- | ---: | ---: |
| 1 | 4413,942 | 53,119 |
| 2 | 4445,179 | 57,262 |
| 3 | 4546,204 | 54,857 |
| 4 | 4390,202 | 54,235 |
| 5 | 4577,980 | 54,599 |
| Медиана | 4445,179 | 54,599 |

Снимки итоговых состояний: [detailed.png](docs/evidence/detailed.png), [compact.png](docs/evidence/compact.png).

---

## Изменённые файлы

- [public/index.html](public/index.html) - `analytics.js` загружается с `async` и не блокирует разбор HTML.
- [public/card.html](public/card.html) - `.summary-details` заменён на `span`, все части описания находятся внутри `.story-summary`.
- [public/css/site.css](public/css/site.css) - `aspect-ratio` для иллюстрации, стабильный `line-height` заголовка, компактный вид через селекторы `#news-feed.is-compact`.
- [public/js/app.js](public/js/app.js) - однократная инициализация, один обработчик на кнопку, независимость от порядка `tools.js`/`app.js`, переключение вида без чтения геометрии карточек.

`server.mjs`, `fixture/`, данные новостей и настройки задержек не изменялись. `npm test` проходит: 7 из 7 тестов сервера, данных и доступности ресурсов.
