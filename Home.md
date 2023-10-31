![BASIC Engine logo](images/be_logo_small.png)
## What is BASIC Engine RX
[**BASIC Engine RX**](https://basicengine.org) is a firmware for very low-cost single-board computers with great 2D color graphics and sound capabilities similar to **early to mid-1990s** computers and video game consoles. It can be used on **widely available and [Orange Pi](http://www.orangepi.org) single-board computers** (as well as most other devices built around an Allwinner H3 or H2+ chip) and runs from an SD card.

The RX platform has a ton of new and improved features compared to both the **BASIC Engine NG** and the **classic BASIC Engine**.

To make it easier to spot the differences they're marked in <span style="color:green">green</span> and <span style="color:blue">blue</span>, respectively.

## Features

### Hardware support

The **BASIC Engine RX** makes use of most of the features built into the H3 and H2+ chips and boards:

* <span style="color:blue">all four CPU cores</span> are used (<span style="color:green">three for Engine BASIC, one for the Linux support system</span>)
* <span style="color:blue">up to 2GB of RAM</span>, or however much your board has
* <span style="color:blue">HDMI, DVI</span> and **composite video** output
* <span style="color:blue">16-bit</span> **digital sound** at <span style="color:blue">48 kHz</span> through **analog stereo** and <span style="color:blue">**over HDMI**</span>
* <span style="color:blue">full compatibility with all **MicroSD** cards</span> (no, that’s not a given…​)
* <span style="color:blue">all USB keyboards</span>, mice, <span style="color:green">most</span> <span style="color:blue">game pads, mass storage devices and hubs</span> that you want to hook up should work
* control of all GPIO pins as well as <span style="color:blue">SPI</span> and I2C controllers available on the expansion connector
* <span style="color:blue">wired networking (Ethernet)</span> (<span style="color:green">WiFi</span> is in development)
* <span style="color:green">hardware-accelerated video encoding</span>

*(Note that not all H3-based boards have connectors for all interfaces. If you are adventurous and your soldering skills are up to snuff you may be able to add them yourself, though…​)*
