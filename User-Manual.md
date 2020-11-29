GUI-for-Fortran is a simple and easy to use application to run forward/backward modeling of ground-water in saturated areas. The application allows in-app modification of the input files which makes the software interaction and modeling seamless. Different components of the GUI are segregated in separate tabs to keep the design simple yet intuitive. We have reduced the visual complexity to keep the focus on the user's content.

## Installation Guide
**NOTE:** This application is meant to run only on windows. No other OS is supported.
1. Clone this repo using `git clone https://github.com/the-utkarshjain/GUI-for-Fortran.git`
2. Go to the folder **GUI-for-Fortran** where you have cloned the repo.
3. Open a terminal and execute with `python gui_main.py` (python version >= 3.7)
4. The application window will appear on the screen.

## 2. User Interface
### 2.1 Forward Modeling

#### 2.1.1 Output
The GUI is divided into a total of five tabs to show the output: Experimental Plot, Simulation Plot, Dual Plot, Edit Variables, Experimental Data

1. **Experimental Plot**:  Shows the  Concentration-Time Graphs of the experimental data.
2. **Simulation Plot**: Shows the  Concentration-Time Graphs of the simulated data.
3. **Dual Plot**: Shows a combined experimental and simulation plot for easy comparison.
4. **Edit Variables**: Provides an editor where the user can search a particular variable and modify its value.
5. **Experimental Data**: Provides the functionality to edit the timestamps and base values. Also allows copy-pasting data from outside.

The GUI also consists of a log window that displays the logs generated during runtime to keep you updated in real-time.

#### 2.1.2 Input
There are five buttons provided for the user to provide the files and process them. The functionality of each button is as follows:

1. `File1 Browse`: Press this button and a file explorer with open in front of you. Navigate to the in_1.dat file and upload it.
2. `File2 Browse`: Press this button and a file explorer with open in front of you. Navigate to the in_2.dat file and upload it.
3. `File3 Browse`: Press this button and a file explorer with open in front of you. Navigate to the in_3.dat file and upload it.
4. `EXE Browse`: Press this button to upload the executable file.
5. `Run/Refresh`: Press this button to update the graphs and variables the values after uploading/modifying the data.

In addition to this, the data can also be changed within the GUI. Go to the `Edit Variables` or `Experimental Data` tab and change the data as per your requirement. Once all the necessary updates are made, press the `Run/Refresh` button to refresh the output.

### 2.2 Parameter Estimation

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
