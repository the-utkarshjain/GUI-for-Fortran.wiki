|  **Version** |  **Date** | **Description** |
|---|---|---|
|  v1.0 |  Nov 9, 2020 | Release 1  |
|  v2.0 |  Nov 28, 2020 | Release 2  |


## 1. Introduction
This document contains specifics about the design of our application named **GUI-for-Fortran**. It will describe how the application works and will explain the technologies used to develop the application.

### *1.1 Design Overview*
GUI-for-Fortran is a simple and easy-to-use python-based user interface that lets the user choose between **five** different solute transport models. Each model enables the user to browse input data and run forward/parameter-estimation modeling of ground-water in saturated areas. The application allows in-app modification of the input files which makes the software interaction and modeling seamless. Different plots and important data are displayed within the application during the run time which keeps the user updated in real-time.

### *1.2 Intended Audience*
This document is intended for software managers, coders, and testers.

### *1.3 Environment*
The application is completely based on the python programming language. The GUI is built upon the pysimpleGUI Python Package.

## 2. System Overview
The main function of **GUI-for-Fortran** is to run five different solute transport models within a single application. Each model accepts input files and runs forward/backward modeling software written in Fortran and generates output files. The files contain important information like estimated parameters, confidence limits, K-L information statistics, and time-series data of concentration.

The GUI displays the following information:
* An individual plot of the time-series data
* A combined plot for all the data
* Different associated variables and their values
* K-L information statistics
* Estimated parameters and their confidence range.
  
## 3. Detailed Design

### *3.1 Working*

As soon as the application starts, it gives five different modes to choose from. Each mode has its own pre-defined default values which cannot be changed by the user. The user is expected to fill in the rest of the unset values before proceeding. All these values are crucial for the software to run and cannot be left empty. The `Fill automatically` button provides the functionality to fill the values automatically from the input files. The user is prompted with an error message if the user forgets to fill any value. After the `Next` button is pressed, the plotter-optimizer console is displayed where the user can run the forward/parameter-estimation modeling and visualize the data.

On the plotter-optimizer console, the user can run the forward modeling or choose to execute the parameter estimation model. Pressing the `Run/Refresh` button executes the forward modeling software as a subprocess. The `PE Mode` button lets the user run the parameter-estimation model. Pressing the `PE Mode` button presents the user with the option of choosing different variables as "Determined" or "Initial Guess". Values of initial guesses need to be provided by the user before proceeding. Pressing `Submit` would run the parameter-estimation model as a subprocess. K-L statistics and values of estimated parameters are displayed after the model's successful execution

Forward/parameter-estimation generates output files containing important information like the experimental data, observation distances, time-steps, statistics, etc. Files containing the time-series data are parsed and stored in form of lists which are used for plotting the graphs. Files containing the statistics and estimated parameters are displayed as such on the GUI.

The forward/parameter-estimation models are executed in a non-blocking manner within a child thread to keep the GUI interactive at all times. As soon as the child thread finished the execution, it notifies the parent and exits; at which point the generated data is displayed.

In the case of forward modeling, all of the graphs and information are displayed in separate tabs to keep things neat and organized. The following list provides a description for each tab:
<br />
* `Experimental Plot`:  Shows the  Concentration-Time Graphs of the experimental data.
* `Simulation Plot`: Shows the  Concentration-Time Graphs of the simulated data.
* `Dual Plot`: This shows a combined experimental and simulation plot for easy comparison.
* `Edit Variables`: Provides an editor where the user can search a particular variable and modify its value.
* `Experimental Data`: Provides the functionality to edit the timestamps and base values. Also allows copy-pasting data from outside.

In the case of the parameter-estimation model, the K-L statistics and estimated parameters are displayed in two separate windows to keep things neat and simple. 

### *3.2 External Data*
GUI-for-Fortran takes requires input files and the model executable file to run properly.  All of the input files and executables should be provided by the user.

### *3.3 Libraries*
* [PySimpleGUI](https://pypi.org/project/PySimpleGUI/): PySimpleGUI is a Python package that enables Python programmers of all levels to create GUIs.
 
* [Matplotlib](https://matplotlib.org/): Matplotlib is a plotting library for the Python programming language. This library is used in the application to plot the concentration-time graphs. 

* [Numpy](https://numpy.org/doc/stable/): The library contains a multidimensional array and matrix data structures that are used in the interface.

* Others: threading, hashlib, subprocess.

### *3.4 Assumptions*
* The files are not updating or modifying during the loading time.

## 4. Structure
The main functionality of the application is implemented in gui_main.py and gui_func.py. Most of the GUI rendering is implemented in gui_base.py. Enough comments are provided with each function to give the idea of what they are being used for.

Please refer to the [user manual](https://github.com/the-utkarshjain/GUI-for-Fortran/wiki/User-Manual) to get directions for installing and running the application.