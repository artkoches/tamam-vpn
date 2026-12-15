# TAMAM VPN — Telegram Mini App

Лёгкий личный кабинет клиента VPN для Telegram Mini App (`@tamamvpn_bot`).

## Что умеет

- Автоматически определяет клиента по Telegram `initData` (проверка HMAC-SHA256 на Worker).
- Показывает статус, трафик (загружено / скачано / остаток), срок действия, онлайн-статус.
- Кнопка «Подключить VPN»: Happ (`happ://add/...`), копирование ссылки, QR-код.
- Если Telegram-аккаунт ещё не привязан к клиенту — можно один раз вставить ссылку подписки, она сохранится в `localStorage`.
- Цифровой QR-генератор и официальный `telegram-web-app.js` лежат локально (не зависят от telegram.org, который может быть недоступен из РФ).

## Архитектура

```text
Telegram (@tamamvpn_bot, menu button «VPN»)
        |
        v
GitHub Pages: https://artkoches.github.io/tamam-vpn/   (статика: index.html + telegram-web-app.js)
        |
        |  fetch(API_BASE + /api/...)
        v
Netlify: https://tamam-vpn.netlify.app/api/*           (_redirects -> прокси)
        |
        v
Cloudflare Worker: tamam-vpn.artkoches.workers.dev      (CORS, проверка initData, Bearer-токен панели)
        |                                   \
        v                                    v
3x-ui panel API (clients/get/tgId)     3x-ui subscription server (fastedge.biz)
```

- `src/worker.template.js` — код Cloudflare Worker (API `/api/me`, `/api/sub`, `/health`).
- `src/app.html`, `src/app.css`, `src/app.js` — фронтенд; `scripts/build.mjs` собирает всё в `dist/`.
- Секреты (`BOT_TOKEN`, `PANEL_API_TOKEN`) хранятся только в Cloudflare Worker bindings (`secret_text`), не в коде и не в репозитории.

## Сборка

```bash
npm run build
```

## Деплой

1. **Worker** (Cloudflare API): загрузить `dist/worker.js` как модуль `tamam-vpn`, привязать секреты `BOT_TOKEN` и `PANEL_API_TOKEN`.
2. **Netlify** (site `tamam-vpn`): задеплоить `index.html`, `telegram-web-app.js`, `_redirects` (проксирует `/api/*` на Worker, т.к. `workers.dev` может быть недоступен из РФ).
3. **GitHub Pages** (репозиторий `artkoches/tamam-vpn`): `index.html`, `telegram-web-app.js`, `.nojekyll`.
4. **Telegram**: `setChatMenuButton` для `@tamamvpn_bot` → `web_app` URL `https://artkoches.github.io/tamam-vpn/`.

## Привязка клиентов

- Клиент видит кабинет автоматически, если в 3x-ui у клиента заполнен Telegram ID (`tgId`) — например, через инвайт-ссылку встроенного бота 3x-ui или вручную в карточке клиента.
- Либо клиент вставляет свою ссылку подписки в приложение — она сохраняется на устройстве.

## Секреты

Не коммитить: токен бота, API-токен панели, Netlify PAT, Cloudflare OAuth-токены. Для локальной разработки используйте `.dev.vars` (см. `.dev.vars.example`).
