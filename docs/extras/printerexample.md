# Printer Setup

This example uses a Dai Nippon Printing (DNP) DS-RX1HS dye-sublimation printer on Ubuntu. You can adapt the steps for other printers that use your operating system's print spooler.

## Print Function Setup

Follow the [Share and Print guide](../setup/configuration/share_print.md) to see how the gallery's **Direct Print** button works. Then return here to set up the printer.

## Image Output Setup

Match the image resolution and aspect ratio to your printer and paper. Scale, crop or pad the image as needed. Most borderless printers enlarge the image slightly, so leave space around text, logos and other print marks. See [Media Processing](../setup/configuration/mediaprocessing.md) for layout settings.

## Printer Setup

1. Install the printer driver.
2. Configure the printer and print a test page outside the app.
3. Test the print command in a terminal.
4. Add the command to the app and print from the gallery.

### Linux (Ubuntu 24.04 LTS)

The following example may also apply to other Linux systems, whether Debian-based or not.

#### 1. Driver Installation

DNP printers are supported on Linux via the [Gutenprint](https://gimp-print.sourceforge.io/p_Supported_Printers.php) driver package. Begin by installing the `printer-driver-gutenprint` package.

```sh
sudo apt install printer-driver-gutenprint
```

Restart CUPS to make sure the new drivers are ready for use.

```sh
sudo systemctl restart cups
```

Now, with the printer powered on and connected via USB, you can add it using Settings -> Printers -> Add Printer... or any other preferred method. The DS-RX1HS will be detected and added as the DS-RX1 (since the RX1HS is mainly just a printer firmware upgrade along with redesigned media). When added properly, the printer model should indicate CUPS+Gutenprint as the supporting driver stack.

#### 2. Printer Configuration

After installing and adding the printer, we can now begin configuring the printer's default options to match your preferences and installed print media.

Do this by going to the Printers page in Settings, clicking on the ⋮ menu for the printer, and selecting Printing Options.

You may also go to the CUPS web interface at `http://localhost:631`, click the top tab for Printers, click on the printer name, and then click Set Default Options in the second dropdown menu (that says Administration by default).

Important options to set during initial setup include:

1. Media Size (to match your installed print media)
2. Orientation
3. Image Quality (consider the tradeoff between resolution and print time)
4. Advanced options such as Color Precision, Shrink Page If Necessary to Fit Borders, Overcoat Pattern, etc.

Once you've configured the printer defaults, you may print a test page by clicking Test Page on the printer options screen or in the CUPS web interface using the first dropdown menu (that says Maintenance by default). An Ubuntu system test print with CMYK and RGB test patterns should be printed. If this is successful, you can proceed to testing photographic prints using any image preview / editing software such as GIMP and further refine your settings.

#### 3. Writing the Print Command

Once you are happy with your test prints, we can proceed to write an `lp` command to print image files using the settings you prefer. We'll specify the print options explicitly here. If you omit them, `lp` should use the defaults you set earlier.

We start with the core of the `lp` command:

```sh
lp -d PRINTER_NAME {filename}
```

Options can be added to this command using the pattern `-o OPTION_NAME=OPTION_VALUE`. To know the option names and values accepted by your printer, we can run the following command:

```sh
lpoptions -p PRINTER_NAME -l
```

You should see a long list of option names and values with \* next to the default options you set previously. Based on the list of important options to consider from the previous step, these are the command flags we'll use:

1. `-o PageSize=w288h432` (to print on 4x6 media)
2. `-o orientation-requested=4` (`3` to print portrait, `4` to print landscape)
3. `-o StpColorPrecision=Best`
4. `-o Resolution=300dpi` (`300x600dpi` to print at 600dpi)
5. `-o StpiShrinkOutput=Expand`
6. `-o StpImageType=Photo`
7. `-o StpLaminate=Glossy` (`Matte` to add a matte texture at the cost of longer print time)

Now, we can put this together into a single command to test printing from the command line:

```sh
lp -d PRINTER_NAME {filename} -o PageSize=w288h432 -o orientation-requested=4 -o StpColorPrecision=Best -o Resolution=300dpi -o StpiShrinkOutput=Expand -o StpImageType=Photo -o StpLaminate=Glossy
```

Test this print command by passing a file in place of the `{filename}` boilerplate. If it works as expected, then you're ready to set up your share actions in the app to use this command.

Note: you can also create and use named _printer instances_ that map to a predefined set of configuration options like a preset. For more information, see Creating Saved Options in the [CUPS Command-Line Printing and Options](https://www.cups.org/doc/options.html) page.

#### 4. Finish Print Setup in Photobooth

1. In the Admin Center, go to **Configuration → App → Share** and open the **Printing** action.
2. Paste the command into **Share Command** and save.
3. Open a photo in the gallery and press **Direct Print** to test it.

To offer different print quality, finishes or numbers of copies, create a separate print action for each option.
