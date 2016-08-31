## Setting Up The Directory

So if you downloaded the repository, open the ZIP in whichever program you prefer and drag and drop it to whatever directory you want to work with it in. Otherwise the other methods you should already know where your directory is.

![SetupNMSE](https://i.gyazo.com/0d0fe0010cd1088829e072500d5862f2.gif)

## Opening NMSE In Visual Studios

After setting up your directory navigate to it and open NMSExtender.sln. It should open up in Visual Studio 2013 (if not make sure you select 2013 specifically no other versions).

![OpeningNMSE](https://i.gyazo.com/8f225a545c57591b83823d79d56d9944.gif)

### Note

The solution will probably have some missing projects now and then. Unless you are missing: NMSE_Libs, NMSE_Core_1_0, NMSELauncher, NMSE_steam, or NoHUD, I wouldn't worry about it. You can just delete them.

![DeletingMissingProj](https://i.gyazo.com/6d90527d694ccfeafb12bbdfb7539794.gif)

## Compiling NMSE

Now that you have everything setup you should be able to build NMSE straight out of the box. You may get a few warnings but as long as there are no errors you should be good.

![BuildNMSE](https://i.gyazo.com/7979151e46bf32af1c018efd1b556212.png)

Something you want to make sure you are doing is building in **Debug x64**. Sometimes it switches to release and, if it does, you simply have to switch it back.

![SwitchingtoDebug](https://i.gyazo.com/3342b566b463374d28133a1285ff4338.png)