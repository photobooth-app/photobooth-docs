# Share and Print

Since v4, the share configuration has covered both sharing and printing media items.
You can configure multiple share actions, just as you can configure multiple actions for collages and images. Define them under **Configuration → App → Share**. Every share action can be started by

- Buttons in the gallery
- [GPIO (Raspberry Pi only)](./gpio.md)
- Keyboard shortcuts
- [API](../../reference/api.md), endpoint `/api/share/...`

Buttons, keys and pins are assigned under [**Triggers**](./actions.md#triggers). A new share action needs a button there to show up in the gallery.

## Working Principle

The user can choose an item in the gallery to share or print. In the background, the photobooth-app invokes a custom command that needs to be set in the configuration beforehand.
This way, sharing/printing works on all platforms for which a command is available.
The photobooth app gets no feedback about the print job itself.

If you print to a real printer, you can let the app check the printer before a job: set **Printer Name** and enable **Check Printer Status**. The print is then rejected while the printer is not ready (for example, if it is still printing or out of paper, depending on what the printer driver reports), so jobs don't pile up in the print queue. The printer name is also available as `{printer_name}` in the command.

Set **Max Shares** to limit the number of shares or prints (0 = unlimited).

The configured command is split into an executable and arguments; it is **not run through a shell**. Placeholders such as `{filename}` and user-entered values are passed as single arguments, so values containing spaces remain intact. Shell features such as pipes, redirection, variable expansion, and command chaining are not supported. Put those operations in a separate script and configure the script path and its arguments here.

## Example Setup to Print

The configuration is made in the admin center under **Configuration → App → Share**.

- Turn on **Sharing Enabled**
- Set a time to block new jobs (**Share Blocked Time**). The user needs to wait this time until a new job can be triggered.
- The command to share or print is specific to your platform (Windows/Linux) and your setup.
- In the command, `{filename}` is replaced by the path of the image to print.
- Test printing with a virtual PDF printer: <https://wiki.ubuntuusers.de/CUPS-PDF/>

### Example Setup Printing on Linux

On Linux, printing uses CUPS software. The CUPS web interface is usually available at <http://localhost:631/printers/>.
The link only works from the host Linux system itself as it's not available by default to the local network.
Installing a printer is very specific to the individual printer and its required driver / configuration.
Try to install the printer on your own. In the end, make sure that you have a command that prints a photo.

The following is an example print command using [`lp`](https://www.man7.org/linux/man-pages/man1/lp.1.html) to print a file.
You can replace `{filename}` with a path to some image on the computer for manual testing.

::: code-group

```sh [Example command to print on linux]
lp -d PRINTER_NAME_HERE -o landscape -o fit-to-page "{filename}"
```

:::

Once the command works in the terminal, set it in the app, including the `{filename}` placeholder.

If you use other commands that work better in your installation, let me know in [GitHub Discussions](https://github.com/photobooth-app/photobooth-app/discussions/).

::: info
You might want to update to more recent driver packages. See the following guide:
<https://www.peachyphotos.com/blog/stories/building-modern-gutenprint/>
Also, you might need a ppd file. Here is one for the [Canon Selphy CP1300](https://github.com/reuterbal/photobooth/blob/master/supplementals/Canon_SELPHY_CP1300.ppd) that works.
:::

### Example Setup Printing on Windows

As a first test, use mspaint. Use the following print command on Windows.

::: code-group

```ps [example command to print on windows]
mspaint /p "{filename}"
```

:::

Once the command works in the terminal, set it in the app, including the `{filename}` placeholder.

If you use other commands that work better in your installation, let me know in [GitHub Discussions](https://github.com/photobooth-app/photobooth-app/discussions/).

### Example Share to Telegram Group

::: code-group

```bash [/usr/local/bin/send_photo_to_tg] {11-12}
#!/bin/bash
##############################################################
# use arguments:
# first: filename of the image file
# second: caption for the image in telegram
##############################################################

##############################################################
# EDIT BOT INFO BEFORE USE!
##############################################################
BOT_TOKEN="PUT THE BOT TOKEN IN HERE"
CHAT_ID="PUT THE CHAT ID IN HERE"
file_path=""

##############################################################
# Function to send a photo to Telegram
##############################################################
send_photo() {
 local file_path="$1"
 local caption="$2"
 curl -s -X POST "https://api.telegram.org/bot$BOT_TOKEN/sendPhoto" \
 -F "chat_id=$CHAT_ID" \
 -F "photo=@$file_path" \
 -F "caption=$caption"
}

##############################################################
# send the photo
##############################################################
send_photo "$1" "$2" > /dev/null

```

:::

Set the following as the command in the configuration of the app:

```sh
/usr/local/bin/send_photo_to_tg {filename} "Here is the photo!"
```

- Reference: [GitHub Discussions, thanks to baumrasen](https://github.com/photobooth-app/photobooth-app/discussions/275#discussioncomment-9582709)

## Troubleshooting

- Check the photobooth error log.
