## ASCII (text) time series file

### Loading the data file

The ASCII time series file can be opened by any program that can read ASCII text. Before opening the file, the reader is recommended to move the file to their own local file space or hard drive.

For simplicity, the following example assumes the reader has access to Microsoft Excel.

- Open Excel

- From the ’File’ menu, select ’open’ and find the file using the browser

- Follow the prompts to import the data as comma-delimited text

Note that alternative approaches such as right-click and ’open with’, loading the file directly from the internet, and covering text to data columns, will not work.

### Data structure

The ASCII time series file has 3 header lines and then data lines.

The header files are:

1.  Variable names

2.  Units

3.  Measurement height [m]

The data lines are comma-separated, fixed width fields. All of the time series data from the individual channels are included, as well as the cleaned and rotated data from the sonic anemometers. The following variables are included:

- `time (elapsed)`: time since the start of the data acquisition [seconds].

- `<Channel_name>`: Time series data from all channels with all extreme values (i..e at full scale) removed.

- `Sonic_<x,y,z,Temp>_clean_<z>m`:  Time series data from the sonics with all extreme values and spikes removed. Missing data have been replaced by linearly interpolating. These data should be used together with the time series in `Sonic_cleaned_timestamp`.

- `Sonic_cleaned_timestamp`: time elapsed since the start of the data acquisition [seconds].

- `Sonic_<u,v,w>_<z>m`: data from the sonic anemometers that have been processed so that they are oriented into the prevailing wind direction during that 10-minute interval. These time series have the property that the mean lateral and vertical velocities ($\overline{v}$ and $\overline{w}$, respectively) are zero. These data should be used together with the time series in `Sonic_rotated_timestamp`.

- `Sonic_Temp_rotated_<z>m`: the temperature from the sonic anemometers, at the same temporal resolution as the rotated data.

- `Sonic_rotated_timestamp`: time elapsed since the start of the data acquisition [seconds].