# Updating your Digigurdy with Pre-compiled Code

Beginning with version 1.7.99 and up, pre-built versions of the digigurdy software will be made available in the `builds/` folder of this repository.  For users that do not with to modify the software or set up a build environment to do so, this is a more straightforward way to get updates installed onto your digigurdy.

## Step 1: Download the Teensyduino software

Head over to https://www.pjrc.com/teensy/td_download.html and download the official Teensy software, and install it on your computer.

(The "Teensy" unit is the name of the actual little computer that powers the digigurdy)

## Download the new software

In the `/builds` folder of the repository are `.hex` files.  Download the latest one (or the version you wish).

* The files are names with their version, and what type of Teensy unit they are built for.  New digigurdies are using the Teensy4.1, but 3.6 models were built in the past.

## Get access to your Teensy unit

(This part is referring to the new style digigurdies as of Oct 2022, but the image is from an older one.  Your Teensy won't be this visible inside the gurdy.)

On the underside of your gurdy are three access panels.  Unscrew and open up the middle one.  Just behind some wire plugs is the Teensy unit itself.  If you're having trouble finding it, turn your gurdy on: the Teensy unit has a little orange LED light on it that should be easy to spot.

**You don't need to unplug anything or remove the Teensy unit!**  Next to the orange LED light is a little white button.  You just need to be able to press that button in a couple steps...

![Teensy Loader Automatic Mode](https://raw.githubusercontent.com/wiki/bazmonk/digigurdy-baz/teensy_unit.png) 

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