The [calibration file](TITANIC/local/MetData/M5Twr/M5_calibrations.m) contains information required to convert data acquired by the tower's data acquisition system (e.g. analog voltage signals) into engineering units (degrees, or m/s). It can also be used to correct bad calibrations. it looks like this:

* `calibrations{1}.channel = 65;` the channel number to which the calibration should be applied
* `calibrations{1}.startdatenum = datenum([2015 01 01 00 00 00]) ;` the start of the period for which the calibration should be applied
* `calibrations{1}.stopdatenum = datenum([2015 07 06 17 10 00]) ;` the end of the period for which the calibration should be applied
* `calibrations{1}.reason = 'Converting to TDMS system';` a reason for applying it
* `calibrations{1}.dateadded = datenum([2015 07 15 15 34 00]);` the date this calibration was added
* `calibrations{1}.from.gradient = 0.046530;` the gradient that the data was recorded with (i.e. the prior or wrong calibration)
* `calibrations{1}.from.offset = 0.192610;` the offset that the data was recorded with (i.e. the prior or wrong calibration)
* `calibrations{1}.to.gradient = 0.046550;` the gradient that should have been used (i.e. the new or correct calibration)
* `calibrations{1}.to.offset = 0.190040;` the offset that should have been used (i.e. the new or correct calibration)

Currently only linear calibrations can be used.

**N.B.** The calibration file has to be run, and the `calibrations` data should be saved to a .mat file.