
# Data Collection
TITANIC does not include any scripts or functions to help with data collection or transfer from a remote system to the home network. This is handled by other programs, such as LABVIEW for data Acquisition, and Perl for data transfer.

[[https://github.com/NREL/TITANIC/blob/master/documentation/figures/Data%20to%20Network%20DFD.png|alt=Data Collection]]
**Figure 1. Data Acquisition is not handled by TITANIC**

# Data Processing
TITANIC includes several scripts to analyze data. These are mainly called via `TowerRunAnalysis`.
[[https://github.com/NREL/TITANIC/blob/master/documentation/figures/TITANIC%20RunTowerAnalysis%20DFD.png|alt = Data Processing]]
**Figure 2. Data Processing (grey blocks) is handled by TITANIC**

# Data Delivery
TITANIC includes several scripts to deliver data to a web server or web-accessible storage space. These scripts include `TowerCopy20HzData` and `TowerExportMonthlyData`.
[[https://github.com/NREL/TITANIC/blob/master/documentation/figures/TITANIC%20DataExport%20DFD.png|alt = Data Export]]
**Figure 3. Data Delivery (grey blocks) is handled by TITANIC**