The calibration file contains information required to convert data acquired by the tower's data acquisition system (e.g. analog voltage signals) into engineering units (degrees, or m/s). It can also be used to correct bad calibrations. it looks like this:

* `calibrations{1}.channel = 65;` the channel number to which the calibration should be applied
* `calibrations{1}.startdatenum = datenum([2015 01 01 00 00 00]) ;`
* `calibrations{1}.stopdatenum = datenum([2015 07 06 17 10 00]) ;`
* `calibrations{1}.reason = 'Converting to TDMS system';`
* `calibrations{1}.dateadded = datenum([2015 07 15 15 34 00]);`
* `calibrations{1}.from.gradient = 0.046530;`
* `calibrations{1}.from.offset = 0.192610;`
* `calibrations{1}.to.gradient = 0.046550;`
* `calibrations{1}.to.offset = 0.190040;`

Currently only linear calibrations can be used.

**N.B.** The calibration file has to be run, and the `calibrations` data should be saved to a .mat file.