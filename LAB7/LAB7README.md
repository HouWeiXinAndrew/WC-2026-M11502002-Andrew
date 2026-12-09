# Lab 7: O-RAN Near-RT RIC and xApp
 
## 1. Lab Objectives
 
In the earlier 5G labs you connected a UE, a gNB, and the 5G Core. This lab adds
the O-RAN control plane and then uses it to observe live radio measurements.
 
The procedure is:
 
```text
E2 Setup          gNB is discovered by the Near-RT RIC
→ E42 Setup       xApp connects to the RIC and discovers the gNB
→ KPM Subscription  xApp asks for periodic measurements
→ KPM Indication    measurement reports arrive at the xApp
→ Idle / DL / UL    measured values follow the traffic direction
```
 
This lab ends when you have compared KPM values across three traffic
conditions. It does **not** cover RAN control: no xApp in this lab changes the
scheduler or any resource allocation. Task 5 asks you to prove that from your
own evidence.
 
After this lab you should be able to:
 
1. Distinguish the E2 and E42 interfaces, and name which component sits at each end.
2. Prove from both sides that E2 Setup completed.
3. Trace one identity value from the gNB configuration to the RIC and to the xApp.
4. Distinguish an advertised capability, a received measurement, and a control action.
 
## 2. Files Produced in This Lab
 
All four logs come from the same session.
 
| File | Purpose |
|---|---|
| `lab7-artifacts/ric.log` | Near-RT RIC: E2 Setup reception, accepted RAN Functions. |
| `lab7-artifacts/gnb.log` | gNB: E2 Agent initialization, E2 Setup transmission and response. |
| `lab7-artifacts/xapp-hw.log` | Hello World xApp: E42 Setup and E2 node discovery. |
| `lab7-artifacts/xapp-kpm.log` | KPM xApp: subscription and measurement reports. |
 
## 3. Prerequisites
 
This lab follows the default procedures documented by OAI and FlexRIC, so each
tool runs from its own directory: the OAI gNB and UE from
`cmake_targets/ran_build/build`, and the FlexRIC RIC and xApps from
`openair2/E2AP/flexric`.
 
**Every code block starts with `cd ~/openairinterface5g` and walks to the
directory it needs.** Copy each block whole and it will work; do not paste
just one line of it.
 
Logs always go to `lab7-artifacts/` in the OAI root. Because both working
directories are three levels below the root, the log paths inside the blocks
are all `../../../lab7-artifacts/`.
 
### 3.1 Environment requirements
 
The commands in this lab are the standard ones from the OAI and FlexRIC
documentation, but they have specific environment requirements. They do not run
on any Linux distribution as-is.
 
| Item | Requirement | How to check |
|---|---|---|
| Distribution | On OAI's supported list (below) | `cat /etc/os-release` |
| gcc (for building FlexRIC) | **10, 12 or 13; must not be 11** | `gcc --version` |
| CMake | 3.16 or newer | `cmake --version` |
| sudo | Required (package install, FlexRIC install, running gNB/UE) | `sudo -v` |
| Docker and Docker Compose | Required (the Core, and Task 4's iperf3 endpoint) | `docker ps` |
 
### 3.2 environment setup
 
These steps are required once per machine. If someone has already prepared your
environment, confirm each one rather than running it blindly.
 
FlexRIC is a git submodule and is **not** present in a fresh clone:
 
```bash
cd ~/openairinterface5g
git submodule update --init --recursive
ls openair2/E2AP/flexric | head
```
 
The last command must list source files. An empty directory means the submodule
was not initialized and nothing later in this lab will build.
 
Build OAI with the E2 Agent enabled. `-I` installs system packages and is
only needed the first time; omit it on later rebuilds:
 
```bash
cd ~/openairinterface5g/cmake_targets
./build_oai -I -w SIMU --gNB --nrUE --build-e2
```
 
Confirm the E2 Agent was actually compiled in:
 
```bash
cd ~/openairinterface5g
grep '^E2_AGENT' cmake_targets/ran_build/build/CMakeCache.txt
```
 
You must see `E2_AGENT:STRING=ON`.
 
```bash
cd ~/openairinterface5g/openair2/E2AP/flexric
cmake -S . -B build
cmake --build build -j"$(nproc)"
sudo cmake --install build
```
 
### 3.3 Confirm the gNB configuration
 
This lab uses:
 
```text
ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.conf
```
 
Confirm that it contains an `e2_agent` section. A stock OAI checkout does
**not** have one, so this block may need to be added:
 
```bash
cd ~/openairinterface5g
grep -n -A 4 'e2_agent' ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.conf
```
 
The expected content is:
 
```conf
e2_agent = {
  near_ric_ip_addr = "127.0.0.1";
  sm_dir = "/usr/local/lib/flexric/";
};
```
 
Do not use `gnb.sa.band78.106prb.rfsim.flexric.conf`. Its Core-network settings
and its RIC address do not match this teaching environment.
 
### 3.4 Confirm the UE identity matches the Core
 
Tasks 3 to 5 need a UE with a PDU session, so the UE credentials must match a
subscriber provisioned in your Core database. Check `ue.conf`:
 
```bash
cd ~/openairinterface5g
grep -n -A 5 'uicc0' targets/PROJECTS/GENERIC-NR-5GC/CONF/ue.conf
```
 
The IMSI, key, and OPc must match the subscriber your Core was provisioned
with. If they do not, the UE will reach `RRC_CONNECTED` but will never obtain
`oaitun_ue1`, and no UE-level KPM report will contain useful values.
 
## 4. Start the System and Collect Data
 
### 4.1 Create the output directory
 
```bash
cd ~/openairinterface5g
mkdir -p lab7-artifacts
```
 
Writing logs here, rather than to `/tmp`, avoids a common mistake: both the
gNB and the UE run under `sudo`, so the log files they create are owned by
root. If you later write to the same path without `sudo` (for example,
re-running a command and forgetting to add it), the write will fail with a
permission error.
 
Start the components in this order. Each terminal stays running.
 
```text
Core (already running) → Terminal A: RIC → Terminal B: gNB
→ Terminal C: UE → Terminal D: xApps → Terminal E: iperf3
```
 
### 4.2 Terminal A: Near-RT RIC
 
From the `openair2/E2AP/flexric` directory:
 
```bash
cd ~/openairinterface5g/openair2/E2AP/flexric
stdbuf -oL -eL ./build/examples/ric/nearRT-RIC \
  2>&1 | tee ../../../lab7-artifacts/ric.log
```
 
### 4.3 Terminal B: gNB with E2 Agent
 
Open a new terminal, go to `cmake_targets/ran_build/build`, then run:
 
```bash
cd ~/openairinterface5g/cmake_targets/ran_build/build
sudo -E env RFSIMULATOR=server stdbuf -oL -eL ./nr-softmodem \
  -O ../../../ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.conf \
  --rfsim \
  --gNBs.plmn_list.mcc 208 \
  --gNBs.plmn_list.mnc 95 \
  --gNBs.tracking_area_code 40960 \
  --gNBs.amf_ip_address.ipv4 192.168.70.132 \
  --gNBs.NETWORK_INTERFACES.GNB_IPV4_ADDRESS_FOR_NG_AMF 192.168.70.129 \
  --gNBs.NETWORK_INTERFACES.GNB_IPV4_ADDRESS_FOR_NGU 192.168.70.129 \
  2>&1 | tee ../../../lab7-artifacts/gnb.log
```
 
The PLMN, TAC and AMF address in the configuration file are OAI's own CI values
and do not match this course's core, so they are overridden on the command line.
Match these to your own core rather than copying them:
 
| Parameter | Value in the file | This course's core |
|---|---|---|
| MCC / MNC | 208 / 99 | 208 / 95 |
| TAC | 1 | 40960 |
| AMF address | 192.168.71.132 | 192.168.70.132 |
| gNB's own address | 192.168.71.140 | 192.168.70.129 |
 
Do not override `gNB_ID = 0xe00`; Task 1 uses it.
 
> The numbers in the "This course's core" column above are only valid for this
> particular course's Core. If you are running this lab against your own Core,
> or the Core has been rebuilt since the last session, re-check the AMF
> address and the gNB's own address yourself (usually found in the Core's
> configuration, or with `docker inspect`). Do not copy the numbers in this
> guide.
 
Wait until the gNB reports that the E2 Setup Response was received before
continuing.
 
> If you restart the RIC at any point, restart the gNB afterwards. The gNB
> sends its E2 Setup Request only at startup, so a new RIC process will not
> know about an already-running gNB.
 
### 4.4 Terminal C: NR UE
 
The gNB computes the UE's center frequency from its configuration file at
startup and prints it to its own log. **Check this line first — do not copy
any number that has appeared anywhere in this guide.** The value comes from
the configuration file's `absoluteFrequencySSB`, and it will be different if
you use a different configuration file or a different PRB/band setting:
 
```bash
cd ~/openairinterface5g
grep 'Command line parameters for OAI UE' lab7-artifacts/gnb.log
```
 
You should see a line like this:
 
```text
[GNB_APP] Command line parameters for OAI UE: -C 3319680000 -r 106 --numerology 1 --band 78 --ssb 516
```
 
Copy the number after `-C` and use it in place of `<FROM_GNB_LOG>` below, then
open a new terminal, go to `cmake_targets/ran_build/build`, and run:
 
```bash
cd ~/openairinterface5g/cmake_targets/ran_build/build
sudo -E RFSIMULATOR=127.0.0.1 stdbuf -oL -eL ./nr-uesoftmodem \
  -O ../../../targets/PROJECTS/GENERIC-NR-5GC/CONF/ue.conf \
  --rfsim -r 106 --numerology 1 --band 78 -C <FROM_GNB_LOG> \
  2>&1 | tee ../../../lab7-artifacts/ue.log
```
 
### 4.5 Confirm the UE has a PDU session
 
In Terminal E:
 
```bash
ip -br addr show oaitun_ue1
```
 
Record the UE IP address. Without this interface, Task 4 cannot be completed.
 
**Recorded:** UE IP address = **10.0.0.2** (`oaitun_ue1  UNKNOWN  10.0.0.2/24`).
`ping -I oaitun_ue1 -c 4 192.168.70.135` returned 4/4 replies (about 37 ms), so the PDU session was carrying user data.
 
## 5. Submission Format
 
For every item, submit the screenshot **and** a short explanation.
 
## 6. Task 1: E2 Setup and gNB Identity — 25 points
 
### Step 1: Read the configured identity — 8 points
 
```bash
cd ~/openairinterface5g
grep -nE 'gNB_ID|mcc =|mnc =|near_ric_ip_addr|sm_dir' ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.conf
```
 
Complete the table:
 
```text
gNB_ID (hexadecimal) = 0xe00                      (config line 11)
MCC = 208    MNC = 99                             (config line 20, value written in the file)
Near-RT RIC IP = 127.0.0.1                        (config line 247)
SM library path = /usr/local/lib/flexric/         (config line 248)
```
 
The gNB ID is hexadecimal, but the RIC and xApp print it in decimal. Convert it
and include the command and its output in your report:
 
```bash
printf '%d\n' 0xVALUE
```
 
**My command and output:**
 
```text
$ printf '%d\n' 0xe00
3584
```
 
```text
gNB_ID in decimal = 3584
```
 
Briefly answer: how do a hexadecimal gNB ID and a decimal RIC Node ID identify
the same gNB?
 
**Evidence:**
 
![T1S1_config_identity](https://hackmd.io/_uploads/SyCa2E8eQx.png)

 
**Answer:** They are the same number written in two bases: 0xe00 = 14 × 16² = 3584.
The configuration file writes `gNB_ID` in hexadecimal. The gNB sends this value as its
Global gNB ID in the E2 Setup Request, and FlexRIC prints the same integer in decimal.
Only the notation differs, so Node ID 3584 refers to the gNB configured with 0xe00.
 
**Note on the PLMN:** the file contains `mcc = 208; mnc = 99` (line 20), which are OAI's CI
defaults. My Core (`~/oai-cn5g/conf/config.yaml`) uses MCC 001 / MNC 01 and TAC 1, so, as
Section 4.3 instructs, I matched the gNB to my own Core on the command line with
`--gNBs.[0].plmn_list.[0].mcc 001`, `--gNBs.[0].plmn_list.[0].mnc 01` and
`--gNBs.[0].tracking_area_code 1`. The `--gNBs.plmn_list.mcc` form was rejected by this OAI
version as an unknown option, because list entries need an index such as `[0]`.
`gnb.log` line 100 (`mcc = 1 mnc = 1 mnc_digit = 2 nb_id = 3584`) and `ric.log` line 27
(`PLMN   1. 1`) confirm that the gNB used the overridden PLMN. `gNB_ID` was not overridden.
 

 
### Step 2: gNB-side evidence — 8 points
 
```bash
cd ~/openairinterface5g
grep -naEi 'E2 NODE|E2 AGENT|E2.?SETUP' lab7-artifacts/gnb.log
```
 
Find and record:
 
```text
E2 Agent initialization: RIC address and port = 127.0.0.1 : 36421   (gnb.log line 102)
Line showing E2 SETUP-REQUEST tx = line 138
Line showing E2 SETUP RESPONSE rx = line 139
```
 
Submit one screenshot showing both the `tx` and the `rx` line. Briefly answer:
from the gNB's point of view, what do `tx` and `rx` mean here?
 
**Evidence:**
 
![T1S2_gnb_E2setup](https://hackmd.io/_uploads/HyQ1T4LgXx.png)

 
**Answer:** `tx` (transmit) at line 138 means the gNB's E2 Agent **sent** the E2 Setup
Request to the Near-RT RIC at 127.0.0.1:36421. `rx` (receive) at line 139 means the gNB
**received** the E2 Setup Response back from the RIC. Line 140 shows that both carry
Transaction ID 0, so the response answers that specific request.
 

 
### Step 3: RIC-side evidence and why both sides are needed — 9 points
 
```bash
cd ~/openairinterface5g
grep -naEi 'E2[ _-]SETUP[ _-]REQUEST|Accepting RAN function' lab7-artifacts/ric.log
```
 
Record:
 
```text
RIC E2 SETUP-REQUEST rx = line 27
PLMN reported by the RIC = 1.1 (MCC 001 / MNC 01)
Node ID reported by the RIC = 3584
RAN type reported by the RIC = ngran_gNB
One accepted RAN Function = ID 2, ORAN-E2SM-KPM (line 28)
```
 
**Evidence:**
 
![T1S3_ric_E2setup](https://hackmd.io/_uploads/r1xgp4UeQg.png)

 
Line 27 is the gNB used for the whole lab. Line 16 (`PLMN 208.99`) is from my first gNB
start, whose command-line overrides were rejected, so it briefly registered with the file's
PLMN before it exited.
 
Complete this table:
 
| E2 Setup event | Which log proves it | What it establishes |
|---|---|---|
| gNB transmits E2 Setup Request | `gnb.log` line 138: `E2 SETUP-REQUEST tx` | The E2 Agent started and sent its registration to the RIC. This only proves that it was sent. |
| RIC receives E2 Setup Request | `ric.log` line 27: `E2 SETUP-REQUEST rx from PLMN 1. 1 Node ID 3584 RAN type ngran_gNB` | The request reached the RIC, and the RIC decoded the gNB's identity correctly. |
| RIC accepts advertised RAN Function(s) | `ric.log` lines 28–35: `Accepting RAN function ID 2 … ORAN-E2SM-KPM`, ID 3 RC, IDs 142–148 | The RIC accepted the capabilities the gNB advertised, including KPM (ID 2). |
| gNB receives E2 Setup Response | `gnb.log` line 139: `E2 SETUP RESPONSE rx` | The RIC's answer reached the gNB, so the handshake is complete on both sides. |
 
Briefly answer:
 
1. Does the Node ID in the RIC log match the decimal value you computed in
   Step 1? What does that match prove?
2. Why is the gNB-side `tx` line alone not sufficient to prove that E2 Setup
   completed?
 
**Answers:**
 
1. Yes. The RIC reports Node ID 3584 (`ric.log` line 27), which equals 0xe00 from the
   configuration file (line 11) converted to decimal. This proves that the E2 node registered
   at the RIC is the gNB I configured, and that its identity was carried correctly from the
   configuration file, through the E2 Setup Request, to the RIC.
2. `tx` only shows that the gNB sent the request. It does not show that the message arrived
   (the RIC could be down, the IP or port could be wrong, or the message could be lost), or that
   the RIC accepted it (the RIC could answer with an E2 Setup Failure). E2 Setup is a
   request/response handshake, so completion needs evidence from both ends: the RIC's `rx` and
   `Accepting RAN function` lines (`ric.log` 27–35) and the gNB's `E2 SETUP RESPONSE rx`
   (`gnb.log` 139).
 

 
## 7. Task 2: E42 Setup and E2 Node Discovery — 15 points
 
Open Terminal D, go to `openair2/E2AP/flexric`, then build and run the Hello
World xApp:
 
```bash
cd ~/openairinterface5g/openair2/E2AP/flexric
cmake --build build --target xapp_hw -j"$(nproc)"
 
./build/examples/xApp/c/helloworld/xapp_hw \
  2>&1 | tee ../../../lab7-artifacts/xapp-hw.log
```
 
Submit **one** screenshot of the xApp output containing all four items below.
Highlight each one.
 
| Required item in the screenshot | Points |
|---|---:|
| E42 Setup Request transmission and E42 Setup Response reception | 4 |
| The line reporting the number of connected E2 nodes | 3 |
| The `E2 node 0 info` line, including PLMN and RAN type | 3 |
| The line listing supported RAN Function IDs | 2 |
 
**Evidence:**
 
![T2_xapp_hw_highlighted](https://hackmd.io/_uploads/r1rba4UgXl.png)

 
Record:
 
```text
Connected E2 nodes = 1                                              (xapp-hw.log line 25)
nb_id reported by the xApp = 3584                                   (xapp-hw.log line 26)
Supported RAN Function IDs = 2, 3, 142, 143, 144, 145, 146, 148    (xapp-hw.log line 27)
```
 
Briefly answer below the screenshot:
 
1. Does the xApp `nb_id` match the RIC Node ID from Task 1? Which three places
   does this one configured value now appear in?
2. The xApp connects to the RIC, not to the gNB. Why? Name the interface at
   each end.
 
**Answers:**
 
1. Yes. The xApp reports `nb_id 3584`, the same as the RIC's Node ID 3584. The one configured
   value appears in three places:
    1. gNB configuration: `gNB_ID = 0xe00` (config line 11)
    2. Near-RT RIC: `Node ID 3584` (`ric.log` line 27)
    3. xApp: `E2 node 0 info: nb_id 3584` (`xapp-hw.log` line 26)
 
   The PLMN (1/1) and the RAN Function list (2, 3, 142–148) also match between the RIC
   (`ric.log` 27–35) and the xApp.
2. In the O-RAN architecture, the gNB talks only to the Near-RT RIC, and xApps run on top of
   the RIC. The RIC keeps the list of registered E2 nodes and their RAN Functions, and routes
   subscriptions and reports between xApps and gNBs. Many xApps can therefore share one E2
   connection, and the gNB does not need to know which xApps exist.
    - **E2 interface:** gNB (E2 Agent) ↔ Near-RT RIC, port 36421 (`gnb.log` line 102).
    - **E42 interface:** xApp ↔ Near-RT RIC (FlexRIC iApp), port 36422. Evidence:
      `xapp-hw.log` lines 22–23 (`E42 SETUP-REQUEST tx` / `E42 SETUP-RESPONSE rx`) and
      `ric.log` lines 36–37 (`[iApp]: E42 SETUP-REQUEST rx` / `E42 SETUP-RESPONSE tx`).
 
   The xApp learned about the gNB from the RIC's E42 Setup Response, without contacting the
   gNB directly.
 

 
## 8. Run One KPM Measurement Session (data collection, not graded)
 
Task 3 and Task 4 both analyse the **same log**, produced by the single run in
this section. Collect the data first, then answer the questions.
 
### 8.1 Build the KPM monitoring xApp
 
```bash
cd ~/openairinterface5g/openair2/E2AP/flexric
cmake --build build --target xapp_kpm_moni -j"$(nproc)"
```
 
### 8.2 Prepare the traffic generator
 
In Terminal E, start the iperf3 server inside the external DN container and find
its current address:
 
```bash
docker exec -d oai-ext-dn iperf3 -s
docker exec oai-ext-dn ss -lntp | grep 5201
 
EXT_DN_IP=$(docker inspect -f \
  '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' oai-ext-dn)
echo "$EXT_DN_IP"
```
 
`LISTEN` on port `5201` means the server is ready. Do not assume a fixed
address: the container may receive a different IP after a Core restart. Use the
value `echo` printed in every command below.
 
Then store the UE address in a variable as well. The UE must already be
running with an `oaitun_ue1` interface, from Sections 4.4 and 4.5:
 
```bash
UE_IP=$(ip -br addr show oaitun_ue1 | awk '{print $3}' | cut -d/ -f1)
echo "$UE_IP"
```
 
```text
External DN IP = 192.168.70.135
UE IP = 10.0.0.2
```
 
> **Both variables exist only in the terminal that set them.** The `iperf3`
> commands in Section 8.3 must run in that **same terminal** (Terminal E). If
> you switch terminals, or see `Unable to connect to server`, check with
> `echo "$UE_IP" "$EXT_DN_IP"` and re-run the two commands above if needed.
 
### 8.3 Run the 100-second measurement
 
In Terminal D, start the KPM xApp:
 
```bash
cd ~/openairinterface5g/openair2/E2AP/flexric
 
XAPP_DURATION=100 stdbuf -oL -eL \
  ./build/examples/xApp/c/monitor/xapp_kpm_moni \
  2>&1 | tee ../../../lab7-artifacts/xapp-kpm.log
```
 
Then follow this timeline in Terminal E:
 
| Time after the xApp starts | Action | Sample |
|---|---|---|
| 0 – 15 s | Do nothing | **Idle** |
| about 15 s | `iperf3 -B $UE_IP -c $EXT_DN_IP -R -t 30` | **DL** |
| when it finishes | wait a few seconds | — |
| about 55 s | `iperf3 -B $UE_IP -c $EXT_DN_IP -t 30` | **UL** |
| until 100 s | let the xApp finish | — |
 
`-R` is reverse mode: the external DN sends data to the UE, which is
**downlink**. Without `-R`, the UE sends to the external DN, which is
**uplink**.
 
**Save both iperf3 summaries**; Task 4 needs them.
 
### 8.4 Searching the log afterwards
 
```bash
cd ~/openairinterface5g
grep -n 'SUBSCRIPTION' lab7-artifacts/xapp-kpm.log
grep -n -A 10 'UE ID type' lab7-artifacts/xapp-kpm.log | less
```
 
> Run this section once. If something goes wrong and you need to repeat it,
> **redo 8.2 and 8.3 together**, not just the xApp, or the three conditions
> will not line up in time. Rename the old
> `lab7-artifacts/xapp-kpm.log` first so the two runs do not mix.
 
## 9. Task 3: KPM Subscription and Indication — 20 points
 
This task analyses `lab7-artifacts/xapp-kpm.log`, produced in Section 8.
 
### Step 1: Subscription evidence — 10 points
 
Find lines equivalent to:
 
```text
[xApp]: E42 RIC SUBSCRIPTION REQUEST tx RAN_FUNC_ID 2 ...
[xApp]: SUBSCRIPTION RESPONSE rx
```
 
Record:
 
```text
RAN_FUNC_ID used = 2                                 (xapp-kpm.log lines 27 and 30)
Which Service Model is that ID? = ORAN-E2SM-KPM     (ric.log line 28)
```
 
Submit one screenshot containing both lines. Seeing more than one
request/response pair is normal: the example xApp subscribes to more than one
report style.
 
Briefly answer: in Task 1 the RIC accepted this RAN Function during E2 Setup.
What does the subscription here add that E2 Setup did not already prove?
 
**Evidence:**
 
![T3S1_subscription](https://hackmd.io/_uploads/rJFXpN8xXx.png)

 
There are two request/response pairs (`RIC_REQ_ID 1` at lines 27–28 and `RIC_REQ_ID 2` at
lines 30–31) because the example xApp subscribes to two report styles. Lines 4633–4636 show
both subscriptions being deleted when the xApp finished.
 
**Answer:** E2 Setup (`ric.log` line 28) only proved **capability**: the gNB advertised that
it can provide KPM (RAN Function 2), and the RIC accepted that. No one had asked for any data
yet. The subscription (`xapp-kpm.log` lines 27–28) shows that **a specific xApp asked for
specific measurements** from this gNB (which KPIs, which report style, and a 1 s period), and
that the gNB **accepted** the request through the RIC with a Subscription Response. A
reporting job is now active, but this still does not prove that any data has arrived.
 

 
### Step 2: KPM Indication evidence — 10 points
 
Find one **UE-level** report containing:
 
```text
KPM ind_msg ...
UE ID type = ...
DRB.UEThpDl = ...
DRB.UEThpUl = ...
```
 
The xApp also prints long reports beginning with `CARR.PDSCHMCSDist[...]`.
Those are cell-level MCS-distribution reports. They are valid KPM data, but do
not use them for this lab.
 
Submit one screenshot showing `KPM ind_msg` and at least two KPI values.
Briefly answer:
 
1. What does the arrival of a KPM Indication prove that a Subscription
   Response alone does not?
2. Which two KPI values did you pick, and what does each measure?
 
**Evidence:**
 
![T3S2_kpm_indication](https://hackmd.io/_uploads/BkOE6N8eXl.png)

 
**Answers:**
 
1. A Subscription Response only means the request was **accepted**. A KPM Indication proves
   that **measurement data is actually flowing**: the gNB is measuring, encoding the reports and
   sending them through the RIC to the xApp. In my run, 100 UE-level indications arrived about
   1 s apart (#1 to #199), and their values changed with the traffic I generated.
2. - **`DRB.UEThpDl`** (35,813.29 kbps in report #61) is the **downlink throughput of this UE**,
     measured at the data radio bearer level: the rate at which user data was delivered to the
     UE during the reporting period.
   - **`RRU.PrbTotDl`** (42% in report #61) is the **share of the cell's downlink Physical
     Resource Blocks** that were used during the period, i.e. how much of the DL radio capacity
     was occupied.
 
   One measures how much data moved, the other how much radio resource it cost.
 
Note: the `latency` field (e.g. `1796779254844097 [μs]`) is far too large to be a real latency,
so I did not interpret it. Consecutive UE-level reports differ by about 1,000,000 μs, which
confirms the 1-second reporting period.
 

 
## 10. Task 4: Idle, DL and UL Comparison — 25 points
 
All three samples come from the **one** xApp run in Section 8, so the
subscription and the reporting period are identical across them.
 
### Step 1: The three-condition table — 10 points
 
Select one representative UE-level report per condition and complete:
 
| Condition | `DRB.UEThpDl` | `DRB.UEThpUl` | `RRU.PrbTotDl` | `RRU.PrbTotUl` | Report number |
|---|---:|---:|---:|---:|---:|
| Idle | 0.00 kbps | 0.00 kbps | 0 % | 4 % | #21 (line 494) |
| DL (`-R`) | 35,813.29 kbps | 408.73 kbps | 42 % | 40 % | #61 (line 1414) |
| UL (no `-R`) | 427.12 kbps | 29,111.79 kbps | 1 % | 99 % | #121 (line 2794) |
 

 
**Evidence:**
 
![T4S1_three_reports](https://hackmd.io/_uploads/SywBaNLxXl.png)

 
**How the report numbers map to the three conditions.** Odd-numbered reports are UE-level
reports and even-numbered ones are the cell-level `CARR.PDSCHMCSDist` reports (two
subscriptions, one report each per second). Each representative report was taken from the
middle of its phase:
 
| Phase | Clock time (`timeline.txt`) | UE-level reports |
|---|---|---|
| xApp start | 01:50:18 | #1 |
| Idle | until 01:50:35 | #3 – #29 |
| DL (`-R`) | 01:50:35 – 01:51:06 | #31 – #91 |
| UL (no `-R`) | 01:51:14 – 01:51:45 | #107 – #169 |
 
**Supporting averages over each whole phase:**
 
| Phase (UE-level reports) | Avg `DRB.UEThpDl` | Avg `DRB.UEThpUl` | Avg `RRU.PrbTotDl` | Avg `RRU.PrbTotUl` |
|---|---:|---:|---:|---:|
| Idle #3–#29 (14 reports) | 0 kbps | 0 kbps | 0 % | 4 % |
| DL #33–#89 (29 reports) | 33,086 kbps | 386 kbps | 40.7 % | 40.0 % |
| UL #109–#167 (30 reports) | 347 kbps | 26,997 kbps | 1.0 % | 98.7 % |
 
### Step 2: Downlink evidence — 6 points
 
Submit one screenshot of a UE-level KPM report taken during the DL run, plus
the matching iperf3 summary. Briefly explain which values show that the
direction is downlink.
 
**Evidence:**
 
![T4S2_DL](https://hackmd.io/_uploads/H14Up4IeXl.png)

 
![T4S2_iperf_dl](https://hackmd.io/_uploads/SkovpELeQl.png)

 
**Answer:** `DRB.UEThpDl` rose from 0 (idle) to 35,813 kbps (about 35.8 Mbps), and
`RRU.PrbTotDl` from 0% to 42%, while `DRB.UEThpUl` stayed small at 409 kbps. The data was
flowing **towards** the UE, which matches iperf3 in reverse mode (`-R`): the external DN sent
and the UE received 112 MBytes at **31.2 Mbits/sec** (receiver line). The small UL value is
the TCP acknowledgements the UE sends back.
 
### Step 3: Uplink evidence — 6 points
 
Submit one screenshot of a UE-level KPM report taken during the UL run, plus
the matching iperf3 summary. Briefly explain which values show that the
direction is uplink.
 
**Evidence:**
 
![T4S3_UL](https://hackmd.io/_uploads/HksdT4LlQg.png)

 
![T4S3_iperf_ul](https://hackmd.io/_uploads/BJVtaN8xQx.png)

 
**Answer:** `DRB.UEThpUl` rose from 0 to 29,112 kbps (about 29.1 Mbps), and `RRU.PrbTotUl`
from 4% to 99%, meaning almost all uplink radio resources were in use. At the same time
`DRB.UEThpDl` fell to 427 kbps and `RRU.PrbTotDl` to 1%. The data was flowing **from** the UE,
which matches iperf3 without `-R`: the UE sent 94.2 MBytes to the external DN at
**25.8 Mbits/sec** (receiver line).
 
### Step 4: Comparison — 3 points
 
Compare the three rows. State which KPI changed most clearly in each direction.
 
Two results are expected and are not errors:
 
- Values in the opposite direction are not zero. TCP acknowledgements, HARQ
  feedback and control signalling all use the other direction.
- UL throughput is lower than DL. This gNB uses a TDD configuration with more
  downlink than uplink resources.
 
Do not expect the KPM throughput and the iperf3 throughput to be numerically
equal. They are measured at different layers over different time windows.
 
**Answer:**
 
- **Clearest KPI per direction:** for DL, `DRB.UEThpDl` (0 → 35,813 kbps in #61; 33,086 kbps
  on average). For UL, `RRU.PrbTotUl` (4% → 99% in #121; 98.7% on average), together with
  `DRB.UEThpUl` (0 → 29,112 kbps; 26,997 kbps on average). Each traffic direction mainly
  changed the KPIs of its own direction.
- **Opposite direction is not zero (expected):** during DL, UL throughput was about 0.4 Mbps;
  during UL, DL throughput was about 0.35 Mbps. These are TCP acknowledgements and signalling.
  UL PRB usage was about 40% during DL even though UL throughput was small: a likely reason is
  that the frequent small ACK packets each need their own uplink grant. Even when idle,
  `RRU.PrbTotUl` stayed at 4% from small periodic uplink allocations.
- **UL is lower than DL (expected):** iperf3 measured 31.2 Mbps DL vs 25.8 Mbps UL, and KPM
  measured about 33.1 vs 27.0 Mbps on average. The PRB values show why: UL used about 99% of
  its PRBs and was limited by radio resources, while DL used only about 41% and still had
  spare capacity. This fits a TDD configuration with more DL than UL resources.
- **KPM vs iperf3:** KPM is slightly higher (33.1 vs 31.2 Mbps DL, 27.0 vs 25.8 Mbps UL). KPM is
  measured at the gNB's radio bearer layer with 1-second windows, while iperf3 measures TCP
  payload averaged over 30 s, including the slow-start ramp-up.
- **Anomalies not used:** report #1 shows about 150 Mbps in both directions while idle
  (an invalid first measurement window), and report #166 shows `RRU.PrbTotUl = 103%`
  (a counting or window-length artifact).
 
## 11. Task 5: Assemble the Procedure and Find Its Boundary — 15 points
 
### Step 1: Draw the full MSC — 7 points
 
Draw a Message Sequence Chart with **three** lifelines, in this order:
 
```text
KPM xApp        Near-RT RIC        gNB (E2 Agent)
```
 
Include these messages in the correct order and direction:
 
1. E2 Setup Request
2. E2 Setup Response
3. E42 Setup Request
4. E42 Setup Response
5. RIC Subscription Request (RAN_FUNC_ID 2)
6. RIC Subscription Response
7. RIC Indication carrying a KPM report (mark that it repeats periodically)
 
Label every message with your own evidence: a log file and a line number.
You may draw by hand or use Mermaid, draw.io, or another tool.
 

 ![Lab7_MSC](https://hackmd.io/_uploads/ryt0RVLxQe.png)

**My MSC:**
 

 
| # | Message | Direction | Evidence (log file : line) |
|---|---|---|---|
| 1 | E2 Setup Request | gNB → RIC | `gnb.log`:138 (tx), `ric.log`:27 (rx) |
| 2 | E2 Setup Response | RIC → gNB | `ric.log`:28–35 (RAN Functions accepted), `gnb.log`:139 (rx) |
| 3 | E42 Setup Request | KPM xApp → RIC | `xapp-kpm.log`:23 (tx), `ric.log`:39 (rx) |
| 4 | E42 Setup Response | RIC → KPM xApp | `ric.log`:40 (tx), `xapp-kpm.log`:24 (rx) |
| 5 | RIC Subscription Request (RAN_FUNC_ID 2) | xApp → RIC → gNB | `xapp-kpm.log`:27, 30 (tx, RIC_REQ_ID 1, 2); `ric.log`:42, 43 (tx); `gnb.log`:12040, 12042 (rx, RIC_REQ_ID 1021, 1022) |
| 6 | RIC Subscription Response | gNB → RIC → xApp | `xapp-kpm.log`:28, 31 (rx); 29, 32 (`Successfully subscribed to RAN_FUNC_ID 2`) |
| 7 | RIC Indication (KPM report), repeats every 1 s | gNB → RIC → xApp | `xapp-kpm.log`:34 (#1) … 1414 (#61) … 2794 (#121) … 4599 (#200) |
 
Messages 5–7 pass through the RIC in two hops (E42 on the xApp side, E2 on the gNB side). The
RIC renumbers the subscriptions: the xApp uses `RIC_REQ_ID 1, 2`, but the gNB receives
`1021, 1022`. The gNB and RIC do not print the Subscription Response or the Indications; their
arrival in `xapp-kpm.log` proves they passed through.
 
### Step 2: Separate capability, data and control — 5 points
 
Complete this table. Every row needs a specific log line as evidence.
 
| Claim | True in this lab? | Your evidence |
|---|---|---|
| The gNB supports the KPM Service Model | Yes | `ric.log`:28 `Accepting RAN function ID 2 with def = ORAN-E2SM-KPM`; also `xapp-hw.log`:27 lists ID 2 |
| The RIC knows this gNB exists | Yes | `ric.log`:27 `E2 SETUP-REQUEST rx from PLMN 1. 1 Node ID 3584 RAN type ngran_gNB`; also `xapp-hw.log`:25 `Connected E2 nodes = 1` |
| An xApp receives KPM measurements from this gNB | Yes | `xapp-kpm.log`:1414 `61 KPM ind_msg` with `xapp-kpm.log`:1420 `DRB.UEThpDl = 35813.29 [kbps]` |
| An xApp changed the gNB scheduler | No | No RIC Control Request in any log: `grep -aic 'CONTROL'` = 0 for `gnb.log`, `ric.log`, `ue.log`, `xapp-hw.log`, `xapp-kpm.log`; the only subscriptions are to RAN_FUNC_ID 2, KPM (`xapp-kpm.log`:27, 30) |
 
### Step 3: The message that never appeared — 3 points
 
On your MSC from Step 1, mark the position where a **RIC Control Request**
would appear if an xApp were controlling the gNB. Use a dashed arrow or a note
to show that it did not occur in your run.
 
Briefly answer: which log line proves that KPM data reached the xApp, and which
**absent** event proves that no RAN control took place? Explain why the absence
of that event is legitimate evidence in this lab.
 
**Evidence:**
 
The dashed red arrows on the MSC in Step 1 mark where the RIC Control Request would appear
(xApp → RIC → gNB, after the indications start). It did not occur in my run.
 
![T5S3_no_control](https://hackmd.io/_uploads/BkpjpV8xme.png)

 
**Answer:**
 
- **KPM data reached the xApp:** `xapp-kpm.log` line 1414 (`61 KPM ind_msg`) with line 1420
  (`DRB.UEThpDl = 35813.29 [kbps]`). This is one of 200 RIC Indications received between line 34
  (#1) and line 4599 (#200).
- **The absent event:** the **RIC Control Request**. To change the scheduler, an xApp would have
  to send a RIC Control Request, using the RC Service Model (RAN Function 3), through the RIC to
  the gNB's E2 Agent. No log contains such a message: `grep -aic 'CONTROL'` returns 0 in all
  five logs.
- **Why the absence is legitimate evidence:**
    1. Logging works for this kind of message. In the same session, every other E2/E42
       procedure was logged on both sides, including Subscription Delete (`ric.log` 44–49,
       `gnb.log` 13028–13029). A control procedure would have been logged the same way.
    2. The logs cover the whole session, recorded continuously with `tee` from RIC and gNB
       startup until the xApp ended.
    3. The xApp had no means to control: it only subscribed to RAN Function 2 (KPM), which is a
       read-only monitoring Service Model. RC (RAN Function 3) was advertised (`ric.log` 29)
       but never used.
    4. The KPM values changed only when I changed the traffic (idle, DL, UL), as expected from
       passive monitoring.
 
## 12. Total
 
| Task | Points |
|---|---:|
| Task 1: E2 Setup and gNB identity | 25 |
| Task 2: E42 Setup and E2 node discovery | 15 |
| Task 3: KPM subscription and indication | 20 |
| Task 4: Idle, DL and UL comparison | 25 |
| Task 5: Full procedure and its boundary | 15 |
| **Total** | **100** |
 
## 13. Clean Up
 
Stop the components in reverse order: xApp, UE, gNB, RIC. The Core may stay
running.
 
## 14. When It Doesn't Work: Problems Caused by Environment Differences
 
The commands in this lab are the standard ones from OAI and FlexRIC
documentation, and should run as-is in a clean environment. But if your
machine also has other software installed, the following issues are the most
common. Work through them from top to bottom:
 
1. **gcc version mismatch.** Distributions such as Ubuntu 22.04 ship gcc 11 by
   default, and FlexRIC explicitly rejects gcc-11 (see Section 3.1). Switch
   compiler as described in section 1.1.1 of the FlexRIC README. **After
   switching, you must `rm -rf build` before re-running `cmake`**, or CMake
   will reuse the compiler cached from the previous run and the switch will
   have no effect.
 
2. **A leftover process is holding a port.** This usually happens when a
   previous gNB or UE was not shut down, and the new one fails to start with
   `Address already in use` (typically UDP `2152`). Check for leftover
   processes before starting:
 
   ```bash
   pgrep -af 'nr-softmodem|nr-uesoftmodem'
   ```
 
   If something is still running, stop it with `sudo pkill -f nr-softmodem` /
   `sudo pkill -f nr-uesoftmodem` and try again.
 
3. **The container IP is different from last time.** Docker assigns
   `oai-ext-dn`'s IP (and other containers') at startup, and it can change
   after the Core restarts or the container is rebuilt. This guide already
   handles that with the `$EXT_DN_IP` and `$UE_IP` variables (see Section 8.2),
   but if you split the commands across terminals, the variables will not
   follow you — re-run `echo` to confirm they are still set.
 
4. **`sudo` asks for a password.** On most teaching machines `sudo` is not
   passwordless. Be ready to type your password when starting the gNB, the UE,
   or running `cmake --install`. If a command appears to hang with no output,
   check whether it is waiting for a password rather than assuming it is
   frozen.
 
5. **E2 Setup, E42 Setup, and the KPM subscription all look fine, but
   `ping`/`iperf3` do not work at all.** If your machine also runs other
   software that modifies the Linux routing table, iptables, or nftables rules
   (container networking platforms, VPNs, virtualization environments, and
   similar), downlink packets returning to the host can be routed incorrectly
   instead of being delivered to the local `oaitun_ue1` interface. In this
   case, the control plane (E2/E42/subscription) will look completely normal,
   because none of that traffic uses this path — only the actual user-plane
   data fails. A first check:
 
   ```bash
   ip route get <the UE's IP address>
   ```
 
   If the result does not point to `oaitun_ue1`, or you know the host is
   running other network management tools (Kubernetes, container networking,
   a VPN client, etc.), this usually requires a change to the host's routing
   rules — it is not an OAI or FlexRIC problem. Ask your TA or system
   administrator for help; do not modify the system's routing configuration
   yourself.
 
6. **SELinux/AppArmor blocks a socket or the tun interface.** A few
   distributions enable stricter mandatory access control by default, which
   can prevent the rfsimulator socket from being created, or block creation of
   `oaitun_ue1`. If you see a permission-related `Permission denied` in a log
   even though you are sure you used `sudo`, check `dmesg | grep -i avc` or
   `journalctl -b | grep -i apparmor` for related entries.
