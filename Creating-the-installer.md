# Creating the .exe file
In the root project folder, run the following commands in the console:
1. `pyinstaller main.py`
2. `pyinstaller main.spec`

This will create the .exe and related distributables for running the Python program. The resulting files can be found in the `dist` folder.

# Creating the installer
In Inno Setup Compiler, open `LabelingApp.iss`. In the menu bar, go to `Build` > `Compile` to create the installer.
Once the compilation is complete, the installer can be found in the build output folder. To open the folder, go to `Build` > `Open Output Folder`.