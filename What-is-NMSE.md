## What it is
NMSE is the No Man's Sky Extender. It is a modding tool designed to map out the NMS API through revealing the functions inside the engine.

The way NMSE can does this is by being launched through NMSELauncher. When the NMSELauncher boots up, it hooks into the NMS process memory and injects all of the NMSE .dlls into it, so they now run inside the program itself. After this, the program begins to create hooks into all the mapped out callback registers that have been created and are used as well as well as begin to load all the mods that the user has installed.

## Uses
NMSE has *many* uses currently and will continue to grow with further development. NMSE maps out the game's API and let's users tweak things for themselves. 

I keep everything open source so if users wish to overwrite hooks they just have to look and see if that's possible (look in the tutorials for how to do so). Some currently can not be overwritten safely (such as the in-game OGL init function).

## Modding Applications
Since NMSE's released, a few mods showing just it's BARE functionality have arisen. Some mods include:
* [NoHUD](http://www.nexusmods.com/nomanssky/mods/11/?): this allows you to toggle the HUD on and off with a simple button click, 
* [Item Stacking](http://www.nexusmods.com/nomanssky/mods/108/?): this mod increases the stacking size limits and more.

Right now these mods are just very bare usage of what the NMSE will be capable of as it continues in development and I hope to see some more really fantastic mods as I do so.