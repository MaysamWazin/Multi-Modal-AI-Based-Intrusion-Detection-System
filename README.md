# Multi-Modal AI-Based Intrusion Detection & Prevention System

![CI](https://github.com/MaysamWazin/Multi-Modal-AI-Based-Intrusion-Detection-System/actions/workflows/ci.yml/badge.svg)

A prototype **network intrusion detection and prevention system** that combines signature rules, anomaly
detection and machine-learning models behind one decision engine, with a SOC-style web console.

- **Detects** attacks in network flows (UNSW-NB15 features), live traffic captured from the network card, and log files
- **Classifies** the attack type (DoS, Exploits, Reconnaissance, Backdoor, …) and assigns a severity level
- **Responds** with alerts, notifications and (optional) automatic firewall blocking of the source IP
- **Explains** every decision: which layer fired (rule / AI / anomaly), the risk score and the MITRE ATT&CK technique

> Detailed Turkish user guide: [docs/KULLANIM_TR.md](docs/KULLANIM_TR.md)

## Architecture
```
 Data sources                 Detection layers                         Response & UI
 ─────────────                ───────────────────────────              ─────────────────────────────
 UNSW-NB15 dataset   ─┐       Rule engine (signatures):                Decision engine → risk score
 Live capture (Npcap) ├─►     PortScan, HostSweep, SynFlood,    ─┐     Alerts + Windows / phone notifications
 Log files (SSH, web) ─┘      IcmpFlood, BruteForce, SuspiciousPort│     Firewall rule (netsh / iptables, dry-run default)
                              ML models: DT, RF, XGBoost,          ├─►  SQLite: detections, alerts, blocked IPs, audit log
                              LightGBM, MLP, CNN-LSTM, Ensemble    │     Flask SOC console (admin / observer roles)
                              Isolation Forest (learns YOUR network)┘    REST API for SIEM integration
```

Why several layers? Rules are precise and explainable for scans and floods; ML models generalise to
content-based attacks (Exploits, Generic); the Isolation Forest adapts to the local network, because a model trained
on lab data alone is unreliable on a real network (domain shift). In live mode an AI alert requires **both** the
anomaly model and the classifier to agree, which reduces false positives.

## Results on UNSW-NB15 (official train/test split, 82,332 test flows)

**Binary (normal vs attack)** – best models:

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC | False-positive rate |
|---|---|---|---|---|---|---|
| MLP | **0.909** | 0.874 | 0.974 | **0.921** | 0.984 | **0.172** |
| Hybrid CNN-LSTM | 0.902 | 0.872 | 0.963 | 0.915 | 0.979 | 0.173 |
| Ensemble (F1-weighted soft voting) | 0.899 | 0.859 | 0.977 | 0.914 | 0.985 | 0.196 |
| XGBoost | 0.890 | 0.848 | 0.977 | 0.908 | 0.985 | 0.215 |
| Random Forest | 0.889 | 0.845 | 0.978 | 0.907 | 0.981 | 0.219 |
| Logistic Regression (baseline) | 0.868 | 0.837 | 0.943 | 0.887 | 0.967 | 0.225 |

Repeated 5 times with different seeds: MLP accuracy **0.909 ± 0.006** (95% CI 0.901–0.916).

**Multi-class (10 classes)** – XGBoost is best with accuracy 0.715 and macro-F1 0.50. In the ensemble's per-class
report large classes are recognised well (Generic F1 0.98, Reconnaissance 0.85, Exploits 0.69), while rare classes
such as Analysis, Backdoor and Worms stay below 0.35 despite SMOTE oversampling.

### Honest reading of the results
- **Recall is high (~97%), but the false-positive rate is 17–22%.** UNSW-NB15's official test set has a different
  distribution than the training set, which is why many published results that use a random split look much better.
  Both split modes are supported (`--split official|random`) so the difference can be shown.
- Tuning the decision threshold on validation data did **not** improve test results – another sign of the
  train/test distribution shift, and a reason the live mode adds a locally trained anomaly model.
- These numbers come from a single public lab dataset; performance on a real network must be measured separately.

## Features
| Area | What is implemented |
|---|---|
| Methodology | Official split kept; validation set for early stopping, ensemble weights and thresholds; SMOTE and preprocessing fitted on training data only (no leakage) |
| Models | Logistic Regression, Decision Tree, Random Forest, XGBoost, LightGBM, MLP, hybrid CNN-LSTM, weighted soft-voting ensemble |
| Statistics | Repeated runs with mean ± std, 95% confidence intervals, McNemar test, bootstrap |
| Robustness | Data-poisoning experiment (label flipping) with a defence, after Jagielski et al. (2018) |
| Feature selection | Binary Grey Wolf Optimizer compared with using all 42 features |
| Live network mode | Npcap + Scapy capture, flow table, rule engine, Isolation Forest baseline of the local network |
| Log analysis | SSH brute force and successful compromise, web attacks (SQLi, XSS, path traversal, command injection, scanners), Windows event 4625 |
| Prevention | Severity-based auto-blocking with expiry; dry-run by default; never blocks the host's own IPs |
| Web console | Dashboard, alerts with MITRE ATT&CK mapping, analyst workflow, IP search, reports (Excel/CSV/PDF), model retraining |
| Security of the app itself | Password hashing, forced password change on first login, lockout after 5 failures, session timeout, CSRF tokens, security headers, audit log, API key for REST |

## Quick start (Windows)
Requires **Python 3.11 (64-bit)**. Put the UNSW-NB15 CSV files in `data/raw/` (see the user guide), then double-click:

| File | What it does |
|---|---|
| `1_KURULUM.bat` | creates the virtual environment and installs dependencies (first time only) |
| `2_EGITIM.bat` | trains all models and writes reports to `artifacts/` (20–60 min) |
| `3_ARAYUZ.bat` | starts the web console at http://127.0.0.1:5000 |
| `4_MASAUSTU_KUR.bat` | optional: desktop shortcut and background start |

Or from a terminal:
```bash
python -m venv .venv && .venv\Scripts\activate
pip install -r requirements.txt
python -m scripts.train --task both          # train (UNSW-NB15)
python -m scripts.train --dataset synthetic  # quick try without downloading data
python run.py                                # web console
pytest -q                                    # 47 tests
```
On first start two demo accounts are created (`admin`, `gozlemci`); the console forces a password change at first login.

## Project structure
```
ids/            core: data loading, preprocessing, models, training, detection, rules, anomaly, prevention, database
app/            Flask web console (views, auth, REST API, templates)
scripts/        training, statistics, poisoning experiment, GWO feature selection, stream simulation, desktop install
tests/          pytest suite (runs without TensorFlow; CNN-LSTM is skipped if TensorFlow is missing)
notebooks/      exploratory data analysis of UNSW-NB15
config.yaml     all settings: dataset, models, thresholds, live rules, prevention
```

## Limitations and next steps
- Reduce the false-positive rate: per-network calibration, cost-sensitive training, alert aggregation.
- Evaluate on a second dataset (CIC-IDS2017) to measure cross-dataset generalisation.
- Encrypted traffic: add TLS metadata features (JA3/JA4 fingerprints, certificate data).
- Replace polling capture with Zeek/Suricata as the sensor and keep this system as the analysis and response layer.

## References
UNSW-NB15 (Moustafa & Slay, 2015) · IntruDTree (Sarker et al., 2020) · Jagielski et al., *Manipulating Machine
Learning: Poisoning Attacks and Countermeasures* (2018) · AI@NTDS (Wang et al., 2022) · further sources in the user guide.
