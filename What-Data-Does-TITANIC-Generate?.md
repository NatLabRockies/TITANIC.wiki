TITANIC is a collection of several different scripts that each generate different types of output. 

The following scripts are included in AdminCodeTester:

# `TowerRunAnalysis`
## Raw data
The very raw data from the met tower data system are written out in a standardized matlab format. If the data were read in from `\local\M5twr\2015\07\29`, you'll find these files in `\local\M5twr\2015\07\29\raw_data`. The use of a standardized format makes it much easier and faster to reuse this data at a later time.

## Sensor time series plots
`TowerRunAnalysis` checks for the presence of a `signals` directory in each data folder. If there's no directory of that name, it will generate plots of the raw and QC'd time series for each signal. You'll find one matlab figure and one png file per channel in `\local\M5twr\2015\07\29\signals`. 

These plots can be used to manually check the performance of an instrument and the associated QC process.

## Data plots

## Log files
A log file is generated in `\local\QCReports`. This log includes a lot of information about the data processing. It can be useful for identifying problems with data files.

## Web data

# `TowerPlotSummaryData`

# `TowerExportMonthlyData`