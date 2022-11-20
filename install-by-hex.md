# Updating your Digigurdy with Pre-compiled Code

Beginning with version 1.7.99 and up, pre-built versions of the digigurdy software will be made available in the `builds/` folder of this repository.  For users that do not with to modify the software or set up a build environment to do so, this is a more straightforward way to get updates installed onto your digigurdy.

## Step 1: Download the Teensyduino software

Head over to https://www.pjrc.com/teensy/td_download.html and download the official Teensy software, and install it on your computer.

### Windows

For Windows you'll have to download the Arduino software separately, and then install the Teensyduino on top.  Here's a link straight to the latest version of the Arduino software that works:

https://downloads.arduino.cc/arduino-1.8.19-windows.exe

The default options are fine.  There is a step that will ask you which libraries you want to install: you don't need to install any of them, but if you leave it as default and install them, it's fine.  After you've installed that, install the Teensyduino software:

https://www.pjrc.com/teensy/td_157/TeensyduinoInstall.exe

Again, the default options should work fine.

### Mac

For Macs, the Teensyduino software has the Arduino portion built-in.  For MacOS Sierra and up, you can just install this:

https://www.pjrc.com/teensy/td_157/Teensyduino_MacOS_Catalina.zip

Newer versions are available on the main link above.  Versions 157 and above should work (if you find a newer version doesn't work, [let me know!](https://github.com/bazmonk/digigurdy-baz/issues)).

## Download the new software

Grab the latest copy of the repository.  The repository is organized into branches and you'll want to grab the right one.  For example, this is the "testing" branch:

https://github.com/bazmonk/digigurdy-baz/tree/testing

When I announce new versions, I will specify which branch they are in.  Towards the top-right of the page is a green "Code" button.  Click that, and there's an option to download the repository as a ZIP file.  You **can** download just the HEX file (that's the pre-compiled code you'll need), but web browsers often try to do strange things when you save unfamiliar files.  Downloading the ZIP file and unzipping it on your computer prevents that:

![Repo Zip Download Screen](https://raw.githubusercontent.com/wiki/bazmonk/digigurdy-baz/download-zip.png) 

In the `/builds` folder of the repository are `.hex` files.  Un-zip this file somewhere, find the builds folder, and keep that handy.

* The files are named with their version, and what type of Teensy unit they are built for.  New digigurdies are using the Teensy4.1, but 3.5 models were built in the past.

## Find the Teensy Loader

Included with the Teensyduino is the loader program, which is simply called "Teensy".  This is what we need... but it's hiding.

On Windows, in your `Program Files (x86)` folder, it will be under `arduino\hardware\tools`.  Find this in your file manager.  You're going to need the "Teensy" program, and the "teensy_reboot" program.

On Mac, open a Finder window, go to `Applications/`, _right-click_ on Teensyduino and select "Show Package Contents", and the programs are under `Contents/Java/hardware/tools`.

## Open the Teensy Loader program

Open up the Teensy program you found in the last step.  It looks like this:

![Teensy Loader Main Screen](https://raw.githubusercontent.com/wiki/bazmonk/digigurdy-baz/teensy-loader.png)

## Open the HEX file

In the Teensy Loader, hit the top left icon (or go to "File->Open HEX File") and select the `.hex` file in the unzipped file you downloaded.

_Make sure you are selecting the correct file that matches the Teensy unit you have._

## Plug in your digigurdy to your computer via USB

The very first time you attach your digigurdy to your computer it may take a moment to load up drivers for the first time.

## Run the `teensy_reboot` program

In the same folder where you found the Loader, double-click and run the `teensy_reboot` program.  This will cause the Teensy to load the HEX file you've opened, reboot itself, and start up the new code.

This program will only work _while_ the Teensy Loader is running.  Usually, the way to load up new code is to press a little white button physically on the Teensy unit inside your gurdy.  The `teensy_reboot` program does what that button does, so you don't have to open up the digigurdy to update it.

## Done!

You're good-to-go!  The loading screen shows the version and you can use that to verify you're running off the new code.

You can unplug the digigurdy now.  They'll always be available here, but it's a good idea to hold on to the HEX file in case you need/want to load up an older version.

## Questions?  Problems?

You can [file an issue](https://github.com/bazmonk/digigurdy-baz/issues) here that I will try to respond to as quickly as possible.  Alternately, the DigiGurdy Facebook group is a great resource and lots of people are willing to help.

And don't worry... it's very hard (i.e. I don't know if it's really possible) to *break* the Teensy unit by doing this.  Whatever problem you run into, it's probably fixable :-)