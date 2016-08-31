## What it is
NMSE is the No Man's Sky Extender. It is a modding tool designed to map out the NMS API through revealing the functions inside the engine.

The way NMSE can does this is through being launched through NMSELauncher. When the NMSELauncher boots up it hooks into the NMS process memory and injects all of the NMSE dll's into it, so they now run inside the program itself. After which the program begans to create hooks into all the mapped out callback registers that have been created and are used and also begins to load in all the mods that the user has.

## Uses
NMSE has MANY uses currently and will continue to grow with further development. NMSE maps out the games API and lets users tweak things for their own. 

I keep everything open source so if users wish to overwrite hooks they just have to look and see if that's possible (Look in the tutorials for how to do so). Some currently can not be overwritten safely (such as the ingame ogl init function).

## Modding Applications
Since NMSE's released a few mods showing just its BARE functionality have arisen. Some mods include: [NoHUD](http://www.nexusmods.com/nomanssky/mods/11/?); this allows you to toggle the HUD on and off with a simple button click, [Item Stacking](http://www.nexusmods.com/nomanssky/mods/108/?); this mod increases the stacking size limits and more.

Right now these mods are just very bare usage of what the NMSE will be capable of as it continues in development and I hope to see some more really fantastic mods as I do so.