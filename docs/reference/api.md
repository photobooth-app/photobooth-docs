# REST API

Use the REST API to stream live video, trigger captures, check the app's status or share media. The Vue 3 frontend uses the same API, which runs on Python and FastAPI.

Open [Swagger UI](http://localhost:8000/api/doc) on the photobooth to browse and test all endpoints. From another device, replace `localhost` with the photobooth's hostname or IP address.

Each action is addressed by its ID, which you can copy in the [action editor](../setup/configuration/actions.md#actions). Examples:

| Request                                             | Effect                                     |
| --------------------------------------------------- | ------------------------------------------ |
| `GET /api/actions/{action_id}`                      | Start a capture action                     |
| `POST /api/share/actions/latest/{action_id}`        | Share or print the latest media item       |
| `POST /api/share/actions/{mediaitem_id}/{action_id}` | Share or print a certain media item        |
| `GET /api/processing/confirm`, `reject`, `abort`    | Control the running job                    |

For job control, replace `confirm` in the last row with `reject` or `abort` as needed.

![swagger-ui rest api for the app](../assets/reference/rest-api.png){ width="600" }
