# FFT Spectral Analysis

Having some understanding of the basics of sampled data and spectral analysis will help you to get the best out of Pydosa.

Most of the sections below end with a short paragraph in bold type, summarising the key things to remember.

## Basics

A signal may be viewed in the Time Domain as a plot of signal amplitude against time. It can also be viewed in the Frequency Domain as a plot of amplitude or power against frequency. An oscilloscope does the former and a spectrum analyser does the latter.

An ideal continuous sine wave has all the energy concentrated in a single frequency, so its spectrum is a single extremely narrow peak at that frequency. An arbitrary signal can be considered as the sum of a number of sine waves of different frequencies, each corresponding to a single frequency in the spectrum.

A periodic signal, such as a square wave, is composed of a fundamental frequency and harmonics which are integer multiples of the fundamental. Consequently, the spectrum is a set of discrete spectral lines at those frequencies.

In practice, the situation is more complicated because we are dealing with sampled data captured over a finite period of time. This leads to effects such as aliasing and spectral leakage. It also limits the spectral resolution. These topics are discussed below.

## Aliasing

If a sine wave is sampled at a rate greater than twice the signal frequency, then it is possible to unambiguously recover the original sine wave by interpolating between the sample points. In the following diagram, the blue analogue signal is sampled at 3.33 times the signal frequency, resulting in the red sample points, which can then be interpolated to recover the blue signal:

![aliasing1](assets/aliasing1.png)

More generally, if a signal (not necessarily a sine wave) is band-limited to less than half the sampling rate, then the original signal can be recovered without ambiguity. This is known as the "Shannon Sampling Theorem".

This is how a digital oscilloscope works. It samples the analogue waveform and stores the samples in memory. The samples are then read from the memory and interpolated to recover a smooth waveform for display on the screen.

However, if the sampling frequency is reduced to less than twice the sine-wave frequency, an ambiguity arises. There is no longer a unique sine wave that passes through all the sample points. In the following diagram, the set of red sample points could correspond to either the blue sine wave or the green one:

![aliasing2](assets/aliasing2.png)

This frequency ambiguity is known as "Aliasing". It occurs when the signal contains components at greater than half the sampling frequency. This known as the "Nyquist" frequency.

Another way to visualise aliasing is in terms of the spectrum. The spectrum of a sampled signal is periodic at the sampling frequency $f_s$:

![Periodic_spectrum](assets/Periodic_spectrum.png)

The region of the spectrum we are interested in is shown in dark blue, but has the repetitions shown in pale blue. If the sampling frequency is smaller than twice the maximum signal frequency, the blue regions overlap. It then appears as if components of the signal above the Nyquist frequency are folded back to frequencies below the Nyquist frequency, as shown here in yellow:

![Overlap](assets/Overlap.png)

So, for example, a sampling rate of 100 MHz has a Nyquist frequency of 50 MHz. A sine wave of 60 MHz (50+10) would then appear to be at 40 MHz (50-10). Because the spectrum is periodic, all the following frequencies will appear to be at 40 MHz: 40, 60, 140, 160, 240, ...

**We must ensure that the sampling rate is at least twice the highest frequency present in the signal. Otherwise, we may see features in the spectrum that are really at a higher frequency than shown.**

## Discrete Fourier Transform

The Fourier transform is a mathematical operation that relates the time and frequency domain representations of a continuous signal.

The Discrete Fourier Transform (DFT) is a discrete version that works with sampled data.  It takes a sequence of time domain samples and transforms it into a sequence of frequency domain samples of the same length. The Fast Fourier Transform (FFT) is an algorithm for efficiently calculating the DFT that was developed by Cooley and Tukey in 1965.

Recall that the spectrum of a sampled signal is periodic with a period equal to the sampling frequency $f_s$. If the original signal has $N$ samples, then the DFT gives $N$ samples in the frequency domain with a spacing of $f_s/N$. The measurement duration is $N/f_s$. So, the spacing of the frequency samples is the reciprocal of measurement interval.

The spacing of the frequency samples limits the spectral resolution. We cannot resolve spectral features closer together than this.

**If we want to improve the spectral resolution, we must increase the measurement period. This can be done either by increasing the number of samples or by reducing the sampling rate (or both).**

## Spectral Leakage

Let us start by considering the spectrum of a sine wave, without worrying about sampled data and the discrete frequencies of the DFT.

An ideal sine wave goes on forever and has a spectrum which is a single peak at the frequency of the sine wave. However, in practice, we have to measure the signal for a finite period. This is equivalent to multiplying the signal by a rectangular observation window, resulting in a short burst of cycles that starts and stops suddenly.

This signal has a different spectrum to the original sine wave. The resulting spectrum is the spectrum of the window function shifted to the frequency of the sine wave as shown here. Because the rectangular window has sharp transitions, its spectrum contains energy over a wide frequency range. 

![Sinc](assets/Sinc.png)

This effect is known as *Spectral Leakage*. The messy side-lobes make it difficult to see other features in the spectrum. The spectrum is normally displayed using a log (dB) vertical axis, so even small sidelobes are a problem.

The solution is to use a window that tapers off gradually towards the ends, such as the *Hanning* window shown below in orange. The sine wave now builds up and decays very slowly.

![Hanning_sin](assets/Hanning_sin.png)
The resulting spectrum is now much cleaner with smaller side-lobes as shown below. The trade-off is that the peak is now wider, resulting in poorer spectral resolution.

![Hanning spectrum](assets/Hanning%20spectrum.png)

When we consider the DFT, we obtain values of the spectrum at discrete frequencies in the frequency domain. In the special case that the signal is periodic in the width of the rectangular measurement window, all the side-lobe terms vanish because the DFT samples the spectrum at the zero-crossings of the side-lobes. Most real-world signals are not periodic in the measurement period, so we normally need to apply a window such as the Hanning window. There are few cases, such as pulse waveforms or some noise measurements, where a rectangular window may be sufficient.

**The spectrum of a short measurement of a signal is not the same as that of the original signal. This results in a broadened spectral peak and unwanted side-lobes. The side-lobes can be reduced using a window function at the expenses of a wider main peak. A window function is normally needed, except in a few special cases.**

## Choice of Window

The choice of window is a trade-off between factors such as spectral resolution, side-lobe suppression and amplitude measurement accuracy.

The window functions provided by Pydosa are Rectangle (i.e. no window), Hanning, Blackman and Flat-top. The windows are shown here:

![Windows](assets/Windows.png)

The following plot shows the DFT of each of these windows:

![Window_FFT](assets/Window_FFT.png)

Spectrum analysers uses a logarithmic (decibel) vertical scale to display a wide dynamic range. This makes the spectral leakage effects more apparent as shown here:

![Window_spectra](assets/Window_spectra.png)

The trade-off between spectral resolution and side-lobe suppression can clearly be seen. The Rectangle window has the narrowest Resolution Bandwidth (RBW) but by far the worst side-lobes. The Flat-top window has small side-lobes but a worse RBW; however it has the best amplitude accuracy for sine-wave measurements. The Hanning window is a good compromise for general use. Note that Hanning is also known as Hann and should not be confused with the Hamming window.

**The choice of window is a trade-off between frequency, resolution and measurement accuracy. The Hanning window is a good general-purpose window, but we may occasionally prefer a different window for a special purpose.**

## Noise

All analogue electrical signals have some form of noise. The types of noise include thermal (Johnson) noise, shot (Poisson) noise and 1/f (pink) noise. When measuring a signal, we are often interested in the Signal-to-Noise Ratio (SNR) as it determines our ability to extract the signal from the noise or to recover digital information without error.

### Processing Gain

Noise is added to every sample in the time domain. However, in the frequency domain the noise is spread out across the spectrum. In the case of thermal noise, the noise has an approximately uniform spectrum. The DFT distributes this noise between the N frequency bins. The bin containing the sine wave energy only contains 1/N of the noise energy if there are N bins. If we double the number of bins it doubles the SNR (i.e. increases it by 3dB). This improvement is known as "Processing Gain".

If the noise spectrum is not uniform, the gain might not be as good as this, but we should still obtain some improvement. Also, spectral leakage and window functions can reduce the processing gain by spreading the sine wave energy over multiple bins.

**Increasing the number of samples reduces the noise level. This *Processing Gain* is important for FFT spectrum analysers because it allows us to see very weak signals that might otherwise be buried in the noise.**

### Quantisation Noise

Digital oscilloscopes use an Analogue-to-Digital Converter (ADC) to convert the analogue signal into a sequence of numbers. For an N-bit ADC, the number of levels is $2^N$.

![Quantisation](assets/Quantisation.png)

 The difference between the original signal value and the quantised value is known as Quantisation Error. Quantisation Error can be thought of as a kind of noise that is added to the signal.
 
However, unlike the forms of noise mentioned above, quantisation noise is correlated with the signal. It may appear as periodic structures or spikes in the spectrum, which can be confusing. Because the noise is correlated with the signal, processing gain does not work well for quantisation noise. However, when random (e.g. thermal) noise is present as well as quantisation noise, the random noise tends to dither the quantisation noise and decorrelate it from the signal.

Low-cost digital oscilloscopes typically use an 8-bit ADC, resulting in $2^8 = 256$ distinct quantisation levels. If we measure a signal of 1 volt peak-to-peak that fills most of this range, the quantisation steps will be about 4mV.
 
The theoretical signal-to-quantisation-noise ratio for a sine wave is approximately $6b$ (dB), where $b$ is the number of bits. So, for an 8-bit ADC, we would ideally get about 48dB SNR.

**Quantisation noise may add periodic structures and spikes to the spectrum, which may be misleading. It can be minimised by ensuring that the input signal utilises most of the input range of the ADC. In practice, this means that the signal should occupy most of the height of oscilloscope screen, although it must not clip.**

### Averaging

The noise variance can be reduced by averaging the power spectrum over a number of consecutive acquisitions. This is a form of incoherent averaging which is also known as RMS averaging.

It doesn't reduce the mean noise power, but by reducing the variance it can make small signals more visible when their level is close to the noise floor.

This form of averaging does not reduce quantisation noise because it is correlated with the signal. However, random noise present in the signal may help to decorrelate the quantization noise so that it can be averaged.

## Resolution Bandwidth

Traditional analogue spectrum analysers use the term *Resolution Bandwidth* for the bandwidth of the bandpass filter that is swept across the frequency range. It determines the ability of the instrument to resolve signals whose frequencies are very close together.

In the context of DFT spectrum analysers, the term Resolution Bandwidth (RBW) is usually taken to mean the spacing of the FFT frequency bins. As explained earlier, this is the reciprocal of the measurement period. The actual RBW obtained may be larger than this because of the window function applied.

The RBW of Pydosa cannot be set directly but can be adjusted by changing the number of samples and sample rate as described above. Using the Siglent SDS1000X-E, the RBW is 953.7 Hz for the default of 1Mi samples at 1GSa/s. This is sufficient for frequency spans down to about 1MHz, since at this span the RBW corresponds to about one pixel. The lowest RBW achievable is 1.4Hz when using 14M samples with a sampling rate of 20MSa/s.

The spacing of the frequency samples is the reciprocal of the measurement interval. This is equal to the sampling frequency divided by the number of samples:

${RBW} = \frac{1}{T} = \frac{f_s}{N}$

**The Resolution Bandwidth (RBW) is controlled indirectly by the increasing the number of samples and/or reducing the sampling rate. It is better to increase the number of samples since this does not introduce aliasing. Increasing the number of samples has the added benefit of improving the Signal-to-Noise Ratio (SNR).**

## Span

When using a spectrum analyser, we may start by looking at a wide frequency range to see the overall spectrum and then zoom-in on a smaller range to see features of interest. The width of the frequency range is called the *Span* and is measured in Hertz. 

The maximum span is equal to the Nyquist frequency, which is half the sampling rate. The number of frequency bins on the screen is:

    SPAN_BINS = SPAN / RBW = N * SPAN / f_s
    
If the span is large, there may be many more frequency bins than screen pixels across the spectrum display. Pydosa currently rebins the FFT bins by taking the largest value from those to be combined. This results in a higher noise level than would be obtained by averaging, but averaging would attenuate peaks. This is a temporary solution.

**The span is adjusted to zoom-in on a frequency range of interest. It may be necessary to reduce the RBW to allow spectral features to be resolved at that level of detail.**

## Conclusions

See the paragraphs of key points in bold type.
