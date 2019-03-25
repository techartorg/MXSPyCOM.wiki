To add an external tool to Visual Studio activate the **Tools\External Tools...** menu command
![](https://github.com/JeffHanna/MXSPyCOM/blob/master/images/vs_menu_pre.png)

This will display the External Tools dialog

![](https://github.com/JeffHanna/MXSPyCOM/blob/master/images/vs_external_tools_dialog.png)

In this dialog:
* Click **Add** to create a new external tool.
* In the **Title** box type a name for the tool. In this example "Execute Script in 3ds Max" was used as a name.
* In the **Command** box type the full path to where MXSPyCOM.exe was stored on your hard drive.
* In the **Arguments** box first type either _-f_ or _-s_ (depending on whether you want MXSPyCOM to suppress error dialogs in 3ds Max), a space, and then the Visual Studio variable name for the currently active file, which is _$(ItemPath)_ enclosed in double quotes. e.g. _C:\Program Files\MXSPyCOM\MXSPyCOM.exe -f "$(ItemPath"_. The button to the right of the Arguments box will bring up a dialog listing all of the Visual Studio tool variables and their descriptions.
* Click the **OK** button to close the dialog.

The new external tool will appear in the Visual Studio **Tools** menu

![](https://github.com/JeffHanna/MXSPyCOM/blob/master/images/vs_menu_post.png)

More information on creating external tools in Visual Studio can be found [here](https://docs.microsoft.com/en-us/visualstudio/ide/managing-external-tools).