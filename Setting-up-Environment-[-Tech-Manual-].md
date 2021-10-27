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


# How to update software?

To grab the latest public release please perform below steps via command terminal in folder of Simpletrons 

1. `git pull`


If any error occurs please perform below, do note this will change any code modification you have added. 

1. `git reset --hard`
2. `git checkout master`
3. `git pull`


# How to switch software development channels/versions? 

Do you want to use latest dev build of software? Please note this will overwrite any changes you have made to the code. 

1. `git reset --hard`
2. `git checkout dev` or replace `dev` what select channel/version you wish. 
3. `git pull`



# Code Errors & FAQ


Simpletrons - Error Code




## \[#A1\] Could not find an Robot - is it plugged in or is serial number setup correct?

Please check robot is turn on and the USB connection is properly connected to the computer.

You can check if your robot connection to the computer is functional, on UNIX based system you can run below command into the terminal window to display connected devices.

`lsusb`

Example:

On Windows, you can open Device Manager and under COMM Port should have

Example:

\[#A2\] Error Phrasing serial number, please submit issue on github

Please submit a issue here :

\[#A3 , #A5, #A6\] Running Debugging Mode

Note: Ignore this error if you running headless/debugging mode, it just mean the robot is not connected to device and any command issued to robot will be not received.

If you have any other error code, please refer to other error message readout for more specific help.


## \[#A7\] Error reading usbSerial text file, please double check the file exist and value is entered within the brackets

Please check “usbSerial.txt” text file in the root directory has serial number entered between the brackets.


\[#A8\] Error Loading Database

The software is having issue opening database, this can be caused by corrupted database or outdated SQL. Please run install script again to ensure correct version SQL is installed properly.

If problem persist, you can restore database to original state. IT WILL MEAN any saved containers and configuration will be deleted.

1\. `cd database && mv data.db data.db.old`

2\. `cd ..`

3\. Run `python3 main.py` in root directory of simpletrons to let software to re-create database. 

Note: Between new version, you may require to delete this temporary database as new feature may require database restructure/additional. 

## \[#K1\] Keyboard Input Not Accepted At this Stage

Possible Issues: 
1. Please select a containers and pipette to calibrate before moving the robot.
2. Please confirm software is connection to robot (Please click on home button or load button below the control)

## Pipette Calibration Error (Having issues moving plunger during calibration?) 

1. To rule out if software is buggy, please note the demo/default workspace
2. This usually due to incorrect setup of pipette for instance (invalid container name format for tip track/bin). You need to include location of well tip/bin (For example A2_tiprack-1000ul or B2_trash-box)


## Limit Hit 

This error is commonly occurs if robot arm travel outside it limits during calibration or during a protocol run. 

To reset the robot, please click on robot drop down and click on "home printer" and you can go back to calibrate or run protocol. 

Note: This should not occurs during protocol run unless you have setup the calibration incorrectly. If this happen, please re-run calibration of the containers.   


## Export Fail/Error

Please ensure there is export folder in root directory of the software

## Import Failed or Imported protocol is not running.

It may be imported protocol is on older version and require manual database edit to support new software.

It may be exported is corrupted or missing calibration data or protocol data. 

To fix this issue, the best option is to see if other protocol have similar issue. If so, it may be software issue and you may need to update. 