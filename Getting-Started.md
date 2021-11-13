There are lots of different pathways to using BASIC Engine NG.

# First Things First - The Hardware

The [BASIC Engine NG](https://basicengine.org/nextgen.html) is a bare metal firmware that runs on Orange Pi Allwinner H3 powered single board computers, as well as [some other](https://github.com/uli/basicengine-wiki/wiki/Compatible-Hardware) similar single board computers and Android TV boxes that contain [compatible](https://github.com/uli/basicengine-wiki/wiki/Compatible-Hardware) hardware. The 2D graphics and sound capabilities of the BASIC Engine NG are roughly comparable to early to mid-1990s personal computers and video game consoles.

The BASIC Engine NG supports most features of the Allwinner H3 SOCs and boards, including:

    * four CPU cores
    * up to 2GB of RAM
    * HDMI, DVI, and composite video output
    * 16 bit PCM sound at 48kHz, both analog stereo and audio over HDMI
    * full compatibility will all microSD card
    * support for most USB keyboards
    * support for [many](https://github.com/uli/basicengine-wiki/wiki/Compatible-USB-Game-Controllers) USB game controllers
    * support for many USB mass storage devices and hubs
    * control all GPIO pins, as well as SPI and I2C controllers available on the expansion connector
    * wired network support via ethernet
    *
     Please Note: some H3 devices do not have appropriate connectors for all interfaces
#

## First Things First - The Software

This firmware contains a basic operating system and BASIC interpreter ("Engine BASIC") that allows the BASIC Engine to be used as a stand-alone computer programmable in the BASIC language. It provides easy access to the hardware’s capabilities, as well as numerous other features.

The firmware is not based on any existing operating system. It runs on the "bare metal" and does not impose any restrictions on the user.


    Graphics and Sound:

       * True color text and graphics at 4:3 and widescreen resolutions from 160x200 up to 1920x1200 pixels

       * Video modes hardware-scaled to a fixed output resolution for maximum compatibility with all TVs
         and computer monitors

       * Software sprites (up to 32 sprites sized up to 32x32 pixels) featuring full 360 degree rotation and practically
         unlimited sprite scaling. Each of the 32 sprite may contain xx number of frames.

       * Scrollable tiled background graphics engine with up to four layers.

       * Wavetable synthesizer and PLAY command that renders music in MML format.

       * Loading and saving of most image file formats to and from video memory, including PNG and JPG.

       * Custom text fonts specifically made for the BASIC Engine, as well as the ability to use widely
         available monospaced fonts.

    
    Special Engine BASIC language features:

       * Structured programming constructs (DO/LOOP, WHILE/WEND, IF/THEN/ELSE/ENDIF blocks).

       * Labels and named procedures with local variables.

       * Numbers are double-precision floating point.

       * String and numeric list types (particularly useful for game programming).

       * Escape codes for PRINT, similar to the control characters in Commodore BASIC.

       * Event handlers (sprite collision, end-of-music, errors, game controller input).


    Development Features:
    
       * Traditional 8 bit computer (C64, Atari 8 bit, Amstrad CPC, et al.) style screen editor for direct entry of commands,
         direct manipulation of onscreen code, or scrolling through program code.
        
       * ATTO screen/text editor, fill in more info here



    





