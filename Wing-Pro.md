Wing handles external tools by way of creating custom Python scripts that interact with the Wing API. This limits the ability to utilize external tools to only Wing Pro. The lower priced Wing IDE packages do not contain the extensibility API.

Copy the following script, modify it where necessary (e.g. the path to the MXSPyCOM.exe application) and save it to:
**%APPDATA%\Wing IDE 6\scripts**, and then restart Wing.
Activate the **Edit\Preferences** menu command
In the **Preferences** dialog navigate down the left-hand column to the **Keyboard** option


***
import os\
import subprocess\
import wingapi\
\
def execute_script_in_3ds_max():\
    app = wingapi.gApplication\
    doc = app.GetActiveDocument()

    if doc:
    # Save the active doc first
        wingapi.gApplication.ExecuteCommand("save")
        filepath = doc.GetFilename() # This method is misnamed, as it returns the filepath.
        mxspycom_filepath = "C:\\Program Files\\MXSPyCOM\\MXSPyCOM.exe"
        if os.path.exists(mxspycom_filepath) and os.path.exists(filepath):
            subprocess.Popen([mxspycom_filepath, "-s", filepath])
***



