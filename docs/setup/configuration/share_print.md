# Share and Print

The default print and mail actions use example `echo` commands. Replace each example with a working command before guests use it. See [how to ask for a copy count](#let-guests-choose-the-number-of-copies) for an interactive example. Create one action for each option you want to offer under **Configuration → App → Share**.

In [**Triggers**](./actions.md#triggers), assign a gallery button, keyboard shortcut or [GPIO pin](./gpio.md) (Raspberry Pi only). Add a button for each action you want guests to see in the gallery. You can also start actions through the [API](../../reference/api.md) at `/api/share/...`.

## Working Principle

When a guest shares or prints a gallery item, the app runs the command you configured for your platform. The app receives no updates about the print job after it starts.

To check the printer **before** sending a job, set **Printer Name** and enable **Check Printer Status**. If the driver reports that the printer is busy or out of paper, the app rejects the request to prevent a backlog. Use `{printer_name}` in the command to pass the configured name.

Set **Max Shares** to limit uses of this action (0 = unlimited). The counter tracks successful command executions per action, so a request for multiple copies counts once.

The configured command is split into an executable and arguments; it is **not run through a shell**. Placeholders such as `{filename}` and user-entered values are passed as single arguments, so values containing spaces remain intact. Shell features such as pipes, redirection, variable expansion, and command chaining are not supported. Put those operations in a separate script and configure the script path and its arguments here.

## Let guests choose the number of copies

The built-in **Printing copies** action shows a dialog when guests press **Print Copies** in the gallery. Use it as a starting point for a printer that already works from the command line.

1. In **Configuration → App → Share**, open **Printing copies**. Set **Printer Name** to the name of your print queue and turn on **Ask for Parameters**.
2. Set **Dialog Title** to “How many copies?” and **Dialog Button Label** to “Print”. You can also choose a **Dialog Button Icon**.
3. Under **Parameters**, use **Key** `copies`, **Label** `Copies` and **Input Type** `int`. Set **Default** and **Minimum** to `1` and **Maximum** to `3`.
4. On Linux with CUPS, replace the example **Share Command** with the following command.

```sh
lp -d "{printer_name}" -n {copies} "{filename}"
```

5. Save and check that a [gallery button](./actions.md#ui-buttons) points to **Printing copies**. Select a photo and try two copies with a test queue. The app supplies `2` to `-n` and counts one use of the action.

**Input Type** `int` shows plus and minus buttons. The minimum and maximum limit the number. For `input`, the limits apply to the number of characters. For example, use a text field with key `mail` and pass `{mail}` to your mail script. The script must validate the address.

Parameter keys must contain at least four letters or digits. Use the same capitalization inside the braces. Keyboard and GPIO triggers skip the dialog and use the configured defaults.

## Example Setup to Print

1. Go to **Configuration → App → Share** in the Admin Center.
2. Turn on **Sharing Enabled**. To display the button in the gallery, also enable **Show Share and Print in Gallery** under **Configuration → App → User Interface**.
3. Open the **Printing** action and set **Share Blocked Time** in seconds. Use `0` to disable the wait between uses of that action.
4. Enter the print command for your platform. The app replaces `{filename}` with the path to the selected image.
5. Test the command with a [virtual PDF printer](https://wiki.ubuntuusers.de/CUPS-PDF/).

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
