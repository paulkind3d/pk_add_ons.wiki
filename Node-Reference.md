# PK Add Ons > Math 
  
## Vector Lerp over Time
Transition from one vector to another.  Several Smoothing choices.  
  
![Vector Lerp Over Time](https://github.com/paulkind3d/pk_add_ons/blob/master/wiki_images/vector_lerp_over_time.PNG)
  
### Inputs
**From Vector** – Starting point/vector  
**To Vector** – Ending point/vector.  
**Transition Time** – How long (in seconds) the transition should take  
**Transition Type** – Easing functions.  
**Lerp Vector** – Lerps from the From Vector to the To Vector
**Reset Lerp** – Resets the Lerp
  
### Outputs
**Complete Out** – Pulses when complete.  
**Common Out** – Fires Every Frame. 
**Complete** – Signals “True” when complete, “False” if not.  
**Ratio** – Gives an output from 0 to 1 based on its percentage of completion.  
**Vector Out** – The current Position in the Lerp. 
  
# PK Add Ons > VR  
  
## Laser Pointer
Creates a highly customizable laser pointer (supply your own mesh(s) for laser/contact or leave blank to use the default ones supplied)  
  
![Laser Pointer](https://github.com/paulkind3d/pk_add_ons/blob/master/wiki_images/laser_pointer.PNG)
  
### Inputs
**Hit Filter** – Enter the fit filter you want to use.  
**Hit Types** – Selects the hit types (Dynamics, Statics, or Both) you want the laser to interact with.  
**Invert Projection** – Flips the laser.  
**Laser Contact Unit** – (Optional) Lets you supply a custom Laser Contact Unit.  
**Laser Unit** – (Optional) Lets you supply a custom Laser Unit.  
**Length** – The maximum distance the laser will test for a contacted unit.  
**Offset (X,Y,Z)** – Lets you offset the laser starting point.  
**Projection** – Defines the projection type.  Laser Only, Contact Only, Laser and Contact.  
**Rotation** – The direction you want to fire the laser pointer.  
**Start Position** – The position the laser pointer starts from.  
**Start Laser** – Pulse once to start the laser.  
**Stop Laser** – Pulse once to Stop the laser.  
**Level Update** – Activates/Runs the laser.  

### Outputs  
**Hit**– Pulses once when it hits a new collision object.  
**Not Hit** – Pulses once when it is no longer hitting a collision object.  
**Common Out** – Pulses every frame.  
**Distance/Laser Scale** – Gives the distance/laser length.  
**Hit Actor** – Gives the actor being hit by the laser.  
**Hit Actor ID** – Gives the actor id of the actor being hit.  
**Hit Normal** – Gives the Normal Vector of the hit position.  
**Hit Normal Rotation** – Gives the Rotation of the hit Position.  
**Hit Position** – Gives the location in world space of the position hit by the laser.  
**Hit Unit** – Gives the unit hit by the laser.  
**Hitting** – Replies with true/fasle for whether the laser is currently hitting a physics actor.  
**Laser Contact Unit Out** – Gives access to the laser Unit.  
**Laser Contact Unit** – Gives access to the laser contact unit.  

## Gaze Teleport
Gaze in a direction, icon counts down, you teleport to the location.  No other interaction required.  Useful for teleportation when no controller is wanted.

![Gaze Teleport](https://github.com/paulkind3d/pk_add_ons/blob/master/wiki_images/gaze_teleport.PNG)

## Inputs  
**Collision Filter** - Allows for a specified collision filter to be used for gazing interaction.  
**Collision Type** - Allows for Collision Type selection (Static, Dynamic, Both).  
**Gaze Allowance** - Gaze distance required to break the teleport countdown.  
**Gaze Length** - Maximum distance permitted forgaze/teleport.
**Gaze Position** - The starting Location of the Gaze.  
**Gaze Rotation** - The rotation of the gaze.  
**HMD Scale** -  The scale of the HMD.  
**HMD Type** - Allows you to choose you HMD type.  
**Teleport Icon** - Optionally you can supply a custom teleport icon.  An animated Icon is supplied by default if a unit is not supplied.  
**Teleport Time** - The duration of the countdown timer before teleporting.  
**Trigger Time** - How long you need to gaze at a specific spot before the teleport teleport function starts.  
**In** - Input action for the teleport to be used.  

## Outputs
**Teleport Complete** - Pulses once when a teleport has occurred.  
**Common Out** - Pulses whenever "In" is triggered.  
**Icon Distance** - Outputs the Icons distance from the Gaze Position.  
**Teleport Percent Complete** - Outputs from 0 to 1 denoting its completion percentage.  

# PK Add Ons > Lights  
## Light Flicker  
Flickers a light unit  
  
 ![Light Flicker](https://github.com/paulkind3d/pk_add_ons/blob/master/wiki_images/light_flicker.PNG)  
  
### Inputs  
**Flicker Time Max** – The maximum amount of time in seconds a light will remain in a flicker state for.  
**Flicker Time Min** – The minimum amount of time in seconds a light will remain in a flicker state for.  
**Light Index** – Usually 1.  This is the node of the light source.  
**Light Intensity Max** – The maximum brightness a flicker state can be.  
**Light Intensity Min** - The minimum brightness a flicker state can be.  
**Light Unit** – The light unit you want to affect.  
**Pause Flicker** – Pauses the flicker.  
**In** – Update every frame to flicker the light.  

### Outputs
**Out** – Pulses each time any of the input events are fired.

# PK Add Ons > Materials
## Color to Percent 
Lets you input a standard RGB (255, 255, 255) value and outputs a stingray appropriate color.  
  
 ![Color to Percent](https://github.com/paulkind3d/pk_add_ons/blob/master/wiki_images/color_to_percent.PNG)  
  
### Inputs
**Color** – A vector containing the standard RGB values.  0-255.

### Outputs
**Percent** – A vector containing the RGB values as a percent. 0-1

# PK Add Ons > Cursor  
## Enable/Disable Cursor 
Toggles the cursor on and off.  
  
 ![Enable Disable Cursor](https://github.com/paulkind3d/pk_add_ons/blob/master/wiki_images/enable_disable_cursor.PNG)  
  
### Inputs  
**Enable Cursor** – Pulse once to activate the cursor.  
**Disable Cursor** – Pulse once to disable the cursor.  
**Toggle Cursor** – Pulse once to swap the toggle the state of the cursor on/off.
### Outputs
Out – Pulses each time any of the input events are fired.

## Super Debugger
Debugs any data type, prints to screen or console, lets you even set a prefix/suffix message.  
  
![Super Debugger](https://github.com/paulkind3d/pk_add_ons/blob/master/wiki_images/super_debugger.PNG)  
  
## System Time
Output the current time in string or numeric format.  Calculates the Meridiam, offers both 12h and 24h format.  
  
![System Time](https://github.com/paulkind3d/pk_add_ons/blob/master/wiki_images/system_time.PNG)
  
### Inputs
**Twelve Hour Notation** - Chooses the format of the output.  If true, 12 hour notation, if false, 24 hour notation.

### Outputs
**Current Day (String/Numeric)** - Outputs the Current Day (1-7).  
**Current Hour (String/Numeric)** - Outputs the current Hour (1-12 or 1-24 depending on notation selection).  
**Current Minute (String/Numeric)** - Outputs the current Minute (0-60).  
**Current Month (String/Numeric)** - Outputs the current Month (1-12).  
**Current Second (String/Numeric)** - Outputs the current Second (0-60).  
**Current Year (String/Numeric)** - Outputs the current Year (ie: 2017)
**Meridiem** - Outputs whether the time is AM or PM.

## Super Sum
Add a bunch of numbers together.

## Look at Unit
Have one unit or unit mesh look at specified unit.  Allows for smoothed start for extra goodness.  
  
![Look at Unit](https://github.com/paulkind3d/pk_add_ons/blob/master/wiki_images/look_at_unit.PNG)  
  
### Inputs
**Flat Rotation** – Boolean, if true, locks the z axis.  If false allows free rotation on all axis.  
**Invert Z** - Allows you to flip the Z rotation axis if the rotation is reversed.  
**Looker Unit** - The Unit that will be looking towards the Observed Unit.  
**Looker Unit Mesh** - (Optional) Allows a specific mesh within the Looker Unit to look towards the Observed Unit.  
**Observed Unit** - The Unit you want the Looker Unit / Looker Unit Mesh to look at.  
**Smooth Results** - Smooths the initial look.  
**Stop Looking** - Boolean, If true will stop the look function.  
**Transition Time** - If Smooth Results is true, this time in seconds is how long it will take for the smooth operation to happen.

### Outputs
**Out** - Pulses every frame the Look At function is fed.

## Super Concatenator
Concatenates a bunch of strings together, allows you to use a custom concatenator plus prefix/suffix strings.  
  
![Super Concatenator](https://github.com/paulkind3d/pk_add_ons/blob/master/wiki_images/system_time.PNG)
  
### Inputs
**Concatenator** - The separator you wish to use.  (ie: , / : space )  
**Message 1** - 1st String you want to concatenate.  
**Message 2** - 2nd string you want to concatenate.  
**Message 3** - 3rd string you want to concatenate.  
**Message 4** - 4th string you want to concatenate.  
**Message 5** - 5th string you want to concatenate.  
**Message 6** - 6th string you want to concatenate.  
**Message 7** - 7th string you want to concatenate.  
**Message 8** - 8th string you want to concatenate.  
**Prefix** - A prefix to the concatenated string.  
**Suffix** - A suffix to the concatenated string.  
  
### Outputs
**Concatenated String** - The output string.



## Replace Material
Swap Materials the easy way!

## Replace and Remember Material
Swaps materials but remembers its original material.  Use reset to return the material to its original.  Use reset all to return any meshes youve swapped materials on to their original state.



## Do Once with Reset
Outputs only once until reset.  
  
![Do Once With Reset](https://github.com/paulkind3d/pk_add_ons/blob/master/wiki_images/do_once.PNG)  
  
### Inputs
**Do Once** - Repeated Pulses will only continue through the "controlled out" the first time.  Thereafter all other pulses are ignored.  
**Reset** - Pulse to reset and allow another pass through.  

### Outputs
**Controlled Out** - Pulses only once until reset.

## Simple Timer
An easy to use timer in seconds that allows you to set/reset whenever you need.  Set/Reset with Set Timer input, Test with Check Timer input.

# PK Add Ons > FlowControl

## Single Sequence  
![Single Sequence](https://github.com/paulkind3d/pk_add_ons/blob/master/wiki_images/single_sequence.PNG)
Run down a sequence with each consecutive click.  Allows for looping, notifies when the sequence is complete and more.  Great for switching cameras in a sequence, or well anything you need to do regarding sequential input pulses.

## NTh Update
Updates every Nth Update.  Great for sending messages to the console so you don't flood it.

## Multi-Bool Tester
Allows you to test multiple Boolean inputs to see if they pass.

![Multi-Bool Tester](https://github.com/paulkind3d/pk_add_ons/blob/master/wiki_images/multi_bool_tester.PNG)

### Inputs
**Bool_#_In** - The boolean you want to test against the rule.  
**Bool_#_Rule** - The boolean state required for the given boolean to pass.  

### Outputs
**Passed Test** - Pulses when all booleans are in accordance with their rules.  
**Common Out** - Pulses whenever the test is performed.


