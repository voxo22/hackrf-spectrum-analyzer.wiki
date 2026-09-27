The Signal Quality Tester is opened from the I/Q analyzer. It uses the currently selected I/Q channel and runs a signal-specific decoder or measurement view.

The tester itself does not use context help inside the application. The individual decoder windows and tables contain many technical parameters, so this Wiki section explains the most important fields and abbreviations.

## Available modes

* [RAW signal test](Signal-tester-RAW) - generic I/Q quality, clipping, DC offset and stability.
* [DAB signal test](Signal-tester-DAB) - DAB Mode I OFDM detection and DQPSK constellation.
* [DVB-T signal test](Signal-tester-DVB-T) - DVB-T OFDM synchronization, TPS and constellation.
* [DVB-T2 signal test](Signal-tester-DVB-T2) - DVB-T2 P1/L1 signalling and PLP parameters.
* [FM RDS signal test](Signal-tester-FM-RDS) - FM pilot and RDS group decoding.
* [GSM signal test](Signal-tester-GSM) - GSM FCCH/SCH/BCCH acquisition, cell information and paging observations.
* [LTE signal test](Signal-tester-LTE) - LTE cell search, MIB/SIB decoding and air-load estimate.
* [5G NR signal test](Signal-tester-5G-NR) - NR SSB/PBCH/SIB1 acquisition and air-load estimate.
* [UMTS signal test](Signal-tester-UMTS) - UMTS CPICH/BCH/SIB/PCH acquisition and code-domain load estimate.

## Common status line

Most modes show the tuned center frequency, I/Q sample rate, RMS level and peak sample value.

* RMS dBFS - average signal level relative to digital full scale.
* Peak - highest absolute I/Q sample value in the current processing window.
* dBFS - decibels relative to full-scale digital I/Q samples; this is not calibrated RF power.
* CFO - carrier frequency offset; estimated frequency error between the tuned center and the received signal.
* CRC OK - the decoded transport or signalling block passed its cyclic redundancy check.
* `wait...` or `--` - the field is not decoded yet, not present, or not applicable.

## Quality colors

Green normally means good lock or valid decoding. Yellow means marginal or weak lock. Red means the selected signal, bandwidth, gain or tuning probably needs adjustment.

The exact quality percentage is mode-specific. It usually combines synchronization confidence, pilot/reference quality, error checks and signal level.

## Important note

Many values are live estimates from the currently visible I/Q stream. They are useful for field diagnosis and signal identification, but they are not a replacement for calibrated protocol test equipment.
