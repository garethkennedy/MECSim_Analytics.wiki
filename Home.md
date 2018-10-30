# MECSim Analytics Wiki

The analytics codes available in this github repository fall into two categories:
* simple analysis and plotting codes
* scripting codes for automating the running of MECSim over a range of parameters

## Analysis codes

* HarmonicSplitter.ipynb: split a MECSim output file (MECSimOutput_Pot.txt) into different ac components of the current as specified by Settings.inp. Outputs smoothed functions of time for each harmonic into text file typically called Smoothed.txt
* CompareSmoothed.ipynb: compare the processed Smoothed.txt results from a MECSim simulation with a previously made experimental file, e.g. ExpSmoothed.txt. The output from this is a string of numbers giving the least squares distance between the simulated and experimental data for each harmonic
* MECSimPlotter.ipynb: Plot the raw current, voltage and time data resulting from a MECSim simulation (MECSimOutput_Pot.txt)


## Setting up a grid script

Useful for 2D plots in papers where 2 parameters need to be fit to experimental data and the best fit along with the error bars is of interest.

Procedure is:
* Edit the script/Master.sk text file to ensure that the parameter names for the variables to change are set (e.g. $para1, $para2) and the other fixed parameters are correct.
* Edit python/GenerateScript.ipynb notebook for the parameters and ranges you want ($para1 and $para2)
* Ensure all codes of interest have been converted to standard python scripts (*.py). This is done for the user in the docker version and is not needed if only the script generator files are edited. If others such as the CompareSmoothed.ipynb file have been edited then it must be converted to a py file so that the script will run the updated version. To convert all ipynb files to py files in a directory (python here) use:
`jupyter nbconvert --to python --template=python.tpl python/*`
* Run python/GenerateScript.ipynb in jupyter notebook OR using the py file created in the docker version. This will create a bash script called run_mecsim_script.sh (by default).
* Run the run_mecsim_script.sh bash script from the command line at the parent directory of the repository; e.g. /c/Repos/MECSim_Analytics
* If using Docker then run the docker with the switch `--script`

Once running the bash script will go through the following steps:
* Setup
