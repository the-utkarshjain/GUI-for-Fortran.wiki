The software should present five modes at the beginning, each with its own set of pre-defined default values. The five modes are:
* ADE
* MIM
* MPNE
* DADE
* TPNE

The user should enter all the remaining unset values. After this, the user should be able to execute forward/parameter-estimation modeling and visualize the results.

### Forward Modelling
Given the input files and the executable, the user should be able to run forward modeling within the GUI.
Using the GUI, the user should be able to do the following:
* Re-run modeling multiple times.
* Edit the parameters in the input file.
* View individual concentration-time graph of the experimental and simulated data.
* View a combined concentration-time graph of the experimental and simulated data.

### Parameter Estimation
Given the input files and the executable, the user should be able to run the parameter-estimation modeling within the GUI.
Using the GUI, the user should be able to do the following:
* Select a set of different variables as "Determined or "Initial Guess".
* Give the initial guesses for the variables selected as "Initial Guess". Values of "Determined" variables should be picked directly from the input file.
* Give the upper and lower bound for all the "Initial Guess" variables.
* View the generated output i.e estimated parameter values and K-L statistics information.
