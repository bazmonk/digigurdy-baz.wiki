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

Older versions are available on the main link above.

## Download the new software

Grab the latest copy of the repository.  The repository is organized into branches and you'll want to grab the right one.  For example, this is the "testing" branch:

https://github.com/bazmonk/digigurdy-baz/tree/testing

When I announce new versions, I will specify which branch they are in.  Towards the top-right of the page is a green "Code" button.  Click that, and there's an option to download the repository as a ZIP file.  You **can** download just the HEX file (that's the pre-compiled code you'll need), but web browsers often try to do strange things when you save unfamiliar files.  Downloading the ZIP file and unzipping it on your computer prevents that.

![Repo Zip Download Screen](https://raw.githubusercontent.com/wiki/bazmonk/digigurdy-baz/download-zip.png) 

In the `/builds` folder of the repository are `.hex` files.

* The files are named with their version, and what type of Teensy unit they are built for.  New digigurdies are using the Teensy4.1, but 3.6 models were built in the past.

## Find the Teensy Loader

Included with the Teensyduino is the loader program, which is simply called "Teensy".  This is what we need... but it's hiding.

On Windows, in your `Program Files (x86)` folder, it will be under `arduino\hardware\tools`.  Find this in your file manager.  You're going to need the "Teensy" program, and the "teensy_reboot" program.

On Mac, open a Finder window, go to `Applications/`, _right-click_ on Teensyduino and select "Show Package Contents", and the programs are under `Contents/Java/hardware/tools`.

## Open the Teensy Loader program

Where ever you installed the Teensyduino software (on a Mac this will be under `Applications`, on Windows this is probably in `Program Files`), find the loader program in the `hardware/tools` folder.  The program itself is just named "Teensy", and when you run it, it looks like this:

![Teensy Loader Main Screen](https://raw.githubusercontent.com/wiki/bazmonk/digigurdy-baz/teensy-loader.png)

## Open the HEX file

In the Teensy Loader, hit the top left icon (or go to "File->Open HEX File") and select the file you downloaded.

## Turn on "Automatic Mode" in the Teensy Loader

Click the top-right icon (or select "Operation->Automatic Mode") in the loader program.  _It may already be on._

![Teensy Loader Automatic Icon](https://raw.githubusercontent.com/wiki/bazmonk/digigurdy-baz/teensy-loader-auto-icon.png) ![Teensy Loader Automatic Mode](https://raw.githubusercontent.com/wiki/bazmonk/digigurdy-baz/teensy-loader-automatic.png)

## Plug in your digigurdy to your computer via USB

The included cable might make this awkward because it's short, but do what you gotta do :-). This won't take long...

You'll see the orange LED light on your Teensy unit turn on.

## Press the white button on the Teensy unit

Once you press it, the loader will automatically go through the steps of loading the new code and rebooting the Teensy.

If after clicking the button you see this and nothing else happens:

![Teensy Loader Automatic Mode](https://raw.githubusercontent.com/wiki/bazmonk/digigurdy-baz/teensy-loader-program.png) 

...you weren't in Automatic Mode (see how it's not enabled).  That's ok: just click the "AUTO" icon now and it'll do the same thing.

## Done!

You're good-to-go.  The loading screen shows the version and you can use that to verify you're running off the new code.

You can unplug the digigurdy now and put the access cover back on.  They'll always be available here, but it's a good idea to hold on to the HEX file in case you need/want to load up an older version.

## Questions?  Problems?

You can [file an issue](https://github.com/bazmonk/digigurdy-baz/issues) here that I will try to respond to as quickly as possible.  Alternately, the DigiGurdy Facebook group is a great resource and lots of people are willing to help.