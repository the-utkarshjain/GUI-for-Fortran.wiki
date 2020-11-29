GUI-for-Fortran is a simple and easy to use application to run forward/backward modeling and Parameter Estimation of ground-water in saturated areas. The application allows in-app modification of the input files which makes the software interaction and modeling seamless. Different components of the GUI are segregated in separate tabs to keep the design simple yet intuitive. We have reduced the visual complexity to keep the focus on the user's content.

## Installation Guide
**NOTE:** This application is meant to run only on windows. No other OS is supported.
1. Clone this repo using `git clone https://github.com/the-utkarshjain/GUI-for-Fortran.git`
2. Go to the folder **GUI-for-Fortran** where you have cloned the repo.
3. Open a terminal and execute with `python gui_main.py` (python version >= 3.7)
4. The application window will appear on the screen.

## User Interface Description
## 1. Initial Window
The Initial Window offers users five modes of different solute transport models. The user has to select the mode and has to give input to the non-default values.
![Initial Window of GUI](https://github.com/the-utkarshjain/GUI-for-Fortran/blob/master/LAP_GUI_Images/First_Image.png)<br>
After pressing Next we will obtain the next GUI window "Plotter/Optimiser GUI"
After clicking "Run Refresh" graphs with initially selected mode will be plotted<br>
![Plotted graph with initially selected mode](https://github.com/the-utkarshjain/GUI-for-Fortran/blob/master/LAP_GUI_Images/Experimental_Plot.png)<br>

editable base concentration values and timestamp values data. Then press run refresh button to plot data with new data after altering the values.
2nd Part of GUI:  PE Mode(Parameter Estimation mode)  
Variables are given checkbox to determine "Determined" and "Initial Guess" and then give entries to corresponding checkbox. <br>
![Checkbox entries](https://github.com/the-utkarshjain/GUI-for-Fortran/blob/master/LAP_GUI_Images/Variable_Settings.png)<br>
After Clicking the Submit button, user will be directed to the Bound Settings.
User has to set Lower Bound and Upper bound for the parameters which were given the initial guess.<br>
![Bound settings](https://github.com/the-utkarshjain/GUI-for-Fortran/blob/master/LAP_GUI_Images/Bound_Settings.png)<br>
After clicking the submit button processing will be done and the outputs will be observed as follows.
The KL Information Statistics<br>
![KL Information Statistics](https://github.com/the-utkarshjain/GUI-for-Fortran/blob/master/LAP_GUI_Images/KL-Information-Statistics.png)<br>
The estimated parameters with their confidence limits<br>
![Parameters](https://github.com/the-utkarshjain/GUI-for-Fortran/blob/master/LAP_GUI_Images/Parameter_Estimation.png)

## Video
[Watch the video!](https://www.youtube.com/watch?v=yitUJjIjMNo&t)
