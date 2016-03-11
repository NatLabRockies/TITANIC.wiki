There are a few things you need to do to make TITANIC work for you.

# Write out (or concatenate) data in 10-minute blocks
TITANIC prefers to receive data in a single file for a 10-minute block. You may need some kind of intermediary file to convert data from your tower's data acquisition system (DAS) into one file of the right duration. This ability is not included in TITANIC. 

# Creating Directories for Data
For data security it is suggested to keep the data that TITANIC process separate from the data that are written out by the tower's DAS. This can be done by copying data from the tower's DAS to a network location, and only processing data on the network. This transfer can be done in many ways, including perl scripts or similar.

On the network, mirror the directory set up that is in this repository for the M5 Tower. If your data are in a directory that we'll call `$data_root`, you'll need:
 1. Your 10-minute data files in one directory per day: `$data_root/year/month/day`.
 2. A directory for outputs, like `data_root/QCREports`.
 3. A directory to represent your web server.

# Configuring TITANIC for your Tower and Data
You should only really need to change a few files to make TITANIC work with your data. These files are the input files required to make everything work:
 1. `M5_config.m`, also known as the _configuration file_
 2. `M5_outages.m`, also known as the _outage file_
 3. `M5_calibrations.m` also known as the _calibration file_, and
 4. `AdminCodeTester.m`.

## Setting Up The Configuration File
The tower configuration file describes how the tower is set up, the data files, and the different sensors. You will need to set the configuration for your particular tower.

### Tower Metadata
The first part of the tower configuration file includes general information about the tower.
* `tower.name = 'M5';` descriptive name for the tower
* `tower.id = '4.0';` some form of ID for the tower location
* `tower.baseheight= 1845;` height of base above sea level [m]

* `tower.UTCoffset = -7` offset from local to UTC, not including daylight savings time
* `tower.timezone = 'MST';` local time zone, in this case Mountain Standard Time

* `tower.daq.freq.value(1) = 20;` the base frequency that the DAQ runs at. Note that this should be the highest frequency.
* `tower.daq.freq.fromdate(1,:) = [0 0 0 0 0 0]`
* `tower.daq.duration.value(1) = 10; 		% interval duration in minutes`
* `tower.daq.duration.fromdate(1,:) = [0 0 0 0 0 0];`

### File Information
`tower.processing.datafile` contains all of the information needed to read in a file. The information varies a bit depending on the file type, as described below.

#### NWTC TDMS Files
* `tower.processing.datafile.type = 'NWTC_TDMS';`
* `tower.processing.datafile.extension = '*.tdms';`
* `tower.processing.datafile.dateFormatStr = 'mm_dd_yyyy_HH_MM_SS';`

### Profile Information

#### Wind speed and direction profiles
Wind speed / direction pairs are required to calculate mean wind directions from cup and vane pairs. Column 1 is the number of the datastream giving speed, column 2 is the number of the datastream giving wind direction. If no direction data is available, use 'NaN' in the second column.
* `tower.veldirpairs = [65 NaN; 66 40; 67 NaN];` defines three sets of cups and vanes (with only a cup at one height).

If there are no cups and vanes on the tower, replace this with `tower.veldirpairs = []`;

`tower.veldetrendingorder = 0` sets the order of detrending used to calculate turbulence from the cups.

#### THERMODYNAMICS
Define channels used for temperature profiles
* `tower.thermodynamics.zground = 32;` the number of a channel at the ground, used to get the height of that instrument above the ground.
* `tower.thermodynamics.Pground = 63;`  the channel number of the reference pressure. Could be `[]`.
* `tower.thermodynamics.ATground = 32;`  the channel number of the air temperature. Could be `[]`.
* `tower.thermodynamics.DPTground = 36;`  the channel number of the dewpoint temperature. Could be `[]`.
* `tower.thermodynamics.AT = [31 30 NaN];` the channel number of air temperatures. Could be `[]`.
* `tower.thermodynamics.DT = [39 38 37];` the channel number of the temperature differentials. Could be `[]`.
* `tower.thermodynamics.DPT = [35 34 33];` the channel number of the dewpoint temperatures. Could be `[]`.

#### SONIC ANEMOMETERS
Define how to treat the sonic anemometer data.
* `tower.sonicrotationmethod = 'pitchnyaw';` defines the method used to rotate sonic anemometer data
* `tower.sonicdetrendingorder = 0;` defines the detrending to use to calculate turbulence
* `tower.sonicinterpmethod = 'linear';` defines the method to use to fill in gaps in the time series
* `tower.sonicpassrate = 0.92;` defines the fraction of data required to get wind speeds and directions from the sonic [0-1].
* `tower.sonicrotaterate = 0.95;` defines the fraction of data required before the sonic data will be rotated (required to get turbulence information from the sonic) [0-1].
* `tower.sonictype = {'ATIK';'ATIK';'ATIK';'ATIK';'ATIK';'ATIK'};` is the type of sonic at each level. Currently implemented types include ATI k-types, and CSAT3. New types should be added in `SubFlowFromUxUyUz.m`.
* `tower.sonicdespike = [1 1 1 1 1 1];` apply despiking to the sonics? (true / false matrix)
* tower.sonicpairs is a matrix for each sonic. It includes [u,v,w,T, acceleration in x, acceleration in x, acceleration in x]. Each sonic needs its own line. For example, `tower.sonicpairs = [6 7 8 9 45 46 47; 10 11 12 13 48 49 50;];` describes two sonic anemometers. This can be replaced with `tower.sonicpairs = [];`, or if the sonics only deliver wind speed (no accelerometers), with `tower.sonicpairs = [1 2 3 4 NaN NaN NaN];`.

#### RICHARDSON NUMBER
Wind speed, wind direction, and temperature pairs are required to calculate a Richardson number. Data below are given as the index of the wind speed instruments to calculate the richardson number across, e.g. instrument 12 to 31, etc.
* `tower.richardsonpairs = [71 66;...  % tip-to-tip
      74 66;...   % ground-to-top
      74 68;...   % ground-to-hub
      71 73];     % tip-to-10 m`

This can also be replaced with `tower.richardsonpairs = [];`.

#### SHEAR
Shear is a measure of the variation of wind speed with height.
* `tower.shearpairs{6} = [68 71 73 74];` is the list of the channels of the wind speed sensors (cups only) that can be used to estimate the power law exponent. There is no need for this to be in height order.

This can also be replaced with `tower.shearpairs{1} = [];`.

#### PRECIPITATION
* `tower.precipsensor = 64;` is the channel number of a precipitation sensor. This is useful for detecting periods when other sensors might not be able to measure properly.

This can also be replaced with `tower.precipsensor = [];`.

N.B. the precipitation sensor is currently assumed to be a Vaisala DRD11a. You may need to adjust `FirstLook.m` so that the precipitation is correctly handled for your sensor. Search for "% IS IT RAINING?" in `FirstLook.m`. The output of the precipitation sensor is assumed to be some kind of relative rate (not absolute measure). This could be changed in future versions.

#### Profiles
The datastreams to plot as part of a velocity profile are also listed.
* `tower.velprofile = [65 66 67 68 69 70 71 72 73 74];` is the channel list of velocity sensors (cups)
* `tower.tempprofile = [30 31 32];` is the channel list of temperature sensors.

This can also be replaced with `tower.velprofile = [];` and `tower.tempprofile = [];`.

### Sensor Information
You will need to provide details for every single instrument on the tower. This takes some time to work through, but once you've done one or two you'll get the idea. 

**Important**: you'll notice each instrument is defined as being in it's own _datastream_ cell. The number of the datastream  corresponds to the column number of the data in structured data.

Using the example of the M5 tower, let's define the first instrument in the data file which is the 119-m sonic anemometer. This is in column 6 of the data files.

* `datastream{6}.config.height = 119;` the height above ground [m] - required for plots and calculations
* `datastream{6}.config.boomlength = 0.0;`  the length of boom from tower face [m];
* `datastream{6}.config.inflow = 278;` inflow angle [deg mag]; required to orient readings

* `datastream{6}.instrument.name = 'Sonic x velocity';` used as a descriptive name for charts, etc
* `datastream{6}.instrument.variable = 'Sonic_x_119';` used as a variable name
* `datastream{6}.instrument.TDMSchanName = '119m_U';` only required if you are using TDMS data, this helps find the data.
* `datastream{6}.instrument.measures = 'velocity';` measurement type, used for plots
* `datastream{6}.instrument.units ='m/s';` units (SI as far as possible), used for plots

* `datastream{6}.qc.doqc = 1;` true/false 1/0 flag to enable quality control for this instrument or channel
* `datastream{6}.qc.nanvalue =-99999;` The number that the instrument or DAS writes out when a reading is known to be bad
* `datastream{6}.qc.range.max = 35.05;` maximum measurement value (manufacturer's value)
* `datastream{6}.qc.range.min = -35.05;` minimum measurement value (manufacturer's value)
* `datastream{6}.qc.range.rate = 0.99;` minimum fraction of data within manufacturer's values required for this channel to be 'ok' [0-1].
* `datastream{6}.qc.accept.max = 35.05;` maximum measurement value (user's experience or site-specific value)
* `datastream{6}.qc.accept.min = -35.05;` minimum measurement value (user's experience or site-specific value)
* `datastream{6}.qc.accept.rate = 0.99;` minimum fraction of data within user's range values required for this channel to be 'ok' [0-1].
* `datastream{6}.qc.alsoflag = [7 8 9];` other data streams to flag, if this one is flagged.
* `datastream{6}.qc.alsofail = [7 8 9];` other data streams to fail, if this one fails. 

Some data streams might also include the following:
* `datastream{30}.instrument.skipnsamples = 20;` allows instruments with different refresh rates to be included in the same file. In this case, we only use every 20th data record. In the example of the M5 tower, we have sonic anemometers who are sampled at 20 Hz, and cup anemometers who are also sampled at 20 Hz. However, the cup anemometer data is only refreshed every second. Therefore, we only take the data every second; this prevents incorrect statistics.

## Reading your data in
After line 600 of `Firstlook.m`, you'll see a series of different ways (cases) to read in raw data. Ways that are currently supported include:
* NWTC-specific formats:
 * NWTC TDMS
 * NWTC Binary
* Matlab files

You need to identify which type of data you have, in the configuration file.

### Reading a custom data format
`FirstLook.m` expects certain pieces of data to be available after the file has been read in. These are basically the timestamp and data values. 
If you need to write a custom interface to your data files, you can add this in the read data block of Firstlook.m. This is somewhere between lines 600 and 700. Before you start to write your interface, run the code using the M5 data but set a breakpoint at the end of the `NWTC_TDMS` case (around line 704) and look at what `raw_data` and `nt` contain. Then, add a case for your specific data format before the `otherwise` case, and pass your data file through your conversion / IO routine. Make sure that the output from your routine is `raw_data` and `nt`.

You'll also need to identify your data files as using your custom case in the configuration file. For example, to read the `NWTC_TDMS` type, use:

* `tower.processing.datafile.type = 'NWTC_TDMS';`
* `tower.processing.datafile.extension = '*.tdms';`
* `tower.processing.datafile.dateFormatStr = 'mm_dd_yyyy_HH_MM_SS';`

You can use the `tower.processing.datafile` structure to store whatever information will make it easier to read your files.