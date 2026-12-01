# Доступность по спецификации

UI-kit прячет виджеты, а сгенерированный код охотно ставит `aria-*`, которые не совпадают с поведением. Здесь доступность как спецификация взаимодействия: имя, роль, клавиатура, дерево доступности.

У каждого пункта одна пометка:

- 🛠️ можно применить в реальном проекте
- 🧪 стоит отработать отдельно, вне реального проекта

## Что выучить

- [ ] 🛠️ Имя, роль, значение. Как браузер собирает accessible name.
- [ ] 🛠️ Дерево доступности в DevTools и чем оно отличается от DOM.
- [ ] 🛠️ Когда хватает нативного элемента (`button`, `a`, `dialog`, `input`) и когда ARIA начинает врать.
- [ ] 🛠️ Клавиатурный интерфейс: roving tabindex, что делает Tab, а что — стрелки.
- [ ] 🛠️ Dialog (modal): фокус внутрь, цикл Tab, Escape, возврат фокуса, `aria-modal` только если диалог и правда модальный.
- [ ] 🛠️ Tabs: `tablist`, `tab`, `tabpanel`, стрелки против Tab, `aria-selected`, `aria-controls`.
- [ ] 🛠️ Listbox: `option`, одиночный и множественный выбор, что listbox не умеет (ссылки и кнопки внутри option).
- [ ] 🛠️ Combobox: поле и popup, editable и select-only, `aria-expanded`, `aria-activedescendant` или фокус на option.
- [ ] 🛠️ Как проверять: только клавиатура, дерево доступности, один проход скринридером. axe как подсказка, не как вердикт.
- [ ] 🛠️ `prefers-reduced-motion` как часть доступности движения, в связке с view transitions из первого блока.

## Что попрактиковать

Довести виджеты из `01-css-html-platform/practice/` или собрать заново в `03-accessibility/practice/`. Цель — поведение из APG, а не внешний вид.

- [ ] 🧪 Dialog: фокус при открытии на элемент внутри, Tab не выходит наружу, Escape закрывает, фокус возвращается на кнопку, которая открыла.
- [ ] 🧪 Tabs на четыре панели. Стрелки двигают вкладку, Tab уходит в панель, неактивные панели не попадают в Tab-порядок.
- [ ] 🧪 Listbox с одиночным выбором и клавиатурой по APG.
- [ ] 🛠️ Editable combobox: ввод фильтрует список, стрелки двигают активный пункт, Enter выбирает, Escape закрывает popup и возвращает фокус в поле.
- [ ] 🛠️ Для каждого виджета снимок дерева доступности и короткий чеклист в `practice/rubric.md`: имя, роль, состояние, клавиши. Этот чеклист потом используется в блоке 5.
- [ ] 🛠️ Один проход VoiceOver (macOS) по combobox. Записать, что объявляется при открытии и при смене пункта.

## Материалы

Спецификация поведения:

- [ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/)
- [Keyboard interface](https://www.w3.org/WAI/ARIA/apg/practices/keyboard-interface/)
- [Dialog (Modal)](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/)
- [Tabs](https://www.w3.org/WAI/ARIA/apg/patterns/tabs/)
- [Listbox](https://www.w3.org/WAI/ARIA/apg/patterns/listbox/)
- [Combobox](https://www.w3.org/WAI/ARIA/apg/patterns/combobox/)
- [Accessibility tree](https://developer.mozilla.org/en-US/docs/Glossary/Accessibility_tree)

Разборы, когда ARIA не нужен:

- [Inclusive Components](https://inclusive-components.design/), Heydon Pickering. Tabs, menus, dialogs как решения, а не как роли.
- [Adrian Roselli](https://adrianroselli.com/) — блог. Искать разборы конкретных ролей перед тем, как ставить `role` руками.

Платно, если нужен один связный курс вместо APG:

- [Practical Accessibility](https://practical-accessibility.today/), Sara Soueidan. Семантика, дерево доступности, скринридер и оценка чужой, в том числе сгенерированной, вёрстки.

## Готово, когда

Combobox и dialog проходятся с клавиатуры без мыши, в дереве доступности у них честные имя и роль, и в `practice/rubric.md` есть проверки, по которым можно отклонить чужую реализацию.
