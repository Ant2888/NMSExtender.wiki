This step in the process is actually very simple but very crucial.

Without the exports file the linker has no idea what functions your DLL is going to provide. So we simply create an export of the `OnStart` method we make.

### Note

In further tutorials you will be adding to this file so don't completely forget about it. Whenever you place some function inside that extern "C" portion you will most likely be adding it to the exports. More on that in Registering Your Function.

## Exports File
You'll start by creating an exports.def file right in your project. You can do it the same as you added the C++ file. Right-click the project > Add > New Item. Than just ignore the rest and just name it exports.def

![exports](https://i.gyazo.com/2fb0ed9118f2d1fab49540f05ee39801.png)

Than you'll fill the file with the following (be sure to change the name accordingly):

```yaml
LIBRARY "ExampleProject"
EXPORTS
OnStart
```

And that's it. It is as simple as that.