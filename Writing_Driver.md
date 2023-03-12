# Writing a Pydosa Oscilloscope Driver

## Overview

To add support for a different type of oscilloscope, it is necessary to write a driver module in Python that acquires waveform samples from the instrument. The instrument must have a LAN interface and support the VXI-11 standard. Many modern digital oscilloscopes support this standard.

The driver sends SCPI commands to the oscilloscope to acquire a set of samples and download them to the computer. SCPI (Standard Commands for Programmable Instruments) is a standardized command syntax for communicating with instruments. However, it does not define the commands to perform specific tasks as these tend to be instrument specific. This is why a custom driver needs to be written for each type of oscilloscope.

Pydosa runs the driver in a separate thread. This allows the next signal acquisition to be performed while the main thread is processing and displaying the previous set of samples. This speeds up the overall capture-analyse-display cycle. Threading also allows the driver to wait for the acquisition to complete without blocking the main program thread and GUI. The threading is handled by Pydosa, so the author of a new driver need not worry about it.

## Structure of a Driver

The overall structure of the driver is as follows:
```
from pydosa.dsa.scope_driver import ScopeDriver

class Driver(ScopeDriver):
    # Constants specifying information about the driver go here.
    # See the section on "Instrument Parameters" below.
    
    def __init__(self):
       self.scope = None
       
    def open(self, instrument):
        self.scope = instrument
        
    def prepare(self):
        """Configure the oscilloscope"""
        ...
        
    def fetch_data(self, nsamples, srate_option):
        """Fetch set of samples from instrument"""
        ...
        return data, srate
    
    def close(self):
        """Close the driver"""
        self.scope.close()
```

The Driver in implemented as a sub-class of the abstract base class ScopeDriver and should be called 'Driver'.

The driver starts by defining a few constants that are used to give Pydosa information about the driver (see the section Instrument Parameters below for details).

The *open* method is passed a VXI-11 connection to the instrument. This is saved in an instance variable so that it can be used by the other methods to send commands to the instrument. For example (using Siglent commands):
```
    self.scope.write('TDIV 1E-3') # Set time per divison to 1ms
    self.scope.ask('C1:VDIV?')    # Ask volts/division for channel 1 
```
See your SCPI programming manual to find the relevant commands for your instrument.

The *prepare* method is called once to initialise the instrument to a suitable state. For example, it may send SCPI commands to turn on channel 1 and turn off the other channels.

The *fetch_data* method fetches a sequence of samples with a specified number of samples and sample_rate. The method returns a tuple of a numpy float array of voltages and the sample rate.

The *close* method is called to close the driver. As a minimum, this method should close the VXI-11 connection.

For a complete working example, see the module *pydosa.plugins.sds1000xe* in the Pydosa source distribution.

## Plugins

Pydosa has a configuration file called ".pydosa.cfg" which resides in the user's home directory. The [DEVICE] section of this file defines a variable 'plugins' which is set to a comma-separated list of the installed instrument drivers. By default, it contains:
```
[DEVICE]
plugins = pydosa.plugins.siglent_sds1000xe 
```
New instrument drivers can be implemented as a module in a python package and installed in the user's Python environment. The module can then be added to the plugins variable in the configuration file.

This is a very simple plugin mechanism but sufficient for the moment.

## Instrument Parameters

The driver sets a few properties to make information on the driver and instrument available to Pydosa. These are defined as abstract properties of the abstract base class ScopeDriver and simply need to be assigned values in the driver.

The first group specifies the instruments supported by the driver. It is used by Pydosa to find a driver that matches an instrument. Consequently, the values must match the details returned by the SCPI "*IDN?" command.

The following example is from the Siglent SDS1000X-E driver:

    make = 'Siglent'
    models = ['SDS1104X-E', 'SDS1204X-E']
    min_firmware = '7.3.6.1.37R9'

The firmware version is checked using lexicographical ordering of each of the dot-separated version fields, working from left to right. The 'make' must be a unique prefix string of the manufacturer returned by "*IDN?".

The second group specifies the values used to populate the "Samples" and "Sa/s" menus. This allows the driver to customise these menus to suit the oscilloscope. The following example is from the driver for the Siglent SDS1000X-E:

    sample_rates = ['1G', '500M', '250M', '100M', '50M', '20M']
    sample_sizes = ['1Mi', '2Mi', '4Mi', '8Mi', '12Mi', '14M']

The sample size is the number of samples downloaded from the oscilloscope. The oscilloscope typically only provides a few fixed memory sizes for acquisition. Consequently, more samples may be captured than are downloaded to Pydosa. The overhead is small as the acquisition time is typically much less than the download time.

By default, the first menu item in the list is selected when the driver is loaded. If required, the following optional parameters can be set to specify the default item:

    initial_sample_size = '1Mi'
    initial_sample_rate = '1G'

