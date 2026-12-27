# Data Storage

The app creates these folders in its working directory at startup. Always start the app from the same directory. To download original files or a ZIP archive, use [Admin Center → Files](./bulktransferfiles.md#admin-center-files).

| Path relative to the working directory | Contents |
| --- | --- |
| `media/camera_original/` | Original camera captures |
| `media/processed_full/` | Processed captures and generated media such as collages |
| `config/` | App and plugin settings |
| `log/` | Log files |
| `userdata/` | Custom frames, fonts and other assets |
| `recycle/` | [Originals retained after gallery deletion](../setup/configuration/admincenter.md#what-happens-to-deleted-photos) when recycling is enabled |
| `database/` | Internal database |
| `cache/` | Cached media representations |
| `tmp/` | Temporary files |

To [customize the theme](./customizetheme.md), create `userdata/private.css`. The app serves it at `http://IP:8000/private.css`.

## Open a processed item in a browser

Use `http://IP:8000/media/full/{mediaitem_id}`. Replace `IP` with the photobooth's hostname or IP address and `{mediaitem_id}` with the item's UUID from `GET /api/mediacollection/`. Replace `full` with `preview` or `thumbnail` for a smaller version.

The app's media route uses IDs and serves processed items. Paths such as `media/processed_full/{filename}` in the [QR sharing examples](../setup/configuration/qrshareservice.md) refer to files on a separate web server after synchronization.
