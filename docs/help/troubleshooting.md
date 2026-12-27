# Troubleshooting

## Gather information to troubleshoot

If the Admin Center still opens, look at [**Logs**](../setup/configuration/admincenter.md#logs) first. Otherwise, read the log files. The app writes one per day to the `log/` folder in its [data folder](../reference/datastorage.md). On Windows, that is `photobooth-data\log` in your user folder.

The following Linux commands help to track down issues:

```bash
# log files from service (last 200 lines)
journalctl --user --unit=photobooth-app -n 200 --no-pager

# log files created by photobooth every day
ls ~/photobooth-data/log/
cat ~/photobooth-data/log/photobooth_$(date +%Y%m%d).log

# check CmaFree especially for Arducams if low:
cat /proc/meminfo
```

## Manually start the app

If the service crashes, stop it and check for a remaining process. Use the final command only if the photobooth process is unresponsive. It forcibly stops all matching processes.

```bash
# stop the photobooth service (if installed)
systemctl --user stop photobooth-app

# check whether there is a process still running but not responsive:
ps ax | grep photobooth

# kill it
pkill -9 -f photobooth
```

Manually start the app and watch the terminal.

::: info
The app uses the current directory as its data directory! Make sure to `cd` to the correct directory before starting.
:::

::: code-group

```bash [Linux and macOS]
cd ~/photobooth-data
photobooth
```

```powershell [Windows]
Set-Location "$HOME\photobooth-data"
py -m photobooth
```

:::

If you need help interpreting an error, include the message in a [discussion](https://github.com/photobooth-app/photobooth-app/discussions).

## Bind error during app startup

Run only one instance of the app at a time. Devices such as USB cameras may allow only one connection. If another process already uses port `8000`, you may see this error.

```txt
[Errno 98] error while attempting to bind on address ('0.0.0.0', 8000): address already in use
```

This usually happens when you start a second instance in the terminal while the app is already running as a background service.
[Stop the service](#manually-start-the-app) and start the app manually again in the terminal.
