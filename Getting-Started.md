## Downloading the toolbox

* Download the repository as a ZIP file and unzip it!

## Installing Python and MATLAB, and setting up the toolbox

* For instructions on how to install Python (version 3.9.13), set up your virtual environment, and install the toolbox, you can view [this page](https://github.com/TheEmBodyStudy/Wiki_draft/wiki/Python-3.9-Setup)! 

* MATLAB can be downloaded [here](https://www.mathworks.com/products/get-matlab.html?s_tid=gn_getml%E3%80%82) through your institution

### Additional installations

* To run the Em-Body toolkit, you will need to have Microsoft Visual C++ 14.0 or greater installed on your computer. Get it with "Microsoft C++ Build Tools": https://visualstudio.microsoft.com/visual-cpp-build-tools/

* GStreamer is also required: https://gstreamer.freedesktop.org/download/

## Launching the toolbox

* Run `Em_Body_toolkit.py` and click away!

```
(with your virtual environment activated) 
.venv\Scripts\activate
python .\Em_Body_toolkit.py
```
<img width="532" height="275" alt="image" src="https://github.com/user-attachments/assets/5181e27f-9477-4e21-88c1-5ca952eb0f76" />

***
## Run a task

* Select **Run Tasks**, you will be taken to the task menu. 
* You will be prompted to enter the participant's details and set your save directory, and then you can click on a task to begin. 

<img width="532" height="275" alt="image" src="https://github.com/user-attachments/assets/5de7e558-95d2-45cc-848f-faaeccdd6f7e" />

***
## Preprocess data

* Select **Preprocess Data**, you will be taken to the preprocessing menu. 

* Select the task and channels that you want to preprocess.
Select whether you are processing a one or more participants (and if so in sequence or parallel), and the directory the data files are in.
Then press 'Save and Run Preprocessing'

<img width="532" height="275" alt="image" src="https://github.com/user-attachments/assets/2d1e9578-a974-4933-a31b-cb99eeb3e2cf" />

## General Troubleshooting

**For specific troubleshooting questions see [this page](https://github.com/TheEmBodyStudy/Wiki_draft/wiki/%E2%9D%97-Troubleshooting) for running specific tasks and [this page](https://github.com/TheEmBodyStudy/Wiki_draft/wiki/%E2%9D%97-Troubleshooting-(PrePro)) for preprocessing**

❗ **I can't run Em_Body_toolkit.py!**

_Solution_: If you find this error message (```Program 'python.exe' failed to run: Access is denied```), this could be due to your antivirus system blocking Python from initialising. To fix this, ensure the folder containing the toolkit is included in your antivirus exclusions list.

[Microsoft Defender Antivirus/Windows Security](https://learn.microsoft.com/en-us/defender-endpoint/microsoft-defender-security-center-antivirus#add-exclusions-for-microsoft-defender-antivirus-in-the-windows-security-app)
