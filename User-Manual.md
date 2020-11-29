GUI-for-Fortran is a simple and easy to use application to run forward/backward modeling and Parameter Estimation of ground-water in saturated areas. The application allows in-app modification of the input files which makes the software interaction and modeling seamless. Different components of the GUI are segregated in separate tabs to keep the design simple yet intuitive. We have reduced the visual complexity to keep the focus on the user's content.

## 1. Installation Guide
**NOTE:** This application is meant to run only on windows. No other OS is supported.
1. Clone this repo using `git clone https://github.com/the-utkarshjain/GUI-for-Fortran.git`
2. Go to the folder **GUI-for-Fortran** where you have cloned the repo.
3. Open a terminal and execute with `python gui_main.py` (python version >= 3.7)
4. The application window will appear on the screen.

## 2. First Part of GUI: Forward Modelling
## 2.1 Initial Window
The Initial Window offers users five modes of different solute transport models namely `ADE`, `MIM`, `MPNE`, `DADE` and `TPNE`. The user has to select the mode and has to give input to the non-default values.
The predefined values are shown in green color and can not be edited by the user.
Or the user can also select the "Fill Automatically" option which will fill raw values or initial guess values providing a starting point for the users. <br>
<p align="center">
<img src="https://github.com/the-utkarshjain/GUI-for-Fortran/blob/master/LAP_GUI_Images/First_Image.png" width="600" height="500"/><br>
</p>
After clicking the "Next" button user will be directed to the "Plotter/Optimiser GUI" window.

## 2.2 "Plotter/Optimiser GUI" window
The Window is divided into a total of four tabs to show the output: Experimental Plot, Simulation Plot, Dual Plot, Edit Variables, Experimental Data

1. **Experimental Plot**:  Shows the  Concentration-Time Graphs of the experimental data.
2. **Simulation Plot**: Shows the  Concentration-Time Graphs of the simulated data.
3. **Dual Plot**: Shows a combined experimental and simulation plot for easy comparison.
4. **Experimental Data**: Provides the functionality to edit the timestamps and base values. Also allows copy-pasting data from outside.

The Input files and exe file addresses are set as default and the GUI also provides a log window that displays the logs generated during runtime to keep the user updated with any process occurrence in real-time.

There are two buttons provided for the user to execute files and obtain plots and to switch to Parameter Estimation mode. The functionality of each button is as follows:

`Run/Refresh`: Press this button to update the graphs and variables the values after uploading/modifying the data corresponding to the mode initially selected by the user.<br>
`PE Mode`: To edit parameters.

After clicking "Run Refresh" graphs with initially selected mode will be plotted<br>
<p align="center">
<img src="https://github.com/the-utkarshjain/GUI-for-Fortran/blob/master/LAP_GUI_Images/Experimental_Plot.png" width="600" height="500"/><br>
</p>
In addition to this, the data can also be changed within the GUI. 
Go to the `Experimental Data` tab and change the base concentration values and timestamp values data as per your requirement. Once all the necessary updates are made, press the `Run/Refresh` button to plot the output with the required data.
<p align="center">
<img src="https://github.com/the-utkarshjain/GUI-for-Fortran/blob/master/LAP_GUI_Images/Experimental_Data.png" width="600" height="500"/><br>
</p>

## 3. Second Part of GUI:  PE Mode(Parameter Estimation mode)  

Variables are given checkbox to determine "Determined" and "Initial Guess" and then give entries of Initial guess to corresponding variable. After giving the values as shown in the image below click on the Submit button.<br>
<p align="center">
<img src="https://github.com/the-utkarshjain/GUI-for-Fortran/blob/master/LAP_GUI_Images/Variable_Settings.png" width="600" height="500"/><br>
</p>
After clicking the Submit button, user will be directed to the Bound Settings.
User has to set Lower Bound and Upper bound for the parameters which were given the initial guess.<br>
<p align="center">
<img src="https://github.com/the-utkarshjain/GUI-for-Fortran/blob/master/LAP_GUI_Images/Bound_Settings.png" width="600" height="500"/><br>
</p>
After clicking the Submit button processing will be done and the outputs will be observed as follows:

#### The KL Information Statistics<br>

<p align="center">
<img src="https://github.com/the-utkarshjain/GUI-for-Fortran/blob/master/LAP_GUI_Images/KL-Information-Statistics.png" width="600" height="500"/><br>
</p>

#### The estimated parameters with their confidence limits<br>

<p align="center">
<img src="https://github.com/the-utkarshjain/GUI-for-Fortran/blob/master/LAP_GUI_Images/Parameter_Estimation.png" width="600" height="500"/><br>
</p>

## Video
[Watch the video!](https://www.youtube.com/watch?v=yitUJjIjMNo&t)
