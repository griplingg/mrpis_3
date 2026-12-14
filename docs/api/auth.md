# Аутентификация

[← К разделу API](README.md)

Эндпоинты контроллера `auth-controller`. Доступны без токена.

| Метод | Путь | Описание |
|:--|:--|:--|
| `POST` | `/auth/register` | регистрация |
| `POST` | `/auth/login` | вход |
| `POST` | `/auth/refreshToken` | обновление токена доступа |

## Регистрация

`POST /auth/register`

| Поле | Тип | Ограничения |
|:--|:--|:--|
| `username` | string | 3–50 символов, уникально |
| `email` | string | корректный формат, уникально |
| `password` | string | не менее 8 символов |

```json
{
  "username": "cinema_fan",
  "email": "fan@example.com",
  "password": "strongPass1"
}
```

Ответ — строка с результатом операции. Новому пользователю назначается роль «Пользователь».

## Вход

`POST /auth/login`

```json
{
  "login": "cinema_fan",
  "password": "strongPass1"
}
```

Ответ — `JwtAuthenticationDto`:

```json
{
  "token": "<access-token>",
  "refreshToken": "<refresh-token>"
}
```

## Обновление токена

`POST /auth/refreshToken`

```json
{ "refreshToken": "<refresh-token>" }
```

Ответ — новый `JwtAuthenticationDto`.

## Как это использует клиент

1. После входа приложение сохраняет обе строки в *защищённом хранилище* устройства (предложение: Keychain на iOS, Keystore на Android).
2. Каждый защищённый запрос отправляется с токеном доступа.
3. Если сервер вернул `401`, клиент один раз пробует обновить токен через `/auth/refreshToken` и повторяет запрос.
4. Если обновление не удалось — сеанс завершается, пользователь возвращается на экран входа.
5. Выход из системы — удаление токенов на устройстве.
