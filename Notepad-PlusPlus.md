To add a command to Notepad++ activate the **Run\Run** menu command

![](https://github.com/JeffHanna/MXSPyCOM/blob/master/images/notepad%2B%2B_menu_pre.png)

This will display the Tools Configuration dialog

![](https://github.com/JeffHanna/MXSPyCOM/blob/master/images/notepad%2B%2B_run_dialog.png)

In this dialog:

Either use the **...** button to browse to the location of MXSPyCOM.exe or type the path in. After the path add a space, either **-f** or **-s**, another space, and then **"$(FULL_CURRENT_PATH)"**, e.g. _C:\Program Files\MXSPyCOM\MXSPyCOM.exe -s "$(FULL_CURRENT_PATH)"_

Click the **Save** button, this will display the **Shortcut** dialog.

![](https://github.com/JeffHanna/MXSPyCOM/blob/master/images/notepad%2B%2B_shortcut_dialog.png)

In the **Name** box enter a name for the command, e.g. _Execute Script in 3ds Max_
If desired, enter selections to create a hotkey combination to active the command.
Click the **OK* button to close the dialog.

The new command will appear on the **Run** menu.

![](https://github.com/JeffHanna/MXSPyCOM/blob/master/images/notepad%2B%2B_menu_post.png)