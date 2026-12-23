# Synchronize Media Files (since v9)

## Setup the Synchronizer

Since v9 Rclone is added as unified tool to synchronize to several storage types. The [former sync options are described in the legacy section](./synchronizelegacy.md).

| Storage Type                                                      | Description                                                                                                                                                                                                                                           |
| ----------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| FTP                                                               | Great for immediate online backups. Also very simple to set up QR code sharing if the uploaded files are made automatically accessible via HTTPS by the service provider.                                                                             |
| Nextcloud                                                         | Could be a good option if the media shall be made accessible in a gallery provided by Nextcloud. The photobooth-app's included sharepage cannot be set up automatically in this scenario.                                                             |
| S3                                                                | S3 object stores are available from many cloud infrastructure providers. It works well but needs a CDN in front of the bucket for HTTPS and full sharepage functionality. Depending on the provider the costs can be as low as a few cents per month. |
| local filesystem                                                  | This type is used for data duplication only, not intended to be used to share QR codes.                                                                                                                                                               |
| [other, see rclone overview](https://rclone.org/overview/) custom |                                                                                                                                                                                                                                                       |

The general procedure to set up synchronization is as follows. A full example using an FTP/HTTPS server is described in the next chapter.

- In the Admin Center go to Configuration → Synchronizer → Set Enabled to on, save config and apply.
- Rclone is started in the background during the app's runtime, you can access the Rclone web-ui on the same device browsing to <http://localhost:5573>.
- Configure a remote in Rclone. There are many storage types supported, please see the Rclone+Service provider documentation on how to set up. The remotes can be configured easily in Rclone's web-ui.
- After having the remote configured, in the app's synchronization configuration, add the newly created remote name.
- Save the configuration.
- Take a picture and check the logs for issues during uploading.
- If there are no errors, double-check on the service provider's website, that all media files have been uploaded as expected.

## Reference Setups

::: info

The following describes how to set up the file synchronization using Rclone. It is a prerequisite to allow for [QR code sharing to be set up separately](./qrshareservice.md).
:::

All targets that Rclone supports can be used. Some might work better than others, and not all setups are described here.
The most straightforward way to allow for QR code shares is probably FTP on a shared webspace that supports HTTPS (shared webhosting).

As an example, a setup using an FTP server is described in the following sections. For all supported services see the [rclone overview](https://rclone.org/overview/).

### Rclone Remote Setup

::: info Assumptions for the FTP-Server setup example

- FTP-Server: `ftpserver.example.com`
- FTP-Subdir: `/photos/`
- HTTP-URL: `https://photos.example.com/`,
- Verified: Files uploaded to the folder `photos` on the FTP-Server are available at `https://photos.example.com/`

:::

#### Rclone Configuration

With the photobooth-app started, open a browser on the same device running the photobooth-app and browse to <http://localhost:5573>.
It should display the Rclone WebUI Dashboard. You can use it to administer all Rclone related aspects of the synchronization, such as creating/modifying remotes and monitoring Rclone's status.

![example to configure ftp server in the rclone webui](./assets/synchronizer-rclone-config-ftp.png)

The result is an entry in the rclone config similar as follows, given for your reference here:

::: code-group

```ini [~/photobooth-data/config/rclone.conf]
[ftp-server]
type = ftp
host = ftpserver.example.com
pass = GP**************BqKY5
```

:::

After the configuration is finished, please ensure in the Rclone WebUI → Explorer that the remote loads properly.
If you encounter issues, please search the internet for how to set up Rclone remotes properly.

#### App Configuration

::: danger
The app will delete unknown files from the target without further confirmation. Double check to choose the correct subdir as target!
The app needs exclusive access to the folder! It is recommended to lock the ftp-server login credentials to a specific folder only to avoid any data loss and data leakage because the credentials are only obfuscated by Rclone in its configuration file.
:::

Next step is to tell the photobooth-app to use the remote configured. In the admin center go to the synchronization configuration and add a new remote to the list:

![example to configure ftp server in the app](./assets/synchronizer-app-config-ftp.png)

It's recommended to enable all synchronization types usually:

- `Enable Immediate Sync` to upload new/modified media files directly - a prerequisite for QR code sharing.
- `Enable Regular Sync` to check every 5 minutes (default) if any files need to be synchronized. If the internet connection is weak and an immediate upload failed, this could help to ensure a consistent state on the remote. Also, this option is useful for backup copies.
- `Enable Sharepage Sync` to copy the sharepage to the remote. If you want to use the sharepage, enable this, otherwise disable. Find [more details in the description of sharing via QR codes](./qrshareservice.md)

#### Generate QR Codes

Want to display QR codes in the gallery for a remote?
Check the [separate description how to generate QR codes](./qrshareservice.md)

### Local Filesystem

Synchronizing to the local filesystem could be used to copy data to external USB drives to back up the media files.

#### Rclone Setup (Local)

For a local target, there is no setup in rclone required.

#### Synchronizer Setup (Local)

To tell the app to copy to a local folder, set the remote to "/". In the admin center go to the synchronization configuration and add a local folder to the list. The subdir is interpreted as an absolute path, here `/tmp/localsync` in the example.

::: danger

The app will delete unknown files from the target without further confirmation. Double check to choose the correct subdir as target!
:::

![example to configure local copy in the app](./assets/synchronizer-app-config-local.png)
