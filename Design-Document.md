|  **Version** |  **Date** | **Description** |
|---|---|---|
|  v1.0 |  Nov 9, 2020 | Release 1  |


## 1. Introduction
This document contains specifics about the design of our application named **GUI-for-Fortran**. It will describe how the application works and will explain the technologies used to develop the application.

### *1.1 Design Overview*
GUI-for-Fortran is a simple and easy to use python-based user interface which enables a user to browse input data and run forward/backward modeling of ground-water in saturated areas. The application allows in-app modification of the input files which makes the software interaction and modeling seamless. Different plots are plotted within the application which lets the user visualize the data in real-time.

### *1.2 Intended Audience*
This document is intended for software managers, coders, and testers.

### *1.3 Environment*
The application is completely based on the python programming language. The GUI is built upon the pysimpleGUI Python Package.

## 2. System Overview
The main function of **GUI-for-Fortran** is to take input files and run forward/backward modeling software written in Fortran and generate an output file. The files are processed to extract time-series data which is later plotted.

The GUI as such displays the following information:
* An individual plot of the time-series data
* A combined plot for all the data
* Different associated variables and their values
  
## 3. Detailed Design

### *3.1 Working*

The user uploads three input files and an executable file through the in-built file explorer. A copy of all the files is made and saved in a temporary folder which is used for all the future computations. As soon as the user presses the `Run/Refresh` button, the modeling software runs and generates an output file. 

The input files contain important information like the experimental data, observation distances, time-steps, etc. The generated output files contain simulated data and different distances. All of this data is parsed from the respective files and saved in a dictionary and lists for easy data retrieval and graph plotting. The data stored in the lists are primarily used for plotting graphs. The dictionary is used for displaying the information to the user which can be dynamically modified within the application. Whenever such a modification occurs, the changes are reflected back to the original file immediately.

The modeling software is executed in a non-blocking manner within a child thread to keep the GUI interactive at all times. As soon as the child thread finished the execution, it notifies the parent and exits; at which point the graphs are plotted and displayed. Each input file is saved with its fingerprint which is used to check if the file is modified or not. This saves the application from re-running if no changes in the input files are detected, hence saving computational resources. 

All of the graphs and information are displayed in separate tabs to keep things neat and organized. The following list provides a description for each tab:
<br />
* `Experimental Plot`:  Shows the  Concentration-Time Graphs of the experimental data.
* `Simulation Plot`: Shows the  Concentration-Time Graphs of the simulated data.
* `Dual Plot`: Shows a combined experimental and simulation plot for easy comparison.
* `Edit Variables`: Provides an editor where the user can search a particular variable and modify its value.
* `Experimental Data`: Provides the functionality to edit the timestamps and base values. Also allows copy-pasting data from outside.

### *3.2 External Data*
GUI-for-Fortran takes requires some input files and the executable file. It generated an output file after the execution is over. All of the files should be provided by the user.

### *3.3 Libraries*
* [PySimpleGUI](https://pypi.org/project/PySimpleGUI/): PySimpleGUI is a Python package that enables Python programmers of all levels to create GUIs.
 
* [Matplotlib](https://matplotlib.org/): Matplotlib is a plotting library for the Python programming language. This library is used in the application to plot the concentration-time graphs. 

* [Numpy](https://numpy.org/doc/stable/): The library contains a multidimensional array and matrix data structures that are used in the interface.

* Others: threading, hashlib, subprocess.

### *3.4 Assumptions*
* The files are not updating or modifying during the loading time.

## 4. Structure
The main functionality of the application is implemented in gui_main.py and gui_func.py. Most of the GUI rendering is implemented in gui_base.py. Enough comments are provided with each function to give the idea of what they are being used for.

## 5. Next Steps
The application is **under development** and as of now only supports forward modeling. In the future release, support for backward modeling will be implemented.
<br /> <br />
Please refer to the [user manual](https://github.com/the-utkarshjain/GUI-for-Fortran/wiki/User-Manual) to get directions for installing and running the application.