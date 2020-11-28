|  **Version** |  **Date** | **Description** |
|---|---|---|
|  v1.0 |  Nov 9, 2020 | Release 1  |
|  v2.0 |  Nov 28, 2020 | Release 2  |


## 1. Introduction
This document contains specifics about the design of our application named **GUI-for-Fortran**. It will describe how the application works and will explain the technologies used to develop the application.

### *1.1 Design Overview*
GUI-for-Fortran is a simple and easy-to-use python-based user interface that lets the user choose between **five** different solute transport models. Each model enables the user to run forward/parameter-estimation modeling of ground-water in saturated areas. The application allows in-app modification of the input files which makes the software interaction and modeling seamless. Different plots and important data are displayed within the application during the run time which keeps the user updated in real-time.

### *1.2 Intended Audience*
This document is intended for software managers, coders, and testers.

### *1.3 Environment*
The application is completely based on the python(3.7) programming language. The GUI is built upon the pysimpleGUI Python Package.

## 2. System Overview
The main function of **GUI-for-Fortran** is to run five different solute transport models within a single application. Each model runs forward/backward modeling software written in Fortran and generates output files. The files contain important information like estimated parameters, confidence limits, K-L information statistics, and time-series data of concentration.

The GUI displays the following information:
* An individual plot of the time-series data
* A combined plot for all the data
* Different associated variables and their values
* K-L information statistics
* Estimated parameters and their confidence range.
* Logs of the runtime
  
## 3. Detailed Design

### *3.1 Working*

As soon as the application starts, it gives five different modes to choose from. Each mode has its own pre-defined default values which cannot be changed by the user. The user is expected to fill in the rest of the unset values before proceeding. All these values are crucial for the forward/parameter-estimation modeling to run and cannot be left empty. The `Fill Automatically` button provides the functionality to fill the values automatically from the input files. All the variables are stored in the form of a dictionary for easy and fast access. The user is prompted with an error message if he/she forgets to fill any value. After the `Next` button is pressed, the plotter-optimizer console is displayed where the user can run the forward/parameter-estimation modeling and visualize the data.

***
**Forward Modeling** <br />

Pressing the `Run/Refresh` button on the plotter-optimizer console runs the forward modeling executable as a subprocess. The software generates an OUTPUT.dat file, which stores the concentration-vs-time data points. This file is parsed and the data is stored in a form of a list which is used to plot the graphs.

Different graphs and information are displayed in separate tabs to keep things neat and organized. The description of the information displayed on each tab is available on [user manual](https://github.com/the-utkarshjain/GUI-for-Fortran/wiki/User-Manual#21-forward-modeling).

***
**Parameter Estimation** <br />

The `PE Mode` button lets the user run the parameter-estimation model. Pressing the `PE Mode` button presents the user with the option of choosing different variables as "Determined" or "Initial Guess". Values of initial guesses need to be provided by the user before proceeding. After this, the user is asked to fill the upper bound and lower bound for all the "Initial Guess" variables. Pressing `Submit` would run the parameter-estimation model as a subprocess. Successful execution of the model generates a test.rec file which contains the estimated parameter values and K-L statistics information. These values are displayed in two separate windows to keep the distinction clear.
***
**NOTE:** The forward/parameter-estimation models are executed in a non-blocking manner on a child thread to keep the GUI interactive at all times. As soon as the child thread finished the execution, it notifies the parent and exits; at which point the generated data is displayed.

A more detailed working of the modeling software is available on [this link.](https://drive.google.com/file/d/1W-jfHyDNaAymN6jDPFqDu4Hduy0FDnwp/view?usp=drivesdk)

### *3.2 External Data*
GUI-for-Fortran requires input files and the model executable file to run properly.  All of the input files and executables should be provided by the user.

### *3.3 Algorithms and Data Structures*
No special algorithms were used or designed while developing this application. Python dictionaries and lists are the major data structures used for storing different variables. Dictionary provides an easy way to store and access key:value pairs and are used to keep track of all the variables. Lists are useful to store an array of values, such as the time-series data, which is later used for plotting the graphs.

### *3.4 Scalability and Ease-of-Use*
Scalability is one of the key considerations we kept in mind while developing this application. The code is written in a way to reduce redundancy as much as possible to keep the application light on the RAM. The modeling software is a CPU-intensive process, hence to save computational resources we have kept track of the digital fingerprint of each input file. The models are blocked from re-running if no changes are found in the fingerprint i.e no changes are found in the input files. All the models are executed as a subprocess to keep the GUI free, thus making it more interactive. **The modeling may take more or less time depending on the size of the input file.**

The GUI was designed after many days of diligent research to make it as user-centered and user-friendly as possible. Our GUI fulfills **Jakob Nielsen's 10 usability heuristics** for user interface design and yes, we did keep **Grudin's paradox** in mind. Different components of the GUI are segregated in separate tabs to keep the design simple yet intuitive. We have reduced the visual complexity to keep the focus on the user's content.

### *3.5 Libraries*
* [PySimpleGUI](https://pypi.org/project/PySimpleGUI/): PySimpleGUI is a Python package that enables Python programmers of all levels to create GUIs.
 
* [Matplotlib](https://matplotlib.org/): Matplotlib is a plotting library for the Python programming language. This library is used in the application to plot the concentration-time graphs. 

* [Numpy](https://numpy.org/doc/stable/): The library contains a multidimensional array and matrix data structures that are used in the interface.

* Others: threading, hashlib, subprocess.

## 4. Structure
The main functionality of the application is implemented in gui_main.py and gui_func.py. Most of the GUI rendering is implemented in gui_base.py. Enough comments are provided with each function to give the idea of what they are being used for.

Please refer to the [user manual](https://github.com/the-utkarshjain/GUI-for-Fortran/wiki/User-Manual) to get directions for installing and running the application.