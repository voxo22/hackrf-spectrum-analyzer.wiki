The Signal Analyzer window is opened from the I/Q analyzer window. It uses the currently selected I/Q channel and runs a signal-specific decoder or measurement view.

The analyzer itself does not use context help inside the application. The individual decoder windows and tables contain many technical parameters, so this Wiki section explains the most important fields and abbreviations.

## Available modes

* [Generic QAM signal analyzer](Signal-analyzer-Generic-QAM) - generic I/Q quality, clipping, DC offset and stability.
* [FM RDS analyzer](Signal-analyzer-FM-RDS) - FM pilot and RDS group decoding.
* [DAB analyzer](Signal-analyzer-DAB) - DAB Mode I OFDM detection and DQPSK constellation.
* [DVB-T analyzer](Signal-analyzer-DVB-T) - DVB-T OFDM synchronization, TPS and constellation.
* [DVB-T2 analyzer](Signal-analyzer-DVB-T2) - DVB-T2 P1/L1 signalling and PLP parameters.
* [ISM 868 analyzer](Signal-analyzer-ISM-868) - wide-band SRD discovery and Wireless M-Bus, LoRa and sensor decoding.
* [TETRA downlink analyzer](Signal-analyzer-TETRA) - TETRA cell information, SDS/PID messages, call-control events and PID 209 passenger-information boards.
* [GSM 2G downlink analyzer](Signal-analyzer-GSM) - GSM FCCH/SCH/BCCH acquisition, cell information and paging observations.
* [UMTS 3G downlink analyzer](Signal-analyzer-UMTS) - UMTS CPICH/BCH/SIB/PCH acquisition and code-domain load estimate.
* [LTE 4G downlink analyzer](Signal-analyzer-LTE) - LTE cell search, MIB/SIB decoding and air-load estimate.
* [5G NR downlink analyzer](Signal-analyzer-5G-NR) - NR SSB/PBCH/SIB1 acquisition and air-load estimate.
* [GNSS L1 analyzer](Signal-analyzer-GNSS-L1) - independent GPS L1 C/A/LNAV, Galileo E1/I/NAV and BeiDou B1C/B-CNAV1 acquisition, tracking, ephemeris and position decoders on the shared 1575.42 MHz band.
* [Bluetooth analyzer](Signal-analyzer-Bluetooth) - CRC-valid Bluetooth LE advertising packets and session device inventory from the current I/Q passband.
* [Wi-Fi analyzer](Signal-analyzer-Wi-Fi) - 802.11 DSSS/OFDM acquisition, AP/client details and channel observations.

## Common status line

Most modes show the tuned center frequency, I/Q sample rate, RMS level and peak sample value.

* **RMS dBFS** - average signal level relative to digital full scale.
* **Peak** - highest absolute I/Q sample value in the current processing window.
* **dBFS** - decibels relative to full-scale digital I/Q samples; this is not calibrated RF power.
* **CFO** - carrier frequency offset; estimated frequency error between the tuned center and the received signal.
* **CRC OK** - the decoded transport or signalling block passed its cyclic redundancy check.
* **`wait...` or `--`** - the field is not decoded yet, not present, or not applicable.

## Quality colors

* **Green** normally means good lock or valid decoding.
* **Yellow** means marginal or weak lock.
* **Red** means the selected signal, bandwidth, gain or tuning probably needs adjustment.

The exact quality percentage is mode-specific. It usually combines synchronization confidence, pilot/reference quality, error checks and signal level.

## Important note

Many values are live estimates from the currently visible I/Q stream. They are useful for field diagnosis and signal identification, but they are not a replacement for calibrated protocol test equipment.
