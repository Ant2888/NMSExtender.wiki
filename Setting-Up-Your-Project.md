# Creating The Project

So as far as making mods for the NMSE goes I would say this is probably one of the **MOST** important portions to make sure you follow correctly.

So assuming you have done everything before this properly and you have NMSE setup and compiled than you are ready to start making your first mod!

In this section I will be simply showing how to setup your project. It won't really have any functionality other than to show how to properly make an NMSE compatible mod.

## Setting Up

To start off let's create an empty, C++, project. I'll name it ExampleProject. To do this: Right-click Solution 'NMSExtender' -> Add -> New Project. Than create a project just like this.

![CreateProj](https://i.gyazo.com/cb14a5f3c7f30e7066d9c2f145771f2a.png) 

I usually then delete the Header, Resource, and Source folders/filters but you don't have to you if you like them.

After creating the empty project "Add" a "C++ File" and name it whatever you like. This will be our main that we will further develop in the next section. For now we are going to leave it empty. (We just needed to do that so that our build will generate both linker options and the C/C++ tab)

![CreatingMainEmpty](https://i.gyazo.com/83745207f5c7ca16f4bac5b7b2b202ae.gif)

## Setting The Properties

Okay **please pay attention to this,** if you mess almost **ANY** of this portion up your program will almost definitely not compile/work properly.

This portion will be setting up EVERYTHING required to make sure your program compiles properly. It is split up into each section that matters.

To start Right-click the project and go to "Properties"

###Note

If you do not see a property page header, assume that you do not have to set that page up!

### Configuration Manager

So to start the top of your "Properties" page most likely looks like this. 

![configman](https://i.gyazo.com/25453b574a9d31cd5f0dab7abe1ebb23.png)

Now the Active(Debug) is fine (if it doesn't say that change it to that, though it should). We want to change the "Platform" to x64. To do this simply click "Configuration Manager", Under Platform, next to ExampleProject, click "New..." than select x64 (or create it if it asks you) and make sure the "Create New Solution Platforms" box is unchecked.

**Also make sure that the "Build" box is checked!**

![configsetup](https://i.gyazo.com/f4e0e9dc1f8b2d5dfb9d2ba97722ec61.gif)


### Common Properties

In this section we need to make the mod dependent on both the NMSE_Libs and NMSE_Core. To do this we need to navigate the properties page (as shown above) and click on the "Common Properties" section. 

![commonprops1](https://i.gyazo.com/e580acfd0e4d998b8eab8d94705973b9.png)

Now we just need to click "Add New Reference" and select both "NMSE_Core_1_0" and "NMSE_Libs".

![commonprops2](https://i.gyazo.com/bdf924f4c8232db1be564ce0585f8fd1.png)

After checking them you just press okay and you have then set the dependencies up.

### Configuration Properties > General

![cfgg](https://i.gyazo.com/3b32b7f071b6b1ec583e15ad7d574067.png)

### Configuration Properties > C/C++ > General

![cfgcg](https://i.gyazo.com/46d03c783a0412a8662cdc9a0e12aab3.png)

### Configuration Properties > C/C++ > Optimization

I'd recommend turning off Optimization as it COULD make some very erroneous choices since the way we will be programming with the use of this application isn't typical.

![cfgco](https://i.gyazo.com/db1adefbc7741f5e7fdd695a34ef7692.png)

### Configuration Properties > C/C++ > Preprocessor

For this you can simply copy what you see but be sure to make the EXAMPLEPROJECT_EXPORTS reads as YOURPROJECTNAME_EXPORTS.

![cfgPreproc](https://i.gyazo.com/7463c0b2b298aad79156cdec23aa48bf.png)

### Configuration Properties > C/C++ > Code Generation

![cfgccg](https://i.gyazo.com/4376cd5bbc3541631fddab30620e0ab5.png)

### Configuration Properties > C/C++ > Precompiled Headers

Just make sure you have NOT using Precompiled headers selected.

### Configuration Properties > C/C++ > Advanced

![cfgca](https://i.gyazo.com/f51b356bbddf41baadd36811c59815ab.png)

### Configuration Properties > Linker > General

![cfglg](https://i.gyazo.com/6896c5393808618ac1d8a454a8926750.png)

### Configuration Properties > Linker > Input

![cfgli](https://i.gyazo.com/8136af64df93eff7c114d201dce23710.png)

### Configuration Properties > Linker > Debugging

![cfgld](https://i.gyazo.com/e8d35f5b86b4e34229820d4304f04ae3.png)

### Configuration Properties > Linker > System

![cfgls](https://i.gyazo.com/bda8f3e316cec2689ccb1c9e50dd02d6.png)


And that's it. I'd recommend double checking and make sure that you've set everything properly. For future references you can always just use NoHUD or any other projects (that aren't core) and just jump back and forth to make sure you have set up everything properly.
