# Пользователи и подписки

[← К разделу API](README.md)

Эндпоинты контроллера `user-controller`. Поля, помеченные *(admin)*, доступны только администратору.

## Профиль

| Метод | Путь | Описание | Входные данные |
|:--|:--|:--|:--|
| `GET` | `/users/me` | мой профиль | — |
| `PATCH` | `/users/me` | редактировать профиль | `username`, `email`, `aboutMe` |
| `PATCH` | `/users/me/avatar` | сменить аватар | multipart: `file` |
| `DELETE` | `/users/me/delete-profile` | удалить свой профиль | — |
| `GET` | `/users/id/{id}` | профиль по id | — |
| `GET` | `/users/{username}` | профиль по имени | — |
| `GET` | `/users` | список пользователей | `query`, `sortOrder`, `page`, `size` |

Пример тела `PATCH /users/me`:

```json
{
  "username": "cinema_fan",
  "email": "fan@example.com",
  "aboutMe": "Люблю нуар и европейское кино"
}
```

## Подписки на пользователей

| Метод | Путь | Описание |
|:--|:--|:--|
| `POST` | `/users/follow/{id}` | подписаться |
| `DELETE` | `/users/follow/{id}` | отписаться |
| `GET` | `/users/me/followers` | мои подписчики |
| `GET` | `/users/me/followings` | мои подписки |
| `GET` | `/users/{username}/followers` | подписчики пользователя |
| `GET` | `/users/{username}/followings` | подписки пользователя |

## Администрирование *(admin)*

| Метод | Путь | Описание | Входные данные |
|:--|:--|:--|:--|
| `PATCH` | `/users/id/{id}` | изменить профиль пользователя | `username`, `email`, `aboutMe` |
| `PATCH` | `/users/id/{id}/avatar` | сменить аватар пользователя | multipart: `file` |
| `PATCH` | `/users/{id}/role` | назначить роль | `role`: `USER` или `REVIEWER` |
| `DELETE` | `/users/id/{id}/delete-profile` | удалить учётную запись | — |

## Замечания для клиента

- Загрузка аватара выполняется отдельным запросом, а не вместе с остальными полями профиля.
- Удаление аккаунта необратимо — перед запросом клиент обязан показать *подтверждение*.
- Администраторские эндпоинты вызываются только из экрана управления пользователями.
