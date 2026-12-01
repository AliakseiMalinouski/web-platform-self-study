# CSS и HTML как платформа

Стили в ежедневной работе — это SCSS modules и чужой UI-kit. Здесь CSS и HTML последних лет как собственная платформа: каскад, слои, нативные виджеты и привязка оверлеев.

У каждого пункта одна пометка:

- 🛠️ можно применить в реальном проекте
- 🧪 стоит отработать отдельно, вне реального проекта

## Что выучить

- [ ] 🛠️ Каскад: origin, importance, specificity, порядок в файле. Почему слой важнее специфичности.
- [ ] 🧪 `@layer`: порядок слоёв, что неслоистые стили бьют слои, как `!important` переворачивает порядок.
- [ ] 🧪 `@scope` и scoping proximity: чем область видимости отличается от специфичности.
- [ ] 🛠️ Custom properties: наследование, где их задавать, как через них гонять тему без JS-флага.
- [ ] 🛠️ Container queries: size query, `container-type`, чем это отличается от `@media`.
- [ ] 🛠️ `:has()` и subgrid на уровне «когда раскладка больше не нуждается во обёртке».
- [ ] 🛠️ Stacking context и containing block: какие свойства (`opacity`, `transform`, `filter`, `position`) создают новый контекст и прячут dropdown.
- [ ] 🛠️ Popover API: `popover`, `popovertarget`, top layer, light dismiss.
- [ ] 🛠️ `<dialog>` и Invoker Commands: `command` / `commandfor`, `showModal`, top layer.
- [ ] 🛠️ CSS anchor positioning: неявный якорь у popover, `position-area`, fallback через `position-try`.
- [ ] 🛠️ View Transitions для смены состояния на той же странице и `prefers-reduced-motion`.
- [ ] 🧪 Scroll-driven animations: анимация от скролла, а не от `setInterval`.

## Что попрактиковать

Отдельная страница в `practice/`, без UI-kit и без стейт-менеджера. React допустим только как тонкая оболочка.

- [ ] 🧪 Три слоя `@layer` (reset, components, utilities). Компонент с высокой специфичностью проигрывает слою utilities. Короткий комментарий в CSS, почему так.
- [ ] 🛠️ Карточка, которая перестраивается по ширине своего контейнера, а не вьюпорта.
- [ ] 🧪 `<dialog>`, открытый и закрытый через invoker commands, с затемнением страницы.
- [ ] 🛠️ Popover, привязанный к кнопке через anchor positioning. Стрелка или отступ остаются верными, если поповер переворачивается fallback-ом.
- [ ] 🛠️ Два экрана на одной странице с переходом через View Transition. При `prefers-reduced-motion: reduce` переход выключен.
- [ ] 🧪 Намеренно сломать stacking: popover под диалогом или под `overflow` предка. Починить и записать в `practice/notes.md` одну причину.

## Материалы

Бесплатно:

- [Introduction to the CSS cascade](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Cascade/Introduction)
- [`@layer`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@layer)
- [Using container size and style queries](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Containment/Container_size_and_style_queries)
- [Using the Popover API](https://developer.mozilla.org/en-US/docs/Web/API/Popover_API/Using)
- [`<dialog>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/dialog), включая invoker commands и анимацию открытия
- [Using CSS anchor positioning](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Anchor_positioning/Using)
- [CSS view transitions](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/View_transitions)
- [Using the View Transition API](https://developer.mozilla.org/en-US/docs/Web/API/View_Transition_API/Using)
- [View transitions in SPAs](https://web.dev/learn/css/view-transitions-spas)
- [What the heck, z-index??](https://www.joshwcomeau.com/css/stacking-contexts/) — stacking context на примерах
- [Every Layout](https://every-layout.dev/) — раскладка как набор примитивов, без привязки к фреймворку

Платно, если нужен связный курс по каскаду и layout, а не россыпь MDN:

- [CSS for JavaScript Developers](https://www.css-for-js.dev/), Josh Comeau. Курс про устройство layout и каскада для людей, которые пишут интерфейс из JS. Новые API 2024–2026 он покрывает частично, их добивать по MDN выше.

## Готово, когда

Можешь по странице в `practice/` объяснить, почему поповер оказался под диалогом или container query не сработал, не начиная с перебора стилей в DevTools.
