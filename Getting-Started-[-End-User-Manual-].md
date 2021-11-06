# Basic Information

Calibration of the container is required to be calibrate performed before each protocol. Pipette calibration should have been performed by technician. If you have any custom containers, please contact technician for assistance but most common containers should be available in drop down menu. 


Please note, during normal protocol running process, the robot will travel to each first well to confirm the calibration is correct. If you notice the travel location is incorrect, stop the protocol and restart the calibration. 


Additional Documentations

[OT-One: Calibrating the Deck | Opentrons Help Center](https://support.opentrons.com/en/articles/689977-ot-one-calibrating-the-deck)


Workspace Reference:

<img src="https://github.com/skydivercactus/simpletrons/blob/master/docs/images/e17a72de9ca94c739ea3faaf78acb5a6.png" alt="DeckMapEmpty.png" width="509" height="454" class="jop-noMdConv">

Note: D and E Columns is consumed by heater elements and storage robotic, please ensure calibration is correct if you are using this components. 
Note: Row 3 is not usable in QUT setup due to configuration of the hardware


# Starting Graphical Interface (Simpletrons) 

This Guide is only applicable for setup running Raspberry Pi Os. 


![](https://github.com/skydivercactus/simpletrons/blob/dev/docs/images/Raspberry%20PI%20Desktop.png)

1. Click on the terminal icon in the top tool bar. ![](https://github.com/skydivercactus/simpletrons/blob/dev/docs/images/firefox_yCie7nThp5.png)
2. In the black terminal window, please type in `cd simpletrons` and press enter. You should see file directory change to showing you're simpletrons folder as shown below. [As shown in below photo]

![](https://github.com/skydivercactus/simpletrons/blob/dev/docs/images/totermw_wQGUXC40nC.png)

3. Please type in `python3 main.py` and press enter [As shown in below photo]

![](https://github.com/skydivercactus/simpletrons/blob/dev/docs/images/totermw_knKakcMXuV.png)

4. Give it a few seconds to load the software you should see a few messages, if no errors occurs a window should open as shown in below photo. If that is all working you can move to next setup to setup workspace. 

![](https://github.com/skydivercactus/simpletrons/blob/dev/docs/images/python_YUwSVq3gs1.png)

Note: Program cannot be closed, if closed calibration of containers or protocol will be lost. [ Importing Protocol / Calibration is not supported yet ]. Exporting Protocol is currently available via protocol File - Export Protocol. 

# Setup Workspace (Containers Setup)

Please Note: The current pre-load workspace is based off configuration below. 
This can editable by the tech within the `main.py` function. 

<details>
  <summary>Default Container</summary>

* Tip Rack 1000ul (Location: A2)
* 24 Well Plate (Location: A1)
* 48 Well Plate (Location: B1)
* Tip Trash (Location: B2)


</details>

1. Using the drop down menu to select the container that is present on the workspace for you protocol. 

![](https://github.com/skydivercactus/simpletrons/blob/dev/docs/images/python_DrG7P3BBdj.png)

2. Once you have selected all the containers. Click on the save button to process to next setup to setup the pipette tab.




# Create Pipette (Pipette Setup)
After setting up workspace for you tip/trash rack. You need to setup this tip a rack/trash if you wish to use pick up tip/return tip/trash tip options. 


Please note: The default configuration of the pipette is below parameters with a tip rack and shared trash. If you setup varies please use the setup tool to create your custom pipette. If you are Tech, please refer to [ Default Pipette Setup ] to save your pipette parameters.

<details>
  <summary>Default Pipette Setup</summary>

**Axis B (Left)**
* 1000ul Pipette
* Max Volume: 1000ul
* Min Volume: 100ul
* Speed: 600 Aspirate , 800 Dispense
* Channel: 1
* Default Tip Racks [A2 Location]
* Default Tip Bin [B2 Location] - Shared Bin


**Axix A(Right)**
* 100ul Pipette
* Max Volume: 1000ul
* Min Volume: 100ul
* Speed: 600 Aspirate , 800 Dispense
* Channel: 1
* Default Tip Racks [A3 Location]
* Default Tip Bin [B2 Location] - Shared Bin

</details>

1. Select the desire axis corresponding to left and right pipette on the OT-1. 
2. Setup parameters for your pipette 
3. Double check tip and trash tip is selected
4. Save the pipette

![](https://github.com/skydivercactus/simpletrons/blob/dev/docs/images/python_e1NXU1NBMW.png)

# How to Calibrate Pipette

Calibration of the pipette is vital process [This step is optional as this should be setup already by lab techs] You can still use below step to double check calibration setting. 

1. Select "Step 3 Calibrate Pipette Tab"
2. Select “Connection To Robot” Under Movement Slider
3. Select Connect > Reset > Home [If you don't see the robot move/home back to top right back corner. Try on Manual Connection and > Reset > Home] 

![321ff8a9a4164a852aad40e046727c97.png](https://github.com/skydivercactus/simpletrons/blob/master/docs/images/d93b50c6150d48ccb0880b7308796afa.png)

4. Click on the drop down to calibrate (Pipette B [Left Pipette Axis] and Pipette A [Right Pipette Axis])
5. Click on drop down position to check calibration for top position for selected Pipette. 
6. Click on gear icon[You should see the pipette go to selected position], go through all the position to check if they are correct. 
7. If all the calibration is correct can you skip step 8-10


![](https://github.com/skydivercactus/simpletrons/blob/dev/docs/images/python_dui6HQZFAl.png)

If the calibration seem incorrect, you can attempt to calibrate using below step or lodge a request for Lab tech to re-calibrate the pipettes. 

8. Adjust the calibration position using Up / Down arrows. You can use the slider to increase the movement speed. 
9. Save the calibration once position is correct. 
10. Continue to calibrate the remaining positions \[top, button, blow\_out, drop\_tip\]

# How to Calibrate Containers

Note: Calibration point is first well or tip on the rack, in most setup should be bottom left corner. 

1. Select the desire pipette and corresponding container to calibrate with in drop down. 

2. Click on the home button to confirm robot is homed correctly before proceeding to next step. 


![](https://github.com/skydivercactus/simpletrons/blob/dev/docs/images/python_FaCqP0ht43.png)

3. Click on gear icon to move to calibration point to check if software pre-programmed calibration point is correct. 
[Note: in graphic ui hint for difference between tip/well calibration]

4. Click on the save button if calibration is correct. If not use the keypad to move to correct calibration location and press save. 
[Hint: Calibrate Tip-Track First, once tip is pickup you can calibrate the remaining of the containers]
[Hint: Use the gear icon to check if calibration has been saved successfully.]

5. Go ahead and calibrate all the loaded containers. 

[Do note: If the movement is not corresponding to command, you may have hit limit of the robot. You would need to click on home to reset and produce from step 3 again] 

6. This process is require to be completed for all loaded containers to ensure calibration is properly stored for protocol stage. 

# How to program a protocol [Simple Transfer]

This is a simple transfer function, transfer one set volume from one well cell to another. It can be on same well plate or into a different well plat in a different location. 

Note: Ensure you have setup workspace with require labware/pipette and calibration of container is performed. 

1. Select File - New Protocol
2. Select "Simple Transfer" Under Shortcut dropdown
3. Select a Pipette 
4. Set a Name for the step or leave it blank
5. Set a Friendly for this step or leave it blank
6. Enter a Transfer Volume
7. Select a Aspirate Container in dropdown
8. Enter desire aspirate cell
9. Select a Dispense Container in dropdown
10. Enter desire dispense cell
11. Click on the save button to save step
12. Repeat this process for the next step. 
13. Once full protocol is ready, click on File - Start Protocol

![](https://github.com/skydivercactus/simpletrons/blob/dev/docs/images/python_C2NTyfbjat.png)

# How to program a protocol [One to Many Transfer]

This is a simple one to many function, transfer one set volume from one container column or row. It can be save plate or different.

Note: Ensure you have setup workspace with require labware/pipette and calibration of container is performed. 

1. Select File - New Protocol
2. Select "One to Many" Under Shortcut dropdown
3. Select a Pipette 
4. Set a Name for the step or leave it blank
5. Set a Friendly for this step or leave it blank
6. Enter a Transfer Volume
7. Select a aspirate Container in dropdown
8. Enter desire aspirate cell
9. Select a dispense Container in dropdown
10. Enter desire dispense row (number[1-12]) or a column (Alphabet [A-Z] )
11. Click on the save button to save step
12. Repeat this process for the next step. 
13. Once full protocol is ready, click on File - Start Protocol

![](https://github.com/skydivercactus/simpletrons/blob/dev/docs/images/python_zwlbZlKHCS.png)

# How to export a protocol
1. After creating the desire protocol, in the protocol UI select "File -- Export Protocol" in title menu 
2. Enter a name if you wish to save the protocol as.
3. Click on the save.

[Protocol are save by default in folder export in simpletrons folder]. 

# How to import a protocol

1. Start the application as usual via command line. [[More Info](https://github.com/skydivercactus/simpletrons/wiki/Getting-Started-%5B-End-User-Manual-%5D#starting-graphical-interface-simpletrons)]
2. Select File - Import Protocol
3. Use the file browser and select the desire protocol .db you wish to import. 
4. Click on start on popup window to start loaded protocol.

