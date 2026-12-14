# Подборки

[← К разделу API](README.md)

Подборка — тематический список фильмов с названием, описанием и обложкой.
Подборка может быть публичной (`isPublic`) или личной.

## Основные операции

| Метод | Путь | Описание | Входные данные |
|:--|:--|:--|:--|
| `GET` | `/compilations` | публичные подборки | `query`, `sortBy` (`title`/`popularity`), `sortOrder`, `page`, `size` |
| `POST` | `/compilations` | создать подборку | multipart: `title`, `description`, `isPublic`, `cover` |
| `GET` | `/compilations/{id}` | страница подборки со списком фильмов | — |
| `PATCH` | `/compilations/{id}` | изменить название и описание | `UpdateCompilationRequest` |
| `PATCH` | `/compilations/{id}/cover` | обновить обложку | multipart: `file` |
| `DELETE` | `/compilations/{id}` | удалить подборку | — |
| `GET` | `/compilations/top10` | топ-10 по лайкам | — |

## Фильмы в подборке

| Метод | Путь | Описание |
|:--|:--|:--|
| `POST` | `/movies/{id}/compilations` | добавить фильм в выбранные подборки (`compilationIds`) |
| `DELETE` | `/compilations/{compilationId}/movie/{movieId}` | убрать фильм из подборки |

## Лайки и подписки

| Метод | Путь | Описание |
|:--|:--|:--|
| `POST` | `/compilations/{id}/like` | поставить лайк |
| `POST` | `/compilations/{id}/subscribe` | подписаться на подборку |
| `DELETE` | `/compilations/{id}/subscribe` | отписаться |

## Списки подборок

| Метод | Путь | Описание |
|:--|:--|:--|
| `GET` | `/compilations/my` | мои подборки |
| `GET` | `/compilations/my/subscriptions` | подборки, на которые я подписан |
| `GET` | `/compilations/my/liked` | понравившиеся мне подборки |
| `GET` | `/compilations/user/{userId}` | подборки пользователя |
| `GET` | `/compilations/user/{userId}/subscriptions` | подписки пользователя на подборки |
| `GET` | `/compilations/user/{userId}/liked` | понравившиеся пользователю подборки |

## Замечания

- Эндпоинт добавления фильма в подборки находится в контроллере фильмов (ПУКФ), но используется из интерфейса подборок.
- Обложка отправляется как файл, поэтому форма создания подборки отправляется в формате `multipart/form-data`.
- В старой версии API для снятия лайка с подборки отдельного эндпоинта не описано — требует уточнения.
