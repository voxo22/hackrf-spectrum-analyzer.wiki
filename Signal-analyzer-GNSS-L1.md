The **GNSS L1 analyzer** receives and decodes three civil navigation signals that share the **1575.420 MHz** carrier:

* **GPS L1 C/A**
* **Galileo E1**
* **BeiDou B1C**

The three receivers are deliberately independent. Select one with the **GPS**, **Galileo**, or **BeiDou** radio button in the analyzer window; GPS is selected by default. Only the selected receiver performs acquisition, tracking, navigation decoding and position calculation, so an unused decoder does not consume processing time or affect the result of another system. The current implementation does not combine measurements from different constellations into a mixed fix.

GLONASS is not part of this analyzer. Its L1 service does not use the common 1575.420 MHz carrier covered by this mode.

<img src="https://github.com/voxo22/hackrf-spectrum-analyzer/blob/master/docs/images/GNSS_analyzer.jpg">

## Supported decoding

### GPS L1 C/A

The GPS receiver searches civilian C/A codes **PRN 1-32**, estimates code phase and Doppler, continuously tracks up to six channels and checks LNAV word parity. Valid subframes 1-3 are assembled into a coherent orbit-and-clock ephemeris. The receiver also decodes satellite health, GPS time and, when LNAV subframe 4 page 18 has been received, the GPS-to-UTC parameters. Four or more timed satellites with usable ephemerides permit a GPS-only 3D position solution.

### Galileo E1

The Galileo receiver scans **SVID 1-36** and uses the E1-B data and E1-C pilot components for acquisition. It tracks the E1-B stream, recovers I/NAV page parts, deinterleaves them, applies soft Viterbi decoding and accepts complete pages only after the broadcast CRC has passed. Consistent I/NAV words 1-4 form the Galileo orbit-and-clock ephemeris; word 5 supplies E1-B health, data-validity, GST and broadcast group-delay information. Four or more usable Galileo observations permit a Galileo-only position solution.

### BeiDou B1C

The BeiDou receiver progressively scans **PRN 1-63**, performs pilot-assisted B1C acquisition and tracks the data component. It decodes B-CNAV1 subframe 1 with BCH error correction and subframes 2 and 3 with the specified GF(64) LDPC codes and CRC-24Q validation. Valid messages provide BDT, satellite health and a complete orbit-and-clock ephemeris. Four or more timed BeiDou satellites with usable ephemerides permit a BeiDou-only position solution.

## Required hardware

GNSS satellite signals at the Earth's surface are extremely weak. **A HackRF alone, or a HackRF with an ordinary passive wide-band antenna, is not sufficient for reliable GNSS reception.** Use an active L1 GNSS antenna with an integrated low-noise amplifier, preferably a patch antenna intended for GPS/Galileo/BeiDou. A patch antenna sold as a HackRF accessory with an SMA connector is a typical suitable choice.

Place the patch antenna horizontally with its active face towards the sky and give it the clearest possible view of the horizon. Buildings, a vehicle roof, foliage, indoor use, interference and multipath can greatly reduce the number of usable satellites.

An active antenna must be powered:

* Enable **BiasT** on the spectrum-analyzer panel before starting the live I/Q capture. The HackRF BiasT supplies approximately **3.3 V DC** to the antenna through the SMA connector. Use it only with an antenna designed for BiasT power and do not combine it with an incompatible external DC feed.
* It is often also necessary to enable **RF amp**, particularly with a small patch antenna or a lossy cable. Adjust LNA/VGA gain if needed, but avoid clipping and strong nearby interference. More gain cannot recover a signal that is already distorted or blocked.

For a **HackRF One**, a stable reference clock is also required for dependable acquisition and tracking. Install an external **TCXO** in the HackRF clock connector, or use the TCXO fitted on a compatible PortaPack board. The standard oscillator can have enough frequency error and drift to move weak GNSS signals outside the expected Doppler search or make long navigation-message tracking unreliable.

## Frequency and minimum bandwidth

All three supported signals are centered on **1575.420 MHz**, but their modulation occupies different bandwidths. The analyzer applies these minimum complex I/Q sample-rate/bandwidth requirements:

| Selected system | Signal | Minimum I/Q bandwidth / sample rate | Practical setting |
| --- | --- | ---: | ---: |
| GPS | L1 C/A | **2.2 MS/s** | 2.5 MS/s or higher |
| Galileo | E1-B/E1-C | **4.2 MS/s** | **5 MS/s** |
| BeiDou | B1C | **3.3 MS/s** | **5 MS/s** |

The complete required band must lie inside the recorded I/Q passband, not merely touch its edge. **5 MS/s centered on 1575.420 MHz is the recommended general-purpose setting** when recordings may later be tested with any of the three decoders. A higher rate increases CPU load and recording size without necessarily improving decoding.

## Automatic tuning and starting the analyzer

1. Start a live I/Q capture and open the [I/Q analyzer](IQ-analyzer).
2. In the signal-analyzer drop-down list select **GNSS L1**.
3. During **LIVE capture**, this selection immediately changes the I/Q center frequency to **1575.420 MHz**, regardless of the frequency previously selected in the main spectrum analyzer. The selected sample rate is intentionally left unchanged so that the user can choose it for the required constellation.
4. Select the desired sample rate/bandwidth. Use at least the minimum in the table above.
5. Enable **BiasT** for the active antenna and, when required, **RF amp** on the spectrum-analyzer panel.
6. Click **ANALYZE**, then choose GPS, Galileo or BeiDou in the analyzer window.

For an I/Q replay the analyzer does not rewrite the frequency stored in the recording metadata. The replay must already contain 1575.420 MHz with sufficient bandwidth.

Acquisition can take several scan cycles, especially for Galileo and BeiDou, whose satellite sets are scanned progressively to keep the UI responsive. Acquisition or prompt lock alone is not a position fix: the receiver must maintain tracking long enough to collect consistent navigation messages and timing from at least four suitable satellites.

## Upper information panel

The upper panel describes the selected receiver and, when available, its calculated solution:

* **Fix** - current position-solver status. Four satellites produce a solution without measurement redundancy; additional satellites provide redundancy.
* **Position** - latitude and longitude in decimal degrees.
* **Altitude** - height above the WGS84 reference ellipsoid, not height above mean sea level.
* **System time** - GPS time/TOW, Galileo GST, or BeiDou BDT, depending on the selected receiver.
* **UTC** - GPS UTC date and time when the required LNAV UTC parameters have also been received.
* **Locked / used** - satellites currently tracked and satellites used by the accepted position solution.
* **Ephemerides / timed** - complete usable ephemerides and observations with usable timing.
* **DOP (P / H / V)** - position, horizontal and vertical dilution of precision. Lower values normally mean better satellite geometry; they are not an error estimate in metres.
* **Range RMS** - pseudorange-fit residual when enough redundant observations are available.
* **Channel** - acquisition/tracking state or the reason the current I/Q channel cannot be analyzed.
* **IQ resets** - processing-queue overflow resets. A rising value means processing could not keep up and tracking had to restart.
* **Center / rate** - actual I/Q center frequency and complex sample rate.

The general **RMS dBFS** and **peak** values describe the complete I/Q channel, not an individual satellite. They are relative to digital full scale and are not calibrated RF power measurements.

### GPS time and UTC

GPS time and UTC are deliberately displayed separately. UTC conversion requires the parameters and leap-second information broadcast in **LNAV subframe 4, page 18**. This page is transmitted less frequently than the main ephemeris, so UTC can take considerably longer to appear than a position fix.

The LNAV message contains a 10-bit GPS week number, which repeats every 1024 weeks. The analyzer uses the computer's approximate date to select the nearest week era. An incorrect computer date, or replaying a very old recording, can therefore select the wrong era.

## Satellite table

The table always contains all identifiers belonging to the selected system: GPS `G01-G32`, Galileo `E01-E36`, or BeiDou `C01-C63`. This keeps the display stable while progressive acquisition and tracking results change.

Rows use the following background colors:

* **Black** - no validated navigation data has yet been received from this satellite.
* **Yellow** - live validated navigation data is being collected, but the ephemeris is not complete.
* **Green** - a complete ephemeris is available and live navigation reception continues.
* **Red** - validated navigation data was received earlier, but the live navigation signal has since been lost. The row and its last decoded values are retained.
* **Blue** - the row selected by the user. Selection is preserved across updates and has visual priority over the navigation-state color.

| Column | Meaning |
| --- | --- |
| **SV** | Satellite identifier for the selected constellation. |
| **Signal state** | Candidate, acquired code/pilot, tracked data, or a retained lost signal. |
| **Doppler** | Estimated carrier-frequency offset in hertz. It includes satellite Doppler and receiver reference-clock error. |
| **Code phase** | Estimated position in the spreading-code cycle, in chips. |
| **C/N0 est.** | Approximate carrier-to-noise-density estimate in dB-Hz; it is not calibrated RF power. |
| **Prompt lock** | Short-window prompt-correlation stability. It is not a probability that the calculated position is correct. |
| **NAV** | LNAV, I/NAV, or B-CNAV1 collection and validation state. |
| **Health** | Health/data-validity information decoded from the selected navigation system. |
| **Ephemeris** | Orbit-and-clock assembly progress or **Complete**. |
| **Used** | **Yes** when the satellite is used in the current accepted position solution. |

Hover over the state, health or ephemeris cells for additional constellation-specific data. Click a row to select it. Click column headings to add or prioritize sort keys; colored headings, arrows and priority numbers show the active sorting. Right-click a sorted heading to remove that key, or an unsorted heading to clear sorting. Column order, widths and sorting are saved in `hackrf-iq-analyzer.ini`.

## Limitations

The calculated position is a single-frequency, code-based solution for the currently selected constellation. It does not use carrier-phase positioning, differential corrections, RTK, RAIM or an atmospheric correction model, and it is not a replacement for a calibrated or safety-certified navigation receiver. Multipath, interference, antenna quality, oscillator error and poor satellite geometry can significantly affect the result.

Galileo acquisition uses a reduced-band representation of the dominant BOC(1,1) components. The current decoder does not apply optional I/NAV FEC2 Reed-Solomon recovery. The analyzer does not provide a three-satellite 2D fix.

`--`, **No signal**, or a waiting message means that a value has not yet been decoded or a suitable solution is not currently available. A plausible acquisition candidate, or even one complete ephemeris, is not by itself proof of a valid position.
