DVB-T (Digital Video Broadcasting - Terrestrial) mode monitors DVB-T OFDM synchronization and equalized constellation quality.

<img src="https://github.com/voxo22/hackrf-spectrum-analyzer/blob/master/docs/images/DVB-T_analyzer.jpg">

## Main values

**TPS** - Transmission Parameter Signalling. DVB-T uses TPS carriers to describe mode, modulation, guard interval and code rate:

* **FFT mode** - detected DVB-T OFDM size, usually 2K or 8K.
* **Guard interval** - cyclic prefix ratio, for example 1/32, 1/16, 1/8 or 1/4.
* **Modulation** - detected constellation, for example QPSK, 16-QAM or 64-QAM.
* **Code rate** - forward error-correction code rate decoded from TPS signalling.
* **MER** - Modulation Error Ratio in dB. Higher is better.
* **CP** - cyclic prefix correlation; indicates OFDM timing lock.
* **Pilots** - pilot coherence; indicates how well continual/scattered pilots match expected positions.
* **CFO** - carrier frequency offset in Hz.

## Constellation

The constellation panel shows equalized DVB-T carrier points. Tight clusters indicate good demodulation. Wide clouds indicate low SNR, multipath, wrong bandwidth, bad tuning or overload.

## Practical notes

Use a channel bandwidth wide enough for the selected DVB-T channel. For 8 MHz DVB-T, the I/Q analyzer should capture the full channel.
