# Basic Information

All OT-1 is require to be calibrate to ensure accuracy of the pipeting robot. This process is REQUIRED to be complete for each new container in the program. You are require to use builtin calibration application to ensure calibration are correctly configured for you custom or pre-defined containers. 

Please note, during normal protocol running process, the robot will travel to each first well to confirm the calibration is correct. If you notice the travel location is incorrect, stop the protcol and restart the calibration. 

Additional Documentations

[OT-One: Calibrating the Deck | Opentrons Help Center](https://support.opentrons.com/en/articles/689977-ot-one-calibrating-the-deck)


Workspace Reference:

<img src="https://github.com/skydivercactus/simpletrons/blob/master/docs/images/e17a72de9ca94c739ea3faaf78acb5a6.png" alt="DeckMapEmpty.png" width="509" height="454" class="jop-noMdConv">

Note: D and E Columns is consumed by heater elements and storage robotic, please ensure calibration is correct if you are using this components. 


# Starting Graphical Interface (Simpletrons) 

This Guide is only applicable for setup running Raspberry Pi Os. 


![](https://github.com/skydivercactus/simpletrons/blob/dev/docs/images/Raspberry%20PI%20Desktop.png)

1. Click on the terminal icon in the tool bar. ![](https://github.com/skydivercactus/simpletrons/blob/dev/docs/images/firefox_yCie7nThp5.png)
2. In the black terminal window, please type in `cd simpletrons` . You should see file directory change to showing you're simpletrons folder as shown below. [As shown in below photo]

![](https://github.com/skydivercactus/simpletrons/blob/dev/docs/images/totermw_wQGUXC40nC.png)

3. Please type in `python3 main.py` and press enter [As shown in below photo]

![](https://github.com/skydivercactus/simpletrons/blob/dev/docs/images/totermw_knKakcMXuV.png)

4. Give it a few seconds to load the software you should see a few messages, if no errors occurs a window should open as shown in below photo. If that is all working you can move to next setup to setup workspace. 

![](https://github.com/skydivercactus/simpletrons/blob/dev/docs/images/python_YUwSVq3gs1.png)

# Setup Workspace (Containers Setup)

Please Note: The current pre-load workspace is based off configuration below. 
This can editable by the tech within the `main.py` function. 

1. Using the drop down menu to select the container that is present on the workspace for you protocol. 

![](https://github.com/skydivercactus/simpletrons/blob/dev/docs/images/python_DrG7P3BBdj.png)

2. Once you have selected all the containers. Click on the save button to process to next setup to setup the pipette tab.




# Create Pipette (Pipette Setup)

Please note: The default configuration of the pipette is below parameters with a tip rack and shared trash. If you setup varies please use the setup tool to create your custom pipette. If you are Tech, please refer to [ Default Pipette Setup ] to save your pipette parameters. 


1. After setting up workspace for you tip/trash rack. You need to setup this tip rack/trash if you wish to use pick up tip/return tip/trash tip options. 
![](https://github.com/skydivercactus/simpletrons/blob/dev/docs/images/python_e1NXU1NBMW.png)

# How to Calibrate Pipette

Calibration of the pipette is vital process 

1.  Run `python3 main.py` in root directory of Simpletron via a terminal window (Perform `cd simpletrons` for standard install)
2.  Select “File - Connections Options”
3.  Select Connect and Home \[Note: You should see the robot home it axis to top right back corner, if not please try manual connection method\] If you still have issues please follow FAQ section regarding USB connectivity.

![321ff8a9a4164a852aad40e046727c97.png](https://github.com/skydivercactus/simpletrons/blob/master/docs/images/d93b50c6150d48ccb0880b7308796afa.png)

4.  Select  load all require containers on the workspace, follow the prompts on graphical interfaces. Please enter a value in each box, all measurement are in MM (millimetres). ![6cde9d01d1313d2c169a742df48725d2.png](https://github.com/skydivercactus/simpletrons/blob/master/docs/images/ca5b8a97cbaa4ccc8685adcdde9b4c55.png)
5.  Press Save Workspace
6.  Customised pipetting profile such as max/min volume and desire tip rack and saving. \[Note: If you are using two pipette you need to setup second axis \[Left and Right\] ![d6aeb338d1a822816a622cafa42508f2.png](https://github.com/skydivercactus/simpletrons/blob/master/docs/images/b53ba53889db42f1bb53c4408a39a620.png)
7.  Now confirm the software have connected to robot, press the home button after selecting a pipette and position button.

![914658f2e82bc97eccc2ed89ba9809c7.png](https://github.com/skydivercactus/simpletrons/blob/master/docs/images/dca0a90214af4571a00c417a702c2f3b.png)

8.  Use up/down buttons and movement slider to move the piston to desire position.
9.  To confirm position, press the save button and select the next position to calibrate until all 4 position has been calibrate. \[top, button, blow\_out, drop\_tip\]
10. Continue to next step to calibrate each container. 
11. Select pipette and container to calibrate, use the quick access button to go selected container. ![e5c13c2e5fea45cab20b678b4d06b5b5.png](https://github.com/skydivercactus/simpletrons/blob/master/docs/images/fd1fddc741604ef3bc18a07a2f068376.png) 

12 Once all the calibration is calibrated you can go ahead and program protocol.
