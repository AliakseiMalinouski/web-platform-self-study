# Система типов TypeScript

На работе TypeScript проверяет модели и контракты. Здесь система типов как язык, на котором проектируют API и читают чужой, в том числе сгенерированный, тип.

У каждого пункта одна пометка:

- 🛠️ можно применить в реальном проекте
- 🧪 стоит отработать отдельно, вне реального проекта

## Что выучить

- [ ] 🛠️ Сужение: `typeof`, `in`, предикаты, discriminated unions, exhaustiveness через `never`.
- [ ] 🛠️ Generics: зачем параметр, где вывод ломается и тип становится `unknown` или `any`.
- [ ] 🛠️ Conditional types и distributive conditional types. Когда голый `T extends ...` разъезжается по union.
- [ ] 🛠️ `infer`: достать тип из функции, промиса, массива, шаблонной строки.
- [ ] 🛠️ Mapped types: `keyof`, модификаторы `?` и `readonly`, переименование ключей.
- [ ] 🛠️ Template literal types.
- [ ] 🛠️ `satisfies`: проверить форму и не размыть литералы.
- [ ] 🛠️ Variance на практическом уровне: почему callback принимает более широкий аргумент, и что меняют аннотации `in` / `out`.
- [ ] 🛠️ Дыры, через которые сгенерированный код проходит `tsc`: индексная сигнатура, `any` в дженерике, утверждение `as`.

## Что попрактиковать

- [ ] 🧪 [type-challenges](https://github.com/type-challenges/type-challenges): 20 задач уровня medium. Каждую, которую решил, уметь объяснить вслух. Решение без объяснения не считается.
- [ ] 🧪 5 задач уровня hard из того же репозитория. Если задача не идёт час, смотреть разбор и переписывать своим типом, а не копировать.
- [ ] 🧪 Параллельно, если удобнее курсом, чем задачами: упражнения из [type-transformations-workshop](https://github.com/total-typescript/type-transformations-workshop) и [advanced-patterns-workshop](https://github.com/total-typescript/advanced-patterns-workshop).
- [ ] 🧪 В `practice/` маленький API combobox без UI: пропсы, где нет `onSelect` — ошибка компиляции, произвольный лишний `aria-*` не проходит, а известный набор (`aria-expanded`, `aria-controls`) проходит. Тип лежит рядом с коротким комментарием, какую дыру он закрывает.

## Материалы

Бесплатно:

- [Type Challenges](https://github.com/type-challenges/type-challenges)
- [Creating Types from Types](https://www.typescriptlang.org/docs/handbook/2/types-from-types.html)
- [Conditional Types](https://www.typescriptlang.org/docs/handbook/2/conditional-types.html)
- [Mapped Types](https://www.typescriptlang.org/docs/handbook/2/mapped-types.html)
- [Template Literal Types](https://www.typescriptlang.org/docs/handbook/2/template-literal-types.html)
- [Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html)
- [Optional variance annotations](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-7.html#optional-variance-annotations-for-type-parameters)
- [Type Transformations Workshop](https://github.com/total-typescript/type-transformations-workshop)
- [Advanced Patterns Workshop](https://github.com/total-typescript/advanced-patterns-workshop)

Платно, видео к тем же упражнениям:

- [Total TypeScript](https://www.totaltypescript.com/), Matt Pocock. Имеет смысл, когда задача medium уже не щёлкается по handbook.

## Готово, когда

Двадцать medium и пять hard объясняются вслух, а тип пропсов в `practice/` не компилируется, если выкинуть обязательный колбэк или подсунуть произвольный ARIA-атрибут.
