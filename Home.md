![BASIC Engine logo](images/be_logo_small.png)
## What is BASIC Engine RX
[**BASIC Engine RX**](https://basicengine.org) is a firmware for very low-cost single-board computers with great 2D color graphics and sound capabilities similar to **early to mid-1990s** computers and video game consoles. It can be used on **widely available and [Orange Pi](http://www.orangepi.org) single-board computers** (as well as most other devices built around an Allwinner H3 or H2+ chip) and runs from an SD card.

The RX platform has a ton of new and improved features compared to both the **BASIC Engine NG** and the **classic BASIC Engine**.

To make it easier to spot the differences they're marked in $\textcolor{green}{\textsf{green}}$ and $\textcolor{blue}{\textsf{blue}}$, respectively.

## Features

### Hardware support

The **BASIC Engine RX** makes use of most of the features built into the H3 and H2+ chips and boards:

* $\textcolor{blue}{\textsf{all four CPU cores}}$ are used ($\textcolor{green}{\textsf{three for Engine BASIC, one for the Linux support system}}$)
* $\textcolor{blue}{\textsf{up to 2GB of RAM}}$, or however much your board has
* $\textcolor{blue}{\textsf{HDMI, DVI}}$ and **composite video** output
* $\textcolor{blue}{\textsf{16-bit}}$ **digital sound** at $\textcolor{blue}{\textsf{48 kHz}}$ through **analog stereo** and $\textcolor{blue}{\textsf{over HDMI}}$
* $\textcolor{blue}{\textsf{full compatibility with all \textbf{MicroSD cards}}}$ (no, that’s not a given…​)
* $\textcolor{blue}{\textsf{all USB keyboards}}$, mice, $\textcolor{green}{\textsf{most}}$ $\textcolor{blue}{\textsf{game pads, mass storage devices and hubs}}$ that you want to hook up should work
* control of all GPIO pins as well as $\textcolor{blue}{\textsf{SPI}}$ and I2C controllers available on the expansion connector
* $\textcolor{blue}{\textsf{wired networking (Ethernet)}}$ ($\textcolor{green}{\textsf{WiFi}}$ is in development)
* $\textcolor{green}{\textsf{hardware-accelerated video encoding}}$

*(Note that not all H3-based boards have connectors for all interfaces. If you are adventurous and your soldering skills are up to snuff you may be able to add them yourself, though…​)*
