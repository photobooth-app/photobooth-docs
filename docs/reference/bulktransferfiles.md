# Transfer Files from the Photobooth

To keep both the original captures and the processed versions, download the `media` folder from the app's working directory.

## Admin Center - Files

For a one-time download, use the browser on your computer.

1. Connect your computer and the photobooth to the same Wi-Fi network.
2. Open the photobooth web interface and go to **Admin Center → Files**.
3. Select the folders you want and click **Download ZIP**. The app creates an archive containing your selection.

You can also upload files and create folders here.

## SCP / SSH

Enable SSH on the photobooth. On Windows, connect with WinSCP using SFTP, usually on port `22`. Use the same username and password you use for SSH.

## Synchronizer

For automatic backups, [set up the Synchronizer](../setup/configuration/synchronize.md). Since v9, it uses Rclone to copy files to a USB drive, an FTP server or a service such as Nextcloud. You can also use online copies for [QR code sharing](../setup/configuration/qrshareservice.md).
