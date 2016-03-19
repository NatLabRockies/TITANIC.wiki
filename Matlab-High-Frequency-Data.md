## MATLAB 20-Hz files

The MATLAB 20-Hz file includes all of the time-series (20 Hz) data that were written out from each of the instruments. The file includes both measurement data and metadata.

### Loading the data file

Load the file using MATLAB’s `load` function. If `myfile.mat`is the name of the file, use

    load{myfile}

### Data structure

Each channel is written out into a separate variable. To get a listing of all of the variables in the file, load the file and then use the `who` command. The following variables will be listed in the workspace:

- `time_UTC`: the UTC time stamp of the data. This is a MATLAB serial date number, and can be converted to seconds from the start of the file using the following MATLAB code:

        time_elapsed = (time_UTC.val-time_UTC.val(1))*60*60*24;

- `Channel_name>`: Time series data from all channels with all extreme values (i.e., values at full scale) removed.
- `Sonic_<x,y,z,Temp>_clean_<z>m`: Time series data from the sonics with all extreme values and spikes removed. Missing data have been replaced by linearly interpolating. These data should be used together with the time series in `Sonic_cleaned_timestamp`.
- `Sonic_dt_clean_<z>m`: time elapsed since the start of the data acquisition [seconds].
- `Sonic_<u,v,w>_<z>m`: data from the sonic anemometers that have been processed so that they are oriented into the prevailing wind direction during that 10-minute interval. These time series have the property that the mean lateral and vertical velocities are zero. These data should be used together with the time series in `Sonic_rotated_timestamp`.
- `Sonic_Temp_rotated_<z>m`: the temperature from the sonic anemometers, at the same temporal resolution as the rotated data.

Each variable is a structure containing information that help to identify the data. The structure includes:

- `.val` All data obtained during the 10-minute interval. For a 10-minute file from instruments that were sampled at 20 Hz, this should include approximately 12,000 samples. There may be less samples if a measurement was skipped.
- `.label`. Text string to use as a label for charts, etc.
- `.units`. Text string containing a LaTeX-formatted string describing the units, e.g. `'m s^{-1}'`.
- `.height`. The height $z$ above ground \[m\].

To plot the raw, cleaned, and rotated sonic anemometer temperature at 100 m a.g.l., versus the elapsed time since the start of the file, try the following Matlab code:

    % get the time in seconds that is elapsed since the start of the file
    time_elapsed = (time_UTC.val-time_UTC.val(1))*60*60*24;

    figure
    plot(time_elapsed,Sonic_Temp_100.val,'ko')
    hold on
    plot(Sonic_dt_clean_100m.val, Sonic_Temp_clean_100m.val,'b+')
    plot(Sonic_dt_clean_100m.val,Sonic_Temp_rotated_100m.val,'rx')

    legend('Raw data','Cleaned data','Rotated data')
    set(legend, 'location', 'best')

### Metadata structure

The data file also includes a variable called `tower`. This is a structure containing information (metadata) about the
meteorological tower and the data processing and is based on the [configuration file](https://github.com/NREL/TITANIC/wiki/The-Configuration-File). Not all fields are relevant for the end user. For completeness, the following fields are found in the `tower` structure:

- `tower.config.date`: A date array of the last update to the configuration file.
- `tower.name`: A name to use for the tower, e.g. ‘M4’.
- `tower.id` A unique identifier for the tower, e.g. ‘4.4’.
- `tower.baseheight`: The height of the tower base above sea level [m], e.g. 1845.
- `tower.UTCoffset`: The number of hours offset between the local time zone and UTC, where local = UTC + offset, e.g. -7.
- `tower.timezone`: a string identifying the timezone that the tower is operating in, e.g. ‘MST’.
- `tower.daqfreq`: the frequency at which the DAQ is operating [Hz], e.g. 20.
- `tower.windowsize`: the number of expected samples per data file, e.g. 12000.
- `tower.veldirpairs`: An $m\times 2$ array of channel numbers of wind speed and direction to use to calculate a  velocity profile. Each row includes the channel number of a cup and a vane.
- `tower.veldetrendingorder`: The order of detrending  to use on velocity data to estimate turbulence, e.g. 0
    (no detrending).
- `tower.thermodynamics`: A structure containing information about the mean thermodynamic properties during the 10 minutes.
- `tower.sonicrotationmethod`: A description of the technique used to rotate the sonic anemometer data into the prevailing wind, e.g. ‘pitchnyaw’.
- `tower.sonicdetrendingorder`: The order of detrending to use on sonic anemometer velocity data to estimate
    turbulence, e.g. 0 (no detrending).
- `tower.sonicinterpmethod`: The method to use to fill gaps in the sonic anemometer time series, e.g. ’linear’ for
    linear interpolation.
- `tower.sonicpassrate`: The minimum frequency of good data that is required to calculate statistics from the sonic
    anemometer data. For example, 0.92 indicates that 92% of data must be good.
- `tower.sonicrotaterate`: The minimum frequency of good data that is required for the sonic anemometer data to be rotated into the prevailing wind. For example, 0.95 indicates that 95% of data must be good.
- `tower.sonictype`: A cell array of strings that describe the sonic anemometers. These can be used to switch between different processing routines for different types of instrument.
- `tower.sonicdespike`: A logical array that determines if a sonic anemometer time series should be despiked (true) or not (false), e.g. [1 1 1 1 1 1] means that all sonic anemometers should be despiked.
- `tower.sonicpairs`: Channel numbers for the sonic anemometers and accelerometer. Each row includes the _x_, _y_, _z_ velocities and temperature, and the _x_, _y_, and _z_ acceleration.
- `tower.shearpairs`: A cell array of instruments that should be used to calculate a shear exponent from.
- `tower.precipsensor`: The channel number of the device that detects precipitation, e.g. 64.
- `tower.velprofile`: A list of channels to use to display a velocity profile over.
- `tower.tempprofile`: A list of channels to use to display a temperature profile over.
- `tower.processing`: A structure containing information about the processing that this file has had.
- `tower.outage`: A cell array of structures containing data about known outages on this tower.