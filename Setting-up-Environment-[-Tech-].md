Welcome to the simpletrons Environment Setup!

This software is designed to be run on Unix based system such as Raspberry pi as it cost effective mini computer. 

# Setup Raspberry Pi

Download Raspberry Pi Os Installer ([Raspberry Pi OS – Raspberry Pi)](https://www.raspberrypi.org/software/)

Install Video: [How to use Raspberry Pi Imager | Install Raspberry Pi OS to your Raspberry Pi (Raspbian) - YouTube](https://www.youtube.com/watch?v=ntaXWS8Lk34)

You can now insert the SD card into the Raspberry Pi and power it up. For the official Raspberry Pi OS, if you need to manually log in, the default user name is `pi`, with password `raspberry`. Remember the default keyboard layout is set to UK.

Remember to set a new password if not DO NOT connect to the network. Any data store can be accessible by anyone who has access to the raspberry pi. This is to prevent any unauthorised access to the raspberry pi and associate printers or devices.

Once Raspberry Pi is boot up, please update and install require software. A Internet connection is require to ensure all software is running up to date.

# Configure Simpletrons on Raspberry Pi

1\. Open Terminal

2\. Ensure some preliminary program is installed. `sudo apt install git `

3\. Enter to grab simpletrons latest release `git clone https://github.com/skydivercactus/simpletrons`

4\. Navigate to directory `cd simpletrons`

5\. Run Install Script sudo ./install.sh

6\. Wait until install script finish install

7\. If no error occurred you should be all set to start your first program. (You can ignore any warning occurring in the install script - if you face any error in install script please submit a issues on github https://github.com/skydivercactus/simpletrons/issues/new)

# Configure Simpletrons on Window Based Bash

# Headless Setup

If you wish to setup opentrons headless (without a monitor), please follow below instructions.

1.  After initial raspberry pi setup, please keep SD card plugged into the computer.
2.  Open File Explorer (Windows)/ Finder (Mac) and access portable drive called boot.
3.  create the following files wpa_supplicant.conf and ssh.

File Name: wpa_supplicant.conf

```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=AU

network={
 ssid="<Name of your wireless LAN>"
 psk="<Password for your wireless LAN>"
}
```

File name “ssh” without any extension as shown in below Figure.

<img src="https://github.com/skydivercactus/simpletrons/blob/master/docs/images/a16c2a3c9345407ea3bb369447e41763.png" alt="c7c493d8d8e672eef6a16bcef17c3ea0.png" width="687" height="537" class="jop-noMdConv">

4.  Now you can unplug sd card from the computer and insert into raspberry pi.
5.  Plug the power into raspberry pi and give it a few minutes to boot up.
6.  Use a SSH client (PUTTY) to ssh into headless raspberry pi and follow above step to setup simpletrons.

# How to setup correct serial connection to robotic (OT-1)

1.  Please plug in OT-1 communication USB cable into the device.
2.  Please unplug all other USB connection apart from keyboard/mouse.
3.  Check if you simpletrons directory, if not please navigate to that directory using `cd`
4.  Run `python3 tools/toolScanner.py`
5.  Copy/write down serial information.
6.  Open txt named usbserial.txt and paste/enter serial information into it.
7.  Enter `python3 main.py` into the terminal to start up software and under File - Connection Menu - Connect

If you have issues with connection via Automatic connection method, the manual connection is also available.

It would require you to edit moduleCommand.py.

1. Find function "manual_connect" within moduleCommand.py file.
2. Find robot.connect(" ")
3. Replace the text within the bracket with serial port
4. Save the file and try running software by entering `python3 main.py`
