# Opening the designer
To edit the gui components you need the Qt Designer application. This application is installed with the pyqt5_tools package. 

You can locate designer.exe in the folder where you installed your packages using SIP. For example:
* PycharmProjects\LabelingApp\venv\Scripts\designer.exe
* PycharmProjects\LabelingApp\venv\Lib\site-packages\pyqt5_tools\Qt\bin\designer.exe

# Editing the dialogs
The dialogs are stored in LabelingApp/gui/designer

# Generating python code from gui .UI files

To generate the python code from the .UI files, use the pyuic5 program as follows: 
pyuic5 -x filename.ui -o filename.py

An error may be generated due to following line of code in generated .py file 'self.verticalLayout.addWidget(self.mediaPlayer)'. The workaround for now is to outcomment this line.

