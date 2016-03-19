# MATLAB 10-Minute Summary and Derived Data Files

MATLAB data files containing statistics and derived data are generated automatically for every 10-minute period. These file are stored separately from the raw data. The files also have the naming convention <span>`mmddy_HH_MM_SS_FFF.mat`</span>. The files contain multiple structures for each of the channels, the sonic anemometer data, and the derived data.

## Variable Structure

The structure of `<variable name>` is as follows:

- `.val` Mean value during the 10-minute interval, after removing data outside of manufacturer’s limits.

- `.date` Serial date number of the start of the 10-minute interval.

- `.label` Text string to use as a label for charts, etc.

- `.units` Text string containing a LaTeX-formatted string describing the units, e.g. `'m s^{-1}'`.

- `.height` The height _z_ above ground [m].

- `.npoints` The number of points in the 10-minute interval.

- `.flags` Quality-control (QC) codes. 
 - QC codes indicating that data are ‘flagged’ (possibly bad) are in the range 1000 to 4999. Reasons for flagging channels include:

  - **1001**: irregular timing. The period between measurements should be 0.05 seconds
at a data acquisition rate of 20 Hz. If more than 1% of data are more
than 5% from the ideal period, this QC code is set.

  - **1002, 1003**: if the number of points within the manufacturer’s limits or users’
limits is below a threshold set in the configuration file. These threshold values are the `range` rate (QC code 1002) and the `accept` rate (QC code 1003).

  - **1004**: indicates that the sonic anemometer time series contain less than 95% of the expected number of records, and thus the data have not been rotated into the mean flow for that interval.

  - **1006**: if the standard deviation drops below 0.01% of the mean and so a channel
is assumed to have a constant value during the measurement interval.

  - **20_nn_**: if a channel is flagged because it is linked with another channel that
has been flagged, where _nn_ is the number of the channel that was
flagged.

 - QC codes indicating that channels or data have failed are greater than 5000. Reasons for marking channels as failed include:

   - **5001**: if a channel is empty.

   - **5002**: if all data in a channel have known ‘bad’ values, e.g. -999.

   - **5003**: if all data in a channel are not-a-number (NaN).

  - **5004**: if the boom speed exceeds 0.1 m/s at any time during the 10 minute interval.

  - **5005**: if the channel is affected by a known outage.

  - **60_nn_**: if a channel fails because it is linked with another channel that has failed, where _nn_ is the number of the channel that failed.

For brevity, usually only the output value in `<variable_name>.val` and the quality control output to `<variable_name>.flags` will be described in the following sections.

## Metadata

### Data file records

- `Data_File_Records` The number of records in the data file (rows).

- `Data_File_Valid_Records` The number of the first record at which data import fails.

## Instrument data

### Channel means and standard deviations

- `Raw_<Channel_name>_<z>m_mean` Mean value of all channel data within the manufacturer’s limits from the 10-minute interval.

- `Raw_<Channel_name>_<z>m_sdev` Standard deviation of all channel data within the manufacturer’s limits from the 10-minute interval.

## Cup wind speed and turbulence intensity

- `Wind_Speed_Cup_<z>m.val` Mean value of all cup wind speeds within the manufacturer’s limits from the 10-minute interval.

- `Wind_Speed_Cup_<z>m.flags` Quality flags
    for the wind speed are inherited from the channel data.

- `Ti_Cup_<z>m.val` Ratio of standard deviation to mean (percentage) of all cup wind speeds within the manufacturer’s limits from the 10-minute interval.

- `Ti_Cup_<z>m.flags` Quality flags for the turbulence intensity are inherited from the mean wind speed at the heights at which the turbulence intensity is calculated.

## Sonic Anemometer data

If any of the individual sonic velocity component channels or temperature channel are coded with the codes **1006** (low standard deviation), **5001** (empty data channel), **5002** (all bad values) or **5003** (all NaNs), these quality codes are inherited. Other quality codes are ignored.

### Horizontal wind speed (sonic anemometer)

- `Wind_Speed_Horizontal_Sonic_<z>m.val` Horizontal wind speed at height _z_ [m s^-1^].

- `Wind_Speed_Horizontal_Sonic_<z>m.flags` QC flags are defined depending on the amount of data, the boom motion and individual channel status.

### Cup-equivalent wind speed (sonic anemometer)

- `Wind_Speed_CupEq_Sonic_<z>m.val` Cup-equivalent wind speed at height _z_ [m s^-1^].

- `Wind_Speed_CupEq_Sonic_<z>m.flags` Quality control codes used for the cup-equivalent wind speed are inherited from the horizontal wind speed.

### Cup-equivalent turbulence intensity (sonic anemometer)

- `Ti_CupEq_Sonic_<z>m.val` The cup-equivalent turbulence intensity of the streamwise velocity component at height _z_ [%].

- `Ti_CupEq_Sonic_<z>m.flags` Turbulence statistics are only calculated if the number of data points exceeds
    the target percentage given in the configuration file by the parameter `tower.sonicrotate`. If there is not enough data, the quality control code **1004** is recorded. Other quality control codes are inherited from the horizontal wind speed.

### Total wind speed (sonic anemometer)

- `Wind_Speed_Total_Sonic_<z>m.val` Total wind speed at height _z_ [m s^-1^].

- `Wind_Speed_Total_Sonic_<z>m.flags`
    Quality control codes used for the total wind speed are inherited
    from the horizontal wind speed (Section [s:MDP_S_WS]).

### Flow angle (sonic anemometer)

- `Wind_Inflow_Angle_Sonic_<z>m.val` Inflow
    angle at height _z_. A positive angle implies a mean vertical
    velocity above zero (rising flow).

- `Wind_Inflow_Angle_Sonic_<z>m.flags`
    Quality control codes used for the inflow angle are inherited from
    the horizontal wind speed (Section [s:MDP_S_WS]).

### Advection wind speed (sonic anemometer)

- `Wind_Speed_Advection_Sonic_<z>m.val`
    Advection wind speed at height _z_ [m s^-1^].

- `Wind_Speed_Advection_Sonic_<z>m.flags`
    Quality control codes used for the advection wind speed are
    inherited from the horizontal wind speed (Section [s:MDP_S_WS]).

### Standard deviations of velocities and temperatures (sonic anemometer)

- `Sigma_u_Sonic_<z>m.val` The standard
    deviation of the streamwise velocity component at height _z_ [m
    s^-1^].

- `Sigma_v_Sonic_<z>m.val` The standard
    deviation of the lateral velocity component at height _z_ [m
    s^-1^].

- `Sigma_w_Sonic_<z>m.val` The standard
    deviation of the vertical velocity component at height _z_ [m
    s^-1^].

- `Sigma_T_Sonic_<z>m.val` The standard
    deviation of the temperature at height _z_ [K].

- `Sigma_<u,v,w,T>_Sonic_<z>m.flags`
    Turbulence statistics are only calculated if the number of data
    points exceeds the target percentage given in the configuration file
    by the parameter `tower.sonicrotate`. If there is
    not enough data, the quality control code **1004** is recorded.
    Other quality control codes used are inherited from the horizontal
    wind speed (Section [s:MDP_S_WS]).

### Friction velocity (sonic anemometer)

- `ustar_Sonic_<z>m.val` The friction
    velocity at height _z_ m [m s^-1^].

- `ustar_Sonic_<z>m.flags` Friction velocity
    is only calculated if the number of data points exceeds the target
    percentage given in the configuration file by the parameter
    `tower.sonicrotate`. If there is not enough data,
    the quality control code **1004** is recorded. Other quality control
    codes are inherited from the horizontal wind speed
    (Section [s:MDP_S_WS]).

### Convective temperature scale (sonic anemometer)

- `Tstar_Sonic_<z>m_mean.val` The convective
    temperature scale at height _z_ [k].

### Turbulent kinetic energy (sonic anemometer)

- `TKE_Sonic_<z>m_mean.val` The mean
    turbulent kinetic energy at height _z_
    [m^2^ s^-2^].

- `TKE_Sonic_<z>m_peak.val` The maximum
    turbulent kinetic energy at height _z_ during
    the 10-minute interval [m^2^ s^-2^].

- `TKE_Sonic_<z>m_<mean,peak>.flags`
    Turbulence statistics are only calculated if the number of data
    points exceeds the target percentage given by the parameter
    `tower.sonicrotate` (Section [s:20HzMetadata]).
    If there is not enough data, the quality control code **1004**
    is recorded. Other quality control codes used are inherited from the
    horizontal wind speed (Section [s:MDP_S_WS]).

### Coherent TKE (sonic anemometers)

- `CTKE_Sonic_<z>m_mean.val` The RMS
    coherent turbulent kinetic energy at height _z_ [m^2^ s^-2^].

- `CTKE_Sonic_<z>m_peak.val` The maximum
    coherent turbulent kinetic energy at height _z_ during the 10-minute
    interval [m^2^ s^-2^].

- `CTKE_Sonic_<z>m_<mean,peak>.flags`
    CTKE is only calculated if the number of data points exceeds the
    target percentage given by the parameter
    `tower.sonicrotate`. If there is not enough data,
    the quality control code **1004** is recorded. Other quality control
    codes are inherited from the horizontal wind speed
    (Section [s:MDP_S_WS]).

### integral length scales (sonic anemometers)

Several different integral length scales are defined, after
@Pichugina_2008_a.

- `L_integral_<u,v,w>_Sonic_<z>m.val`
    The integral of the autocorrelation function from 0 to infiinty at
    height _z_ [m].

- `L_zc_<u,v,w>_Sonic_<z>m.val` The
    integral of the autocorrelation function from 0 to the zero crossing
    at height _z_ [m].

- `L_sz_<u,v,w>_Sonic_<z>m.val` The
    integral length scale from _t= 0_ to the zero-crossing time at
    height _z_ [m].

- `L_Peak_<u,v,w>_Sonic_<z>m.val` The
    length scale associated with the peak of the spectrum _fS(f)_ at
    height _z_ [m].

- `L_Kaim_<u,v,w>_Sonic_<z>m.val` The
    length scale associated with a fit to the spectrum assuming the
    spectrum has a Kaimal spectral, at height _z_ [m].

- `L_<integral, zc, sz, Peak, Kaim>_<u,v,w>Sonic_<z>m.flags` Turbulence time and length scales are only calculated if the number of data points exceeds the target percentage given in the configuration file by the parameter `tower.sonicrotate`. If there is not enough data, the quality control code **1004** is recorded. Other quality control codes used are inherited from the horizontal wind speed.

### Structure functions of velocity and temperature (sonic anemometers)

- `CV2m_Sonic_<z>m.val` The median value of _C_{V^2}_ at height _z_ [m^2^ s^-3^].

- `CT2m_Sonic_<z>m.val` The median value of _C_{T^2}_ at height _z_ [k^2^ m^2/3^].

The structure function parameters _C_{V^2}_ and _C_{T^2}_ are not quality controlled.

### Dissipation rate (sonic anemometer)

- `Drate_SF_Sonic_<z>m.val` The dissipation rate _\epsilon_ at height _z_ .

- `Drate_SF_Sonic_<z>m.flags` The
    dissipation rate is only calculated if the number of data points
    exceeds the target percentage given in the configuration file by the
    parameter `tower.sonicrotate`. If there is not
    enough data, the quality control code **1004** is recorded. Other
    quality control codes used are inherited from the horizontal wind
    speed (Section [s:MDP_S_WS]).

## Derived Data

### Wind direction (cups and vanes)

- `Wind_Direction_Vane_<z>m.val` Mean wind
    direction measured by the vane during the 10 minute interval [].

- `Wind_Direction_Vane_<z>m_sdev.val`
    Standard deviation of the wind direction measured by the vane during
    the 10 minute interval [].

- `....flags` Quality flags for the wind speed and
    wind direction are inherited from the time-resolved wind speed and
    direction measurement channels. For example, if there are
    insufficient data in the wind speed time series, the mean wind speed
    will also be flagged as having too few data points with the QC code
    **1002** or **1003**.

### Power law velocity profile exponent (cups)

- `Wind_Shear_z2_z2m.val` Power law exponent
    calculated from the mean velocities at heights _z1_ and _z2_ [-].

- `Wind_Shear_z2_z2m.flags` Quality flags for the
    wind shear are inherited from the mean wind speed at the heights
    over which the shear is calculated. Data area also flagged if the
    best fit does not converge.

### Log law friction velocity and roughness length

- `Friction_velocity_cup_<z1>_<z2>m.val`
    Friction velocity [m s^-1^].

- `Friction_velocity_cup_<z1>_<z2>m.flags`
    Quality codes for the friction velocity are inherited from codes for
    the wind speed and wind direction at the heights over which the
    friction velocity is calculated.

- `Roughness_Length_cup_<z1>_<z2>m.val`
    Roughness length [m].

- `Roughness_Length_cup_<z1>_<z2>m.flags`
    Quality codes for the roughness length are inherited from codes for
    the wind speed and wind direction at the heights over which the
    friction velocity is calculated.

### Wind veer (cups)

- `Wind_Veer_<z1>_<z2>m.val` Wind veer
    between heights _z1_ and _z2_. If multiple heights are defined, for
    example, across the rotor disk of the turbine, the largest
    difference is used [].

- `Wind_Veer_<z1>_<z2>m.flags` Quality
    codes for the wind veer are inherited from the mean wind direction
    at the heights over which the veer is calculated.

### Rain

The channel number of the rain sensor is given in the configuration file
(`tower.precipsensor = c`, see Section
[s:20HzMetadata]).

- `Raw_PRECIP_INTEN_mean.val` Mean during the
    measurement interval.

### Air temperature

- `Air_Temperature_<z>m.val` Air temperature
    at height _z_ [C].

- `Air_Temperature_<z>m.flags` The air
    temperature inherits the quality codes of the tower-base temperature
    measurement and the differential temperature measurements.

### Relative humidity

- `Relative_Humidity_<z>m.val` The relative
    humidity at height _z_ [%].

- `Relative_Humidity_<z>m.flags` The relative
    humidity inherits the quality codes of the relative and saturation
    vapor pressure.

### Air pressure

- `Air_Pressure_<z>m.val` The air pressure at
    height _z_ [mBar].

- `Air_Pressure_<z>m.flags` The pressure at
    each height inherits the quality codes of the ground pressure and
    pressure gradient.

### Potential temperature

- `Potential_Temperature_<z>m.val` The
    potential temperature at height _z_.

- `Potential_Temperature_<z>m.flags` The
    potential temperature inherits the quality codes from the pressure
    profile and calculated air temperature profile.

### Virtual potential temperature

- `Virtual_Potential_Temperature_<z>m.val`
    The 10-minute mean virtual potential temperature at height _z_ [].

- `Virtual_Potential_Temperature_<z>m.flags`
    The virtual potential temperature inherits the quality codes from
    the local specific humidity, air temperature and pressure.

### Gradient Richardson number

- `Ri_grad_<z1>_<z2>m.val` Gradient
    Richardson number between heights _z_1_ and _z_2_ [-].

    Where the height interval scans multiple measurement heights, all of
    those heights will be used in the name, e.g
    `Ri_grad_<z1>_<z2>_<z3>_<z4>m.val`.

- `Ri_grad_<z1>_<z2>m.height` Heights
    _z_1_ and _z_2_ [m].

- `Ri_grad_<z1>_<z2>m.flags` The
    gradient Richardson Number inherits the quality codes from the wind
    speed and direction, and the virtual potential temperature data that
    were used.

### Speed Gradient Richardson number

- `Ri_WS_<z1>_<z2>m.val` Speed
    Richardson Number between heights _z_1_ and _z_2_ [-].

- `Ri_WS_<z1>_<z2>m.height` Heights
    _z_1_ and _z_2_ [m].

- `Ri_WS_<z1>_<z2>m.flags` The
    Richardson number inherits quality control flags from the individual
    speed and direction sensors that are used in this calculation.

### Brunt-Vaisala Frequency

- `BruntVaisala_<z1>_<z2>m.val`
    Brunt-Vaisala Frequency (_N_) between heights _z1_ and _z2_
    [s^-1^].

- `BruntVaisala_<z1>_<z2>height`
    Heights _z1_ and _z2_ [m].

- `BruntVaisala_<z1>_<z2>m.flags` If
    the speed Richardson number _Ri_S_ exceeds _\pm_10, the
    Brunt-Vaisala frequency is set to NaN and the flag **1007** is set.

### Heat flux (sonic anemometers)

- `wT_Sonic_<z>m_mean.val` The mean value of
    _w^\prime T_s^\prime_ at height _z_ [<span>m s^_-_1^</span> K].

- `wT_Sonic_<z>m_mean.flags` The mean of
    _w^\prime T_s^\prime_ is only calculated if the number of data
    points exceeds the target percentage given in the configuration file
    by the parameter `tower.sonicrotate`. If there is
    not enough data, the quality control code **1004** is recorded.

- `Heat_flux_Sonic_<z>m.val` The heat flux
    _Q_ at height _z_ [W m^-2^].

- `Heat_Flux_Sonic_<z>m.flags` The heat flux
    is only calculated if the number of data points exceeds the target
    percentage given in the configuration file by the parameter
    `tower.sonicrotate`. If there is not enough data,
    the quality control code **1004** is recorded. The heat flux
    requires the air density and so is only calculated if there
    is a thermistor temperature profile. Other quality control codes are
    inherited from the horizontal wind speed (Section [s:MDP_S_WS]).

### Monin-Obukhov length

- `MO_Length_Sonic_<z>m.val` The Monin-Obukhov length _L_ at height _z_ [m].

- `zover_MO_Length_Sonic_<z>m.val` The ratio _\zeta = z / L_, which is the Monin-Obukhov length, normalized by the measurement height _z_ [-].

- `MO_Length_Sonic_<z>m.flags` The Monin-Obukhov length _L_ is only calculated if the number of data points exceeds the target percentage given in the configuration file by the parameter `tower.sonicrotate`. If there is not enough data, the quality control code **1004** is set. Other quality control codes used are inherited from the horizontal wind speed.

- `zover_MO_Length_Sonic_<z>m.flags` The ratio _z/L_ is only calculated if _L_ is calculated. If there is not enough data to calculate _L_, the quality control code **1004** is set. Other quality control codes used are inherited from the horizontal wind speed (Section [s:MDP_S_WS]). Quality control codes can also be inherited from the virtual potential temperature.