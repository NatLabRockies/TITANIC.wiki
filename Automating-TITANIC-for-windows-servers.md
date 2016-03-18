In order to automate TITANIC on a windows server, you'll need to:

1. Compile TITANIC  
2. Install MATLAB's runtime engine
3. Pass information to TITANIC about the data to be processed, and  
4. Run the compiled TITANIC automatically using scheduled tasks.

These steps are described in the following text.

# Compiling the Matlab scripts
In `MATLAB source code\compiler_projects` you'll find five sort-of-make files that will compile the MATLAB scripts (if you have the matlab compiler toolbox). The make files are:

1. `makeTowerRunAnalysis.m`, which is the script to analyze a block of raw data files
2. `makeTowerPlotSummaryData.m`, which plots data,
3. `makeTowerDeleteCorruptData.m`, which checks the web server for corrupt data files,
4. `makeTowerExport20HzData.m`, which copies high frequency raw data from the data server to the webserver, 
5. `makeTowerExportMonthlyData.m`, which copies data from the data server to the webserver, and 
6. `makeAll.m`, which runs all of the above.

In each file you will need to modify the paths; search for "blah" and replace this as required. You should not need to modify anything else. Then run `makeAll`.

# Install the MATLAB Runtime
The MATLAB runtime can be found at http://www.mathworks.com/products/compiler/mcr/index.html. Follow the instructions there to download it and add it to your paths / environment.