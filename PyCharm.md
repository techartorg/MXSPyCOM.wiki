In PyCharm external tools are created in the **External Tools** section of the **Settings** dialog. Open that dialog by activating the **File\Settings...** menu command

![](https://github.com/JeffHanna/MXSPyCOM/blob/master/images/pycharm_settings_dialog.png)

In the **Settings** dialog click the green + button to add a new command. The **Create Tool** dialog will be displayed.

![](https://github.com/JeffHanna/MXSPyCOM/blob/master/images/pycharm_create_tool_dialog.png)

In the **Name** box enter a name for the tool
In the **Program** box either use the **...** button to browse to MXSPyCOM.exe or enter the full path to the program. e.g. _C:\Program Files\MXSPyCOM\MXSPyCOM.exe_
In the **Arguments** box enter either **-s** or **-f**, a space, and then the PyCharm variable for the currently loaded file, **$FilePath$** enclosed in double quotes, e.g. _-s "$FilePath$"_.
Click the **OK** button to close the **Create Tool** dialog.
Click the **OK button to close the **Settings** dialog.

The external tool will be available in PyCharm's **Tools\External Tools** menu list.

![](https://github.com/JeffHanna/MXSPyCOM/blob/master/images/pycharm_menu_post.png)

More information on external tools in PyCharm can be found [here](https://www.jetbrains.com/help/pycharm-edu/settings-tools-external-tools.html).
