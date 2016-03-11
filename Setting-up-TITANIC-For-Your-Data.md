There are a few things you need to do to make TITANIC work for you.

# Write out (or concatenate) data in 10-minute blocks
TITANIC prefers to receive data in a single file for a 10-minute block. You may need some kind of intermediary file to convert data from your tower's data acquisition system (DAS) into one file of the right duration. This ability is not included in TITANIC. 

# Create Directories for Data
For data security it is suggested to keep the data that TITANIC process separate from the data that are written out by the tower's DAS. This can be done by copying data from the tower's DAS to a network location, and only processing data on the network. This transfer can be done in many ways, including perl scripts or similar.

On the network, mirror the directory set up that is in this repository for the M5 Tower. If your data are in a directory that we'll call `$data_root`, you'll need:
 1. Your 10-minute data files in one directory per day: `$data_root/year/month/day`.
 2. A directory for outputs, like `data_root/QCREports`.
 3. A directory to represent your web server.

# Configure TITANIC for your Tower and Data
You should only really need to change a few files to make TITANIC work with your data. These files are the input files required to make everything work:
 1. `M5_config.m`, also known as the _configuration file_. See https://github.com/NREL/TITANIC/wiki/The-Configuration-File for details.
 2. `M5_outages.m`, also known as the _outage file_
 3. `M5_calibrations.m` also known as the _calibration file_, and
 4. `AdminCodeTester.m`.

# Reading your data in
After line 600 of `Firstlook.m`, you'll see a series of different ways (cases) to read in raw data. Ways that are currently supported include:
* NWTC-specific formats:
 * NWTC TDMS
 * NWTC Binary
* Matlab files

You need to identify which type of data you have, in the configuration file.

## Reading a custom data format
`FirstLook.m` expects certain pieces of data to be available after the file has been read in. These are basically the timestamp and data values. 
If you need to write a custom interface to your data files, you can add this in the read data block of Firstlook.m. This is somewhere between lines 600 and 700. Before you start to write your interface, run the code using the M5 data but set a breakpoint at the end of the `NWTC_TDMS` case (around line 704) and look at what `raw_data` and `nt` contain. Then, add a case for your specific data format before the `otherwise` case, and pass your data file through your conversion / IO routine. Make sure that the output from your routine is `raw_data` and `nt`.

You'll also need to identify your data files as using your custom case in the configuration file. For example, to read the `NWTC_TDMS` type, use:

* `tower.processing.datafile.type = 'NWTC_TDMS';`
* `tower.processing.datafile.extension = '*.tdms';`
* `tower.processing.datafile.dateFormatStr = 'mm_dd_yyyy_HH_MM_SS';`

It is essential that `tower.processing.datafile.type` match the case you used to identify your custom file type.

You can use the `tower.processing.datafile` structure to store whatever information will make it easier to read your files.