# Instructions to create a new virtual environment and set your kernel to Python 3.9.13.

To set Python to version 3.9.13 for this instance, you need to ensure that Python 3.9.13 is installed on your system and then create a virtual environment using Python 3.9.13. 

Here's how you can do it:

### Step 1. Install Python 3.9.13:

*  Download and install Python 3.9.13 from [the official Python website](https://www.python.org/downloads/release/python-3913/).
*  When prompted, add the ```python.exe``` path to the system path.

### Step 2. Add the ```python.exe``` path manually to the system path (if not already done in Step 1)

*  Find Python's install path, copy it, add to PATH in Windows environment variables. [More info here.](https://realpython.com/add-python-to-path/#how-to-add-python-to-path-on-windows)

### Step 3. Create a virtual environment using Python 3.9:

#### IN TERMINAL:
* Open a terminal or command prompt.
* Navigate to the directory where you want to create the virtual environment.
* Type in ```py -3.9.13 -m venv .venv```.

#### IN VISUAL STUDIO CODE: 
* Open a terminal or command prompt.
* Open the Command Palette using ```Ctrl+Shift+P```, search for and select the Python: Create Environment command. On selection, click on the ```.venv``` option. A list of interpreters will then be presented: select the Python 3.9.13 interpreter that you installed at the beginning of the tutorial.
* When prompted to select ```requirements.txt```, _**DO NOT SELECT IT**_ (```requirements.txt``` will be used manually when installing the toolbox).

### Step 4. Activate the virtual environment:

* Type in ```.venv\Scripts\activate``` into the terminal.

### Step 5. Install the required packages:
* Within your virtual environment run ```installation.py```. 

#### IN TERMINAL:
```
cd [PATH TO EM-BODY TOOLKIT]/
python installation.py
```
* The MATLAB engine for Python will be installed automatically - a MATLAB window will open during the installation process. DO NOT CLOSE this window. When prompted in the console output in VSCode to press ENTER, navigate back to the open MATLAB window and press ENTER in the MATLAB console to resolve the prompt.
* If unable to install the MATLAB engine automatically, please install it manually (see bottom for instructions).
* This should install all required packages, and is formatted to resolve any incompatibilities. You can read requirements.txt and installation.py for more information.

### Step 6 (OPTIONAL). If you want to run a Jupyter Notebook kernel within the virtual environment:
* Install the ipykernel package in the virtual environment:
```
pip install ipykernel jupyter
```
* Add the virtual environment as a Jupyter kernel:
```
python -m ipykernel install --user --name=myenv --display-name "Python 3.9 (myenv)"
```

* Select the new kernel in Jupyter Notebook:

* Open Jupyter Notebook.

* Go to the Kernel menu

* Select Change kernel

* Choose Python 3.9.13 (.venv) 

* Now, your Jupyter Notebook will use Python 3.9.13 for this instance. You can verify the Python version by running the following code in a notebook cell:
```
from platform import python_version 
print(python_version())
```

### Step 7. You are done!
* You should now have Python 3.9.13 installed, the virtual environment set up, and the Em-Body toolbox set up ready to be used! For next steps please read the [Getting Started page](https://github.com/TheEmBodyStudy/Wiki_draft/wiki/Getting-Started).

# Instructions to link Python and MATLAB: MATLAB engine manually (if ```installation.py``` does not work for you).

In order to run the respiration tasks that are coded in MATLAB, you will need to install the matlab engine. Instructions to do this can be found [here](https://uk.mathworks.com/help/matlab/matlab_external/install-the-matlab-engine-for-python.html).

### Step 1: Open PowerShell as Admin
* Search “PowerShell” in Start Menu → Right-click → “Run as administrator”
* Navigate to MATLAB engine folder:

`cd "C:\Program Files\MATLAB\R2023b\extern\engines\python"`

### Step 2: Use your .venv Python explicitly

`C:\Users\Researcher\Desktop\Hannah_test\Em_Body_toolkit\.venv\Scripts\python.exe setup.py install`

* Running this as admin allows Python to build and copy the engine package successfully.
* Make sure that the folder names do not contain any spaces as it will cause the code to not work!

### Step 3: Verify installation
* After the install finishes:
`C:\Users\Researcher\Desktop\Hannah_test\Em_Body_toolkit\.venv\Scripts\python.exe`
* Then in Python:
```
import matlab.engine
eng = matlab.engine.start_matlab("-desktop")
print("MATLAB Engine is working!")    
```