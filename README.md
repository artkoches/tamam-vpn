# TAMAM VPN — Telegram Mini App

Лёгкий личный кабинет клиента VPN для Telegram Mini App.

- `index.html` — интерфейс кабинета (трафик, срок, подписка, QR, подключение в Happ).
- `telegram-web-app.js` — официальный скрипт Telegram WebApp (лежит локально, чтобы не зависеть от telegram.org).
- API-запросы идут на `https://tamam-vpn.netlify.app/api/*` (прокси на Cloudflare Worker, который проверяет Telegram initData и читает данные из 3x-ui).

Секретов в репозитории нет. Исходники проекта: локальная папка `tamam-vpn-miniapp`.
