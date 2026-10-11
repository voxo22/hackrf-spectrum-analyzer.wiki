DAB (Digital Audio Broadcasting) mode looks for a DAB Mode I OFDM signal and displays differential DQPSK constellation information.

<img src="https://github.com/voxo22/hackrf-spectrum-analyzer/blob/master/docs/images/DAB_analyzer.jpg">

## Main values

* **FIC** - Fast Information Channel. Part of the DAB multiplex that carries control and configuration information required for the correct reception and decoding of the broadcast signal. The FIC is transmitted as part of every DAB transmission frame. A receiver can decode it to obtain multiplex information without first decoding the audio of a specific radio station.
* **OFDM** - Orthogonal Frequency Division Multiplexing. DAB uses many narrow carriers in parallel.
* **DQPSK** - Differential Quadrature Phase Shift Keying, the modulation used by DAB carriers.
* **Contrast** - level difference used to detect the DAB null symbol and useful OFDM symbol energy.
* **Offset** - estimated frequency offset of the detected DAB ensemble.
* **Null** - strength of the null-symbol detection.
* **CP** - cyclic prefix timing correlation.
* **CFO** - carrier frequency offset in Hz.

## Constellation

The DAB constellation panel shows differential carrier points. A clean DAB signal should form stable clusters. Spread or rotating points usually indicate low SNR, wrong tuning, insufficient bandwidth or overload.

## Practical notes

DAB Mode I uses about 1.536 MHz of useful carrier bandwidth. Select a channel bandwidth wide enough to include the whole ensemble, and avoid clipping in the I/Q analyzer.
