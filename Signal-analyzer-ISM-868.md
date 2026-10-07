# ISM 868 Signal Analyzer

The `ISM 868` mode is a wide-band activity and protocol-acquisition view for the European
863-870 MHz SRD band. It consumes the same IQ stream as the other Signal Analyzer modes and
does not start a second SDR process.

## Processing pipeline

1. A background Welch/FFT scan estimates the in-band noise floor and separates active emissions.
2. Each emission is measured (frequency, occupied bandwidth, level in dBFS and SNR).
3. Frequency plan and bandwidth produce a **candidate** protocol label.
4. A protocol-specific PHY may promote a candidate only after synchronization and checksum validation.
5. CRC-valid Wireless M-Bus observations are grouped by manufacturer and meter ID. A new meter
   gets its own row; repeated C/T telegrams from the same meter update its count, RF values and
   latest validated payload. Undecoded spectral candidates remain separate from meter rows.

`candidate` is intentional: frequency alone cannot reliably distinguish all devices. For example,
868.3 MHz can carry Wireless M-Bus S traffic as well as LoRa deployments.

## Current decoder coverage

- Wide-band discovery across the visible part of 863-870 MHz.
- Candidate classification for Wireless M-Bus S, Wireless M-Bus C/T, LoRa EU868 channels,
  the 869.4-869.65 MHz sub-band, and otherwise unknown `rtl_433`-style SRD traffic.
- Native Wireless M-Bus C 100 kbit/s NRZ, T 100 kchip/s 3-of-6 and S 32.768 kchip/s
  Manchester acquisition.
- Wireless M-Bus S/C/T format A and C format B: sync/coding, all data-link block CRCs,
  CRC removal, manufacturer, meter ID, version, device type, C/CI fields and the clean telegram
  payload expected by the next decoder layer.
- The table keeps the raw CRC-stripped telegram internally but does not display the hex blob. Link
  fields have dedicated columns (`ID`, manufacturer, medium, version, C, CI, frame and security).
- Standard TPL/ELL access numbers are tracked per manufacturer + meter ID. `Received` ignores the
  same AC seen again in an overlapping IQ window; `Missed` uses modulo-256 AC gaps and `Tx/min`
  uses those gaps, so reception loss does not artificially lower the estimated transmit rate.
- The application layer is additive: the native PHY/link decoder remains authoritative and
  wmbusmeters-compatible drivers supply only missing meter semantics. The first ported driver is
  Techem `fhkvdataiii` (`TCH`, version `0x69/0x94`, type `0x80`), including current/previous HCA,
  dates and room/radiator temperatures. Its output appears in `Driver` and `Decoded values`.
- Recognized TPL security modes are shown as `clear`, `encrypted (mode N)` or
  `protected/unknown`; proprietary layouts are never guessed to be clear unless a matching driver
  actually parses them.
- Continuous IQ history prevents short meter bursts from falling between UI analysis intervals.
- The receiver accepts narrow 250 ks/s recordings as well as wider captures; supplied real-world
  S and T WAV samples lock with valid CRCs. `WmbusProbe` runs the same decoder outside the GUI.

The table says `RSSI`, but the value is currently **dBFS**, not dBm. Absolute RF power requires a
HackRF gain/frequency calibration curve. LoRa labels remain candidates until a chirp/header/FEC/CRC
decoder is added. W-MBus S/C/T have deterministic noisy-IQ and damaged-CRC regression tests plus
real S/T IQ validation; additional meters remain useful for widening clock/deviation coverage.

## Upstream strategy

- Use [rtl_433](https://github.com/merbanan/rtl_433) as a protocol and regression reference. Port
  small, testable demodulator/decoder units into the existing Java IQ pipeline instead of launching
  a competing SDR process.
- Feed CRC-valid Wireless M-Bus telegram hex to
  [wmbusmeters](https://github.com/wmbusmeters/wmbusmeters) for the large meter-driver, decryption and
  semantic-value layer. The UI model already keeps the raw payload needed by such an adapter.
- A standalone LoRa PHY such as
  [LoraReceiverStandalone](https://github.com/mmmaly/LoraReceiverStandalone) is a useful algorithm
  reference for chirp detection, deinterleaving, Hamming FEC and CRC, but its implementation should
  be adapted to the analyzer's shared IQ stream and Java 8 constraints.

## Useful capture setup

To see the complete band in one IQ window, use a center near 866.5 MHz with at least 8 MS/s.
A narrower recording is also valid; the status row reports the exact intersection currently visible.
