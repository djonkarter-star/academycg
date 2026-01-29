# AcademyCG - Online Courses Platform

Платформа для онлайн-курсов по компьютерной графике.

## Структура проекта

- `/backend` - Backend API на Node.js
- `/frontend` - Frontend приложение на React (будет добавлено позже)

## Основные функции

- Регистрация и авторизация пользователей
- Система подписки с оплатой через ЮKassa
- Доступ к видеоурокам
- Интеграция с Telegram ботом
- Личный кабинет пользователя

## Технологии

- Backend: Node.js, Express, MongoDB
- Frontend: React, TailwindCSS
- Платежи: ЮKassa
- Бот: Telegram Bot API

## Telegram WebApp и SSL

Если в Telegram WebApp появляется предупреждение `net::ERR_CERT_COMMON_NAME_INVALID`,
это значит, что TLS-сертификат не соответствует домену (CN/SAN).
Чтобы исправить проблему:

- Выпустите сертификат, который включает домен, указанный в WebApp
  (например, `academycg.online` и/или `www.academycg.online`).
- Либо используйте домен/поддомен, для которого сертификат уже валиден.
- Проверьте, что DNS A/AAAA записи указывают на сервер с этим сертификатом.

В backend можно задать `PUBLIC_BASE_URL` в `.env`, чтобы ссылки (например,
`return_url` для платежей) использовали корректный домен.