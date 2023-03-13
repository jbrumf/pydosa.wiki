# Pydosa User Guide

PYDOSA -Digital Oscilloscope Spectrum Analyser

## Introduction

Pydosa is a spectrum analyzer application for use with Siglent SDS1000X-E and SDS1000X-U series oscilloscopes. It works by capturing a sequence of time-domain samples from the oscilloscope and computing the power spectrum using a Fast Fourier Transform (FFT).

The oscilloscope driver is written as a plugin, so that support may be added for other VXI-11 compliant instruments. For details, see the accompanying note on [Writing a Pydosa Oscilloscope Driver](https://github.com/jbrumf/pydosa/wiki/Writing_Driver).

Modern digital oscilloscopes typically have an FFT function that allows display of the signal spectrum. On low cost instruments it is often difficult to adjust the settings to obtain the desired spectrum plot. They may also limit the number of samples that can be used for the FFT, resulting in a poor resolution bandwidth.

Pydosa runs on a computer and connects to the oscilloscope via a LAN network. This allows a better user interface for easier control and display on a larger screen. It is possible to increase the number of samples, resulting in an improved resolution bandwidth.

A limitation is that low-cost digital oscilloscopes typically use an 8-bit analog-to-digital converter. The resulting quantization noise may result in spurious peaks in the spectrum. 

## FFT Spectral Analysis

To get the best out of Pydosa, it is important to understand the basics of FFT Spectral Analysis. If you are not already familiar with this topic, it is recommended to start by reading the accompanying short introduction: [FFT Spectral Analysis](https://github.com/jbrumf/pydosa/wiki/Spectral_Analysis).

## Getting Started

### Installation

Start by downloading Pydosa from [https://github.com/jbrumf/pydosa](https://github.com/jbrumf/pydosa)

The Python packages needed by Pydosa can be installed in a Conda environment as follows:

    cd pydosa
    conda env create -f environment.yml
    conda activate pydosa

Alternatively, Pydosa may be installed using setuptools (with python>=3.10):

    cd pydosa
    python setup.py install

At a future date, Pydosa might be made available as a PyPI and/or Conda package.

### Configuring the Oscilloscope

- Connect the oscilloscope to the LAN.

- Enable the oscilloscope's LAN interface and ensure that it is on the same subnet as the computer. It is OK to use DHCP or a fixed IP address.

### Running Pydosa

 `python -m pydosa`

- The spectrum window should appear after a few seconds
- Select "Open instrument..." from the File menu
- Select your oscilloscope from the pop-up menu
- Connect a signal to channel 1 of the oscilloscope
- Adjust the vertical gain on the oscilloscope

Pydosa controls the oscilloscope while it is running. The only controls you should adjust manually are those for the vertical channel to ensure that the waveform is filling several vertical divisions without clipping. If the input is clipped it will result in spurious spectral components. If the input level is too low it will increase the quantization noise.

If the instrument is not detected, check that the computer and oscilloscope are on the same LAN subnet. Problems may be encountered if there is a firewall blocking the connection (see Networking Issues in the [README](https://github.com/jbrumf/pydosa#readme) file.

## User Interface

### Vertical Controls

The following group of controls is mostly concerned with the vertical axis of the display:

![Vertical](assets/Vertical.png)

#### Mode

The **Mode** may be set to Normal, Average, Maximum or Minimum.

- The Normal mode simply displays the spectrum of each signal acquisition in turn.

- The Average mode takes the running mean of the last 20 signal acquisitions. This is useful for reducing random noise whilst leaving repetitive signals unaffected. The average is computed as the mean of the signal power. 

- In a similar way, the Maximum and Minimum modes display the maximum or minimum values over the last 20 acquisitions.

#### Window

The **Window** control selects a window function to reduce the effects of spectral leakage. The available modes are: Rectangle, Hanning, Flat-Top and Blackman. The default is Hanning.

- Hanning is a good general purpose mode. It is recommended for normal use.

- Rectangle: Uniform weighting equivalent to no windowing. This may result in severe spectral leakage but can be useful for broadband noise measurements.

- Flat-Top has good amplitude accuracy for sinusoidal signals but poor spectral resolution.

- Blackman has a wider main lobe but smaller sidelobes than Hanning.

Note that the Hanning window is also known as the Hann window. It should not be confused with the Hamming window,

#### Units

The **Units** control allows the measurement units to be set to dBm, dBV or dBc. These are, respectively, the signal power in decibels relative to 1mW (in 50 ohms), 1 volt RMS or the largest peak in the spectrum (e.g. carrier).

#### dB/div

The **dB/div** control allows the vertical scale to be set to a specific number of dB per vertical division. The options available are 1, 3, 5, 10, 15 and 20. The default is 10dB/div. The 3dB mode is useful because -3dB corresponds to half power.

#### Ref

The **Ref** control allows the reference level to be set. This is the maximum value shown at the top of the spectrum display. It may be adjusted between +30dB and -90dB. Its effect is to shift the spectrum display up and down.

### Sampling Controls

The following group of controls is concerned with sampling the waveform:

![Sampling](assets/Sampling.png)

#### Samples

The samples control allows the number of waveform samples to be set between 1Mi and 14M (1Mi = 1048576, 1M = 1000000). The default is 1Mi. Increasing the number of samples has the effect of reducing the noise floor and reducing the resolution bandwidth (RBW), but has the disadvantage that it slows down the waveform acquisition rate.

#### Sa/s

The **Sa/s** control sets the number of samples per second. The default is 1GSa/s which is the maximum supported by the SDS1000X-E oscilloscope. With a 100 or 200MHz bandwidth oscilloscope, a sampling rate of 1GHz normally avoids problems with aliasing because the oscilloscope bandwidth acts as an anti-aliasing filter.

Reducing the sampling rate will further reduce the resolution bandwidth but has the undesirable side-effect of reducing the Nyquist frequency (half the sampling rate), which is the highest frequency for which aliasing does not occur. The sampling rate should only be reduced if the number of samples is at maximum (14M) and the resolution bandwidth is still not low enough to resolve spectral features of interest.

Before reducing the sampling rate, first look at the spectrum over a wide span to check that there are no signals present that may get aliased into the frequency range of interest. If reducing the sampling rate makes features appear or move in the spectrum, it is likely that they are aliased.  When using this very low sample rate, it may help to set the oscilloscope's bandwidth limit to a lower value (e.g. 20 MHz for the SDS1000X-E).

#### RBW Hz

The **RBW** field displays the Resolution Bandwidth (RBW) in Hz. It is the basic RBW value determined by the measurement duration and does not take into account the effect of the window function.

It cannot be set directly but can be adjusted by changing the number of samples and sample rate as described above. The RBW is 953.7Hz using the default of 14M samples at 1GSa/s. This is sufficient for frequency spans down to about 1MHz, since at this span the RBW corresponds to about one pixel. The lowest RBW achievable is 1.4Hz when using 14M samples with a sampling rate of 20MSa/s.

The recommended procedure is to set the span to the frequency range of interest, then increase the number samples to lower the RBW as needed. If this still is not enough, the sample rate can be reduced, taking into account the aliasing precautions mentioned above. 

#### Pause

The **Pause** button allows the signal acquisition to be paused and then continued.

### Frequency Span Controls

The following group of controls is concerned with setting the frequency range displayed:

![Span](assets/Span.png)

- **Min/Max** mode is used to specify minimum and the maximum frequencies.

- **Centre/Span** mode is used to specify a centre frequency and span (width).

### Menus

The **File** menu provides the following items:

![Menu](assets/Menu.png)

- **Open instrument...**  brings up the instrument selection dialog.

- **Open simulator** starts the simulator.

- **Close connection** closes any instrument or simulator connection that is already open. It is recommended to close the oscilloscope connection or stop Pydosa, before disconnecting the oscilloscope.

- **Preferences...** is a placeholder for future additions. It is not currently used.

## Simulator

### Overview

Pydosa has a built-in signal simulator. It was originally written to allow Pydosa to be tested using signals with precisely known properties. It is also useful for trying out the program when a suitable oscilloscope is not available.

To enter simulation mode, select *Open simulator* from the File menu. Controls for the simulator should appear on the right-hand side of the main window.

The simulator only supports sinusoidal signals, with optional sinusoidal amplitude modulation. A sine wave results in a single spectral peak and so is very useful for testing Pydosa. Amplitude modulation provides closely spaced spectral peaks for testing the spectral resolution.

### Sine Wave Controls

The following group of controls is used to configure the sine wave:

![Sine Wave](assets/Sine%20Wave.png)

These are largely self-explanatory. The amplitude modulation can be turned off by setting the modulation depth to zero.

![General](assets/General.png)


- **DC offset** allows a DC offset be added to the sinusoidal signal.

- **Noise** allows the Gaussian noise to be added to the signal. The value may be given in dBm or Vrms.

- **Quantize** sets the quantization step size in Volts. Quantization can be turned off by setting this to zero.

## Configuration File

When Pydosa is run for the first time, it creates a file  ".pydosa.cfg" in the user's home directory. This is used to save instrument plugin and simulator configurations between sessions. The file can safely be deleted to return to the default installation configuration.
