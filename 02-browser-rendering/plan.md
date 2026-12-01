# Как браузер собирает кадр

Производительность на работе всплывает точечно. Здесь собирается модель кадра: что браузер считает, что рисует и что можно не трогать.

У каждого пункта одна пометка:

- 🛠️ можно применить в реальном проекте
- 🧪 стоит отработать отдельно, вне реального проекта

## Что выучить

- [ ] 🛠️ Путь кадра: style, layout, paint, composite. Что из этого повторяется при каждом изменении.
- [ ] 🛠️ Invalidation: браузер пересчитывает не всю страницу, а помеченные куски. Где это видно в трейсе.
- [ ] 🛠️ Main thread и compositor thread. Какие свойства анимируются на композиторе (`transform`, `opacity`) и какие заставляют layout.
- [ ] 🛠️ Бюджет кадра: 16 мс при 60 Гц, long task, dropped frame.
- [ ] 🛠️ Принудительный layout: чтение геометрии сразу после записи стиля.
- [ ] 🛠️ Слои: что создаёт слой, чем слой помогает и чем память слоя вредит.
- [ ] 🛠️ `content-visibility` и CSS containment: когда браузер имеет право пропустить layout и paint поддерева.
- [ ] 🛠️ `will-change` как редкая подсказка, а не стиль по умолчанию.
- [ ] 🛠️ Как читать Performance panel: Main, Layout, Paint, Composite, long tasks.
- [ ] 🛠️ Rendering tools в DevTools: paint flashing, layout shift borders, layer borders.

## Что попрактиковать

Демка в `practice/`, несколько тысяч строк и одна анимация. Чужие рабочие экраны не профилировать.

- [ ] 🧪 Снять трейс «до»: скролл списка и бесконечная анимация ширины или `top` у бейджа.
- [ ] 🧪 Записать, какой участок трейса фиолетовый (layout) и какой зелёный (paint).
- [ ] 🧪 Один осознанный фикс: `content-visibility: auto` на пунктах списка или перенос анимации на `transform`.
- [ ] 🧪 Трейс «после» и полстраницы `practice/notes.md`: что было узким местом, какое изменение его сняло, что трейс показывает теперь.
- [ ] 🧪 Отдельный мини-пример forced layout: цикл «прочитал `offsetHeight`, записал стиль». Убрать его и увидеть разницу в трейсе.

## Материалы

- [Life of a Pixel](https://www.youtube.com/watch?v=K2QHdgAKP-s), Steve Kobes. Весь пайплайн Chromium от контента до пикселя, около 45 минут. Указатель на слайды лежит в [дизайн-документах Chromium](https://www.chromium.org/developers/design-documents/).
- [Understanding the critical path](https://web.dev/learn/performance/understanding-the-critical-path) — первые шаги рендера.
- [Learn Performance](https://web.dev/learn/performance/) — курс web.dev, идти выборочно по рендеру, а не по сети.
- [content-visibility](https://web.dev/articles/content-visibility)
- [CSS containment](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Containment)
- [Tasks, microtasks, queues and schedules](https://jakearchibald.com/2015/tasks-microtasks-queues-and-schedules/), Jake Archibald. Нужен, чтобы отличать работу кадра от работы очереди задач.
- [Performance panel](https://developer.chrome.com/docs/devtools/performance/overview) — как снимать и читать запись.
- [High-performance animations](https://web.dev/articles/animations-guide) — какие свойства дёргать, чтобы остаться на композиторе.

## Готово, когда

По двум трейсам своей демки можешь сказать, ушёл ли кадр в layout или остался на композиторе, и почему выбранный фикс это изменил.
