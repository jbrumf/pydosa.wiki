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
    # Constants specifying information about the driver go here.
    # See the section on "Instrument Parameters" below.
    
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

The Driver in implemented as a sub-class of the abstract base class ScopeDriver and must be called 'Driver'.

The driver starts by setting the value of some properties to give Pydosa information about the driver (see the section Instrument Parameters below for details). These properties are defined in the abstract base class.

The *open* method is passed a VXI-11 connection to the instrument, which is saved in the instance variable 'self.scope'.

The *prepare* method is called once to initialise the instrument to a suitable state. For example, it may send SCPI commands to turn on channel 1 and turn off the other channels.

The *fetch_data* method fetches a sequence of samples with a specified number of samples and sample rate. The method returns a tuple consisting of a numpy float array of voltages and the sample rate.

The *close* method is called to close the driver. As a minimum, this method should close the VXI-11 connection.

For a complete working example, see the module *pydosa.plugins.siglent_sds1000xe* in the Pydosa source distribution.

## Instrument Parameters

The driver sets a few properties to share information with Pydosa. These are defined as abstract properties of the abstract base class ScopeDriver and simply need to be assigned values in the driver.

The first group specifies the instruments supported by the driver. It is used by Pydosa to find a driver that matches an instrument. Consequently, the values must match the details returned by the SCPI "*IDN?" command.

The following example is from the Siglent SDS1000X-E driver:

    make = 'Siglent'
    models = ['SDS1104X-E', 'SDS1204X-E', 'SDS1104X-U']
    min_firmware = '7.3.6.1.37R9'

The firmware version is checked using lexicographical ordering of each of the dot-separated version fields, working from left to right. The 'make' must be a unique prefix string of the manufacturer returned by "*IDN?".

The second group specifies the values used to populate the "Samples" and "Sa/s" menus. This allows the driver to customise these menus to suit the oscilloscope. The following example is from the driver for the Siglent SDS1000X-E:

    sample_rates = ['1G', '500M', '250M', '100M', '50M', '20M']
    sample_sizes = ['1Mi', '2Mi', '4Mi', '8Mi', '12Mi', '14M']

The 'sample_sizes' are the options presented to the user for the number of samples. In this example, powers-of-two are used (with 'Mi' suffix) except for '14M' which is the maximum memory depth. Powers-of-two are commonly used for FFTs because the basic FFT algorithm only works with these. However, the numpy FFT used in Pydosa works well with sizes that have factors 2 and 5, so this is not really a problem.

The number of samples requested must not be larger than the memory depth. You could make your driver adjust the memory depth to the smallest value consistent with the number of samples. However, the overhead in keeping the memory depth at maximum is likely to be small because the acquisition time is typically much less than the download time.

By default, the first menu item in the list is selected when the driver is loaded. If required, the following optional parameters can be set to specify the default items:

    initial_sample_size = '1Mi'
    initial_sample_rate = '1G'

## SCPI and VXI-11

**SCPI** commands may be *set* operations that perform an action on the instrument, such as setting the oscilloscope's time per division:

`TDIV 1E-3`

Alternatively, they can be *queries*, ending with a '?', that return a value:

`TDIV?`

Most queries return an ASCII representation of the quantity. However, some queries may return binary data, such as waveform samples.

**VXI-11** is a protocol that allows SCPI commands to be sent over a network using TCP/IP. 

The VXI-11 *write* method is used to send a SCPI *set* command. For example:

`self.scope.write('TDIV 1E-3')`

The *ask* method is used to send a query that expects an ASCII response:

`tdiv = float(self.scope.ask('TDIV?'))`

As shown here, it may be necessary to convert the ASCII reponse to the correct data type.

The *ask* method expects an ASCII response, so it can't be used for get binary data such as raw byte waveform data. Instead, we need to do a *write* followed by a *read_raw*:

```
self.scope.write('C1:WF? DAT2')
data = self.scope.read_raw()
```

Note that in this case, we are sending a query (with a '?') using a 'write' command.

The above examples are based on the Siglent SDS1000X-E oscilloscope. See your oscilloscope's programming manual to find the relevant SCPI commands for your instrument.

## Plugins

Pydosa has a configuration file called ".pydosa.cfg" which resides in the user's home directory. The [DEVICE] section of this file defines a variable 'plugins' which is set to a comma-separated list of the installed instrument drivers. By default, it contains:
```
[DEVICE]
plugins = pydosa.plugins.siglent_sds1000xe 
```
New instrument drivers can be implemented as modules in a python package and installed in the user's Python environment. The module can then be added to the plugins variable in the configuration file.

This is a very simple plugin mechanism but sufficient for the moment.

## Tips and Hints

- Read your instrument's SCPI programming manual carefully. You should be ready to write the driver when you can answer the following questions:

   - What sequence of SCPI commands is needed to request a specified number of samples at a specified sample rate?

   - What state does the oscilloscope have to be in to perform these operations? The driver's 'prepare' method needs to configure the oscilloscope accordingly.

   - What error conditions could occur and do you need to handle them?
      
   - Does the command that reads the sample data from the scope wait (i.e. block) until the data is ready? If not, how do you poll the scope to find out when the data is ready?

   - How do you set the oscilloscope's sample rate? This is typically done indirectly using the timebase time-per-division in combination with the memory depth.

   - What is the format of the raw data blocks returned by the instrument? This is normally an IEEE 488.2 definite length block (see below).  

   - How are the raw sample values encoded? There are several possibilities such as signed (int8) and unsigned (uint8). How do you convert them into voltages? 

   - Does the scope let you retrieve all the samples in one read operation or do you have to read it in chunks and then put the chunks back together?

- It may help to use a SCPI client program to send commands interactively, so that you can gain experience and try out sequences of commands. A simple SCPI client is included in 'pydosa.tools' package (see below).

- The oscilloscope's programming manual may show some examples of how to read sample data from the instrument.

- The driver must return the sample data as a 'numpy' array. Numpy arrays support very efficient vectorized operations. The raw bytes returned by the VXI-11 ask_raw() command should be converted to a numpy byte array. The data can then easily be scaled to voltages before being returned.

- Oscilloscopes typically share ADCs between channels, so the maximum sample rate and sample memory may be reduced when more than one channel is enabled. Consequently, the 'prepare' method should ensure only one channel is active.

## IEEE Definite-Length Blocks

When sample data is requested in byte format, it is usually returned as an IEEE Definite-Length Block. This has a header which gives the length of the block, followed by the data bytes and a final newline character. For example:
```
  #9000000008\x00\x01\x02\x03\x04\05\x06\x07\n'
```
The character following the '#' gives the number of digits in the length that follows. So, in this example, the length is given by the 9 digits '000000008', meaning that 8 data bytes follow. The '\n' footer is not counted in the length.

Some instruments may add an additional header and footer bytes. For example, the SDS1000X-E returns sample bytes in the following format:
```
  DAT2,#9000000008\x00\x01\x02\x03\x04\05\x06\x07\n\n'
```
The purpose of the header is so that you know how many bytes to read. However, VXI-11 takes care of that for you. If the oscilloscope manual states that the header and footer are always a fixed length, you can simple trim off the header and footer. For the SDS1000X-E example:
```
data = self.scope.read_raw()[16:-2]
```
Otherwise, you will need to decode the header so you know how much to trim off. For example:
```
raw = self.scope.read_raw()
hsize = int(chr(raw[1]))  # Header size
size = int(raw[2:hsize+2].decode('utf-8')) # Number of data bytes
data = raw[hsize+2:hsize+size+2]
```

## SCPI Client

The pydosa.tools package contains a simple SCPI client called 'scpi_main'. This is useful for gaining experience with SCPI commands and for confirming your understanding when things are not clear from the manual.

The SCPI client is run from the command line, including the IP address of the oscilloscope:
```
python -m pydosa.tools.scpi_client -s 192.168.1.5
```
Commands are typed after the 'scpi>' prompt and responses to queries appear on the following line. This is illustrated by the following example:
```
scpi> *IDN?
Siglent Technologies,SDS1204X-E,SDSMM000000000,7.3.6.1.37R9
scpi> CHDR OFF
scpi> TDIV?
1.00E-03
```
The keyboard up and down arrow keys allow you to re-execute a previous command without needing to type it again. The command history is saved between sessions. To exit the SCPI client, type 'EXIT'.

When a query returns raw sample bytes, only the first and last few bytes are displayed, since binary data may be very long.

```
scpi> CHDR OFF
scpi> WFSU NS,1024
scpi C1:WF? DAT2
b'DAT2,#9000001024\x00\x00\x00\x00 ... \x00\n\n'
```
In this example:
- CHDR OFF turns off headers in query responses
- WFSU NS,1024 configures retrieval for 1024 samples
- C1:WF? DAT2 requests data from channel 1

This example is specific to the Siglent oscilloscope but should give you an idea of what you can do with the SCPI client.

## Debugging and Testing a New Driver

- Rather than try to debug a driver by running it in Pydosa, it is much easier to test it stand-alone using a simple debug harness. The pydosa.tools package contains an example called debug_driver.py. Make a copy of it which you can edit.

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

The logging wrapper monitors the VXI-11 connection and prints the SCPI commands and responses. This will help in debugging any problems.

Start with a small value for NSAMPLES so that the SCPI log is short and easy to study. Then try various values up to the scope's memory depth. Repeat for other sample rates.

When the fetch_data method is working and returning voltages successfully, you should next check that the voltages are correct. First short the scope input and fetch some samples and check that they are zeros. Then apply +1V to the scope input on a suitable range, fetch some samples and check they are +1 volts. Repeat for -1 volts. Then try with the scope's vertical gain and position set to various values. The values returned should not depend on the vertical gain and position if the signal remains on the scope screen.
