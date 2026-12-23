# Transfer Files from the Photobooth

To download all media files after an event, the following methods are available.
Usually, the /media folder should be downloaded as it stores the original, unmodified files from the camera and the processed variants.

## Admin Center - Files

This is the easiest option to download any files from the photobooth-app's working directory.
Connect the photobooth to the same Wi-Fi as your computer and open the webinterface.
In Admin Center → Files, select all folders to download and click "download zip".
The folder is created on the fly and holds all selected data.
Uploading files and creating new folders is easy too.

## SCP / SSH

Enable SSH access on the photobooth device.
On Windows computers use WinSCP to connect to the device.
Protocol is SFTP, the port is usually 22. Username and password are the same as for the SSH login.

## Synchronizer

Starting from v9 there is a synchronizer using Rclone available. The synchronizer can be used to back up files to a USB storage or remote hosts like FTP, Nextcloud and more.
You can use the synchronizer to back up files and also to upload them to online services so the files can be used in QR codes.
