# DAB Signal Analyzer

DAB mode looks for a DAB Mode I OFDM signal and displays differential DQPSK constellation information.

## Main values

* OFDM - Orthogonal Frequency Division Multiplexing. DAB uses many narrow carriers in parallel.
* DQPSK - Differential Quadrature Phase Shift Keying, the modulation used by DAB carriers.
* Contrast - level difference used to detect the DAB null symbol and useful OFDM symbol energy.
* Offset - estimated frequency offset of the detected DAB ensemble.
* Null - strength of the null-symbol detection.
* CP - cyclic prefix timing correlation.
* CFO - carrier frequency offset in Hz.

## Constellation

The DAB constellation panel shows differential carrier points. A clean DAB signal should form stable clusters. Spread or rotating points usually indicate low SNR, wrong tuning, insufficient bandwidth or overload.

## Practical notes

DAB Mode I uses about 1.536 MHz of useful carrier bandwidth. Select a channel bandwidth wide enough to include the whole ensemble, and avoid clipping in the I/Q analyzer.
