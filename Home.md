Welcome to the devback wiki!

## endpoints

- `/` GET
- `/api/v1/ping` GET
- `/api/v1/messages` GET
- `/api/v1/contacts` GET
- `/api/v1/contacts/:id` GET
- `/api/v1/users/login` POST
- `/api/v1/users/register` POST
- `/api/v1/users/delete` POST
- `/api/v1/users/message` POST
- `/api/v1/users/message/:id` PATCH, DELETE
- `/api/v1/<admin path>/users/messages/:id` PATCH, DELETE
- `/api/v1/<admin path>/users/messages/:id/permanently` DELETE
- `/api/v1/<admin path>/users/messages/:id/restore` POST
- `/api/v1/<admin path>/users/:username` DELETE
- `/api/v1/<admin path>/users/:username/permanently` DELETE
- `/api/v1/<admin path>/users/:username/restore` POST
- `/api/v1/<admin path>/links` GET, POST
- `/api/v1/<admin path>/links/:id` GET, DELETE
- `/api/v1/<admin path>/links/:id/permanently` DELETE
- `/api/v1/<admin path>/links/:id/restore` POST
- `/api/v1/<admin path>/contacts` POST

Если указать параметр `limit=n`, то вернется n+1, если есть возможность загрузки следующей страницы 

---

## `/` 

### GET

Главная страница (ничего нет, кроме ссылки на репозиторий github)

---

## `/api/v1/ping`

### GET

Возвращает информацию о клиенте/сервере

Response:

```json
{
    "code": 401,
    "message": "token is empty",
    "start_time": "2023-07-01T18:51:53.299546155+07:00",
    "uptime": "5m41.59161406s",
    "username": ""
}
```

---

## `/api/v1/messages`

### GET

Возвращает сообщения

Queries:

| **query**       | **value** | **description** |
|-----------------|:---------:|-----------------|
| page            |     0     |                 |
| limit           |     0     | Must be [0-50]  |
| include_deleted |     -     |                 |

Response:

```json
[
    {
        "id": 4,
        "modified_at": "2023-07-01T00:28:05.166958Z",
        "created_at": "2023-07-01T00:28:05.166958Z",
        "username": "admin",
        "content": "admin3",
        "reply_to": null
    },
    {
        "id": 5,
        "modified_at": "2023-07-01T00:28:13.972996Z",
        "created_at": "2023-07-01T00:28:13.972996Z",
        "username": "admin",
        "content": "admin4",
        "reply_to": null
    },
    {
        "id": 6,
        "modified_at": "2023-07-01T00:28:19.668109Z",
        "created_at": "2023-07-01T00:28:19.668109Z",
        "username": "admin",
        "content": "admin5",
        "reply_to": null
    }
]
```
