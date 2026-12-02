# Lab 6: NTN Initial Access and RRC Connection Setup (Student Guide)

## 1. Lab Objectives

In this lab, you will use the OAI RFsimulator to create a transparent LEO satellite channel and observe how a UE performs synchronization, reads system information, completes Random Access, and establishes an RRC connection in an NTN environment with long propagation delay and Doppler shift.

This lab ends when `RRCSetupComplete` and `RRC_CONNECTED` are observed. Later procedures such as NAS Registration, PDU Session establishment, and user-plane traffic are outside the scope of this lab.

The main procedure is:

```text
Load the LEO satellite channel model
→ Cell search / initial synchronization
→ MIB / SIB1 / SIB19
→ Msg1 PRACH
→ Msg2 RAR
→ Msg3 RRCSetupRequest
→ Msg4 RRCSetup
→ RRCSetupComplete
→ RRC_CONNECTED
```

## 2. Files Produced in This Lab

You will start the gNB, T-tracer recorder, and NR UE and produce the following files from the same experiment run:

| File | Purpose |
|---|---|
| `Lab6-NTN-ue.log` | Observe initial synchronization, SIB19, satellite delay, Doppler, Random Access, and the RRC state. |
| `Lab6-NTN-gnb.log` | Cross-check the gNB, LEO channel model, and RFsimulator state when necessary. |
| `Lab6-NTN-macnr.pcap` | Use Wireshark to inspect MIB, SIB1, SIB19, RAR, and RRC messages. |

Complete the data collection and confirm that RRC Setup succeeded before analyzing your log and PCAP files.

## 3. Prerequisites

Before starting the lab, confirm that:

1. The OAI gNB and NR UE have been built.
2. All commands below are executed from the `openairinterface5g` root directory.

This lab does not analyze Core procedures. The Core is started only to allow the normal SA UE procedure to run reliably.
## 4. Start the NTN System and Collect Data

### 4.1 Create the output directory

```bash
cd openairinterface5g
mkdir -p lab6-artifacts
```

Use three terminals and start the components in this order:

```text
Terminal A: gNB
Terminal B: T-tracer recorder
Terminal C: NR UE
```

### 4.2 Terminal A: Start the NTN gNB

From the `openairinterface5g` root directory, run:

```bash
sudo -E env RFSIMULATOR=server stdbuf -oL -eL \
  ./cmake_targets/ran_build/build/nr-softmodem \
  -O ci-scripts/conf_files/gnb.sa.band254.u0.25prb.rfsim.ntn-leo.conf \
  --rfsim \
  --gNBs.[0].plmn_list.[0].mcc 208 \
  --gNBs.[0].plmn_list.[0].mnc 95 \
  --gNBs.[0].tracking_area_code 40960 \
  --gNBs.[0].amf_ip_address.[0].ipv4 192.168.70.133 \
  --gNBs.[0].NETWORK_INTERFACES.GNB_IPV4_ADDRESS_FOR_NG_AMF 192.168.70.129 \
  --gNBs.[0].NETWORK_INTERFACES.GNB_IPV4_ADDRESS_FOR_NGU 192.168.70.129 \
  --T_stdout 2 \
  2>&1 | tee lab6-artifacts/Lab6-NTN-gnb.log
```

When the following message appears, leave this terminal running and continue to the next step:

```text
T tracer: waiting for connection on 0.0.0.0:2021
```

### 4.3 Terminal B: Start the T-tracer recorder

Open another terminal, enter the `openairinterface5g` root directory, and run:

```bash
./cmake_targets/ran_build/build/common/utils/T/tracer/record \
  -d common/utils/T/T_messages.txt \
  -o lab6-artifacts/Lab6-NTN.raw \
  -on WIRESHARK
```

After the recorder connects, the gNB will continue starting. Wait until Terminal A displays:

```text
Running as server waiting opposite rfsimulators to connect
```

### 4.4 Terminal C: Start the NTN NR UE

In a third terminal, enter the `openairinterface5g` root directory and run:

```bash
sudo -E stdbuf -oL -eL \
  ./cmake_targets/ran_build/build/nr-uesoftmodem \
  -O targets/PROJECTS/GENERIC-NR-5GC/CONF/ue.conf \
  --band 254 \
  -C 2488400000 \
  --CO -873500000 \
  -r 25 \
  --numerology 0 \
  --ssb 60 \
  --rfsim \
  --rfsimulator.[0].serveraddr 127.0.0.1 \
  --rfsimulator.[0].prop_delay 20 \
  --rfsimulator.[0].options chanmod \
  --time-sync-I 0.1 \
  --ntn-initial-time-drift -46 \
  --initial-fo 57340 \
  --cont-fo-comp 2 \
  2>&1 | tee lab6-artifacts/Lab6-NTN-ue.log
```

Do not omit `prop_delay` or `chanmod`. The UE must load the LEO channel model that matches the gNB so that it can decode the PBCH under the simulated delay and Doppler conditions.

**Note (my run):** The provided `ue.conf` has no `channelmod` section (its `@include "channelmod_rfsimu_LEO_satellite.conf"` line is commented out), so `chanmod` stopped the UE with `List channelmod.DefaultChannelList not found in config file`. I copied `ue.conf` to `lab6-artifacts/ue-ntn-leo.conf` and appended the contents of `targets/PROJECTS/GENERIC-NR-5GC/CONF/channelmod_rfsimu_LEO_satellite.conf` (model `SAT_LEO_TRANS`, the same model as in the gNB configuration). The UE was then started with the same options, only with `-O lab6-artifacts/ue-ntn-leo.conf` (UE log line 1):

```text
CMDLINE: "./cmake_targets/ran_build/build/nr-uesoftmodem" "-O" "lab6-artifacts/ue-ntn-leo.conf" "--band" "254" "-C" "2488400000" "--CO" "-873500000" "-r" "25" "--numerology" "0" "--ssb" "60" "--rfsim" "--rfsimulator.[0].serveraddr" "127.0.0.1" "--rfsimulator.[0].prop_delay" "20" "--rfsimulator.[0].options" "chanmod" "--time-sync-I" "0.1" "--ntn-initial-time-drift" "-46" "--initial-fo" "57340" "--cont-fo-comp" "2"
```

### 4.5 Confirm the RRC Setup result

Run the following command in a fourth terminal, or after stopping the UE:

```bash
grep -nE \
'SAT_LEO|propagation delay|Doppler|Initial sync successful|SIB1 decoded|SIB19|4-Step RA procedure succeeded|Received NR_RRCSetup|State = NR_RRC_CONNECTED|Generating RRCSetupComplete' \
lab6-artifacts/Lab6-NTN-ue.log
```

At minimum, you must find the following evidence:

```text
Initial sync successful
Found SIB19
4-Step RA procedure succeeded
Received NR_RRCSetup
State = NR_RRC_CONNECTED
Generating RRCSetupComplete
```

**Evidence**

![4.5](https://hackmd.io/_uploads/SkAMWGTy7g.png)


*Figure 1. Check of `Lab6-NTN-ue.log` for the six required lines (first occurrence of each).* All six are present: `Initial sync successful` (L78), `Found SIB19` (L95), `4-Step RA procedure succeeded` (L118), `Received NR_RRCSetup` (L119), `State = NR_RRC_CONNECTED` (L121) and `Generating RRCSetupComplete` (L124), so RRC Setup succeeded. The last command (`grep -i ngsetup`) prints nothing: in this run the gNB never completed NG Setup with an AMF (see Task 4).

### 4.6 Stop the components

When data collection is complete, press `Ctrl+C` in each terminal in this order:

1. NR UE
2. T-tracer recorder
3. gNB

### 4.7 Convert the T-tracer raw file to PCAP

From the `openairinterface5g` root directory, run:

```bash
./cmake_targets/ran_build/build/common/utils/T/tracer/macpdu2wireshark \
  -d common/utils/T/T_messages.txt \
  -i lab6-artifacts/Lab6-NTN.raw \
  -no-bind \
  -to-file lab6-artifacts/Lab6-NTN-macnr.pcap
```

Check the generated files:

```bash
ls -lh lab6-artifacts/Lab6-NTN*
```

At minimum, the following files should exist:

```text
Lab6-NTN-gnb.log
Lab6-NTN-ue.log
Lab6-NTN.raw
Lab6-NTN-macnr.pcap
```

**Evidence**

![4.7](https://hackmd.io/_uploads/H1om-MTk7e.png)


*Figure 2. Conversion of `Lab6-NTN.raw` to `Lab6-NTN-macnr.pcap` and the four output files of the same run.* None of the files is empty. The UE log and the raw file end at 01:19 and the gNB log at 01:20, which matches the stop order UE → T-tracer recorder → gNB.

## 5. Submission Format

Use the log and PCAP files generated by your own experiment for every step. Each screenshot must show enough context to identify the relevant log line, Wireshark frame, or expanded field. Add a brief explanation below each screenshot. You do not need to draw boxes or arrows on the screenshots.

## 6. Task 1: LEO Channel and Initial Synchronization — 15 points

This task uses the UE log to confirm that the UE loaded the LEO satellite channel model and completed initial synchronization in the presence of delay and Doppler shift. These are internal RFsimulator and UE PHY states and cannot be proven using only the MAC-NR PCAP.

### Step 1: Find the LEO channel and synchronization evidence

From the `openairinterface5g` root directory, run:

```bash
grep -nE \
'SAT_LEO_TRANS|propagation delay|Downlink delay|Initial sync successful' \
lab6-artifacts/Lab6-NTN-ue.log | head -n 10
```

Your screenshot must include:

- `SAT_LEO_TRANS`
- Satellite orbit height
- `propagation delay`
- The first `Downlink delay` and `Doppler shift SAT->UE`
- `Initial sync successful` and the PCI

Record the values from your log:

```text
Satellite orbit height = 600 km
Configured propagation delay = 20 ms
Observed downlink delay = 18.871161 ms
Observed DL Doppler shift = 57.341456 kHz
PCI = 0
```

Submit the screenshot and briefly answer:

1. What do `propagation delay` and the first `Downlink delay` represent? Why might their values not be exactly the same?
2. Which line proves that the UE successfully found and synchronized with the cell?

**Evidence**

![task1 (2)](https://hackmd.io/_uploads/H1FBWz61Qg.png)


*Figure 3. Output of the Step 1 command on `Lab6-NTN-ue.log`.* L47/L52: `SAT_LEO_TRANS`, satellite orbit height 600 km (L48/L53: the model is loaded for both link directions). L54: configured propagation delay 20 ms (153600 samples). L67: first downlink delay 18.871161 ms and Doppler shift SAT->UE 57.341456 kHz. L78: `Initial sync successful, PCI: 0`. L93, L130 and L135 show that the delay keeps decreasing.

**Answers**

1. `propagation delay 20.000000 ms, 153600 samples` (L54) is the fixed delay configured for the RFsimulator with `--rfsimulator.[0].prop_delay 20` (153600 samples = 0.020 s × 7.68 Msps). The first `Downlink delay 18.871161 ms` (L67) is the actual one-way delay that the `SAT_LEO_TRANS` channel model calculates from the satellite position at that moment, for the path gNB (ground gateway) → satellite → UE. They are not the same because 20 ms is a fixed, rounded setting, while the real delay depends on where the satellite is. The satellite moves at about 7.5 km/s, so the delay keeps changing: 18.871 ms (L67) → 18.825 ms (L93) → 18.779 ms (L130), about 46 µs less every second, which matches `--ntn-initial-time-drift -46` (µs/s).
2. Line 78, `Initial sync successful, PCI: 0`. In the same log, L73 (`pbch decoded sucessfully`) shows the UE could read the PBCH/MIB, L77 shows it corrected a 57340 Hz frequency offset (equal to the 57.34 kHz Doppler shift in L67), and L81 (`UE synchronized!`) confirms the synchronization.



## 7. Task 2: NR and NTN System Information — 20 points

### Step 1: Find MIB and SIB1 — 8 points

Open your `Lab6-NTN-macnr.pcap` in Wireshark and enter this display filter:

```wireshark
nr-rrc.mib_element || nr-rrc.systemInformationBlockType1_element
```

Select one MIB packet and one SIB1 packet. Expand the following fields:

```text
MIB:
MAC-NR BCCH PDU
→ NR Radio Resource Control (RRC) protocol
→ BCCH-BCH-Message
→ mib

SIB1:
MAC-NR BCCH PDU
→ NR Radio Resource Control (RRC) protocol
→ BCCH-DL-SCH-Message
→ systemInformationBlockType1
```

Submit one screenshot for MIB and one for SIB1, then record:

```text
MIB frame number = 35044
MIB transport channel = BCH
SIB1 frame number = 35045
SIB1 transport channel = DL-SCH
SIB1 trackingAreaCode = 40960 (0x00a000)
```

Briefly answer below the screenshots:

1. Why do MIB and SIB1 appear repeatedly in the PCAP instead of only once?
2. Even in an NTN experiment, why must the UE obtain MIB and SIB1 before continuing the access procedure?

**Evidence**

![T2_mib](https://hackmd.io/_uploads/r1BuZMT1mg.png)


*Figure 4. Frame 35044, MIB on the BCH transport channel at SFN 448, slot 0.* This MIB was broadcast in frame 448, where the UE synchronized (UE log L81, `decoded_frame_rx=448`). The `mib` shows `subCarrierSpacingCommon`, `pdcch-ConfigSIB1` and `cellBarred`. The `systemFrameNumber` field carries only the 6 most significant bits of the SFN (448 / 16 = 28); the full SFN 448 is shown in the context.

![T2_sib1](https://hackmd.io/_uploads/Hk6d-fpyQe.png)


*Figure 5. Frame 35045, SIB1 on the DL-SCH transport channel (SI-RNTI) at SFN 448, slot 2.* `cellAccessRelatedInfo` contains PLMN MCC 208 / MNC 95, `trackingAreaCode: 00a000` (decimal 40960) and `cellIdentity` 12345678.

**Answers**

1. MIB and SIB1 are broadcast information. The gNB does not know when a UE will arrive, so it repeats them on a fixed schedule so that any UE can find the cell at any time. In my capture, MIB and SIB1 each appear 24,547 times, every 2 radio frames (20 ms: SFN 446, 448, 450, ...), which matches `ssb-PeriodicityServingCell: ms20` in SIB1. My UE was started about 6 minutes after the gNB and still synchronized at frame 448, only because the gNB kept repeating them. The repetition also lets UEs re-read them to detect changes.
2. NTN adds information to the normal NR procedure; it does not replace it. The MIB gives the frame number, the subcarrier spacing, `pdcch-ConfigSIB1` (where to find SIB1) and whether the cell is barred. SIB1 gives the network identity (PLMN 208/95, TAC 40960), the uplink frequency (`absoluteFrequencyPointA: 322530`, used in UE log L87-L88) and `rach-ConfigCommon`, which tells the UE when and how to send PRACH. In NTN, SIB1 also contains `si-SchedulingInfo-v1700`, which schedules `sibType19`, and `cellBarredNTN-r17: notBarred` (Figure 17). Without SIB1 the UE would not know that SIB19 exists or where to find it, and it could not send Msg1. The UE log shows this order: `SIB1 decoded` (L85) → `Found SIB19` (L95) → Random Access starts (L102).



### Step 2: Find SIB19 — 12 points

First enter the following Wireshark display filter:

```wireshark
nr-rrc
```

Press `Cmd + F` on macOS or `Ctrl + F` on Windows/Linux. Select `Packet details` and `String`, then search for:

```text
sib19
```

Expand the following path:

```text
MAC-NR BCCH PDU
→ NR Radio Resource Control (RRC) protocol
→ BCCH-DL-SCH-Message
→ systemInformation
→ sib-TypeAndInfo
→ sib19-v1700
→ ntn-Config-r17
```

Your screenshot must show the SIB19 hierarchy and the main fields under `ntn-Config-r17`. Record:

```text
SIB19 frame number = 35082
Transport channel = DL-SCH
ntn-UlSyncValidityDuration-r17 = s5 (5 s)
cellSpecificKoffset-r17 = 40
ta-Common-r17 = 4623053
ta-CommonDrift-r17 = -230431
ephemerisInfo-r17 type = positionVelocity-r17
```

Next, confirm from the UE log that the UE received SIB19 and calculated NTN compensation:

```bash
grep -n -m1 'Found SIB19' \
  lab6-artifacts/Lab6-NTN-ue.log

grep -n -m1 'timing_advance_ntn:' \
  lab6-artifacts/Lab6-NTN-ue.log | fold -w 110
```

Submit one Wireshark screenshot and one UE log screenshot, then briefly answer:

1. Compared with MIB and SIB1, what additional type of information does SIB19 provide?
2. Why does an NTN UE need timing/drift and satellite position/velocity information?
3. Does Wireshark's `cellSpecificKoffset-r17` correspond to `k_offset` in the UE log? What does this comparison prove?

**Evidence**

![T2_sib19](https://hackmd.io/_uploads/S1m0bM6k7l.png)


*Figure 6. Frame 35082, SIB19 (`sib19-v1700` → `ntn-Config-r17`) on the DL-SCH transport channel at SFN 481.* This is the first SIB19 decoded by the UE (UE log L94-L95, `481:0 Decoding SI`). It shows `epochTime-r17` (SFN 481), `ntn-UlSyncValidityDuration-r17: s5`, `cellSpecificKoffset-r17: 40`, `ta-Info-r17` (`ta-Common-r17: 4623053`, `ta-CommonDrift-r17: -230431`, `ta-CommonDriftVariant-r17: 8`) and `ephemerisInfo-r17: positionVelocity-r17`. SIB19 values change in every broadcast because the satellite moves, so this frame was chosen to match the UE log.

![T2_sib19_log](https://hackmd.io/_uploads/BJTRZM6kQx.png)


*Figure 7. UE log: `Found SIB19` (L95) and the NTN compensation calculated from it (L101), plus L98-L100 (epoch SFN 481, satellite position and velocity from SIB19).* L101 shows `k_offset: 40ms`, `N_Common_Ta: 18.825072ms`, `drift: -46.086200µs/s`, `timing_advance_ntn: 289121 samples`, DL Doppler 57.341315 kHz and UL Doppler 37.212006 kHz.

**Answers**

1. MIB and SIB1 describe the cell itself (timing, identity, access configuration). SIB19 describes the satellite link that the cell is served through: the satellite position and velocity (`ephemerisInfo-r17`), the common timing advance of the feeder link (`ta-Common-r17`) and how fast it changes (`ta-CommonDrift-r17`, `ta-CommonDriftVariant-r17`), the time these values refer to (`epochTime-r17`, SFN 481), an extra scheduling offset (`cellSpecificKoffset-r17`) and how long the information stays valid (`ntn-UlSyncValidityDuration-r17`, 5 s). Terrestrial NR has none of these.
2. Because the satellite is far away and moving fast.
   - Timing: uplink transmissions must arrive at the gNB aligned with its slots. Here the round trip is about 37.6 ms (L101: `timing_advance_ntn: 289121 samples` / 7.68 Msps = 37.65 ms). The TA field in a RAR can only cover about 2 ms, so the UE must calculate most of the TA itself: the common part (feeder link) from `ta-Common`, and the UE-specific part (service link) from its own position and the satellite position.
   - Drift: the satellite moves at about 7.56 km/s (L100), so the delay changes by about 46 µs every second. The drift values and the velocity let the UE keep its TA correct between SIB19 receptions.
   - Doppler: the velocity lets the UE calculate the Doppler shift and pre-compensate its uplink frequency (L101: DL 57.34 kHz, UL 37.21 kHz; UL is smaller because the UL frequency 1614.9 MHz is lower than the DL frequency 2488.4 MHz).
   - Validity: after 5 s (`s5` → `T430: 5000 ms`, UE log L97) the information is too old and the UE must read SIB19 again.
3. Yes. Wireshark shows the raw integer from the message; converted with the 3GPP unit it gives exactly the value in the UE log, and the same holds for the other SIB19 fields:

   | Wireshark (frame 35082) | Unit | UE log |
   |---|---|---|
   | `cellSpecificKoffset-r17: 40` | 1 slot at 15 kHz = 1 ms | `k_offset: 40ms` (L98, L101) |
   | `ta-Common-r17: 4623053` | × 4.072 ns | `N_Common_Ta: 18.825072ms` |
   | `ta-CommonDrift-r17: -230431` | × 0.0002 µs/s | `drift: -46.086200µs/s` |
   | `ta-CommonDriftVariant-r17: 8` | × 0.00002 µs/s² | `variant: 0.000160µs/s²` |
   | `epochTime-r17 sfn-r17: 481` | - | `Epoch SFN: 481` (L98) |
   | `positionY-r17: -2170619` | × 1.3 m | `pos_sat_0` y = -2821804.7 m (L99) |

   This proves that the UE actually decoded and used this specific SIB19 broadcast (frame 35082): the values the gNB sent over the air reached the UE and were used to compute its K_offset and timing advance.



## 8. Task 3: Random Access — 20 points

### Step 1: Find Msg1 PRACH — 10 points

First, locate PRACH transmissions in the UE log:

```bash
grep -nE 'PRACH' \
  lab6-artifacts/Lab6-NTN-ue.log
```

The UE may transmit PRACH more than once if the first access attempt is not completed. Record the `frame.slot` and `preambleIndex` of each actual transmission in the log, then identify the final transmission that matches the gNB tracer and RAR:

```text
Number of PRACH transmissions in UE log = 2
Successful-chain PRACH frame.slot = 495.4
Successful-chain preambleIndex = 41
```

In Wireshark, clear the display filter. Press `Cmd + F` or `Ctrl + F`, select `Packet details` and `String`, and search for:

```text
RACH Preamble chosen
```

Record:

```text
PRACH tracer frame number = 35099
RAPID = 41
RACH Attempt Number = 0
```

Submit one UE log screenshot and one Wireshark screenshot, then briefly answer:

1. Which `preambleIndex` in the UE log matches the `RAPID` in the gNB tracer? What does this comparison indicate?
2. If the UE log contains multiple PRACH transmissions but the gNB tracer shows only one RAPID, can you conclude that the other PRACH transmissions were never sent? Why or why not?

**Evidence**

![T3_prach_log](https://hackmd.io/_uploads/rk4ezzTJQl.png)


*Figure 8. UE log PRACH lines.* L103-L104 and L109-L110 are only the MAC choosing a PRACH occasion. L105 and L111 are the two actual PHY transmissions: frame.slot 481.4 with preambleIndex 48, and frame.slot 495.4 with preambleIndex 41. L108 shows `RAR reception failed` after the first attempt; L115 shows the RAR found for RAPID 41.

![T3_prach_ws](https://hackmd.io/_uploads/r12efz6ymg.png)


*Figure 9. Frame 35099, gNB tracer event `RACH Preamble chosen` (OAI's tracer stores this event in the MAC-LTE format).* RAPID 41, RACH Attempt Number 0, SFN 495, subframe 4 (= the UE's frame.slot 495.4, since one subframe is one slot at 15 kHz).

![T3_gnb_ra](https://hackmd.io/_uploads/HJ-GGMT1Qg.png)


*Figure 10. gNB log.* The gNB started only one RA procedure, at 495.4 with preamble 41 (L830), and logged nothing at 481.4. L833 shows Msg3 scheduled at 500.9 and L834 shows `timing_offset = 0 (estimated distance 0.0 [m])`.

**Answers**

1. preambleIndex 41 from the UE's second transmission (L111, frame.slot 495.4) matches RAPID 41 in gNB tracer frame 35099, which is recorded at SFN 495, subframe 4, the same PRACH occasion. This shows that the gNB detected the UE's second preamble, so that transmission is the start of the successful access chain. The tracer shows `RACH Attempt Number: 0` even though it was the UE's second try, because a preamble carries no attempt counter and the gNB cannot know about earlier attempts it never heard.
2. No. L105 shows that the UE PHY actually transmitted a preamble (index 48) at 481.4. The gNB tracer records only the preambles that the gNB detected, so a missing entry means the gNB did not detect or answer that preamble, not that the UE did not send it. The UE log agrees: after the first attempt the UE waited for a RAR and got none (L108, `RAR reception failed`), then retried with a new random preamble (48 → 41), which the gNB detected. The gNB log confirms this: it started only one RA procedure, at 495.4 with preamble 41 (gNB log L830, Figure 10), and logged nothing at 481.4. The logs do not say why the first preamble was missed; a plausible cause in NTN is residual timing or frequency error, since it was sent in frame 481, right after the UE had received its first SIB19 in that same frame (L94-L101).



### Step 2: Find Msg2 RAR — 10 points

In Wireshark, press `Cmd + F` or `Ctrl + F`. Select `Packet details` and `String`, then search for:

```text
MAC-NR RAR
```

If it is not found, search for `RAPID` and select the packet decoded as `MAC-NR RAR`. Expand the RAR and record:

```text
RAR frame number = 35100
RA-RNTI = 65 (0x0041)
RAPID = 41
Timing Advance = 0
Temporary C-RNTI = 14567 (0x38e7)
```

Submit one screenshot with the RAR fields expanded, then briefly answer:

1. Does the RAR `RAPID` match the `preambleIndex` from the successful chain in Step 1? What does this indicate?
2. What is the purpose of the `Temporary C-RNTI` assigned by the gNB in the RAR? In which later RRC message should the same RNTI appear again?

**Evidence**

![T3_rar.png](https://hackmd.io/_uploads/S1BXMMakQl.png)


*Figure 11. Frame 35100, MAC-NR RAR addressed to RA-RNTI 65 (0x0041) at SFN 496, slot 1.* The RAPID subheader contains RAPID 41, Timing Advance 0, the UL grant for Msg3 (time resource allocation 0, MCS 1) and Temporary C-RNTI 0x38e7 (14567).

**Answers**

1. Yes. RAPID 41 equals preambleIndex 41 of the successful chain (UE log L111), so this RAR is the gNB's answer to the UE's second preamble, and the UE recognized it as its own (UE log L115: `[496.1] Found RAR with the intended RAPID 41`; Wireshark also shows SFN 496, slot 1). The RA-RNTI confirms it, because it is calculated from where the preamble was sent: RA-RNTI = 1 + start symbol + 14 × slot = 1 + 8 + 14 × 4 = 65 (start symbol 8 and slot 4 from UE log L109), which matches RA-RNTI 65 here and `RA-RNTI 0041` in the UE log. Because this is contention-based access, another UE could have chosen preamble 41 too, so the RAPID match means "the preamble was heard", not yet "this UE won"; that is decided by contention resolution in Msg4.
2. At this point the gNB does not know who the UE is, so it gives the UE a temporary identity, 14567 (0x38e7), to address the next messages to this UE: the Msg3 uplink grant and then Msg4. The same RNTI should appear again in Msg3, `RRCSetupRequest` (sent on the grant addressed to this RNTI), and then in Msg4 `RRCSetup`; if contention resolution succeeds, it becomes the UE's C-RNTI. In my data it does: frames 35107 (RRCSetupRequest), 35108 (RRCSetup) and 35129 (RRCSetupComplete) all carry RNTI 14567, and the UE log later reports `RNTI 38e7` (L126).



## 9. Task 4: RRC Connection Setup — 20 points

### Step 1: Find Msg3 RRCSetupRequest — 5 points

Enter this Wireshark display filter:

```wireshark
nr-rrc.rrcSetupRequest_element
```

Select the result and expand:

```text
MAC-NR UL-SCH
→ Context
→ NR Radio Resource Control (RRC) protocol
→ UL-CCCH-Message
→ rrcSetupRequest
```

Submit one screenshot with `RRCSetupRequest` expanded and record:

```text
RRCSetupRequest frame number = 35107
Context RNTI = 14567 (0x38e7)
ue-Identity type = randomValue
establishmentCause = mo-Signalling
```

Briefly answer below the screenshot:

1. Does the `Context RNTI` match the RAR `Temporary C-RNTI` from Task 3, Step 2? What does this comparison indicate?
2. Can the RRC connection be considered complete when only `RRCSetupRequest` has been observed? Why or why not?

**Evidence**

![T4_msg3](https://hackmd.io/_uploads/B1_VfMakQx.png)


*Figure 12. Frame 35107, Msg3 on UL-SCH (LCID 52, CCCH) with Context RNTI 14567 (0x38e7), Direction Uplink, at SFN 500, slot 9.* `rrcSetupRequest` contains `ue-Identity: randomValue` (19c4a11cae) and `establishmentCause: mo-Signalling`.

**Answers**

1. Yes, both are 14567 (0x38e7). The UE sent Msg3 on the uplink grant that the RAR gave to TC-RNTI 14567, at exactly the time the gNB scheduled it: gNB log L833 `Msg3 scheduled at 500.9`, UE log L117 `[500.9] RA-Msg3 transmitted`, and Wireshark SFN 500, slot 9. This indicates that the gNB can link this Msg3 to the same RA procedure that started with preamble 41. The UE uses a `randomValue` as its identity because it has no 5G-S-TMSI yet (first access to this network), and `mo-Signalling` means the UE itself wants to send signalling (to register).
2. No. `RRCSetupRequest` is only the UE asking for a connection. At this point the gNB has not answered yet, contention is not resolved (another UE that chose preamble 41 could have sent its own Msg3), and the UE has no signalling bearer (SRB1). The connection exists only after the gNB sends `RRCSetup`, the UE applies it and enters RRC_CONNECTED, and the UE replies with `RRCSetupComplete`.

Scoring: screenshot, 2 points; four correct fields, 1 point; two reasonable explanations, 2 points.

### Step 2: Find Msg4 RRCSetup — 6 points

Enter this Wireshark display filter:

```wireshark
nr-rrc.rrcSetup_element
```

Select the result and expand:

```text
MAC-NR DL-SCH
→ Context
→ NR Radio Resource Control (RRC) protocol
→ DL-CCCH-Message
→ rrcSetup
→ radioBearerConfig
```

Your screenshot must show `Contention Resolution`, `Context RNTI`, `rrc-TransactionIdentifier`, and `srb-ToAddModList`. Record:

```text
RRCSetup frame number = 35108
Context RNTI = 14567 (0x38e7)
rrc-TransactionIdentifier = 1
Contention Resolution present = Yes
SRB identity = 1
```

Briefly answer below the screenshot:

1. Is this message sent from the UE to the gNB or from the gNB to the UE? What role does it play in the four-step Random Access/RRC Setup procedure?
2. `Contention Resolution` and `RRCSetup` appear in the same downlink message, which also contains SRB1 and `masterCellGroup`. What is the gNB completing or configuring here?

**Evidence**

![T4_msg4](https://hackmd.io/_uploads/rJVrGGayml.png)


*Figure 13. Frame 35108, Msg4 on DL-SCH with Context RNTI 14567 (0x38e7), Direction Downlink, at SFN 501, slot 8.* The MAC subheader carries `UE Contention Resolution Identity: 119c4a11cae6`; the DL-CCCH `rrcSetup` has `rrc-TransactionIdentifier: 1` and `radioBearerConfig` → `srb-ToAddModList` → `srb-Identity: 1` (`masterCellGroup` follows below, collapsed).

**Answers**

1. It is sent from the gNB to the UE (DL-SCH, `Direction: Downlink`, DL-CCCH-Message). It is Msg4, the last message of the four-step Random Access and the gNB's answer to Msg3. It does two jobs at once: contention resolution, which tells the UE that it won the random access, and `RRCSetup`, the RRC answer to `RRCSetupRequest` that sets up the connection.
2. The gNB is completing the random access: `UE Contention Resolution Identity: 119c4a11cae6` is an exact copy of the UE's 6-byte Msg3 (it contains the UE's randomValue `19c4a11cae`). The UE compares it with what it sent; they match, so it knows that it won and not another UE that chose preamble 41 (UE log L118: `Contention Resolution is successful`), and its Temporary C-RNTI 14567 becomes its C-RNTI. The gNB is also configuring the UE's first dedicated connection: `radioBearerConfig` adds SRB1 (`srb-Identity: 1`), the signalling bearer for dedicated RRC and NAS messages, and `masterCellGroup` gives its lower-layer settings (RLC bearer on logical channel 1 in RLC AM, MAC settings such as scheduling request, BSR, timing advance group and power headroom, and PHY settings). The UE applies them in L120 (`Added srb 1`) and L125 (`Applying CellGroupConfig from gNodeB`).



### Step 3: Find RRCSetupComplete — 5 points

Enter this Wireshark display filter:

```wireshark
nr-rrc.rrcSetupComplete_element
```

Select the result and expand:

```text
MAC-NR UL-SCH
→ Context
→ RLC-NR
→ PDCP-NR
→ NR Radio Resource Control (RRC) protocol
→ UL-DCCH-Message
→ rrcSetupComplete
```

Your screenshot must show `UL-SCH`, `Context RNTI`, the PDCP uplink/SRB1 context, `rrcSetupComplete`, and the transaction ID. Record:

```text
RRCSetupComplete frame number = 35129
Context RNTI = 14567 (0x38e7)
rrc-TransactionIdentifier = 1
selectedPLMN-Identity = 1
```

Briefly answer below the screenshot:

1. Do this packet's RNTI and transaction ID match the earlier RAR and RRCSetup? What does this prove?
2. Which procedure is completed by `RRCSetupComplete`? Even if it carries a `dedicatedNAS-Message`, can you conclude that 5GC Registration is complete?

**Evidence**

![T4_complete](https://hackmd.io/_uploads/r1L8zzTy7e.png)


*Figure 14. Frame 35129, UL-SCH with Context RNTI 14567 (0x38e7), Direction Uplink, at SFN 517, slot 1.* RLC-NR shows AM on SRB 1; the message was split into 3 RLC segments (frames 35122, 35124, 35129) because the uplink grants were small, and Wireshark reassembled it in this frame. PDCP-NR shows `[Configuration: UEId= 1 SRB-1 (direction=Uplink, plane=Signalling)]`. The UL-DCCH `rrcSetupComplete` contains `rrc-TransactionIdentifier: 1`, `selectedPLMN-Identity: 1` and a `dedicatedNAS-Message` (Registration request).

gNB log (`Lab6-NTN-gnb.log`) after the RRCSetupComplete was received:

```text
64:[SCTP]   Connect failed: Connection refused
65:[NGAP]   Received unsuccessful result for SCTP association (3), instance 0, cnx_id 1
67:[GNB_APP] [gNB 0] Received NGAP_REGISTER_GNB_CNF: associated AMF 0
855:[NR_RRC] [UL] (cellID bc614e, UE ID 1 RNTI 38e7) Received RRCSetupComplete (RRC_CONNECTED reached)
856:[NGAP]   Selected PLMN in the NG Initial UE Message: MCC=208 MNC=95
857:[NGAP]   No AMF is associated to the gNB
```

**Answers**

1. Yes. RNTI 14567 is the same as the RAR's Temporary C-RNTI and the RRCSetup's RNTI, so it is the same UE, and `rrc-TransactionIdentifier: 1` is the same as in RRCSetup, so this message is the reply to that RRCSetup. It is also sent on SRB1 (LCID 1, PDCP SRB-1), the bearer that RRCSetup has just created, so the UE really applied the new configuration. Together this proves that preamble 41 → RAR → Msg3 → Msg4 → RRCSetupComplete is one continuous procedure of one UE. `selectedPLMN-Identity: 1` means the first PLMN in SIB1's list, 208/95.
2. `RRCSetupComplete` completes the RRC Connection Setup procedure (RRCSetupRequest → RRCSetup → RRCSetupComplete). No, 5GC Registration is not complete: `dedicatedNAS-Message` only carries the first NAS message (Registration request, initial registration) for the gNB to forward to the AMF, and registration still needs authentication, security mode and Registration Accept/Complete with the core. In my capture there is no downlink RRC or NAS message at all after frame 35129, and the UE log has only `Generate Initial NAS Message: Registration Request` (L122), with no Registration Accept. The gNB log shows why: the gNB never connected to an AMF (L64-L67), so the Registration request could not be forwarded (L857: `No AMF is associated to the gNB`), even though RRC_CONNECTED was reached (L855).



### Step 4: Confirm the RRC state — 4 points

Run:

```bash
grep -nE \
'4-Step RA procedure succeeded|Received NR_RRCSetup|State = NR_RRC_CONNECTED|Generating RRCSetupComplete' \
lab6-artifacts/Lab6-NTN-ue.log
```

Submit one UE log screenshot containing all four lines and record their line numbers:

```text
4-Step RA procedure succeeded = line 118
Received NR_RRCSetup = line 119
State = NR_RRC_CONNECTED = line 121
Generating RRCSetupComplete = line 124
```

Briefly answer below the screenshot:

1. Why is `4-Step RA procedure succeeded` alone insufficient to prove that RRC Connection Setup is complete?
2. What does `State = NR_RRC_CONNECTED` prove? Does it also prove that 5GC Registration and PDU Session establishment are complete?

**Evidence**

![T4_rrc_state](https://hackmd.io/_uploads/BydwMMTkml.png)


*Figure 15. UE log: L118 `4-Step RA procedure succeeded`, L119 `Received NR_RRCSetup`, L121 `State = NR_RRC_CONNECTED`, L124 `Generating RRCSetupComplete`.*

**Answers**

1. L118 is a MAC-layer event: Msg1 to Msg4 are done and contention is resolved. It says nothing about RRC; at that moment the RRC message inside Msg4 has not been processed yet. The RRC connection exists only after the UE processes RRCSetup (L119), sets up SRB1 (L120), changes its state (L121) and sends RRCSetupComplete (L124). Random Access can succeed while the RRC part fails, for example if the gNB put an RRCReject in Msg4 instead of RRCSetup.
2. It proves that the UE's RRC layer applied RRCSetup and now has an RRC connection to the gNB: SRB1 exists and dedicated signalling is possible. It does not prove 5GC Registration or PDU Session establishment; those are NAS procedures between the UE and the core (AMF/SMF) that happen after RRC_CONNECTED. My UE log has only `Generate Initial NAS Message: Registration Request` (L122), with no Registration Accept and no PDU Session established (L19 only says the UE will request one), the PCAP has no downlink NAS after RRCSetupComplete, and the gNB log shows that no AMF was associated (gNB log L857).



## 10. Task 5: The Complete NTN Procedure, Compared With Terrestrial NR — 25 points

Tasks 1 to 4 asked you to locate individual pieces of evidence. This task asks you to assemble them into one picture, and then to decide what NTN actually changed.

### Step 1: Draw the NTN initial access MSC — 10 points

Using the evidence collected in Tasks 1 to 4, draw a Message Sequence Chart between `UE` and `gNB`. Use the same two-lifeline format you used in Lab 5. Include the following events in the correct order and with the correct arrow direction:

1. LEO channel, propagation delay, and Doppler shift
2. Cell Search / Initial Synchronization
3. MIB, SIB1, and SIB19
4. Msg1 PRACH
5. Msg2 RAR
6. Msg3 RRCSetupRequest
7. Msg4 RRCSetup / Contention Resolution
8. RRCSetupComplete
9. `NR_RRC_CONNECTED`

Label every message with the evidence you recorded for it: a UE log line number or a Wireshark frame number. You may draw by hand or use Mermaid, draw.io, or another tool.

**Lab 6 NTN initial access MSC** (L = line in `Lab6-NTN-ue.log` unless marked gNB log; frame = Wireshark frame in `Lab6-NTN-macnr.pcap`):

```mermaid
sequenceDiagram
    participant UE
    participant gNB
    Note over UE: RRC_IDLE
    Note over UE,gNB: LEO channel SAT_LEO_TRANS, orbit 600 km<br/>propagation delay 20 ms, DL delay 18.87 ms, Doppler 57.34 kHz<br/>(UE log L47, L54, L67)
    Note over UE: Cell Search / Initial Synchronization, PCI 0<br/>CFO 57340 Hz corrected (UE log L77-L78)
    gNB-->>UE: MIB on BCH (frame 35044)
    gNB-->>UE: SIB1 on DL-SCH, schedules SIB19 (frame 35045, UE log L85)
    gNB-->>UE: SIB19 ntn-Config: ta-Common, K_offset 40, ephemeris (frame 35082, UE log L95)
    Note over UE: UE computes own TA 37.65 ms and Doppler pre-compensation (UE log L101)
    UE-xgNB: Msg1 PRACH attempt 1, preamble 48 at 481.4, not detected (UE log L105)
    Note over UE: No RAR, retry (UE log L108)
    UE->>gNB: Msg1 PRACH attempt 2, preamble 41 at 495.4 (UE log L111, frame 35099, gNB log L830)
    gNB-->>UE: Msg2 RAR: RAPID 41, TA 0, TC-RNTI 14567 at 496.1 (frame 35100, UE log L115)
    Note over UE,gNB: Msg2 to Msg3 = 48 slots = k2 6 + Δ 2 + K_offset 40 (gNB log L38, L833)
    UE->>gNB: Msg3 RRCSetupRequest, RNTI 14567 at 500.9 (frame 35107, UE log L117)
    gNB-->>UE: Msg4 RRCSetup + Contention Resolution, SRB1 (frame 35108, UE log L118-L119)
    Note over UE: State = NR_RRC_CONNECTED (UE log L121)
    UE->>gNB: RRCSetupComplete, txId 1, on SRB1 (frame 35129, UE log L124)
    Note over gNB: RRC_CONNECTED reached (gNB log L855)
```

- Dashed arrows are downlink (gNB → UE), solid arrows are uplink (UE → gNB), the same format as Lab 5.
- The first PRACH is drawn with a cross: the UE transmitted it (L105), but the gNB never detected it (gNB log L830 shows only preamble 41).
- `NR_RRC_CONNECTED` is placed before `RRCSetupComplete` because that is the order in the UE log (L121 before L124): the UE enters RRC_CONNECTED when it applies RRCSetup, and the gNB reaches RRC_CONNECTED when it receives RRCSetupComplete (gNB log L855).

Scoring: correct order, 4 points; correct arrow directions and UE/gNB roles, 3 points; evidence labelled on every message, 3 points.

### Step 2: Compare against the terrestrial procedure — 10 points

The chart below is the terrestrial initial access procedure you analyzed in Lab 5, on the band 78 rfsim setup used there. Use it as the reference for this step, together with your own Lab 5 work.

```mermaid
sequenceDiagram
    participant UE
    participant gNB
    Note over UE: Cell Search / Initial Synchronization
    gNB-->>UE: MIB / SIB1 broadcast
    UE->>gNB: Msg1 PRACH
    gNB-->>UE: Msg2 RAR (Temporary C-RNTI, Timing Advance)
    UE->>gNB: Msg3 RRCSetupRequest
    gNB-->>UE: Msg4 RRCSetup + Contention Resolution
    UE->>gNB: RRCSetupComplete
    Note over UE: State = RRC_CONNECTED
```

**Lab 6 (NTN LEO) chart, in the same format as the Lab 5 reference** (full chart with evidence labels: Step 1):

```mermaid
sequenceDiagram
    participant UE
    participant gNB
    Note over UE,gNB: LEO channel: DL delay 18.87 ms, Doppler 57.34 kHz
    Note over UE: Cell Search / Initial Synchronization
    gNB-->>UE: MIB / SIB1 / SIB19 broadcast
    Note over UE: UE calculates its own TA from SIB19
    UE-xgNB: Msg1 PRACH (attempt 1, not detected)
    UE->>gNB: Msg1 PRACH (attempt 2)
    gNB-->>UE: Msg2 RAR (Temporary C-RNTI, Timing Advance = 0)
    Note over UE,gNB: + K_offset 40 slots before Msg3
    UE->>gNB: Msg3 RRCSetupRequest
    gNB-->>UE: Msg4 RRCSetup + Contention Resolution
    UE->>gNB: RRCSetupComplete
    Note over UE: State = RRC_CONNECTED
```

Place your Lab 6 chart next to this one and complete the table below. For every row, state what each lab shows, mark whether the two are the same or different, and name the evidence in your own Lab 6 data that supports your answer.

| Item | Lab 5 (terrestrial) | Lab 6 (NTN LEO) | Same or different | Your Lab 6 evidence |
|---|---|---|---|---|
| Message sequence and message names | MIB/SIB1 → Msg1 PRACH → Msg2 RAR → Msg3 RRCSetupRequest → Msg4 RRCSetup + Contention Resolution → RRCSetupComplete (Lab 5 frames 1, 2, 489, 490, 491, 492, 498) | The same messages with the same names in the same order; the only addition is SIB19 (and SIB2) broadcast before Msg1 | Same (SIB19 added) | Frames 35044, 35045, 35082, 35099, 35100, 35107, 35108, 35129 (Figure 16) |
| System information the UE must read | MIB + SIB1 only (no other system information in Lab5.pcap; SIB1 schedules no other SIB) | MIB + SIB1 + SIB19; SIB1 schedules SIB19 (`si-SchedulingInfo-v1700` → `sibType19`) and contains `cellBarredNTN-r17: notBarred` | Different | Frame 35045 (Figure 17); frame 35082 (Figure 6); UE log L85, L91, L95, then RA starts at L102 (Figure 18) |
| Timing relationship between Msg2 and Msg3 | RAR 554.10 → Msg3 554.19 = 9 slots × 0.5 ms = 4.5 ms (k2 6 + Δ 3; Lab 5 gNB log L48, L189) | RAR 496.1 → Msg3 500.9 = 48 slots × 1 ms = 48 ms = k2 6 + Δ 2 + K_offset 40 | Different | `cellSpecificKoffset-r17: 40` (Figure 6); frames 35100 → 35107 (Figure 16); UE log L115, L117 (Figure 18); gNB log L38, L833 (Figure 19) |
| Number of Msg1 transmissions | 1: preamble 16 at 553.19 (Lab 5 UE log L81, frame 489, attempt 0) | 2: preamble 48 at 481.4 was not detected, preamble 41 at 495.4 succeeded | Different (in these runs) | UE log L105, L108, L111 (Figure 8); frame 35099 (Figure 9); gNB log L830 (Figure 19) |
| Source of the timing advance | Measured by the gNB from the PRACH arrival and sent in the RAR; RAR TA = 0 because the RFsimulator has no propagation delay (Lab 5 gNB log L190: estimated distance 0.0 m); all 41 later TA MAC CEs = 31 (no change) | Mostly calculated by the UE from SIB19: common TA (feeder link) + UE-specific TA (UE position + ephemeris) = 37.65 ms; RAR TA = 0 because nothing was left to correct; afterwards only small gNB corrections (21 of 175 TA MAC CEs = 30 or 32) | Different (same RAR value 0, different reason) | UE log L101 (Figure 7); frame 35100, TA 0 (Figure 11); gNB log L834 (Figure 19); UE log L174, L188 (Figure 18); Figures 20 and 21 |
| Final RRC state | NR_RRC_CONNECTED (Lab 5 UE log L90, gNB log L205) | NR_RRC_CONNECTED | Same | UE log L121 (Figure 15); frame 35129 (Figure 14); gNB log L855 (Figure 19) |

**Evidence**

![T5_overview](https://hackmd.io/_uploads/S1QjMMTkQe.png)


*Figure 16. The whole Lab 6 access sequence in one packet list (filter `frame.number in {35044, 35045, 35082, 35099, 35100, 35107, 35108, 35129}`, with System Frame Number and Slot columns).* MIB 448.0, SIB1 448.2, SIB19 481.0, PRACH (frame 35099, MAC-LTE tracer event, SFN 495 subframe 4 in Figure 9), RAR 496.1, RRCSetupRequest 500.9, RRCSetup 501.8, RRCSetupComplete 517.1.

![T5_sib1_ntn](https://hackmd.io/_uploads/HkAoGfpkQl.png)


*Figure 17. Frame 35045, SIB1 `nonCriticalExtension` → `si-SchedulingInfo-v1700` → `schedulingInfoList2-r17` → `sibType19` (broadcasting, si-Periodicity rf16), and `cellBarredNTN-r17: notBarred`.* SIB1 announces SIB19 and allows NTN access; the Lab 5 SIB1 has no such fields.

![T5_ue_timeline](https://hackmd.io/_uploads/rJY2GGpJ7e.png)


*Figure 18. UE log timeline.* L85 SIB1, L91 SIB2 and L95 SIB19 are read before Random Access starts (L102). L115 RAR at 496.1 and L117 Msg3 at 500.9 (48 slots later). L137, L157, L176 and L197: SIB19 is read again about every 2.56 s. L174 and L188: `TA_COMMAND 32` and `30`, small TA corrections from the gNB.

![T5_gnb](https://hackmd.io/_uploads/B1MpfGa1Xe.png)


*Figure 19. gNB log.* L38: TDA index 0 has `k2 6`. L830: only one RA procedure, preamble 41 at 495.4. L833: Msg3 scheduled at 500.9 for the RAR at 496.1. L834: `timing_offset = 0 (estimated distance 0.0 [m])`. L855: `Received RRCSetupComplete (RRC_CONNECTED reached)`.

![T5_ta_ce_all](https://hackmd.io/_uploads/B1x0GfakXg.png)


*Figure 20. Filter `mac-nr.control.timing-advance.command`: 175 Timing Advance MAC CEs were sent to RNTI 14567 (status bar: Displayed: 175).*

![T5_ta_ce_changes](https://hackmd.io/_uploads/ry_AfMpJXl.png)


*Figure 21. Filter `mac-nr.control.timing-advance.command != 31`: only 21 of them changed the TA (TA = 30 or 32, i.e. ±1 step; status bar: Displayed: 21).* The large ~37.6 ms timing advance was therefore calculated by the UE itself, and the gNB only made small corrections.



### Step 3: Separate protocol differences from parameter differences — 5 points

Answer briefly below your table:

1. Which rows of your table are differences in the RRC/MAC procedure itself, and which are only differences in parameters, timing, or the radio channel? Justify each answer in one sentence.
2. Both labs end at `RRC_CONNECTED`. Does the state mean the same thing in both? State what it proves and what it does not prove in each case.

**Answers**

1. Separation of the six rows:
   - Message sequence and message names: no difference, because the four-step Random Access and RRC Setup use the same messages in the same order in both labs.
   - System information the UE must read: difference in the procedure itself, because the NTN UE must acquire a new RRC message (SIB19, scheduled through new SIB1 fields) before it may access the cell, a step that terrestrial NR does not have.
   - Timing relationship between Msg2 and Msg3: only a parameter/timing difference, because the same scheduling rule (k2 + Δ) is used and only an extra offset K_offset = 40 slots from SIB19 is added so that Msg3 can still be sent after a round trip of about 37.6 ms.
   - Number of Msg1 transmissions: only a radio channel/run difference, because retransmitting a preamble after a missing RAR is normal four-step Random Access behaviour in both labs (`preambleTransMax: n10` in both SIB1s), not a protocol change.
   - Source of the timing advance: difference in the procedure itself, because the NTN UE runs a new step that calculates and applies its own timing advance from SIB19 before Msg1, while the RAR TA and the TA MAC CE are still used in the same way but only for small corrections.
   - Final RRC state: no difference, because both labs end in NR_RRC_CONNECTED after RRCSetup is applied.
2. The core meaning is the same in both labs: the UE applied RRCSetup, SRB1 exists and the UE can exchange dedicated signalling with the gNB (Lab 5 UE log L90, Lab 6 UE log L121). In both cases it proves only the RRC connection between the UE and the gNB; it does not prove 5GC Registration or PDU Session establishment.
   - Lab 5: registration did complete afterwards, but this is proven by other lines (Registration Accept at Lab 5 UE log L150, PDU Session request at L156), not by RRC_CONNECTED.
   - Lab 6: there is no downlink NAS after RRCSetupComplete and no Registration Accept, and the gNB had no AMF (gNB log L857), so registration did not complete even though the RRC state is the same.
   - What NTN adds: staying usefully connected depends on the satellite information. The Lab 6 UE read SIB19 again about every 2.56 s (UE log L137, L157, L176) because it is valid for only 5 s (T430, L97), and it kept adjusting its TA (`TA_COMMAND 32/30`, L174, L188); in Lab 5 the timing never changed (all TA commands were 31). So in NTN, RRC_CONNECTED also relies on the UE holding a valid SIB19 and keeping uplink synchronization with a moving satellite; if SIB19 expires, the UE loses uplink synchronization.


## 11. Total

| Task | Points |
|---|---:|
| Task 1: LEO channel and initial synchronization | 15 |
| Task 2: NR and NTN system information | 20 |
| Task 3: Random Access | 20 |
| Task 4: RRC Connection Setup | 20 |
| Task 5: Complete procedure and comparison with terrestrial NR | 25 |
| **Total** | **100** |
