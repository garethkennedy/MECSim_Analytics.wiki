# MECSim Analytics Wiki

The analytics codes available in this github repository fall into two categories:
* simple analysis and plotting codes
* scripting codes for automating the running of MECSim over a range of parameters

## Analysis codes

* HarmonicSplitter.ipynb: split a MECSim output file (MECSimOutput_Pot.txt) into different ac components of the current as specified by Settings.inp. Outputs smoothed functions of time for each harmonic into text file typically called Smoothed.txt
* CompareSmoothed.ipynb: compare the processed Smoothed.txt results from a MECSim simulation with a previously made experimental file, e.g. ExpSmoothed.txt. The output from this is a string of numbers giving the least squares distance between the simulated and experimental data for each harmonic
* MECSimPlotter.ipynb: Plot the raw current, voltage and time data resulting from a MECSim simulation (MECSimOutput_Pot.txt)


## Setting up a grid script

Useful for 