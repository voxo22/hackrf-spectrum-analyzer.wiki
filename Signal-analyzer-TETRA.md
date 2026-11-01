**TETRA (Terrestrial Trunked Radio)** is a digital trunked-radio system used by public-safety, transport, utility and other professional radio networks. The analyzer processes one selected **25 kHz TETRA downlink channel** from the I/Q Analyzer.

The decoder detects downlink bursts, synchronizes to the cell, decodes CRC-verified public system information, SDS messages and visible call-control signalling. It does not decode voice audio and it does not monitor the mobile-station uplink.

## Starting the analyzer

1. In the I/Q Analyzer, select and center one TETRA downlink carrier.
2. Open the Signal Analyzer and select **TETRA**.
3. Use a complex I/Q sample rate of at least **36 kS/s**. A centered signal and a sufficiently clean recording improve synchronization and CRC decoding; a small frequency error is corrected by the decoder.

The analyzer can be used with a live receiver or an I/Q recording. Only the channel currently selected in the I/Q Analyzer is decoded.

## Acquisition information

The upper block summarizes synchronization and the serving cell:

* **Main** - main-carrier number and its calculated downlink frequency, decoded from `MAC-SYSINFO`.
* **MAIN CELL** - shown only when the selected frequency is the decoded main carrier of the cell. It is not shown while listening to another carrier of the network.
* **State** - current acquisition state, for example searching or burst lock.
* **Input / Processing** - selected input frequency and sample rate, followed by the internal processing sample rate.
* **Bursts** - total number of detected downlink bursts.
* **NDB1 / NDB2** - Normal Downlink Burst types 1 and 2.
* **SYNC** - synchronization bursts.
* **Best correlation** - match quality of the best detected TETRA training sequence.
* **CFO** - Carrier Frequency Offset, the estimated tuning error in hertz.
* **BSCH** - Broadcast Synchronization Channel. It supplies basic network and timing information.
* **SCH/F** - full-slot Signalling Channel used for protected control-channel blocks.
* **CRC OK** - number of blocks that passed the Cyclic Redundancy Check.
* **MCC** - Mobile Country Code.
* **MNC** - Mobile Network Code.
* **Colour code** - cell/network colour code used to distinguish radio cells that may reuse frequencies. It is an identity parameter, not an encryption indicator.
* **FN / MN** - Frame Number and Multiframe Number of the synchronized TETRA air-interface time.
* **MAC resources clear/encrypted** - cumulative count of decoded Medium Access Control resources classified as clear or encrypted. These are resource observations, not call counters.
* **fragments start/end** - observed starts and completions of fragmented MAC messages.
* **D-SDS-DATA** - decoded downlink Short Data Service messages.

## PID / SDS MESSAGES

This tab contains decoded SDS application messages. The rows remain available as session history and the table can be sorted by any column. Sorting or scrolling away from the bottom stops automatic following until the user returns to the latest rows.

* **PID** - Protocol Identifier of the SDS application payload.
* **DL SSI** - downlink destination Short Subscriber Identity.
* **Calling SSI** - source/calling Short Subscriber Identity, when included in the message.
* **UDT** - User Defined Data format carried by the SDS message.
* **Bits** - payload length in bits.
* **Data** - complete decoded payload in hexadecimal form.
* **Position** - coordinates decoded from the recognized 256-bit EADS/Airbus AVL layout carried by PID 194. It remains empty for other PIDs and unknown PID 194 layouts.
* **Text candidate** - printable UTF-8 or ASCII runs found in the binary payload. This is only a convenience heuristic; binary data can produce meaningless text.

**SDS** means Short Data Service, **SSI** means Short Subscriber Identity, **PID** means Protocol Identifier and **AVL** means Automatic Vehicle Location. PID values identify applications, but proprietary payload formats can differ between networks.

Select **LOG** to save every decoded `D-SDS-DATA` event to a UTF-8, tab-separated text file in the application's working directory. The filename begins with `# TETRA SDS` and includes the tuned frequency and start time. The log contains the same decoded addresses, PID, raw data, position and text candidate as the table.

## VOICE CALLS

This tab derives call events from visible downlink **CMCE** (Circuit Mode Control Entity) signalling. It indicates that a call is being established, is active or has ended; it does not decode or play the speech.

* **State** - `SETUP`, `ACTIVE` or `ENDED`.
* **Activity** - observed transmitter state such as `TRANSMITTING`, `OTHER TALKER`, `QUEUED`, `IDLE`, `WAIT` or `INTERRUPTED`.
* **Call ID** - signalling identifier used to join events belonging to the same call.
* **Called SSI / address** - called group, subscriber or other destination address.
* **Calling / talking SSI** - calling party or currently signalled talker when available.
* **Service** - speech or circuit-mode data service indicated by call control.
* **Mode** - simplex or duplex call mode when signalled.
* **Security** - `CLEAR`, `E2E ENCRYPTED` or `UNKNOWN`. **E2E** means end-to-end encryption; the value is taken from the visible call-control signalling.
* **Last event** - latest decoded downlink call-control message.

Call information can be incomplete when acquisition starts during an existing call, signalling is missed, the call moves to another carrier, or the relevant control resource is air-interface encrypted.

## CELL DETAILS

The **CELL DETAILS** window retains parameters learned from complete, CRC-verified clear broadcasts, so a value does not disappear merely because it was absent from the newest burst.

### CELL

This tab shows the serving-cell frequency calculation, carrier number, frequency band, grid offset, duplex-spacing code, operating direction, access parameters and the latest `MAC-SYSINFO` time.

* **Location area / LAC** - Location Area Code. It groups cells for mobility management and location registration; it is not a geographic coordinate.
* **Maximum MS transmit power** - broadcast mobile-station transmit-power limit. **MS** means Mobile Station.
* **Minimum RX access level** - minimum received level used by a mobile station when deciding whether the cell is suitable.
* **Subscriber class** - broadcast access-class bitmap.

### SERVICES

This tab lists broadcast capability and access flags, including registration, migration, voice, circuit-mode data, SNDCP, authentication and supported security classes. **SNDCP** is the Sub-Network Dependent Convergence Protocol used for packet data.

The **Air-interface encryption** row is a capability flag. It does not mean that every resource or every call on the cell is encrypted.

### NEIGHBOUR CELLS

This tab merges neighbouring cells learned from `D-NWRK-BROADCAST`. It can contain carrier/frequency, MCC, MNC, location area, reselection, synchronization and service parameters.

Not every broadcast includes every optional neighbour field. Empty values therefore normally mean that the serving cell has not advertised that parameter on the monitored channel, not that decoding has failed. Learned cells are retained and merged by Cell ID.

## PID 209 BOARDS

The **PID 209 BOARDS** window groups recognized PID 209 passenger-information updates by destination SSI. PID 209 is treated as a proprietary observed format rather than a universal TETRA standard payload.

The table keeps the latest state for each board and shows reception/change times, raw identifiers, time values, changes and the original PID 209 bytes. **Updates** counts all accepted messages, while **content changes** counts changes of the interpreted board contents. Click a heading to sort; the chosen column order, widths and sorting are retained by the application.

### Optional mapping file

Raw PID 209 identifiers do not contain human-readable stop, direction or line names. These labels can be supplied in the optional UTF-8 file:

`tetra-pid209-mappings.txt`

Place the file in the application's working directory, normally the directory from which the program or JAR is started. Blank lines and lines beginning with `#` are ignored. Fields are separated by semicolons.

```text
# Board destination SSI; stop; direction
BOARD;3015432;Americké námestie;Rača

# PID 209 Field A in hexadecimal; displayed line
LINE;001E;3

# PID 209 Field B in hexadecimal; displayed destination
DESTINATION;07DA;Rača
```

The supported records are:

* `BOARD;DL SSI;stop name;direction` - maps the decimal destination SSI to the physical board and its direction. The SSI may alternatively use hexadecimal notation with a `0x` prefix. The direction may be empty.
* `LINE;Field A;line name` - maps hexadecimal PID 209 Field A. The `0x` prefix is optional.
* `DESTINATION;Field B;destination name` - maps hexadecimal PID 209 Field B. The `0x` prefix is optional.

If an identifier occurs more than once, the last definition wins. Unknown identifiers remain visible in raw numeric/hexadecimal form, so the decoder works without a mapping file. Use only mappings confirmed by synchronized observations because Field A and Field B are names assigned to the observed proprietary fields, not standardized TETRA route identifiers.

After editing the file, click **RELOAD MAPPINGS** in the PID 209 window. The decoder also checks for a changed file when rebuilding the table. A syntax error is shown in the window summary and the last successfully loaded mapping remains active.

## Limitations

* Only one selected downlink carrier is decoded at a time; uplink transmissions are not monitored.
* Voice-call rows are signalling observations, not voice decoding or lawful-interception functionality.
* Encrypted MAC resources cannot expose the protected message contents.
* Neighbour and service fields depend on what the monitored cell actually broadcasts.
* PID 194 and PID 209 application layouts are proprietary observations and may differ in another network.

