# REST API

The photobooth-app comes with a Vue3 frontend.
The frontend relies on the REST-API provided by Python/FastAPI. This way, the frontend interacts with the underlying hardware, all through the REST-API to stream a live video, trigger captures and share media files.

If you want to add your own solutions to trigger a capture externally or request status information from the photobooth-app, there is a Swagger UI available. All exposed endpoints are documented in the Swagger-UI and you can easily tinker around in the interactive documentation.

Each action is addressed by its ID, which you can copy in the [action editor](../setup/configuration/actions.md#actions). Examples:

| Request                                             | Effect                                     |
| --------------------------------------------------- | ------------------------------------------ |
| `GET /api/actions/{action_id}`                      | Start a capture action                     |
| `POST /api/share/actions/latest/{action_id}`        | Share or print the latest media item       |
| `POST /api/share/actions/{mediaitem_id}/{action_id}` | Share or print a certain media item        |
| `GET /api/processing/confirm`, `reject`, `abort`    | Control the running job                    |

The Swagger-UI is available on the same device as the app: [http://localhost:8000/api/doc](http://localhost:8000/api/doc). To open it from another device, replace `localhost` with the hostname/IP of the device running the app.

![swagger-ui rest api for the photobooth-app](../assets/reference/rest-api.png){ width="600" }
