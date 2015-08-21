All of the simulations have been performed on Ubuntu 14.04

# Setting up a simulation

The following tools are used to compile and simulate the SATA stack:

* [iverilog](http://iverilog.icarus.com/) A verilog simulator and synthesis tool
* [GTKWave](http://gtkwave.sourceforge.net/) A waveform viewer and is used to visual the logic wave forms
* [Cocotb](https://github.com/potentialventures/cocotb) A tool that employs Python to exercise verilog cores, this requires [https://www.python.org/](Python)

# Clone the SATA repository

`git clone https://github.com/CospanDesign/nysa-sata.git`

# Running Cocotb

Change to the 'test' directory and run 'make'
`cd /path/to/nysa-sata/test/`

Run Cocotb

`make`

Visualize the waveform

`make wave`

This will open up GTKWave with the wave forms that were used to debug the SATA stack.

# Enabling/Disabling Tests

The simulation takes a little while to run, in order to reduce the time certain tests have been disabled. To modify which test to enable and disable open up the file 'test/test_sata.py'

in it you will find functions which the following decorators `@cocotb.test(skip = True)`
To enable a test set the 'skip' value to false.

Currently the following tests are available:
* Bootup Test (Starts up the SATA Stack)
* Short write test
* Short read test
* Long write test
* Long read test
* Long write test with easy back pressure
* Long write test with hard back pressure
* Long write with hard back pressure then long read test

I haven't spent the energy figuring out how Cocotb orders the tests but it is not in the order it is written so it can be hard to identify which test is actually being run. In order to help the user find the running test there is a value called 'test_id' and it changed for each test. This value can be viewed in GTKWave.

![Test IDs in GTK Wave](https://github.com/CospanDesign/nysa-sata/blob/master/doc/images/cocotb%20test%20id.png?raw=true)


