# Безопасность веба для фронтенда

Речь не о полном пентесте и не о настройке firewall. Здесь — как в браузере выполняется чужой код, как через интерфейс вытаскивают сессию и данные, как подменяют зависимости и виджеты. Сильный фронтенд-разработчик понимает цепочку атаки и знает, что реально лежит в его зоне: разметка, клиентский код, подключённые скрипты, `postMessage`, редиректы из URL.

Часть защиты живёт на сервере (CSRF-токены, заголовки, HttpOnly-куки). Их всё равно нужно понимать, иначе интерфейс случайно обходит то, что бэкенд построил.

У каждого пункта одна пометка:

- 🛠️ можно применить в реальном проекте
- 🧪 стоит отработать отдельно, вне реального проекта

## Что выучить

### Модель доверия в браузере

- [ ] 🛠️ Same-origin policy: что считается одним origin, что разрешено между вкладками и фреймами.
- [ ] 🛠️ Что атакующий может сделать от имени страницы после успешного XSS: DOM, `localStorage`, запросы с куками, которые JS видит.
- [ ] 🛠️ Почему `HttpOnly`, `Secure` и `SameSite` у session-cookie — первая линия, и почему они не спасают от XSS внутри origin.

### Внедрение и выполнение кода (XSS)

- [ ] 🛠️ Reflected, stored и DOM-based XSS: где живёт payload и кто его «сохраняет».
- [ ] 🛠️ DOM XSS: source → sink. Типичные sources (`location`, `postMessage`, storage) и sinks (`innerHTML`, `eval`, `document.write`, `insertAdjacentHTML`, опасные URL в `src` / `href`).
- [ ] 🛠️ Escape on output против sanitization: когда достаточно `textContent`, когда нужен sanitizer (например DOMPurify), почему regex недостаточен.
- [ ] 🛠️ React и эквиваленты: автоэкранирование в JSX не спасает от `dangerouslySetInnerHTML` и от URL в атрибутах.
- [ ] 🛠️ CSP как второй слой: зачем `unsafe-inline` и `unsafe-eval` ломают защиту, что такое strict CSP с nonce или hash.
- [ ] 🛠️ Trusted Types: `require-trusted-types-for` и политики для покрытых sinks. Знать ограничения поддержки в браузерах.

### Действия от имени пользователя без XSS

- [ ] 🛠️ CSRF: браузер сам шлёт куки; опасные `GET`, формы на чужом сайте; роль непредсказуемого токена и SameSite на сервере.
- [ ] 🛠️ Clickjacking: невидимый `iframe`, прикрытые кнопки; `frame-ancestors` / `X-Frame-Options`.
- [ ] 🛠️ `window.postMessage`: почему `targetOrigin: '*'` и приём без проверки `event.origin` открывают XSS и утечки.
- [ ] 🛠️ Open redirect и client-side redirect из query (`next`, `returnUrl`, `redirect_uri`): фишинг и цепочки с OAuth.
- [ ] 🛠️ Prototype pollution и supply chain на уровне «что фронтендер проверяет в зависимостях» — без углубления в RCE на сервере.

### Чужие и подменённые скрипты

- [ ] 🛠️ Supply chain: скомпрометированный npm-пакет, подмена на CDN, analytics и виджеты с полным доступом к origin.
- [ ] 🛠️ Subresource Integrity: `integrity` и `crossorigin` на внешних `script` / `link`.
- [ ] 🛠️ Минимизация сторонних скриптов и self-host критичных библиотек как архитектурное решение.
- [ ] 🛠️ Что даёт и не даёт lockfile, `npm audit`, подписи registry — как привычка перед обновлением зависимостей.

### Заголовки и политики (читать и не ломать)

- [ ] 🛠️ Набор «безопасных по умолчанию» заголовков: CSP, `Referrer-Policy`, `Permissions-Policy`, при необходимости COOP/COEP — кто выставляет и что ломается на фронте, если заголовок ужесточили.
- [ ] 🛠️ CSP Report-Only и `report-uri` / `report-to`: как по отчётам найти реальный sink до enforce.

## Что попрактиковать

- [ ] 🧪 Пройти в [Portswigger Web Security Academy](https://portswigger.net/web-security) тему Cross-site scripting и раздел DOM-based vulnerabilities. Минимум 5 лаб, среди них хотя бы одна DOM XSS (source → sink).
- [ ] 🧪 На своей странице в `practice/` воспроизвести DOM XSS: взять `location.hash` или query, отдать в sink. Потом починить через `textContent` или sanitizer и снова проверить payload.
- [ ] 🧪 Написать два обработчика `message`: один с проверкой `event.origin`, второй без неё. Зафиксировать в `practice/notes.md`, какие данные получает «чужой» origin.
- [ ] 🧪 Clickjacking в песочнице: своя страница-обманка с `iframe` и полупрозрачным overlay. Защита той же страницы через meta/заголовок `frame-ancestors` на локальном dev-сервере, если получится.
- [ ] 🛠️ В реальном проекте составить список всех сторонних `script` (аналитика, виджеты, CDN). Для каждого: зачем нужен, есть ли SRI, можно ли self-host или убрать.
- [ ] 🛠️ В DevTools → Network на проде или staging одного своего приложения: какие security-заголовки приходят, есть ли CSP, насколько она strict (есть ли `unsafe-inline`).
- [ ] 🛠️ Одна целевая правка в реальном проекте по итогам аудита: SRI на внешний скрипт, убрать лишний виджет, заменить unsafe sink, ужесточить проверку `origin` в `postMessage` — одно изменение с коротким обоснованием в PR или в `practice/notes.md`.
- [ ] 🧪 `practice/attack-chain.md` на одну страницу: схема «XSS → кука / токен в storage → запрос от имени пользователя». Без теории «вообще», только шаги, которые ты можешь показать на лабе или демо.

## Материалы

Опорные спецификации и гайды:

- [Cross-site scripting (XSS)](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/XSS) — MDN
- [Clickjacking](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/Clickjacking) — MDN
- [Supply chain attacks](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/Supply_chain_attacks) — MDN
- [Subresource Integrity](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Subresource_Integrity) — MDN
- [Content Security Policy (CSP)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP) — MDN
- [`postMessage`](https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage) — раздел Security concerns
- [Trusted Types API](https://developer.mozilla.org/en-US/docs/Web/API/Trusted_Types_API) — MDN

OWASP Cheat Sheet Series (коротко, по делу):

- [Cross Site Scripting Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- [DOM based XSS Prevention](https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html)
- [Content Security Policy](https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html)
- [Web Frontend Security](https://cheatsheetseries.owasp.org/cheatsheets/Web_Frontend_Security_Cheat_Sheet.html)
- [Unvalidated Redirects and Forwards](https://cheatsheetseries.owasp.org/cheatsheets/Unvalidated_Redirects_and_Forwards_Cheat_Sheet.html)

web.dev / Chrome:

- [Mitigate XSS with a strict CSP](https://web.dev/articles/strict-csp)
- [Content Security Policy (CSP)](https://web.dev/articles/csp)
- [Security headers](https://web.dev/articles/security-headers)
- [SameSite cookies explained](https://web.dev/articles/samesite-cookies-explained)
- [Trusted Types](https://developer.chrome.com/docs/modern-web-guidance/guides/security/trusted-types) — гайд по внедрению

Практика с лабами (бесплатно):

- [Web Security Academy](https://portswigger.net/web-security) — XSS, DOM-based vulnerabilities, CSRF (для понимания механики), clickjacking
- [How to prevent CSRF](https://portswigger.net/web-security/csrf/preventing) — если нужно связать UI и токен в форме

Зависимости:

- [Verifying registry signatures](https://docs.npmjs.com/verifying-registry-signatures/) — npm

Платно не требуется. Книга *The Web Application Hacker's Handbook* — опционально, если захочешь систему после Academy.

## Готово, когда

Ты можешь вслух пройти цепочку «XSS в нашем origin → что утекает без HttpOnly → что остаётся с HttpOnly». Ты закрыл минимум пять лаб Portswigger по XSS/DOM или воспроизвёл и починил свой DOM XSS в `practice/`. В реальном проекте есть список сторонних скриптов и хотя бы одно осознанное усиление по аудиту. В `attack-chain.md` или `notes.md` зафиксирован один провал `postMessage` без проверки origin и его исправление.