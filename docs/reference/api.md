# REST API

Use the REST API to stream live video, trigger captures, check the app's status or share media. The Vue 3 frontend uses the same API, which runs on Python and FastAPI.

Open [Swagger UI](http://localhost:8000/api/doc) on the photobooth to browse and test all endpoints. From another device, replace `localhost` with the photobooth's hostname or IP address.

Use a capture action ID from [Actions](../setup/configuration/actions.md#actions) for capture requests and a [share action](../setup/configuration/share_print.md) ID for sharing or printing. For `{mediaitem_id}`, use the `id` field from the media collection.

| Request | Effect |
| --- | --- |
| `GET /api/actions/{action_id}` | Start a capture action |
| `GET /api/mediacollection/` | List up to 500 items per request. Use `offset` and `limit` to page through results. |
| `POST /api/share/actions/latest/{action_id}` | Share or print the latest media item |
| `POST /api/share/actions/{mediaitem_id}/{action_id}` | Share or print a specific media item |
| `GET /api/processing/confirm` | Continue the job (also available as `/api/processing/next`) |
| `GET /api/processing/reject` | Reject the current capture |
| `GET /api/processing/abort` | Abort the job |

A job control request returns HTTP 409 if the app isn't waiting for that input.

![swagger-ui rest api for the app](../assets/reference/rest-api.png){ width="600" }
