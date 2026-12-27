# Data Storage

::: info
The app uses the current working directory to store all data.
The app creates the folders below automatically at startup. Paths are relative to the working directory.
:::

| Data                                                                 | Subfolder               | Web access                                        |
| -------------------------------------------------------------------- | ----------------------- | ------------------------------------------------- |
| Original captures without any image filters applied                  | /media/camera_original/ | `http://IP:8000/media/camera_original/{filename}` |
| Processed captures (filters applied) and generated images (collages) | /media/processed_full/  | `http://IP:8000/media/processed_full/{filename}`  |
| Configuration files                                                  | /config                 | via REST API                                      |
| Log files                                                            | /log                    | via REST API                                      |
| Userdata, the place to store your frames, fonts, ...                 | /userdata               | via the file explorer in the admin dashboard      |
| Deleted captures (if the recycle folder is enabled)                  | /recycle                | no access                                         |
| Internal database                                                    | /database               | no access                                         |
| Cached media items                                                    | /cache                  | no user access                                    |
| Custom CSS to override default CSS if the file exists                    | /userdata/private.css   | `http://IP:8000/private.css`                      |
