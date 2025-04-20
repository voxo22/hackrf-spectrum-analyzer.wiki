### Gain (LNA/VGA)

The gain slider automatically combines the LNA and VGA sliders. The LNA and VGA sliders directly control the parameters of the hackRF input circuits. The optimal setting is LNA 40 dB and VGA < 18 dB. If the signals at the input should have a higher level, reduce the overall gain. If the signal is still weak with this setting, turn on the RF amp, or use an external preamplifier.
Warning: the overall signal strength at the hackRF input must not exceed +10 dBm, in case of activated RF amp max -5 dBm!

### RF amp

This checkbox controls the internal hackRF's RF amp. Use in case of analysis of very weak signals (RF amp should add extra approx. 14 dB of gain).
Warning: the total signal strength at the hackRF input must not exceed +10 dBm, in case of activated RF amp max -5 dBm!

### BiasT

This checkbox turns on antenna power. 3.3V DC will appear on the antenna connector.

### No DC

Use this checkbox to get rid of spur artifacts in spectrum chart and waterfall. They are usually displayed as amplitudes (infinite vertical lines on waterfall) that do not change over time and do not actually exist in the signal. They do not disappear even after disconnecting the signal or antenna. Usually their position changes with different frequency range settings. They can be various remnants of harmonic signals of the hackRF's internal clock.

Spur artifact filtering takes a fraction of a second to load a representative evaluation sample. If artifacts appear even with the checkbox checked, uncheck it and check it again. This is usually necessary after switching frequency ranges.

### Spectrum type

These checkboxes enable and disable individual types of curves on the spectrum chart. Enabling some curves also activates other possible settings on the Parameters tab that are related to them.

Note: Disabling the PEAK curve will stop displaying the information panel in the lower right corner of the waterfall and it will not be possible to enable DATA recording (the DATA button will disappear).

### Markers
### Resolution bandwidth (RBW)
### Frequency shift
### Amplitude offset
### Power calibration