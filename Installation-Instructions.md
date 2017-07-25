How to install the contained scripts into your project.

1. Copy the folder pk_tools.  
2. Paste the copied folder into the root directory of your project.  
3. Open scripts/lua/project.lua inside your project and add the following line directly below the line reading "Project = Project or {}".  
`require 'pk_add_ons/scripts/pk_initialize'`
4. Save and close project.lua  
5. Open the boot.package file in your project and add the following line below "lua = [" and before the closing "]"  
`"pk_add_ons/scripts/*"`
6. Save and close boot.package  

Inside your project, you should now have access to the nodes.  All nodes contained will be found in level/unit/external flow drop-downs under the heading "PK_Add_Ons".  

## Other Goodies!!!  
### Content  
Included in this package you will find some other useful goodies in the content folder.  
  
**Direction Null** - A helper unit great for using as a locator.  This null allows you to see the exact direction your null is facing.  Yellow is Up, Arrow faces Forwards.  The null has built in flow to auto-hide itself when the project is played.  
**laser_pointer** - The required models/textures to ensure that the laser pointer works by default.  Feel free to investigate/edit these files to create different laser pointer and contact models and textures.  Note: The laser pointer node allows you to connect content from within your project so you can copy these and connect them manually if you plan to edit them and fear you may break the originals.  
**teleport_icon" - Used by the no_button_teleport node these models can be edited/modified or used as is by default. 
  
### Shaders
Some nice efficient shaders are also included.
**Decal** - Comfortable, simple and efficient decal shader.  
**Paralax** - For users needing more than just normal maps, this shader allows the use of a height map to bring out paralax functionality.  
**Particle Animated** - This shader uses a clever "hack".  By using rotation it gives you a consistent starting point and ending point for flip book animated particles.  The rotation adjust is a multiplier in case you also want to use rotation for rotation.  Setting to 0 nullifies all rotation inputs, 1 is normal rotation.  
**Particle Default** - My standard particle shader.  
**RMA** - Efficient node for RMA style materials.  
**RMA_DS** - Double sided RMA.  
**RMA_EM** - RMA material with Emissive Controls.  
**RMA_EM_O** - RMA material with Emissive and Opacity.  
**RMA-O** - RMA with Opacity.  
**RMA_O_Panner** - Simple panner material useful for panned materials.  
**Simple_Color** - Simple efficient node for applying solid colors to your meshes.  
**Simple_Color_O** - Same as above with opacity controls.  


