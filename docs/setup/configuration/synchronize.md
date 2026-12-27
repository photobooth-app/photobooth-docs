# Synchronize Media Files (since v9)

## Set up the Synchronizer {#setup-the-synchronizer}

The Synchronizer uses Rclone to copy media files to a local drive or an online service. In Rclone, a **remote** is a named connection to a storage location.

| Destination | Best for | Setup notes |
| --- | --- | --- |
| FTP | Online backups and QR codes | Choose a host that serves uploaded files over HTTPS. |
| Nextcloud | Sharing through a Nextcloud gallery | The app can't set up its sharepage automatically here. |
| S3 | Object storage | Use a CDN in front of the bucket for HTTPS and full sharepage support. Costs vary by provider. |
| [Local folder](#local-filesystem) | Backups on a USB drive | Local copies alone don't provide QR code sharing. |
| [Other Rclone providers](https://rclone.org/overview/) | Existing storage accounts | Check your provider's setup instructions. |

1. In the Admin Center, go to **Configuration → Synchronizer → Common**, turn on **Enabled** and save.
2. For online storage, open the [Rclone dashboard](http://localhost:5573) on the photobooth and create a remote. For local storage, skip this step.
3. Add the remote name or local folder to the app's synchronization settings. Choose a dedicated destination folder. **The app deletes unknown files from that folder without confirmation.**
4. Save the settings and take a test photo.
5. Check the logs for errors and verify that the photo appears at the destination.

## Reference Setups

The FTP example uses shared web hosting with HTTPS. Once synchronization works, [set up QR code sharing](./qrshareservice.md) if you want guests to download photos.

### Rclone Remote Setup

::: info Assumptions for the FTP server setup example

- FTP server: `ftpserver.example.com`
- FTP subdirectory: `/photos/`
- HTTPS URL: `https://photos.example.com/`
- Verified: Files uploaded to the folder `photos` on the FTP server are available at `https://photos.example.com/`

:::

#### Rclone Configuration

With the app running, open <http://localhost:5573> on the photobooth. In the Rclone dashboard, create an FTP remote using the settings above.

![example to configure ftp server in the rclone webui](./assets/synchronizer-rclone-config-ftp.png)

The result is an entry in the rclone config similar to the following example:

::: code-group

```ini [~/photobooth-data/config/rclone.conf]
[ftp-server]
type = ftp
host = ftpserver.example.com
pass = GP**************BqKY5
```

:::

In the Rclone dashboard, open **Explorer** and select the remote. If you can't browse its files, check the connection settings against your provider's instructions.

#### App Configuration

::: danger
The app will delete unknown files from the target without further confirmation. Double-check that you've chosen the correct target subdirectory!
Give the app exclusive access to this folder. Restrict the FTP account to this folder as well. Rclone only obfuscates the credentials in its configuration file.
:::

In the Admin Center, go to **Configuration → Synchronizer** and add the remote you created in Rclone.

![example to configure ftp server in the app](./assets/synchronizer-app-config-ftp.png)

Choose which sync options to enable.

- **Enable Immediate Sync** uploads new or changed files right away. QR code sharing requires this option.
- **Enable Regular Sync** checks for changes every five minutes by default. This helps recover missed uploads after a connection drops.
- **Enable Sharepage Sync** copies the sharepage to the remote. Turn it on if you use the [sharepage for QR codes](./qrshareservice.md).

#### Generate QR Codes

To display QR codes in the gallery, follow the [QR code sharing guide](./qrshareservice.md).

### Local Filesystem

Use a local folder to back up media files to an external USB drive.

#### Rclone Setup (Local)

For a local target, no setup in rclone is required.

#### Synchronizer Setup (Local)

1. In the Admin Center, go to **Configuration → Synchronizer** and add a local folder.
2. Set the remote to `/`.
3. Enter the absolute path to the destination in the subdirectory field. This example uses `/tmp/localsync`.

::: danger

The app will delete unknown files from the target without further confirmation. Double-check that you've chosen the correct target subdirectory!
:::

![example to configure local copy in the app](./assets/synchronizer-app-config-local.png)
