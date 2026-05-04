# ⚡ MACD Anomaly Detection

> Real-time streaming anomaly detection for SD-WAN network telemetry across 11K+ enterprise devices at Verizon Business Group

---

## 🔍 Problem

Daily health scoring tells you how yesterday went. It does not tell you what is happening right now.

A customer's bandwidth spiking at 2am, jitter climbing steadily on a critical circuit, CPU creeping toward 100% over 6 hours — these are the events that become incidents if nobody catches them early. By the time they show up in a daily score, the customer has already felt the impact.

**The ask:** Build a real-time anomaly detection system that catches abnormal behavior at the 20-minute window level — before it becomes a customer-impacting incident — across every device, circuit, and metric combination in the network.

---

## 💡 Why MACD?

MACD (Moving Average Convergence Divergence) originated in financial signal processing for detecting momentum shifts in asset prices. Applied to network telemetry:

> When a fast-moving average diverges from a slow-moving average, something has changed in the underlying signal.

Each device-circuit-metric combination develops its own historical behavioral baseline. Anomalies are detected as deviations from that device's own normal — not from a global threshold.

**Why this matters for networks:** A busy 10Gbps link and a quiet 100Mbps link behave completely differently. A global threshold that catches anomalies on one will flood alerts on the other. MACD evaluates each device against its own history — making it robust across heterogeneous network environments without needing labeled training data.

---

## ⚙️ How It Works

### Streaming Architecture
- Runs on **20-minute aggregated windows** (Versa) — ~72 windows per device per day
- Runs on **60-minute aggregated windows** (Viptela — due to hourly rollup restriction)
- Each invocation processes one window for one device-circuit-metric combination
- Must be called **sequentially per key** — parallel execution breaks anomaly continuity
- 10-minute hold time before processing to account for data receipt delays

---

### 📐 EMA Computation (not disclosing the weights for confidential reasons)
Fast EMA   (weight: 0.00) — reacts quickly to recent changes
Slow EMA   (weight: 0.00) — smoother, lags behind
─────────────────────────────────────────
MACD line  = Fast EMA − Slow EMA
Signal     = EMA of MACD (weight: 0.0)
Divergence = MACD line − Signal line

---

### 🚨 Anomaly Scoring
- `meanDivergence` and `stdDivergence` tracked per device-circuit for all time
- `divergenceZ` = (current divergence − meanDivergence) / stdDivergence
- `emaDivergenceZ` = EMA-smoothed Z-score to reduce noise

**Two anomaly types:**

| Type | Condition | Description |
|---|---|---|
| Outlier | Raw metric > 3.5 std deviations | Sudden spike detected |
| Diverged | divergenceZ > 2.0 | Gradual drift detected |

---

### 🔄 Anomaly Lifecycle Tracking

New anomaly detected
↓ unique anomalyId assigned
Subsequent windows — same anomaly continues
↓ status = "Old", same anomalyId retained
Anomaly resolves
↓ continuingAnomaly record closed with end time

- **`metricMacd`** — every 20-min anomaly event (full granular history)
- **`continuingAnomaly`** — one record per anomaly period (start, end, peak divergenceZ, duration)

---

### 📊 Metrics Monitored

| Vendor | Metrics |
|---|---|
| Versa | ulBwUtil, dlBwUtil, delay, fwdDelayVar, revDelayVar, fwdLossRatio, revLossRatio, pduLossRatio, cpuLoad, memLoad, diskLoad, sessLoad |
| Viptela | cpuLoad, memLoad, diskLoad, ulBwUtil, dlBwUtil, availability, jitter, delay, loss |

---

### 🎯 Output Filtering — Actionable Anomalies Only

| Metric | Min Peak Value | Min divergenceZ | Min Duration |
|---|---|---|---|
| Delay | ≥ 150ms | > 5 | ≥ 40 min |
| Jitter | ≥ 70ms | > 5 | ≥ 40 min |
| Packet loss | ≥ 7% | > 0 | ≥ 40 min |
| Bandwidth utilization | ≥ 80% | > 0 | ≥ 40 min |
| CPU load | ≥ 85% | > 0 | ≥ 40 min |
| Memory load | ≥ 85% | > 0 | ≥ 40 min |

Filtering prevents alert fatigue — only anomalies meeting all three criteria surfaced to operators.

---

### 🔧 Initialization

- Requires **2 weeks** of continuous data (90% window coverage acceptable)
- New devices bootstrapped automatically as data accumulates
- Can be bootstrapped by replaying 2 weeks of historical data at processing speed

---

## 📈 Scale

| Dimension | Value |
|---|---|
| Devices monitored | 11K+ |
| Vendors | Versa, Viptela |
| Windows per device per day | ~72 (Versa) / ~24 (Viptela) |
| Metrics monitored per device | 12+ |
| Initialization period | 2 weeks |
| Anomaly types | Outlier, Diverged |

---

## 🧰 Tech Stack

| Component | Tool |
|---|---|
| Language | Python |
| Data processing | Pandas, NumPy |
| Anomaly detection | Custom MACD (EMA-based divergence scoring) |
| Pipeline orchestration | Apache Airflow |
| Data warehouse | GCP BigQuery |
| Reporting | Looker Studio |
| Config management | YAML |

---

## ✅ Results

- Reduced network incidents by **12%** through early anomaly detection
- Enabled operator intervention before customer-impacting incidents across 11K+ devices
- Monitored 12+ metrics per device across Versa and Viptela vendors
- Two-level anomaly output gave operators both granular event history and clean summary views

---

## 💡 What I Learned

> The model must be called sequentially per device-circuit-metric key. Anomaly ID assignment depends on the previous observation — parallel execution breaks continuity.

Output filtering thresholds required more iteration with network operations teams than any modeling decision. Getting the model to detect anomalies is straightforward. Getting it to surface only the ones operators actually care about took months of tuning.

---

## 📝 Note on Code

This system was built on proprietary enterprise telemetry at Verizon Business Group and cannot be shared publicly. A working recreation using public network datasets is coming soon — demonstrating EMA-based divergence scoring, anomaly lifecycle tracking, and output filtering end to end.

---

*Built and owned at Verizon Business Group — VBG Product AI/ML Team*

