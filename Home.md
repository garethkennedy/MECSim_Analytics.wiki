# MECSim Analytics Wiki

The analytics codes available in this github repository fall into two categories:
* simple analysis and plotting codes
* scripting codes for automating the running of MECSim over a range of parameters

## Analysis codes

* `HarmonicSplitter.ipynb`: split a MECSim output file (`MECSimOutput_Pot.txt`) into different ac components of the current as specified by `Settings.inp`. Outputs smoothed functions of time for each harmonic into text file typically called `Smoothed.txt`
* `CompareSmoothed.ipynb`: compare the processed `Smoothed.txt` results from a **MECSim** simulation with a previously made experimental file, e.g. `ExpSmoothed.txt`. The output from this is a string of numbers giving the least squares distance between the simulated and experimental data for each harmonic
* `MECSimPlotter.ipynb`: Plot the raw current, voltage and time data resulting from a **MECSim** simulation (`MECSimOutput_Pot.txt`)


## Setting up a grid script

Useful for 2D plots in papers where 2 parameters need to be fit to experimental data and the best fit along with the error bars is of interest.

Procedure is:
* Edit the `script/Master.sk` text file to ensure that the parameter names for the variables to change are set (e.g. $para1, $para2) and the other fixed parameters are correct.
* Edit `python/GenerateScript.ipynb` notebook for the parameters and ranges you want ($para1 and $para2)
* Ensure all codes of interest have been converted to standard python scripts (*.py). This is done for the user in the docker version and is not needed if only the script generator files are edited. If others such as the `CompareSmoothed.ipynb` file have been edited then it must be converted to a py file so that the script will run the updated version. To convert all ipynb files to py files in a directory (python here) use:
`jupyter nbconvert --to python --template=python.tpl python/*`
* Run `python/GenerateScript.ipynb` in jupyter notebook OR using the py file created in the docker version. This will create a bash script called `run_mecsim_script.sh` (by default).
* Run the `run_mecsim_script.sh` bash script from the command line at the parent directory of the repository; e.g. /c/Repos/MECSim_Analytics
* If using Docker then run the docker with the switch `--script`

Once running the bash script will go through the following steps:
* Setup the smoothed harmonics for the experimental data
* Set the minimum and maximum value ranges for each parameter
* Loop over all value pairs (2D), for each:
1. replace the parameter place holders (e.g. $para1) in Master.sk with parameter values and save to `Master.inp`
2. Run **MECSim** on the `Master.inp` for this parameter set which will output the data file `MECSimOutput_Pot.txt`
3. Run `HarmonicSplitter.py` on the simulation output file and create the smoothed harmonic text file
4. Compare the smoothed harmonic file from the simulation output to that from the experimental data
5. Collect the parameters as well as the output from comparison (least squares values) and append to a `results.txt` file
* Run the `BayesianAnalysis.py` code automatically (or the jupyter notebook version manually) over the `results.txt` file which will create a `posterior.txt` file containing the probabilities for each parameter set which is used to give the optimal parameters and their associated error bars.


## Setting up a random sampling script

Ideal for running **MECSim** across N parameters each with a known min/max value range and comparing these to experimental data. Final results will a text file of X rows with N columns (1 for each parameter value) followed by the least squares values for each harmonic.

This will give a guide as to the next best action - e.g. using PCA to find out the key parameters rather than searching over N or finding a rough optimal parameter value set with error bars. The multi-dimensional nature of this run makes simple 2D plots tricky.

Procedure is:
* Edit the `script/Master.sk` text file to ensure that the parameter names for the variables to change are set (e.g. $para1, $para2, ... $paraN) and the other fixed parameters are correct.
* Edit `python/RandomlySampleRange.ipynb` notebook for the parameters and ranges you want ($para1, $para2, ... $paraN) and for the total number of parameter sets to trial (e.g. X = 1000)
* Run `python/GenerateScript.ipynb` in jupyter notebook which will create a bash script called `run_mecsim_script.sh` (by default).
* Run the `run_mecsim_script.sh` bash script from the command line at the parent directory of the repository; e.g. /c/Repos/MECSim_Analytics
* If using Docker then run the docker with the switch `--script`

The steps this bash script will go through are basically identical to those for the a simple grid setup above. The only difference is that the parameters are randomly set using `ReturnRandomExpFormat.py` or `ReturnRandomInteger.py` at the start of each loop when creating the `Master.inp` file from the `Master.sk` skeleton file.
