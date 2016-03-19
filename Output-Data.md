TITANIC is a collection of several different scripts that each generate different types of output. 

This page describes the data produced by the scripts and functions called by `AdminCodeTester`.

# Output from `TowerRunAnalysis()`
## Raw data
The very raw data from the met tower data system are converted into a standardized matlab format. If the data were read in from `\local\M5twr\2015\07\29`, you'll find these files in `\local\M5twr\2015\07\29\raw_data`. The use of a standardized format makes it much easier and faster to reuse this data at a later time. 

See [MATLAB High-Frequency Data](https://github.com/NREL/TITANIC/wiki/Matlab-High-Frequency-Data) for details of the file content.

## Sensor time series plots
`TowerRunAnalysis` checks for the presence of a `signals` directory in each data folder. If there's no directory of that name, it will generate plots of the raw and QC'd time series for each signal. You'll find one matlab figure and one png file per channel in `\local\M5twr\2015\07\29\signals`. 

These plots can be used to manually check the performance of an instrument and the associated QC process.

## Data plots
In `\local\M5twr\2015\07\29\summary_data` you'll find several plots per data file. These plots depend a bit on the instrumentation on the met tower. If your data file was $file, you'll find .fig and .png versions of:
* `$file_profiles.*`: vertically-resolved profiles of data
* `$file_sonic_anemometer_spectra.*`: spectra from sonic anemometers
* `$file_status.*`: visual overview of every channel
* `$file_structure_function.*`: structure functions from sonic anemometers
* `$file_timing.*`: visual overview of the time interval between samples 

These files are also copied to \local\M5Twr\QCReports as follows:
* `$file_profiles.*` becomes `M5_profiles.png`
* `$file_status.*` becomes `M5_status.png`
The idea of this is to allow these files to be used on a webpage as they have a static name but are continually updated.

## Summary files
In `\local\M5twr\2015\07\29\summary_data` you'll find other files, including:
* `$file_QC_overview.html`: an overview of the results as a standard web page
* `$file.mat`: processed data. See [MATLAB 10-Minute Summary and Derived Data Files](https://github.com/NREL/TITANIC/wiki/Matlab-10-minute-Data) for details of the .mat file content.

## Log files
A log file is generated in `\local\QCReports` called `M5_config_TDMS_log.txt`. This log includes a lot of information about the data processing. It can be useful for identifying problems with data files.

# `TowerPlotSummaryData`

# `TowerExportMonthlyData`