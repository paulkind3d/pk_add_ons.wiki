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
