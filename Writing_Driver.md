# Writing a Pydosa Oscilloscope Driver

## Overview

A custom driver module is needed for each type of oscilloscope. The driver module is written in Python and its purpose is to acquire waveform samples from the instrument. The instrument must have a LAN interface and support the VXI-11 standard. Many modern digital oscilloscopes support this standard.

A 'plugin' architecture is used which allows new drivers to be loaded without modifying the source code of Pydosa.

The driver sends SCPI commands to the oscilloscope to acquire the samples and download them to the computer. SCPI (Standard Commands for Programmable Instruments) is a standardized command syntax for communicating with instruments. However, it does not define the commands to perform specific tasks as these tend to be instrument specific. This is why a custom driver is needed for each type of oscilloscope.

Pydosa runs the driver in a separate thread. This allows the next signal acquisition to be performed while the main thread is processing and displaying the previous set of samples. This speeds up the overall capture-analyse-display cycle. Threading also allows the driver to wait for the acquisition to complete without blocking the main program thread and GUI. The threading is handled by Pydosa, so you should not need to worry about it when writing a new driver.

## Structure of a Driver

The overall structure of the driver is as follows:
```
from pydosa.dsa.scope_driver import ScopeDriver

class Driver(ScopeDriver):
    # Instruments supported by this driver
    make = 'Siglent'
    models = ['SDS1104X-E', 'SDS1204X-E', 'SDS1104X-U']
    min_firmware = '7.3.6.1.37R10'
    
    # Items for instrument-specific menus
    sample_rates = ['1G', '500M', '250M', '100M', '50M', '20M']
    sample_sizes = ['1Mi', '2Mi', '4Mi', '8Mi', '12Mi', '14M']
    
    def __init__(self):
        """Initialization"""
        self.scope = None
       
    def open(self, instrument):
        """Open the driver"""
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

The Driver is implemented as a sub-class of the abstract base class ScopeDriver and must be called 'Driver'.

The driver starts by setting some properties that specify which instruments it supports as well as the sample rates and sample sizes it supports. This information allows Pydosa to find the plug-in driver for an instrument and to configure menus with instrument-specific values.

The methods perform the following functions:

- **\_\_init\_\_** initializes the driver object by creating the instance variable 'scope'.

- **open** is passed a VXI-11 connection to the instrument, which is saved in the instance variable 'scope'.

- **prepare** is called once to initialise the instrument to a known state that is suitable for the sample acquisition. For example, the method may send SCPI commands to set the memory depth and enable only channel 1.

- **fetch_data** is called repeatedly to fetch sequences of samples, given a length and sample rate. The method returns a tuple consisting of a numpy float array of voltages and the sample rate.

- **close** is called to close the driver. As a minimum, this method should close the VXI-11 connection.

Most of the functionaity of the driver is in the *fetch_data* method. The following pseudo-code summarizes the main steps performed by this method:

```
- Set the scope's sample rate to requested value
- Trigger a single-shot acquisition
- Wait for the acquisition to finish
- Read the sample bytes from the scope
- Trim off any header and footer from the data
- Convert the bytes object into a numpy byte array
- Ask the scope for voltage scaling factor and offset
- Scale the byte values to voltages
- Return the numpy voltage array and sample rate
```

For a complete working example, see the module *pydosa.plugins.siglent_sds1000xe* in the Pydosa source distribution.

## Instrument Parameters

The driver sets a few properties to share information with Pydosa. These are defined as abstract properties of the abstract base class ScopeDriver and simply need to be assigned values in the driver.

The first group specifies the instruments supported by the driver. It is used by Pydosa to find a driver that supports the instrument. Consequently, the values must match the details returned by the SCPI "*IDN?" command.

The following example is from the Siglent SDS1000X-E driver:

    make = 'Siglent'
    models = ['SDS1104X-E', 'SDS1204X-E', 'SDS1104X-U']
    min_firmware = '7.3.6.1.37R10'

The 'make' must be a unique prefix string of the manufacturer returned by "*IDN?". The firmware version is checked by comparing each of the dot-separated version fields, working from left to right. The comparison is numeric, so leading zeros are ignored. Field containing non-numeric characters, such as 'R', are further split, so '37R10' is treated as '37.R.10'.

The second group specifies the values used to populate the "Samples" and "Sa/s" menus. This allows the driver to customise these menus to suit the oscilloscope. The following example is from the driver for the Siglent SDS1000X-E:

    sample_rates = ['1G', '500M', '250M', '100M', '50M', '20M']
    sample_sizes = ['1Mi', '2Mi', '4Mi', '8Mi', '12Mi', '14M']

The 'sample_sizes' are the options presented to the user for the number of samples. In this example, powers-of-two are used (with 'Mi' suffix) except for '14M' which is the maximum memory depth. Powers-of-two are commonly used for FFTs because the basic FFT algorithm only works with these. However, the numpy FFT used in Pydosa works well with sizes that have other small prime factors.

The number of samples requested must not be larger than the memory depth. The driver could adjust the memory depth to the smallest value consistent with the number of samples. However, the overhead in keeping the memory depth at maximum is likely to be small because the acquisition time is typically much less than the download time. In any case, the acquisition takes place in parallel with the analysis and display of the previous set of samples.

By default, the first menu item in the list is selected when the driver is loaded. If required, the following optional parameters can be set to specify the default items:

    initial_sample_size = '1Mi'
    initial_sample_rate = '1G'

## SCPI and VXI-11

**SCPI** commands may be either *set* operations or *queries*. Set operations perform an action on the instrument, such as setting the oscilloscope's time per division:

`TDIV 1E-3`

*Queries* end with a '?' and return a value:

`TDIV?`

Most queries return an ASCII representation of the quantity. However, some queries may return binary data, such as raw waveform bytes.

**VXI-11** is a protocol for controlling instruments over a network using TCP/IP. It is used to send SCPI commands and receive the responses to queries.

The VXI-11 *write* method is used to send SCPI *set* commands. For example:

`self.scope.write('TDIV 1E-3')`

The *ask* method is used to send a query that expects an ASCII response:

`tdiv = float(self.scope.ask('TDIV?'))`

As shown here, it may be necessary to convert the ASCII reponse to the correct data type.

The *ask* method is just a short-hand for a *write* followed by a *read*. It expects an ASCII response, so it can't be used to get binary data such as raw waveform bytes. Instead, we need to send the query using a *write* and then read the result using a *read_raw*. The *read_raw* returns a Python 'bytes' object. This is illustrated by the following example for the Siglent oscilloscope:

```
self.scope.write('C1:WF? DAT2')  # Send query requesting data
data = self.scope.read_raw()     # Read the raw sample bytes
```

## IEEE Definite-Length Blocks

When sample data is requested in byte format, it is usually returned as an IEEE 488.2 Definite-Length Block. This has a header which gives the length of the block, followed by the data bytes. For example:
```
  #9000000008\x00\x01\x02\x03\x04\05\x06\x07'
```
The character following the '#' gives the number of digits in the length that follows. So, in this example, the length is given by the 9 digits '000000008', meaning that 8 data bytes follow.

Some instruments may add an additional header and footer. For example, the SDS1000X-E returns sample bytes in the following format:
```
  DAT2,#9000000008\x00\x01\x02\x03\x04\05\x06\x07\n\n'
```
The purpose of the header is so that the software knows how many bytes to read. However, VXI-11 takes care of that for you. If the oscilloscope manual states that the header and footer are always a fixed length, you can simply trim off the header and footer. For the SDS1000X-E example:
```
data = self.scope.read_raw()[16:-2]
```
Otherwise, you will need to decode the header so you know how much to trim off. For example:
```
raw = self.scope.read_raw()
hsize = int(chr(raw[1]))  # Header size
size = int(raw[2:hsize+2].decode('utf-8')) # Number of data bytes
data = raw[hsize+2:hsize+size+2]  # Remove header and footer
```

## SCPI Client

The pydosa.tools package contains a simple SCPI client called 'scpi_main'. This is useful for gaining experience with SCPI commands and for checking your understanding when things are not clear from the manual.

The SCPI client is run from the command line as follows, where 192.168.1.5 should be replaced by the IP address of your oscilloscope:
```
python -m pydosa.tools.scpi_client -s 192.168.1.5
```
Commands are typed after the 'scpi>' prompt and responses to queries appear on the following line. This is illustrated by the following example:
```
scpi> *IDN?
Siglent Technologies,SDS1204X-E,SDSMM000000000,7.3.6.1.37R10
scpi> CHDR OFF
scpi> TDIV?
1.00E-03
```
When run from the command line, the keyboard up and down arrow keys allow you to re-execute a previous command without needing to type it again. The command history is saved between sessions. To exit the SCPI client, type 'EXIT'.

When a query returns raw sample bytes, only the first and last few bytes are displayed, separated by an ellipsis, since the data may be very long. For example:

```
#9001048576\x00\x01\x02\x03\x04 ... \x0FE\xFF\n
```

## Tips and Hints

Read your instrument's SCPI programming manual carefully, paying attention to the acquisition of sample data from the instrument. The manual will probably show some examples of how to do this.

Familiarize yourself with using SCPI to control your instrument with the help of the SCPI client program described above.

You should be ready to write the driver once you can answer the following questions:

- What sequence of SCPI commands is needed to request a given number of samples at a given sample rate?

- What state does the oscilloscope have to be in to perform these operations? The driver's 'prepare' method needs to configure the oscilloscope accordingly.

- What error conditions do you need to handle?
      
- How can the driver determine when the instrument has finished an acquistion and has data ready to be retrieved? 

- How do you set the oscilloscope's sample rate? This is typically done indirectly using the timebase time-per-division in combination with the memory depth.

- What is the format of the raw data blocks returned by the instrument? It is typically an IEEE 488.2 definite length block (see above).  

- How are the raw sample values encoded, for example as signed (int8) or unsigned (uint8) bytes. How do you convert them into voltages? 

- Does the scope let you retrieve all the samples in one read operation or do you have to read them in chunks and then put the chunks back together?

The following are a few things additional to be aware of:

- Oscilloscopes typically share ADCs between channels. Consequently, the maximum sample rate and sample memory may be reduced when more than one channel is enabled. The 'prepare' method should ensure that only one channel is active.

- The oscilloscope may only support a few fixed sample rates. The 'sample_rates' property in the driver ensures that Pydosa will only ask for supported values.

- VXI-11 commands can raise a Vxi11Exception, which you could choose to handle. However, instruments may simply ignore invalid commands rather than raising an exception.

- The sample rate is probably determined indirectly from the time-per-division and memory depth. A function could be written to compute the time-per-division for a given sample rate and memory depth. The example Siglent driver simply sets a fixed memory depth of 14M samples and then uses the dictionary SRATE_TO_TDIV to map allowed sample rates on to time-per-division. This relies on the 'prepare' method ensuring that only one channel is active.

- The driver must return the sample data as a 'numpy' array. Numpy arrays support very efficient vectorized operations. The raw bytes returned by the VXI-11 ask_raw() command should be converted to a numpy byte array. The data can then easily be scaled to voltages before being returned.

## Debugging and Testing a New Driver

Rather than trying to debug a driver by running it in Pydosa, it is much easier to test it stand-alone using a simple debug harness. The pydosa.tools package contains an example called debug_driver.py. Make a copy of it which you can edit.

The key parts of this module are:
```
 from <your_driver_module> import Driver
 
 HOST = '192.168.1.5'  # The IP address of your scope
 NSAMPLES = 1024  # Number of waveform samples requested
 SRATE = '1G'  # Sampling rate requested
 ...
 # Connect to the instrument and log the SCPI commands
 instr = vxi11.Instrument(HOST)
 instr = VxiLogger(instr)
 
 # Instantiate the driver and request some samples
 driver = Driver()
 driver.open(instr)
 driver.prepare()
 data, srate = driver.fetch_data(NSAMPLES, SRATE)
 print('data=\n', data)
 driver.close()
```

The logging wrapper monitors the VXI-11 connection and prints the SCPI commands and responses. This helps when debugging any problems.

Start with a small value for NSAMPLES, such as 100. Then try various values up to the scope's memory depth. Repeat for other sample rates.

When the 'fetch_data' method is working and returning voltages successfully, you should check that the voltages are correct. First short the scope input and fetch some samples and check that they are zeros. The vertical gain should be set to about 1 V/div so that noise does not confuse the result.

Then apply +1V to the scope input on a suitable range, fetch some samples and check they are +1 volts. Repeat for -1 volts. Then try with the scope's vertical gain and position set to various values. The values returned should not depend on the vertical gain and position if the signal remains on the scope screen.

When the driver is working successfully in the debug harness, it is time to try it out in Pydosa, by configuring it as a plugin as described below. If you have a signal generator, feed a 10 MHz 0 dBm sine wave into the oscilloscope and check that Pydosa displays a peak of the correct amplitude at the correct frequency.

## Plugins

Pydosa has a configuration file called ".pydosa.cfg" which resides in the user's home directory. The [DEVICE] section of this file defines a variable 'plugins' which is set to a comma-separated list of the installed instrument drivers. By default, it contains:
```
[DEVICE]
plugins = pydosa.plugins.siglent_sds1000xe 
```
New instrument drivers can be implemented as modules in a python package and installed in the user's Python environment. The module can then be added to the plugins variable in the configuration file.

This is a very simple plugin mechanism but sufficient for the moment.
