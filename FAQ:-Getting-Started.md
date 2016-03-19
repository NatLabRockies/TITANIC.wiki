Confused? Follow these steps.

# Try out TITANIC with sample data
1. Copy this repository to your computer
2. Modify `AdminCodeTester.m` to have the right paths to codes and the sample M5 tower data (replace all instances of "blah" with something more appropriate)
3. Run `AdminCodeTester.m`.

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