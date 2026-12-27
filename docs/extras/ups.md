# Clean shutdown using a UPS

The operating system should be shut down properly to avoid data loss and corruption. Often this is neglected and the power is just cut by removing the power cord from the photobooth.

Here is a recommended UPS setup. The features of the reference setup are:

- automatic startup when the power cord is connected to the photobooth (auto power on)
- automatic shutdown when the UPS detects a loss of power after you unplug the cord
- automatic power cutoff once shutdown is complete to protect the batteries and save power

## Reference setup

| UPS           | Pi supported | Auto power on | Auto shutdown | Cut power | Notes |
| ------------- | ------------ | ------------- | ------------- | --------- | ----- |
| Geekworm X728 | Pi 3,4,5     | ✅            | ✅            | ✅        | -     |

Have you tested another setup? [Please tell us all the details so we can add the solution here!](https://github.com/photobooth-app/photobooth-app/discussions)

## Software setup

### Geekworm X728

#### Power Management Integration

There is no need to use the custom Geekworm software at all. Just set the following parameters in the OS config.txt.

::: code-group

```ini [/boot/firmware/config.txt]
[all]
# Settings for Geekworm x728 v2.5
# cut power after shutdown
dtoverlay=gpio-poweroff,gpiopin=26,timeout_ms=6000 # early x728 versions use GPIO 13
# shutdown automatically on power loss detected, wait 3s before shutdown.
dtoverlay=gpio-shutdown,gpio_pin=6,active_low=0,gpio_pull=down,debounce=3000
# report battery status from x728 to the OS
dtoverlay=i2c-sensor,max17040
```

:::

#### Real-Time Clock Integration {#realtime-clock-integration}

This is useful for all Raspberry Pi models up to and including the Pi 4. The Pi 5 has an integrated real-time clock, so it's easy to use. Just insert the battery.

::: code-group

```ini [/boot/firmware/config.txt]
[all]
# Settings for Geekworm x728 v2.5
# hardware clock
# remove fake-hwclock package when enabling the following line to activate RTC use.
dtoverlay=i2c-rtc,ds1307
```

:::

On current versions of Raspberry Pi OS (Trixie and Bookworm), this should be all that's needed. Earlier OS versions might need more tweaking. Follow the [Geekworm Wiki for more details](https://wiki.geekworm.com/How_to_enable_RTC).
