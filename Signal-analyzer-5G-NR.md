# 5G NR Signal Analyzer

5G NR mode searches for NR synchronization blocks, decodes PBCH/MIB and SIB1 when available, and estimates recent downlink air load.

## Cell table columns

* PCI - NR Physical Cell ID.
* PLMN - Public Land Mobile Network.
* TAC - Tracking Area Code.
* NCI - NR Cell Identity.
* BW - nominal channel bandwidth decoded from SIB1.
* Band - NR operating band, shown as n-band.
* Air load - occupied-PRB estimate in the captured bandwidth.
* SSB - detected Synchronization Signal Block frequency.
* iSSB - decoded SSB index.
* PSS / SSS - synchronization signal quality.
* DM-RS - PBCH demodulation reference-signal quality.
* CFO - carrier frequency offset.
* MIB - Master Information Block status.
* SIB1 - System Information Block 1 status.

## System details

* Physical Cell ID - NR physical-layer cell identity.
* PLMN - public mobile network identifier.
* Tracking Area Code - mobility and paging area.
* NR Cell Identity - 36-bit cell identity from SIB1.
* NR band - operating band advertised by SIB1.
* SSB frequency - measured center of the detected synchronization block.

## Radio details

* PSS / SSS quality - synchronization quality for this PCI.
* PBCH DM-RS quality - reference-signal confirmation of the PCI.
* Frequency offset - estimated residual tuning error.
* SSB index - decoded SSB index for the capture.
* System frame number - radio-frame timing decoded from MIB.
* Common SCS - common subcarrier spacing signalled by MIB.
* kSSB - SSB subcarrier offset.
* DM-RS type-A position - PDSCH DM-RS start position.
* CORESET0 / SearchSpace0 - initial common control-channel configuration.
* Cell access - whether MIB permits ordinary access.
* Carrier resource grid - downlink carrier bandwidth and subcarrier spacing from SIB1.

## SIB1 details

* Initial downlink BWP - common downlink Bandwidth Part.
* Offset to Point A - common resource-block grid offset.
* SI window - time window in which scheduled System Information is transmitted.
* SI schedule - SIB mapping, repetition period and broadcast status.
* Other-SI search space - common search space used for other System Information.
* BCCH modification coefficient - multiplier used for BCCH modification periods.
* Paging cycle - default idle-mode paging cycle.
* Paging frame offset - paging frame configuration.
* Paging occasions per frame - number of paging occasions in a paging frame.
* Paging search space - common search space monitored for paging.

## Decode breadcrumb

* PBCH - Physical Broadcast Channel.
* MIB - Master Information Block.
* CORESET - Control Resource Set.
* CSS - Common Search Space.
* PDCCH - Physical Downlink Control Channel.
* SI-RNTI - System Information Radio Network Temporary Identifier.
* DCI - Downlink Control Information.
* PDSCH - Physical Downlink Shared Channel.
* LDPC - Low-Density Parity-Check channel coding.
* TBS - Transport Block Size.
* AL - aggregation level.
* nCCE - control-channel element index.
* MCS - Modulation and Coding Scheme.
* RV - Redundancy Version.

## Air load

Air load is a radio-resource occupancy estimate for the captured NR downlink span. With 10 MS/s input, the measurement does not cover resources outside the observed bandwidth. It is not BTS CPU load, backhaul load, user count or guaranteed throughput.
