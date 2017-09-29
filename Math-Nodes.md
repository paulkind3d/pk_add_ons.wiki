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