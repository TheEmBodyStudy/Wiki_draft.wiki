# Instructions to create a new virtual environment and set your kernel to Python 3.9.

To set Python to version 3.9 for this instance, you need to ensure that Python 3.9 is installed on your system and then create a virtual environment using Python 3.9. 

Here's how you can do it:

### 1. Install Python 3.9:

> Download and install Python 3.9 from [the official Python website](https://www.python.org/downloads/release/python-3913/).

### 2. Add the Python.exe path to the System Path

> Find Python's install path, copy it, add to PATH in Windows environment variables. [More info here.](https://realpython.com/add-python-to-path/#how-to-add-python-to-path-on-windows)

### 3. Create a virtual environment using Python 3.9:

> IN TERMINAL:
> Open a terminal or command prompt.
> Navigate to the directory where you want to create the virtual environment.
```
py -3.9 -m venv .venv
```

> IN VS_CODE: 
> Open a terminal or command prompt.
Open the Command Palette (Ctrl+Shift+P), start typing the Python: Create Environment command to search, and then select the command. The command presents a list of environment types, Venv or Conda. For this example, select Venv. Create Environment dropdown. The command then presents a list of interpreters that can be used for your project. Select the interpreter you installed at the beginning of the tutorial. Virtual environment interpreter selection

### 4. Activate the virtual environment:

>> On Windows:

```
.venv\Scripts\activate
```

### 5. Install the required packages:
> Within your virtual environment run: 
```
cd [PATH TO EMBODY TOOLKIT]/
python installation.py
```
> This should install all required packages, and is formatted to resolve any incompatibilities. You can read requirements.txt and installation.py for more information.

**If you want to run a Jupyter Notebook kernel within virtual environment:
> Install the ipykernel package in the virtual environment:
```
pip install ipykernel jupyter
```
> Add the virtual environment as a Jupyter kernel:
```
python -m ipykernel install --user --name=myenv --display-name "Python 3.9 (myenv)"
```

> Select the new kernel in Jupyter Notebook:

>> Open Jupyter Notebook.

>> Go to the Kernel menu

>> Select Change kernel

>> Choose Python 3.9 (.venv) 

> Now, your Jupyter Notebook will use Python 3.9 for this instance. You can verify the Python version by running the following code in a notebook cell:


# Instructions to link python and MATLAB: MATLAB engine.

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