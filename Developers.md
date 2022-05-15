
***

> This installation page is made for **Windows 10** only.
# Installation
1. Clone this repository from GitHub.  
_If you don't know how or run into issues, visit [this](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token) method_
2. The project was developed with [Python 3.8](https://www.python.org/downloads/release/python-380/) interpreter.
3. Use requirements.txt with PIP to install missing python packages.  
_It is recommended to use a Python environment when installing differing versions of the same packages.  
Run `pip install -r requirements.txt` to install._


## Required software
Where error messages occur, please download and install the corresponding software (it is possible some software is already setup correctly):
* [VS C++ Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) Select ```Desktop & Mobile``` > ```Desktop development with C++```
* [ExifTool](https://exiftool.org/) Add the ```exiftool.exe``` into the root directory.
* [ffmpeg](https://ffmpeg.zeranoe.com/builds/) is required to be able to acquire time information from video files.
* [LAV filters codec](https://files.1f0.de/lavf/LAVFilters-0.74.1.exe) These filters are needed for **todo**
> Some installations require you to configure `PATH`, the default method can be found [here](https://www.imatest.com/docs/editing-system-environment-variables/#Windows).
