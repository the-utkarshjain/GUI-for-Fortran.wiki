Welcome to the GUI-for-Fortran application. This document will walk you through the installation procedure and the application user interface.

# 1. Installation Guide
**NOTE:** This application is meant to run only on windows. No other OS is supported.
1. Clone this repo: `git clone https://github.com/the-utkarshjain/GUI-for-Fortran.git`
2. Navigate to **GUI-for-Fortran** folder in your terminal.
3. Run: `pip install requirements.txt`
3. Run: `python gui_main.py` (python version >= 3.7)
4. The application window will appear on the screen.

# 2. User Interface
## 2.1 Getting Started - Mode Selection
Once your application is up and running, this is the first page you will see. This starting page offers you five different modes to choose from.
<p align="center">
<img src="https://github.com/the-utkarshjain/GUI-for-Fortran/blob/master/LAP_GUI_Images/First_Image.png" width="550"/><br>
<b>Fig 1: </b> Starting Page
</p>

Each mode has its own set of pre-defined default values (**colored in green**) which cannot be changed. You must provide the remaining unset values manually or you can choose to use the "Fill Automatically" button which will fill all the values for you. <br>

After clicking the "Next" button you will be directed to the "Plotter/Optimiser GUI" console where you can run the modeling.

## 2.2 Plotter/Optimiser GUI
Assuming you provided all the values in the previous step, which if you don't will show an error message, you will be directed to the plotter/optimizer console (*fig. 2*). There are two buttons provided for the user to run forward and parameter-estimation modeling. The functionality of each button is as follows:

1. `Run/Refresh`: Pressing this button would run forward modeling.
2. `PE Mode`: Pressing this button would run parameter-estimation modeling.

In addition to this, there is a log window at the bottom of the console which displays the logs generated while running the modeling. This will keep you updated with the progress of the system.

<p align="center">
<img src="https://github.com/the-utkarshjain/GUI-for-Fortran/blob/master/LAP_GUI_Images/Empty_GUI.png" width="550"/><br>
<b>Fig 2: </b> Plotter/Optimizer Console
</p>

### 2.2.1 Forward Modeling

The console is divided into a total of four tabs: three to display the output and the remaining one for editing the time-series data. Description for each tab is as follows: 
1. **Experimental Plot**:  Shows the  Concentration-Time Graphs of the experimental data.
2. **Simulation Plot**: Shows the  Concentration-Time Graphs of the simulated data.
3. **Dual Plot**: Shows a combined experimental and simulation plot for easy comparison.
4. **Experimental Data**: Lets you edit the timestamps and base values. You can also copy-paste data from any other file for eg., .csv, .xlxs, etc.

Pressing the `Run/Refresh` button would run the forward modeling. All the generated graphs are displayed in their respective tabs (*fig. 3*) as mentioned above. You can edit the input data in the `Experimental Data` tab (*fig. 4*) as per your requirement, after which you are required to press the `Run/Refresh` button to refresh the graphs.

**NOTE:** The paths for the input files and the executable are hardcoded within the software as per your requirements. Please place all the necessary files within this application's folder.


|  ![](https://github.com/the-utkarshjain/GUI-for-Fortran/blob/master/LAP_GUI_Images/Experimental_Plot.png) |  ![](https://github.com/the-utkarshjain/GUI-for-Fortran/blob/master/LAP_GUI_Images/Experimental_Data.png) |
|---|---|
|  <div align="center"><b>Fig 3:</b> Tab displaying time-series plot</div> |  <div align="center"><b>Fig 4:</b> Variable editing tab</div> |

## 2.2.3. Parameter Estimation  

As soon as you press the `PE Mode` on the Plotter/Optimizer console a variable setting window (*fig. 5*) will show up in front of you. Each displayed variable is given a checkbox from which you must choose "Determined" or "Initial Guess". For all the variables selected as "Initial Guess", you must provide an initial guess. After clicking the `Submit` button, you will be directed to the bound settings window (*fig. 6*) where you should enter the lower and upper bound for all the variables chosen as "Initial Guess".

|  ![](https://github.com/the-utkarshjain/GUI-for-Fortran/blob/master/LAP_GUI_Images/Variable_Settings.png) |  ![](https://github.com/the-utkarshjain/GUI-for-Fortran/blob/master/LAP_GUI_Images/Bound_Settings.png) |
|---|---|
|  <div align="center"><b>Fig 5:</b> Setting variables</div> |  <div align="center"><b>Fig 6:</b> Bounding "Initial Guess" variables</div> |

Clicking the `Submit` button on the bound setting window will then run the parameter-estimation model. Assuming the modeling runs without any error, the KL information statistics will be displayed (*fig. 7*). After viewing the statistics, close the window to view the estimated parameters with their confidence limits (*fig. 8*)

|  ![](https://github.com/the-utkarshjain/GUI-for-Fortran/blob/master/LAP_GUI_Images/KL-Information-Statistics.png) |  ![](https://github.com/the-utkarshjain/GUI-for-Fortran/blob/master/LAP_GUI_Images/Parameter_Estimation.png) |
|---|---|
|  <div align="center"><b>Fig 7:</b> KL Information Statistics</div> |  <div align="center"><b>Fig 8:</b> Estimated parameters and their confidence limits</div> |

# Customer Support
In case you face any difficulty or need additional support, please contact us at:

| Domain | Contact         |
| ------- | ------------------ |
| GUI Functionality     | b17072@students.iitmandi.ac.in (Abhishek Bhardwaj) |
| GUI Design  | b17046@students.iitmandi.ac.in (Jhalak Choudhary) |
| Others  | b17029@students.iitmandi.ac.in (Utkarsh Jain) |

You can also opt to open an issue at our [issues page](https://github.com/the-utkarshjain/GUI-for-Fortran/issues).

# Video
Want to see a live working video? [Here's the link!](https://www.youtube.com/watch?v=mCEPoadt3kc&feature=youtu.be)
