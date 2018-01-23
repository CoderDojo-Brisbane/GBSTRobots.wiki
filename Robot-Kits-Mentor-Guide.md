# Introduction

This guide helps CoderDojo Brisbane mentors set up the Raspberry Pi and MBot robot kits for use in the dojo.

# Hardware Check

![](https://i.imgur.com/z6HPA7mm.jpg)

Check that you have the following items:

mBot Robot

![](https://i.imgur.com/woclkSPm.jpg)

Raspberry Pi Computer

![](https://i.imgur.com/Fwkf2njm.jpg)

Raspberry Pi Power Supply

![](https://i.imgur.com/oseRyWzm.jpg)

Raspberry Pi SDCard with NOOBS preinstalled

![](https://i.imgur.com/uRYDNJMm.jpg)

USB Keyboard

![](https://i.imgur.com/npJLjp9m.jpg)

USB Mouse

![](https://i.imgur.com/XhZvPULm.jpg)

HDMI Cable

![](https://i.imgur.com/UC0rsEsm.jpg)

(optional) Raspberry Pi Plastic Case

TODO Image

(optional) 4 x AA Batteries

TODO image

# Raspberry Pi Setup

Unpack the Raspberry Pi and install it in the (optional) case. It's static sensitive, so try not to touch exposed metal contacts - hold it by the edge of the board and rest it on the paper bag it came in.

![](https://i.imgur.com/dSNoJ3hm.jpg)

On the underside of the Pi, locate the SDCard slot. Remove the microSD card from the full-size SDCard and push it fully into the slot, with the metal contacts on the board side.

![](https://i.imgur.com/ate4BXlm.jpg) ![](https://i.imgur.com/yiRtd2ym.jpg)

Leaving the power disconnected, hook up the HDMI cable to a screen or projector, and the mouse and keyboard to the USB ports.

![](https://i.imgur.com/9L0PKSUm.jpg)

Configure the power adapter with the Australian plug pins and plug it into a wall socket.

![](https://i.imgur.com/XCyfkWAm.jpg)

Being careful not to touch any metal contacts, plug in the microUSB power to the Pi. Red and green LEDs should light as the Pi boots into the Raspbian OS.

![](https://i.imgur.com/vpoNI0lm.jpg) ![](https://i.imgur.com/vklkJrAm.jpg)

Once the Desktop loads, your Pi is ready to use.

![](https://i.imgur.com/JoaP3nhm.png)

# Basic Raspberry Pi Configuration

* Configure the WiFi by clicking on the WiFi symbol in the application bar.

* ensure the keyboard layout matches the USB keyboard:

    Preferences > Raspberry Pi Configuration > Localisation > Set Keyboard > Australia - English (Australian)

* You can change the timezone to Australia > Brisbane as well in the Localisation area.

* Update the Raspbian OS by opening Terminal and issuing the following commands (internet access required). This can take a while (20 min on ADSL) depending on internet speed:

    `sudo apt-get update`

    `sudo apt-get upgrade`

    `sudo apt-get dist-upgrade`

The Raspberry Pi comes preconfigured with a number of programming tools including Scratch 2. Like any computer, it prefers to be shut down properly before power is removed, so please take care of it!

# MBot Setup

The MBot software natively supports PC, Mac, ChromeOS and Debian/Ubuntu Linux. It's available for download here: http://www.mblock.cc/software/mblock/mblock3/ .  

Follow the guides on the MBot website and on the manual supplied with the MBot to build and configure it. The MBot kit is supplied with all the tools you need to assemble it.

The simplest way to test the MBot is to place it on a flat surface, turn it on and press the button on the front of the electronics case once. This will take it from the default IR controller mode to obstacle avoidance mode. Make sure nobody treads on it!

There are apps for Android and iOS which can be used to control the MBot.

# MBot on Raspberry Pi

It is possible, though somewhat experimental, to get the MBot software working on Raspberry Pi as follows:

Follow the instructions listed here: https://codingkids.nl/raspberrypi-mbot-connect.html (translate to English in Chrome browser)

# Using the MBot