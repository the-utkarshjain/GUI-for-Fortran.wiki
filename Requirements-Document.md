This software has two parts: Forward Modeling, and Backward Modeling.

## Forward Modelling
Should provide an interface for running a FORTRAN executable and plotting the output.
It should contain a GUI which:
* Prompts the user to select input files.
* Edit the parameters in the input file from within the GUI.
* Select and run the FORTRAN executable.
* Display an individual concentration-time graph of the experimental and simulated data.
* Display a combined concentration-time graph of the experimental and simulated data.

The application should also provide the functionality to save the project in a different folder whose name would be given by the user.


## Parameter Estimation
Should provide a button to run the parameter-estimation model.
* On pressing the button it should display a window with the option of choosing different variables as "Determined or "Intial Guess".
* Values of intial guesses need to be provided by the user before proceeding.
* After this, display a window to ask the user to fill the upper and lower bound for all the "Intial Guess" variables.
* After filling the bound values, show a submit button which is to be submitted byt eh user.
* Should generate a test.rec file which contains the estimated parameter values and K-L statistics information on successful execution of the model.
* Should also display these values on two separate windows.
