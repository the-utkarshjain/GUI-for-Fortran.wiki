This software has two parts: Forward Modeling, and Parameter Estimation.
Display a window to show the following models which contains few default values and requests for other values.
* ADE
* MIM
* MPNE
* DADE
* TPNE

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
* Display a window with the option of choosing different variables as "Determined or "Intial Guess".
* Values of intial guesses need to be provided by the user before proceeding.
* Display a window to ask the user to fill the upper and lower bound for all the "Intial Guess" variables.
* Generate a test.rec file which contains the estimated parameter values and K-L statistics information on successful execution of the model.
* Display estimated parameter values and K-L statistics information in two separate windows.
