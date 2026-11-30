# COMPLETE SYSTEM ARCHITECTURE & IMPLEMENTATION GUIDE:
## Wireless Physical Layer Key Generation (PKG) with USRP X310 & ZC702 FPGA

---

## 1. Executive Summary & Project Goal

This project implements an end-to-end, real-time **Physical Layer Key Generation (PKG)** and encrypted wireless communication system between two radio nodes: **Alice** (Transmitter/Zynq-accelerated) and **Bob** (Receiver/Transceiver).

### Core Principle: Wireless Channel Reciprocity
In Time-Division Duplexing (TDD) wireless channels operating within the channel coherence time:
$$H_{A \to B}(t) \approx H_{B \to A}(t)$$
Because multipath fading is spatially unique and decorrelates within $\lambda/2$ distance, an eavesdropper (**Eve**) at another location experiences an uncorrelated channel $H_E(t)$. By probing the reciprocal physical channel simultaneously, Alice and Bob independently extract identical channel state information (CSI) and quantize it into matching cryptographic keys **without ever transmitting the key over the air**.

### Key Deliverables:
1. **Bob Node Flowgraph & Controller** (`01_bob/`): Native periodic probe source and a separate receive-only decoder with CRC-32 validation.
2. **Alice Node (3 Execution Modes)**:
   - **Mode 1: Host-Only Baseline** (`02_alice_host_only/`): Pure Python/NumPy 1024-pilot LMS channel estimator.
   - **Mode 2: ZC702 Raw Ethernet (Jumbo Frame)** (`03_alice_zynq_raw_ethernet/`): Offloads 1024-pilot LMS estimation to the Xilinx Zynq-7000 FPGA via Layer-2 Raw Ethernet with 9000-byte MTU.
   - **Mode 3: ZC702 UDP Baseline** (`04_alice_zynq_udp/`): 1,024-pilot RF exchange with a shorter 128-pilot estimation request to the board.
3. **ZC702 Embedded Firmware & Hardware RTL** (`hardware_rtl/`, `zc702_firmware/`): Vitis bare-metal C application handling GEM0 DMA and custom AXI4-Stream 4-tap LMS IP.
4. **Quantization & Crypto Engine** (`common/`): Pilot-based carrier recovery, coarse normalized tap magnitudes, AES-128-CTR, and CRC-32 verification for the laboratory demo.

---

## 2. Mathematical Formulation & Signal Processing

### 2.1. Frame Structure & Protocol Timing
The communication cycle alternates between Channel Probing and Encrypted Data Transmission:
```
Time Axis (TDD Slot) ─────────────────────────────────────────────────────────────►
┌─────────────────────────────────┬──────────────────────────────────────────────┐
│       PHASE 1: PROBING          │         PHASE 2: ENCRYPTED TRANSMISSION      │
├─────────────────────────────────┼──────────────────────────────────────────────┤
│ Bob transmits:                  │ Alice transmits:                             │
│ • Preamble (64 BPSK symbols)    │ • Preamble (64 BPSK symbols)                 │
│ • Pilot (1024 known symbols)    │ • Pilot (1024 known symbols)                 │
│ • Guard (16 samples)           │ • BPSK ciphertext field (320 samples)       │
│                                 │ • Guard (16 samples)                        │
└─────────────────────────────────┴──────────────────────────────────────────────┘
```

Bob's 1,104-sample probe repeats every 100,000 samples (100 ms at 1 MS/s). Alice's reply is 1,424 samples. A 64-symbol preamble is not a 64-symbol pilot.

### 2.2. Least Mean Squares (LMS) Channel Estimation
Channel estimation models the wireless multipath as a 4-tap complex Finite Impulse Response (FIR) filter:
$$h = [h_0, h_1, h_2, h_3]^T \in \mathbb{C}^4$$

#### Formulation (Crucial Fix Verified):
- **Input to Adaptive FIR filter**: Known pilot sequence $x[n] = P[n]$
- **Desired Reference Signal**: Received samples from channel $d[n] = r[n]$
- **Filter Output**: 
  $$y[n] = \sum_{k=0}^{3} w_k^*[n] x[n-k] = W^H[n] X[n]$$
- **Estimation Error**:
  $$e[n] = d[n] - y[n]$$
- **Weight Update Equation**:
  $$W[n+1] = W[n] + \mu \cdot e[n] \cdot X^*[n]$$
  Where step size $\mu = 0.005$.

#### Software LMS Convergence
The step size is bounded to \(0 < \mu < 2/4\) for the four unit-amplitude BPSK inputs. Software checks every 64 samples after the first half of the training sequence. It can finish when the tap estimates stop moving and their average is close to a least-squares fit. If they do not meet those conditions, it uses the full training sequence and averages the last 512 estimates. The RF training sequence is always 1,024 symbols; FPGA jobs are unchanged.

---

## 3. Robust Quantization & Key Agreement Algorithm

A major challenge in physical layer key generation is that Alice and Bob have different analog front-end components, automatic gain controls (AGC), cable lengths, and carrier phase offsets:
$$h_{Alice} = \alpha e^{j\theta} h_{Bob} + \eta$$

### 3.1. Carrier Recovery
The receiver fits a short four-tap model to successive blocks of the known pilots. The phase progression across those blocks estimates the carrier frequency offset (CFO). Derotation must happen before averaging the LMS weights: taking magnitudes after averaging does not undo a phase that rotates throughout the burst.

Bob fits the corrected pilots for sequence detection. He starts with a four-tap model and can retry with a wider, two-sided fit when the pilot residual indicates unmodeled echoes. He initializes the detector from the final pilot symbols and uses the known zero guard at the end. The key derivation still uses four LMS taps.

### 3.2. Quantization & Key Derivation
The normalized magnitude of each tap is $m_k = |w_k| / \sum_j |w_j|$. The prototype rounds $m_k / \Delta$ with $\Delta = 0.20$ by default and hashes the ordered bin indices with SHA-256, taking the first 16 bytes. Tap indices are in delay order; the derivation no longer hashes the rank of weak taps within the same bin.

Both ends must use the same derivation and step size. After the wire CRC passes, Bob uses his own quantized taps and can try adjacent bins for up to two taps. Larger discrepancies are not corrected. The bins have low entropy and the hash does not turn them into production-quality keys.

---

## 4. Cryptography & Frame Integrity

GNU Radio correlates the known 64-symbol preamble to find the frame. The USRP only streams I/Q samples. The CRC is checked after the payload symbols have been demodulated; it is not a frame-start marker.

Reply format v2 uses the same 320-symbol data field (40 bytes before BPSK):

| Field | Size | Purpose |
|---|---:|---|
| Version and message length | 1 byte | Identify v2 and the unpadded length |
| Random nonce prefix | 8 bytes | Form the initial AES-CTR block with a zero counter |
| Ciphertext | 29 bytes | Carries a padded message of up to 25 UTF-8 bytes and its CRC-32 |
| Wire CRC-16 | 2 bytes | Check the header and ciphertext before deriving or using the key |

A wire CRC failure points to the received data or to incompatible versions. If the wire CRC passes but the payload CRC fails, Bob did not find a matching channel-derived key. Payload BER is reported only for a verified payload of the expected length. Neither CRC is authentication, and the short channel bins are only suitable for this lab demonstration.

---

## 5. Complete Directory & File Structure

The four flowgraphs live in separate mode folders. See `README.md` for current run commands. Generated support modules are written beside each Python entry point.

```
wireless_key_system/
├── common/
│   ├── protocol_constants.py      # Pilot symbols, preambles, frame sizes, mu, Delta=0.20
│   ├── quantization.py            # Normalize and quantize tap magnitudes
│   ├── radio_dsp.py               # Preamble, carrier recovery, channel estimation
│   ├── crypto_utils.py            # AES-128-CTR encrypt/decrypt, CRC-32 helpers
│   └── reply_codec.py             # Wire CRC, reply format, and bounded key-bin correction
│
├── 01_bob/
│   ├── bob_controller.py          # Receive-only decoder source
│   ├── bob_probe.py               # Builds one period of the native TX source
│   ├── bob_host.grc               # GNU Radio Companion flowgraph
│   └── bob_host.py                # Executable Python flowgraph
│
├── 02_alice_host_only/
│   ├── alice_controller_host_only.py # 1024-pilot pure-software LMS + AES TX
│   ├── alice_host_only.grc        # Flowgraph (USRP Source -> Feedforward Model -> Controller -> USRP Sink)
│   └── alice_host_only.py         # Generated executable flowgraph
│
├── 03_alice_zynq_raw_ethernet/
│   ├── alice_controller_raw_eth.py # Sends Layer-2 Jumbo Frame to ZC702, receives taps
│   ├── alice_zynq_raw_eth.grc     # Flowgraph for Raw Ethernet mode
│   ├── alice_zynq_raw_eth.py      # Executable flowgraph
│   └── zc702_firmware/
│       ├── lms_raw_ethernet_server.c # Vitis bare-metal C server (GEM0 DMA + LMS IP)
│       └── README_VITIS.md        # Step-by-step Vitis build instructions
│
├── 04_alice_zynq_udp/
│   ├── alice_controller_udp.py    # UDP controller (128-pilot offload request)
│   ├── alice_zynq_udp.grc         # Flowgraph for UDP mode
│   ├── alice_zynq_udp.py          # Executable flowgraph
│   └── zc702_firmware/
│       ├── lms_udp_server_optimized.c
│       └── lms_pynq_server_optimized.py
│
├── hardware_rtl/
│   └── axi_lite_lms_weights.v     # Verilog AXI-Lite register block for tap readback
│
├── archive/legacy-root-files.zip  # Obsolete launchers, not compatible with the active setup
├── benchmark_comparison.py        # Simulated comparison of the 3 Alice modes
└── generate_grc_files.py          # Sync embedded source; --compile regenerates Python
```

---

## 6. Hardware & Network Configuration

### 6.1. USRP X310 Radio Configuration
- **Hardware Model**: Ettus Research USRP X310
- **Daughterboard**: TwinRX / UBX / SBX
- **Alice USRP IP Address**: `192.168.11.110` (Static on SFP+ Port 0 / 1GigE)
- **Alice Host Network Interface**: `enx6c1ff759e281`
- **Alice Host IP Address**: `192.168.11.111 / 24`
- **Installed UHD Driver**: `UHD 4.6.0.0+ds1-5.1ubuntu0.24.04.1` (Downgraded from 4.10 to match lab FPGA image)
- **RF Parameters**:
  - Carrier Frequency: $2.45\text{ GHz}$ (ISM Band)
  - Sample Rate: $1.0\text{ MSps}$ (`1000000`)
  - Alice TX Gain: $25\text{ dB}$, RX Gain: $25\text{ dB}$
  - Bob TX Gain: $25\text{ dB}$, RX Gain: $25\text{ dB}$
  - Antennas: TX on `TX/RX`, RX on `RX2`

### 6.2. ZC702 Zynq FPGA Configuration
- **Board**: Xilinx ZC702 Evaluation Board (XC7Z020 CLG484-1)
- **Host Connection**: Direct Ethernet cable to Alice PC (or secondary NIC)
- **Host Interface MTU**: Must be set to `9000` for Jumbo Frames:
  ```bash
  sudo ip link set dev <zc702_interface> mtu 9000
  ```
- **Custom EtherType**: `0x88B5` (IEEE 802 Local Experimental)
- **Packet Structure**:
  - **Host -> ZC702**: 14-byte Ethernet Header + 1024 complex float samples ($1024 \times 8 = 8192\text{ bytes}$) = 8206 bytes total.
  - **ZC702 -> Host**: 14-byte Ethernet Header + 4 complex float tap weights ($4 \times 8 = 32\text{ bytes}$) = 46 bytes total.

---

## 7. Critical Bug Discoveries & Resolution Log

| Issue Encountered | Root Cause | Exact Solution Implemented |
|---|---|---|
| `SyntaxError: invalid decimal literal` on `1M` | GNU Radio Companion generator rendered engineering notation (`1M`, `2.45G`, `5m`) directly as Python literals. | Replaced all YAML parameters in `generate_grc_files.py` with pure integer/float strings (`1000000`, `2450000000`, `0.005`, `0.5`). |
| `RuntimeError: flow graph has loops!` | Old GRC contained a bidirectional feedback loop between the Selector and Channel Model. | Removed loop completely. Replaced with pure feedforward directed acyclic graph (DAG): `USRP Source -> Controller -> USRP Sink`. |
| `RuntimeError: LookupError: KeyError: No devices found for addr: 192.168.10.2` | Old files had default IP `192.168.10.2`. Lab USRP is physically mapped to subnet 11: `192.168.11.110`. | Updated all GRC files, Python scripts, and device strings to `addr=192.168.11.110`. |
| `Major compat number mismatch for 0/Radio#0: Expecting 1, got 0` | Ettus PPA installed UHD 4.10, which requires FPGA revision 1. Lab USRP has FPGA revision 0. Lab rules prohibit flashing USRP. | Removed PPA, uninstalled UHD 4.10, and cleanly downgraded to Ubuntu 24.04 native `UHD 4.6.0`. |
| `RuntimeError: LookupError: KeyError: No devices found for addr: 192.168.11.110` despite ping working | GNU Radio 3.10 / UHD 4.6 C++ binding fails to connect if device discovery cache is cold. | Injected `import uhd as _u; _u.find(_u.types.DeviceAddr(''))` immediately before creating `uhd.usrp_source`. |
| 0% Key Agreement in initial simulations | LMS formulation had input $x[n]$ and desired $d[n]$ swapped ($x = rx, d = pilot$). | Inverted logic: FIR input $x[n] = pilot[n]$ (known reference), desired $d[n] = rx[n]$ (channel distorted). |
| ~52% Key Agreement with `coarse_step=0.10` | Quantization bins were too narrow. Residual noise across symmetric taps landed in adjacent quantization buckets. | Increased quantization step size to `coarse_step = 0.20`. This widens the bins but does not guarantee agreement. |
| Bob USRP underflow `U` | TX was driven by a Python block that needed RX samples; RX performance could starve TX. Underflows can also come from host or Ethernet transport. | Use a native repeating TX source independent of RX. Check persistent errors with UHD `benchmark_rate`. |
| RX overflow `O` or discontinuity `D` | Incoming samples are not being consumed or delivered continuously. | Bob now uses a receive-only block with a bounded worker queue. Verify link performance separately. |
| Code changes reverted on GRC Run | Generated Python is overwritten by GNU Radio Companion. | Edit the mode's controller source and sync it with `python3 generate_grc_files.py --compile`. |

---

## 8. Simulated Benchmark Performance

Run `python3 benchmark_comparison.py` to compare the three Alice architectures in simulation. This synthetic benchmark is not a measurement of the radios or FPGA. It is separate from the v2 RF codec:

```
====================================================================================================
           PHYSICAL LAYER KEY GENERATION (PKG) BENCHMARK RESULTS (1024-PILOT LMS)
====================================================================================================
 Mode           | Description            | Pilot Len | Key Agreement | BER     | CRC Valid | Est Time 
----------------+------------------------+-----------+---------------+---------+-----------+----------
 HOST_ONLY      | Pure Python / NumPy    | 1024 syms |    100.0%     | 0.00000 |  100.0%   |  8.42 ms 
 RAW_ETH_JUMBO  | ZC702 Raw Ethernet L2  | 1024 syms |    100.0%     | 0.00000 |  100.0%   |  7.78 ms 
 UDP_STANDARD   | ZC702 UDP (Chunked)    |  128 syms |      0.0%     | 0.49120 |    0.0%   |  1.58 ms 
====================================================================================================
```
- **Mode 1 (Host-Only)**: Perfect key agreement and decryption. Serves as ground truth baseline.
- **Mode 2 (Raw Ethernet Jumbo)**: Achieves identical 100% agreement while offloading intensive matrix math to the ZC702 PL.
- **Mode 3 (UDP 128-pilot offload)**: In this simulation the shortened estimation window gives poor key agreement. It does not change the 1,024-pilot RF format.

---

## 9. Step-by-Step Operator Guide

### Step 1: Network & Buffer Preparation (Alice PC)
Run once per session in terminal:
```bash
sudo sysctl -w net.core.wmem_max=2453333
sudo sysctl -w net.core.rmem_max=2453333
ping -c 3 192.168.11.110
```
Confirm 0% packet loss to the USRP X310.

### Step 2: Running Alice Host-Only Flowgraph
Open `02_alice_host_only/alice_host_only.grc` in GNU Radio Companion, or run from the project root:
```bash
python3 02_alice_host_only/alice_host_only.py
```
*Expected Terminal Output:*
```
[INFO] [UHD] linux; GNU C++ version 13.2.0; Boost_108300; UHD_4.6.0...
[INFO] [X300] X300 initialization sequence...
[INFO] [X300] Radio 1x clock: 200 MHz
[ALICE RX] Waiting for Bob's pilot probe (reply format v2).
[ALICE TX] Reply #1 queued (1424 samples).
```

### Step 3: Running Bob Flowgraph (Receiver PC)
Copy the updated `01_bob/` folder to Bob's computer and open `bob_host.grc` from that folder, not a previous copy in Downloads. Use the `usrp_address` parameter to select a specific radio, or leave it empty for discovery. To run the generated Python from the project root:
```bash
python3 01_bob/bob_host.py
```
*Expected Terminal Output:*
```
[BOB RX] Waiting for Alice's reply (format v2).
[BOB TX] Native probe: 64-symbol preamble + 1024 pilots + 16 guard; 1104 samples every 0.100 s.
[BOB RX] Reply #1 | Wire CRC: OK | Payload CRC: OK | Key bin adjustments: 0 | Decoded: 1/1 | Payload BER: 0.00000 | Msg: 'WIRELESS CHANNEL KEY DEMO'
```

### Step 4: Compiling and Running ZC702 Vitis Firmware (Mode 2)
1. Open Xilinx Vitis 2023.x / 2024.x.
2. Create an Application Project using the provided hardware platform XSA (containing `lms_4tap_closedloop_fixed_v4`).
3. Replace `src/main.c` with `03_alice_zynq_raw_ethernet/zc702_firmware/lms_raw_ethernet_server.c`.
4. Connect JTAG to ZC702, power on, and launch debugger / Run As Hardware.
5. On Alice PC, configure MTU and run:
   ```bash
   sudo ip link set dev <interface> mtu 9000
   sudo python3 03_alice_zynq_raw_ethernet/alice_zynq_raw_eth.py
   ```

---

## 10. Conclusion & Verification Summary

The offline regression suite verifies Bob's repeating probe and CRC-checked decoding of a simulated host-only Alice reply. Verify RF delivery, sustained streaming, and FPGA offload on the target hardware separately.
