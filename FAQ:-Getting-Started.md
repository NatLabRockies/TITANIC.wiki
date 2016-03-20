Confused? Follow these steps.

# Install the Code
Click on the "Download ZIP" button at https://github.com/NREL/TITANIC. Then, unpack the .zip file. You will find the following directory structure: 
- `MATLAB source code` contains the meat of the TITANIC code.
- `/local/MetData/M5Twr` contains raw test data.
- `webserver` represents a web server. This will be your pseudo web output, corresponding to the archives at http://wind.nrel.gov/MetData/135mData/M5Twr/

# Try out TITANIC with sample data
1. Modify `AdminCodeTester.m` to have the right paths. Change `C:\blah\`, etc to the path to the directory you just created. 
2. Run `AdminCodeTester.m`. Each cell has a different purpose: 
  1. The first few cells set your paths. Check these are correct.
  1. `TowerRunAnalysis.m`: read in a raw data file and analyse the data. Push results to file in the directory, and push files to the web.
  2. `TowerPlotSummaryData.m`: create summaries of data for arbitrary periods.
  3. `TowerDeleteCorruptData.m`: check the web archive for damaged files
  4. `TowerExportMonthlyData.m`: export summaries of data as .txt and matlab files to a web server
  5. `TowerCopy20HzData.m`: copy the highest resolution data to the web server

# Try TITANIC with your own data
1. Create a `local\<name of tower>` directory, and populate it with one or two days of data files.
2. Copy the configuration file, calibration file, and outage file, in to `local\<name of tower>`.
3. Modify these files, following the instructions for the [configuration file](https://github.com/NREL/TITANIC/wiki/The-Configuration-File),
4. Modify `AdminCodeTester.m` for your data
  1. Copy the code cell that starts `TowerRunAnalysis(...` to a new cell.
  2. Modify the new cell to have the right paths, dates, etc.
  3. Try that cell
  4. Debug..

# Automated Processing
See [Automating TITANIC for windows servers](https://github.com/NREL/TITANIC/wiki/Automating-TITANIC-for-windows-servers) for details.