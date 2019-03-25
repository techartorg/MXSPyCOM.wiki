To add an user tool to UltraEdit go to the **Advanced** tab, and in the **User Tools** dropdown button in the **Tools** group active the **Configure tools** command

![](https://github.com/JeffHanna/MXSPyCOM/blob/master/images/ue_ribbon_pre.png?raw=true)

This will display the **Tools Configuration** dialog

![](https://github.com/JeffHanna/MXSPyCOM/blob/master/images/ue_external_tools_dialog.png?raw=true)

In this dialog:
* Click **Insert** to create a new user tool.
* In the **Menu item name** box type a name for the tool. In this example "Execute Script in 3ds Max" was used as a name.
* In the **Command line** box type the full path to where MXSPyCOM.exe was stored on your hard drive, a space, either _-f_ or _-s_ (depending on whether you want MXSPyCOM to suppress error dialogs in 3ds Max), a space, and then the UltraEdit variable name for the currently active file, which is %f, enclosed in double quote characters. 
e.g. _C:\Program Files\MXSPyCOM\MXSPyCOM.exe -f "%f"_.
* Click the **Options** tab. Ensure the **Program Type** is set to **DOS Program** and that the **Save active file** checkbox is checked.

![](https://github.com/JeffHanna/MXSPyCOM/blob/master/images/ue_configure_tools_dialog_options_tab.png?raw=true)

* Click the **Output** tab. Ensure the **Capture output** checkbox is unchecked.

![](https://github.com/JeffHanna/MXSPyCOM/blob/master/images/ue_configure_tools_dialog_output_tab.png?raw=true)

* Click the **OK** button to close the dialog.

The new external tool will appear under the **Configure tools** command in the **User Tools** dropdown on the **Tools** group of the **Advanced** tab.

![](https://github.com/JeffHanna/MXSPyCOM/blob/master/images/ue_ribbon_post.png)

More information on creating user tools in UltraEdit can be found [here](https://www.ultraedit.com/support/tutorials-power-tips/ultraedit/user-and-project-tools.html).