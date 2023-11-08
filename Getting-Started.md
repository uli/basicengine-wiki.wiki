# Getting Started with BASIC Engine RX

To use BASIC Engine you'll basically need three things:

* A **Single Board Computer** (SBC) or **Set-top Box** (STB) with with *Allwinner H3* chipset.
* An **SD card**.
* A way to **flash the firmware image** onto the SD card.

Let's start with the hardware needed to run BASIC Engine.

## Hardware Requirements

BASIC Engine run on the [Allwinner H3](https://linux-sunxi.org/H3) SoC. There are several Single Board Computers and Set-top Boxes that use the chipset than can be acquired in online stores like AliExpress.

If you want to see a list of hardware that use this chipset, check the [Compatible Hardware](Compatible-Hardware) page.

## Downloading BASIC Engine RX

You can download *nightly builds* SD card images that are ready to use  from the [git_builds directory](https://basicengine.org/git_builds/h3_rx/). Keep the zip file in an easily accesible directory (there's no need to unzip the file).

Download the most recent file. After that, you'll need to flash the image onto an SD card.

## Flashing BASIC Engine RX onto an SD card

To flash the card to an SD card, you'll need any kind of software designed to burn disk images onto SD cards or pendrives. Examples of this type of software are [Balena Etcher](https://etcher.balena.io), [imgFlasher](https://sourceforge.net/projects/imgflasher/), [USBImager](https://bztsrc.gitlab.io/usbimager/), [Rufus](https://rufus.ie/) or the [dd](https://manpages.org/dd) command line utility.

## Using BASIC Engine RX

### Introduction to BASIC Programming

If you have never programmed a computer in BASIC or any other programming language, you may want to start with the [Introduction to BASIC Programming](https://basicengine.org/introduction.html).

### Reference Manual

Consult the [Engine BASIC RX Reference Manual](https://basicengine.org/manual.html) to find out how to make the most of the capabilities of Engine BASIC.

### Cheat Sheets

The Engine BASIC cheat sheets provide a handy reference for beginners:

* Cheat sheet #1: [Handling BASIC Programs](https://basicengine.org/cs1.pdf)
* Cheat sheet #2: [Flow Control]https://basicengine.org/cs2.pdf()

### Demos

BASIC demo programs can be found in the [Engine BASIC demos](/uli/basicengine-demos) repository. Note that all of these demos are included on the nightly SD card image.