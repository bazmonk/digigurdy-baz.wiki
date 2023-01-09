# Digigurdy-baz Documentation Main Page

Welcome to the repository for the digigurdy-baz code.  If you're thinking, "What on Earth is a digigurdy-baz?", check out the Digigurdy website at https://digigurdy.com for info on the instrument itself by John Dingley.  This is the software that runs it.  

Why `-baz`?  I'm Basil, and I didn't want to call it the same thing as the object itself :-)

Refer here for help compiling, installing, and using this code on your Digigurdy.

## User Guide

* [Digigurdy User Guide](https://github.com/bazmonk/digigurdy-baz/wiki/User-Guide) - setup, operation, and general use

* [Quick Start Guide (Under Construction)](Quick-Start-Guide) - by David aka Gubbledenut

## Installing/Upgrading your Digigurdy

* [Updating your Digigurdy (with pre-compiled code)](install-by-hex) - how to install the "builds" listed below to upgrade the software on your gurdy without having to compile it yourself.  Here's a video of the process:

  [![Loading Software Updates to Digi-Gurdy](https://img.youtube.com/vi/XpZLFBAtYpw/0.jpg)](https://www.youtube.com/watch?v=XpZLFBAtYpw "Loading Software Updates to Digi-Gurdy")

  (Performed and narrated by John Dingley himself!)

### Latest Builds

**NOTE: The versions below (especially the testing version) are _not_ necessarily the latest versions.  They're just the latest version with pre-compiled builds available.**

These are the latest builds available pre-compiled.  The builds are `.hex` files in the `/builds` folder in these branches of the repository.  Simply download the ZIP file here as-needed, extract it on your computer, and find the builds folder in it.

| Crank Style | Teensy Board | Screen Type | Secondary Audio | LED/Accessory Pedal? | Version | Branch | ZIP Download |
| --- | ----------- | --------- | --- | --- | --- | --- | --- |
| Optical | Teensy4.1 - HW SPI | "White" OLED | MIDI-OUT/Trigger | Pedal (MIDI only) | **2.4.0** | [main](https://github.com/bazmonk/digigurdy-baz/tree/main) | https://github.com/bazmonk/digigurdy-baz/archive/refs/heads/main.zip |
| Optical | Teensy4.1 - HW SPI | "White" OLED | MIDI-OUT/Trigger | Pedal (MIDI only) | **2.5.2** | [testing](https://github.com/bazmonk/digigurdy-baz/tree/testing) | https://github.com/bazmonk/digigurdy-baz/archive/refs/heads/testing.zip |
| LEGACY VERSIONS |
| Crank | Teensy3.5 - SW SPI | "Blue"(3.5 only) OLED | Tsunami(3.5) | No | 2.0.23 | [2.0.0](https://github.com/bazmonk/digigurdy-baz/tree/2.0.0) | https://github.com/bazmonk/digigurdy-baz/archive/refs/heads/2.0.0.zip |
| Optical, Crank | Teensy3.5,4.1 - SW SPI | "White" and "Blue"(3.5 only) OLED | MIDI-OUT, Tsunami(3.5) | LED (Optical Only, Pedal (MIDI only) | 2.0.22 | [2.0.0](https://github.com/bazmonk/digigurdy-baz/tree/2.0.0) | https://github.com/bazmonk/digigurdy-baz/archive/refs/heads/2.0.0.zip |
| Motor | Teensy3.5 | "White" and "Blue" OLED | MIDI-OUT | None | 1.4.1 | [v1.4.1](https://github.com/bazmonk/digigurdy-baz/tree/v1.4.1) | https://github.com/bazmonk/digigurdy-baz/archive/refs/heads/v1.4.1.zip |
| Motor | Teensy4.1 | "White" OLED | MIDI-OUT | None | 1.4.1 | [v1.4.1](https://github.com/bazmonk/digigurdy-baz/tree/v1.4.1) | https://github.com/bazmonk/digigurdy-baz/archive/refs/heads/v1.4.1.zip |

## Compiling the Code Manually

* [Building Digigurdy-baz manually](install-from-source) - notes for compiling the source code yourself

Branches can be downloaded as zip files (the green "Code" button on each branch page), but if you're going to be compiling the code I recommend you pull the git repository yourself, especially if you want to submit changes (pull requests).

## Hardware SPI

Beginning with version 2.2, your Digi-Gurdy _must_ be wired up to use hardware-accelerated SPI for your screen.  Digi-Gurdies before December, 2022 are not wired up by default for this, and will need to be re-wired to use versions beyond 2.0.

[See here for more information.](hardware-spi)

## [Full Code Documentation](https://bazmonk.github.io/digigurdy-baz/html/index.html) **(New!!!)**

See [here](https://bazmonk.github.io/digigurdy-baz/html/index.html) for auto-generated documentation for every class and function used in the code, as well as all configuration variables.  Anyone interested in modifying or reconfiguring the code should check it out!

* These docs will stay synchronized with the testing-branch version of them.  They are also in the repository itself, in the `docs/html/` directory.  