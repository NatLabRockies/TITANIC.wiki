You should only really need to change a few files to make TITANIC work with your data. These files are:
 1. AdminCodeTester.m
 2. M5_configuration.m
 3. 
 4. 
 5. 



# Setting Up The Configuration File
The tower configuration describes how the tower is set up, the data files, and the different sensors. You will need to set the configuration for your particular tower.

## Tower Metadata

## File Information

## Sensor Information
Let's look at the first instrument, which is the 119-m sonic anemometer.
* % 119 m Sonic U-component velocity
* `datastream{6}.config.height = 119;`     % height above ground [m]
* `datastream{6}.config.boomlength = 0.0;`  % length of boom from tower face [m]
* `datastream{6}.config.inflow = 278;`        % inflow angle [deg mag]

* `datastream{6}.instrument.installdate = [2011 04 01 00 00 00];`    % installation date [yyyy mm dd HH MM SS]
* `datastream{6}.instrument.serialno = 'XXXXXXXXX';`               % serial number associated
* `datastream{6}.instrument.name = 'Sonic x velocity';`                 % descriptive name for charts, etc
* `datastream{6}.instrument.variable = 'Sonic_x_119';`                  % variable name
* `datastream{6}.instrument.TDMSchanName = '119m_U';`
* `datastream{6}.instrument.measures = 'velocity';`             % measurement type
* `datastream{6}.instrument.units ='m/s';`                      % units (SI as far as possible)
* `datastream{6}.instrument.nanvalue =-99999;`                       % NaN value

* `datastream{6}.qc.doqc = 1;`
* `datastream{6}.qc.range.max = 35.05;`              % maximum measurement value
* `datastream{6}.qc.range.min = -35.05;`              % minimum measurement value
* `datastream{6}.qc.range.rate = 0.99;`            % minimum range rate to pass / interval
* `datastream{6}.qc.accept.max = 35.05;`             % maximum acceptable value
* `datastream{6}.qc.accept.min = -35.05;`             % minimum acceptable value
* `datastream{6}.qc.accept.rate = 0.99;`           % minimum acceptable rate to pass / interval
* `datastream{6}.qc.alsoflag = [7 8 9];`                % datastream to flag as well
* `datastream{6}.qc.alsofail = [7 8 9];`                % datastream to kill as well

# Reading your data in
After line 600 of `Firstlook.m`, you'll see a series of different ways (cases) to read in raw data. Ways that are currently supported include:
* NWTC-specific formats:
 * NWTC TDMS
 * NWTC Binary
* Matlab files

## Reading a custom data format
`FirstLook.m` expects a certain data format. If you are using the data files in the github repository, try setting a breakpoint at the end of the `NWTC_TDMS` case (around line 704) and looking at what `raw_data` and `nt` contain.

You can add a case for your specific data format before the `otherwise` case, and pass your data file through to some kind of reader. Make sure that the output from your reader is `raw_data` and `nt`.

You'll also need to identify your data files as using this case in the configuration file:

* `tower.processing.datafile.type = 'NWTC_TDMS';`
* `tower.processing.datafile.extension = '*.tdms';`
* `tower.processing.datafile.dateFormatStr = 'mm_dd_yyyy_HH_MM_SS';`