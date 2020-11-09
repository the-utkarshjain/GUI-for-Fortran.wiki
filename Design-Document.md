## 1. Introduction
This document contains specifics about the design of our application named **GUI-for-Fortran**. It will describe how the application works and will explain the technologies used to develop the application.

### *1.1 Design Overview*
GUI-for-Fortran is a simple and easy to use python-based user interface which enables a user to browse input files and run executable files on them by clicking the Run/Refresh buttons. The pop-up window provide tabs showing plots obtained after execution on the input files and also provide options to edit input variables of the files and import/edit data of the files and then plot the data which is the concentration v/s time plot for the edited data.

### *1.2 Intended Audience*
This document is intended for software managers, coders, and testers.

### *1.3 Environment*
The application is completely based on the python programming language. The GUI is built upon the pysimpleGUI Python Package.

## 2. System Overview
The main function of **GUI-for-Fortran** is to take input files, run executable file on them and generate output.dat, process them and extract variables to display the following information on the GUI:
* Experimental Plot
* Simulation Plot
* Dual Plot
* Edit Variables
* Experimental Data
  

## 3. Detailed Design

### *3.1 Working*
The user uploads 3 input text files and an executable file through the in-built file explorer by clicking the buttons provided on the GUI. After the upload is complete, the "Run/Refresh" button is pressed to immediately plot the Concentration-Time Graphs. 
Tabs are created on the window:<br />
**Experimental Plot and  Simulation Plot** Tabs shows the corresponding Concentration-Time Graphs,<br />
**Dual Plot** Tab shows both the plots together for the user to extract information by comparing both the plots,<br />
**Edit Variables Tab** provides a Variable Editor section where user can search a particular Variable and edit its values as per the requirements,<br />
**Experimental Data Tab** Provides the functionality to edit the timestamps and base values by simply clicking on the values and typing the new ones also user can import data by copy pasting the values in the pop-up text bar which appears after clicking on the Import Data Button. Hence making it a lot easier and feasible for the user edit the data.

All of this computation can be repeated after any entry of the input files is updated after the user clicks the "Run/Refresh" button or refreshes the GUI.

### *3.2 External Data*
GUI-for-Fortran takes input as input files and the executable files and outputs output.dat after the executable file is run, all of the input files should be provided by the user. The application does not create any additional files.

### *3.3 Libraries*
* [PySimpleGUI](https://pypi.org/project/PySimpleGUI/): PySimpleGUI is a Python package that enables Python programmers of all levels to create GUIs. Using PySimpleGUI we specify our GUI window using one of the 4 supported frameworks to display and interact with our window. Supported frameworks include tkinter, Qt, WxPython, or Remi. 
 
* [Matplotlib](https://matplotlib.org/): Matplotlib is a plotting library for the Python programming language. This library is used in the application to plot the Concentration-Time graphs. 

* [numpy](https://numpy.org/doc/stable/): The library contains multidimensional array and matrix data structures which are used in the interface.

### *3.4 Assumptions*
* The files are not updating or modifying during the loading time.

## 4. Structure
 The main functionality of the application is implemented in git_main.py. Enough comments are provided with each function to give the idea of what they are being used for.  <br /> 
Please refer to the [user manual](https://github.com/the-utkarshjain/GUI-for-Fortran/wiki/User-Manual) for the installation guide and to see how the various components in the GUI are used.