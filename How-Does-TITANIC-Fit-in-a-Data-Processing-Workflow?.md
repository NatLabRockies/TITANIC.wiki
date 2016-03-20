
# Data Collection
TITANIC does not include any scripts or functions to help with data collection or transfer from a remote system to the home network. This is handled by other programs, such as LABVIEW for data Acquisition, and Perl for data transfer.

[[https://github.com/NREL/TITANIC/blob/master/documentation/figures/Data%20to%20Network%20DFD.png|alt=Data Collection]]
**Figure 1. Data Acquisition is not handled by TITANIC**

# Data Processing
TITANIC includes several functions to analyze data. These are called via `TowerRunAnalysis` and include `Firstlook` and `TowerPlotSummaryData`.
[[https://github.com/NREL/TITANIC/blob/master/documentation/figures/TITANIC%20RunTowerAnalysis%20DFD.png|alt = Data Processing]]
**Figure 2. How Data Processing is handled by TITANIC (grey blocks are implemented in TITANIC)**

The functions do the following:
* `TowerRunAnalysis`: Identify files to be analyzed, manage the data analysis process.
* `FirstLook`: read in a raw data file and analyse the data. Push results to file in the directory, and push files to the web.
* `TowerPlotSummaryData`: create summaries of data for arbitrary periods.

# Data Delivery
TITANIC includes several scripts to deliver data to a web server or web-accessible storage space. These scripts include `TowerDeleteCorruptData.m `, `TowerCopy20HzData` and `TowerExportMonthlyData`.
[[https://github.com/NREL/TITANIC/blob/master/documentation/figures/TITANIC%20DataExport%20DFD.png|alt = Data Export]]
**Figure 3. How Data Delivery is handled by TITANIC (grey blocks are implemented in TITANIC)**

The functions do the following:
* `TowerDeleteCorruptData.m`: check the web archive for damaged files
* `TowerExportMonthlyData.m`: export summaries of data as .txt and matlab files to a web server
* `TowerCopy20HzData.m`: copy the highest resolution data to the web server