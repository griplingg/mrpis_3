# Рецензии и комментарии

[← К разделу API](README.md)

## Комментарии (`comment-controller`)

Комментарии пишут все авторизованные пользователи на странице фильма.

| Метод | Путь | Описание | Входные данные |
|:--|:--|:--|:--|
| `GET` | `/comment/movie/{movieId}` | комментарии к фильму | query: `page` |
| `POST` | `/comment/movie/{movieId}` | добавить комментарий | `content` |
| `PATCH` | `/comment/{commentId}` | редактировать свой комментарий | `content` |
| `DELETE` | `/comment/{commentId}` | удалить свой комментарий | — |

```json
{ "content": "Отличная операторская работа!" }
```

## Рецензии (`review-controller`)

Создавать и публиковать рецензии могут пользователи с ролью «Рецензент» и администраторы.
Рецензия сохраняется как **черновик** или **опубликована** (поле `isPublish`).

| Метод | Путь | Описание |
|:--|:--|:--|
| `GET` | `/reviews` | все рецензии (`query`, `sortBy`, `sortOrder`, `page`, `size`) |
| `POST` | `/reviews` | написать рецензию |
| `GET` | `/reviews/{id}` | страница рецензии |
| `PATCH` | `/reviews/{id}` | редактировать (`EditReviewRequest`) |
| `DELETE` | `/reviews/{id}` | удалить |
| `POST` | `/reviews/{id}/like` | поставить лайк |
| `GET` | `/reviews/my` | мои рецензии |
| `GET` | `/reviews/my/liked` | рецензии, которые мне понравились |
| `GET` | `/reviews/user/{userId}` | рецензии пользователя |
| `GET` | `/reviews/user/{userId}/liked` | понравившиеся пользователю рецензии |
| `GET` | `/reviews/movie/{movieId}` | рецензии к фильму |
| `GET` | `/reviews/top10` | топ-10 по числу лайков |

Пример тела `POST /reviews`:

```json
{
  "movieId": 301,
  "title": "Тихий шедевр",
  "content": "Текст рецензии...",
  "isPublish": false
}
```


