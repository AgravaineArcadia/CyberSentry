# CyberSentry

**CyberSentry is an anomaly-based network intrusion detection system (IDS) for a single Windows
computer.** It captures the traffic on a network interface you choose, groups the packets into
connections (flows), and uses a **MAD-GAN** model (Multivariate Anomaly Detection with Generative
Adversarial Networks) trained on the **TON_IoT** network dataset to decide whether each connection
looks like normal traffic or an anomaly. Related anomalous connections are grouped into alerts,
ranked by urgency, explained in plain language, and can be exported as PDF or CSV reports.

Instead of matching traffic against a list of known attacks, CyberSentry learns what *normal*
traffic looks like and flags traffic that deviates from it, so it can also notice unfamiliar
behaviour. Everything runs locally: no cloud service, internet connection or external API is needed.

> CyberSentry detects and explains; it does not block traffic. Suspected categories such as
> "Possible Port Scanning" are heuristic descriptions of the observed behaviour, not confirmed attacks.

---

## Features

### Detection
- **Live capture** on a selected interface (Wi-Fi, Ethernet or Loopback) with Npcap/Scapy; monitoring
  starts only when you click **On** (Pause and Off are always available).
- **Flow construction**: packets are grouped into connections and each finished connection is
  described by **18 flow features** (ports, protocol, duration, bytes, packet counts, connection state, ...).
- **MAD-GAN scoring**: the generator reconstructs each flow; the reconstruction error is scored by an
  **Isolation Forest** trained on normal traffic, against a trained threshold.
- **DR-Score** (Discrimination and Reconstruction score, 0 to 1) shown for every decision as a
  diagnostic value; the detection decision itself comes from the Isolation Forest score.
- **Alert grouping**: related anomalous connections become one incident/alert that updates as it
  grows, instead of one alert per packet or flow.

### Alerts and triage
- **Urgency levels** (Critical, High, Medium, Low) computed from recorded evidence: severity (how far
  the anomaly score is above the threshold), incident size and suspected behaviour. Urgency is a
  triage aid and never changes a detection decision.
- **Suspected category** with evidence strength (for example *Possible DDoS*, *Possible Port
  Scanning*, *Unusual Traffic Volume*), or *Unclassified Anomaly* when the evidence is insufficient.
- **Alert Center**: every kept alert, most urgent first, filterable by urgency, with a full
  explanation of what was observed, why it was flagged and what to check next.
- **Source device identification**: the source IP and, when it can be identified reliably on the
  local network, the source device's **MAC address** (from captured frames or this PC's ARP table);
  otherwise "Unavailable". It never guesses and never shows a router's MAC as a remote device's.
- **Emergency notifications**: distinct alarm sounds per urgency, a screen-edge warning flash and a
  spoken warning (Windows' built-in, offline speech engine) for High and Critical alerts, plus a
  repeating alarm and blinking **Live detection results** panel when an anomaly is detected.
  All of it can be configured under **Notification settings**.

### Dashboard
- Summary first: alert counts by urgency, **This device** panel (device name, interface, local IP,
  this adapter's MAC address, link and monitoring status), live result, DR-Score and the
  **Recent confirmed anomalies** table (urgency / DR-Score, anomaly type, description, MAC address,
  IP address, suggested action).
- **View More Details** reveals Traffic Analysis (session summary and charts), Detection Details
  (flagged traffic) and System Health (pipeline metrics).
- **Visualization** page with timelines, severity distribution and protocol charts.

### Reports and evaluation
- **PDF and CSV reports** with a section picker (device, session summary, urgency summary, alert
  details, connection records, protocols, pipeline health, offline evaluation, replay results).
- **Offline evaluation** on the labelled TON_IoT test split, kept separate from live results.
- **Labelled TON_IoT replay**: replays labelled test records through the same model and compares
  each decision with the record's true label (a reproducible demonstration of detection quality).
- **Detection Environment**: an optional, bounded traffic generator (`Live_simulation/`) that sends
  controlled test traffic to this PC only (127.0.0.1), for demonstrations on the Loopback interface.

### Accounts
- Local accounts with **Administrator** and **Standard User** roles; passwords stored only as salted
  PBKDF2-SHA256 hashes.
- **Create New Account** on the login screen (always a Standard User) and **Forgot Password?** with a
  single-use, 30-minute recovery code issued by an Administrator.
- Safeguards: the last active Administrator cannot be removed, disabled or demoted; login lockout after
  repeated failures.

---

## Model performance (offline, labelled TON_IoT test split)

| Metric | Value |
|---|---|
| Test records | 154,939 (10,000 normal, 144,939 attack) |
| Accuracy | 96.18% |
| Precision | 99.61% |
| Recall (detection rate) | 96.30% |
| F1-score | 97.93% |
| ROC AUC | 0.979 |
| False positive rate | 5.45% |

Confusion matrix: TN 9,455 · FP 545 · FN 5,366 · TP 139,573
(`System Code/data/evaluation/ton_iot_evaluation.json`, status VERIFIED).

The labelled replay demonstration (460 records) gives TN 135, FP 5, FN 19, TP 301.

Live traffic has no ground-truth labels, so live decision counts are **not** an accuracy measurement.
The model learned "normal" from the TON_IoT test network; ordinary traffic from a different network
can look unusual to it.

---

## Two applications, one pipeline

| Entry point | Description |
|---|---|
| `System Code/frontend/CyberSentry_single.py` | All-in-one desktop app (default) |
| `System Code/frontend/dashboard.py` | Modular dashboard app with built-in login |
| `System Code/frontend/login.py` | Stand-alone login that opens `dashboard.py` |

Both apps use the same backend: capture and flow tracking (`flow_tracker.py`), the live engine
(`live_engine.py`), the MAD-GAN inference pipeline (`inference_pipeline.py`), alert grouping
(`alert_aggregator.py`), urgency (`alert_urgency.py`), device attribution (`device_attribution.py`),
accounts (`account_store.py`) and reports (`report_export.py`).

```
CyberSentry/
├── System Code/
│   ├── backend/      capture, flows, inference, alerts, urgency, accounts, reports
│   ├── frontend/     the desktop apps and their shared UI modules
│   ├── model/        trained MAD-GAN (generator, discriminator, encoder), scalers,
│   │                 Isolation Forest and threshold - the default "original" model
│   ├── config/       UI and live-engine settings (accounts are created on first login)
│   ├── data/         verified offline evaluation summary and replay scenario
│   ├── experiments/  analysis scripts
│   └── tests/        regression tests
├── Live_simulation/  optional local test-traffic generator (Detection Environment)
├── Model Code/       training notebooks (MAD-GAN and baseline)
├── run_cybersentry.ps1 / .bat   launcher
└── requirements.txt
```

---

## Getting started

### Requirements
- Windows 10/11
- Python 3.13
- [Npcap](https://npcap.com/) (for live capture; install with "WinPcap API-compatible mode")

### Install
```powershell
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
```

### Run
```powershell
.\run_cybersentry.ps1              # all-in-one app (CyberSentry_single.py)
.\run_cybersentry.ps1 dashboard    # dashboard.py
.\run_cybersentry.ps1 login        # login.py -> dashboard.py
```

On first start there is no account yet: create the first Administrator with

```powershell
.\run_cybersentry.ps1 set-password
```

Then sign in, choose an interface in the header and click **On**.

### Dataset (for evaluation and replay)
The TON_IoT dataset is not included in this repository. Download the TON_IoT *Train_Test_Network*
CSV from the UNSW Canberra TON_IoT dataset page and save it as `data/train_test_network(in).csv`.

```powershell
.\run_cybersentry.ps1 evaluate "data\train_test_network(in).csv"   # offline evaluation
.\run_cybersentry.ps1 replay-check                                 # labelled replay, headless
.\run_cybersentry.ps1 demo                                         # labelled replay window
```

### Tests
```powershell
.\run_cybersentry.ps1 tests
```

---

## Scope and limitations
- CyberSentry monitors the **selected interface of the computer it runs on**. It is not a
  network-wide or centralized monitoring system and does not see traffic that never reaches this PC.
- MAC addresses are shown only for local-network sources that can be identified unambiguously;
  internet sources and Loopback traffic show "Unavailable".
- Suspected categories and urgency are explanations and triage aids built after detection; they do
  not change what the model detects.
- Experimental retrained models exist in the development environment but are not part of this
  repository; the default model is the original MAD-GAN trained on TON_IoT.

---

## Acknowledgements
- TON_IoT dataset: Moustafa, N. et al., UNSW Canberra Cyber.
- MAD-GAN: Li, D. et al., *MAD-GAN: Multivariate Anomaly Detection for Time Series Data with
  Generative Adversarial Networks* (2019).
