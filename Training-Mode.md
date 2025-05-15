# Training Mode

ThreatWraith's `--train` mode turns attack scenarios into complete forensic lab environments. It automatically stores logs, artifacts, and context files inside a timestamped directory, then packages everything into a zip archive for easy distribution.

## 🎯 Purpose

Training Mode is ideal for:

- Creating blue team investigation challenges
- Teaching IR and forensic triage workflows
- CTF-style memory and log analysis cases

## ✅ How It Works

When you run a scenario with `--train`, ThreatWraith:

1. Executes the scenario normally
2. Logs each step to both `.txt` and `.json` formats
3. Drops simulated artifacts (files, registry keys, eventlogs, etc.)
4. Writes a training case `README.txt` with guidance
5. Archives the entire folder into a `.zip` file

## 🚀 Usage

```bash
python3 main.py --scenario scenarios/sample_infection.yml --train
```

## 📁 Output Structure

```
outputs/training_cases/YYYY-MM-DD_HHMMSS/
├── scenario.yml
├── run_log.txt
├── run_log.json
├── README.txt
├── dropped_files/
└── YYYY-MM-DD_HHMMSS.zip
```

## 📜 README.txt Example

```
ThreatWraith Training Case: 2024-05-14_1533

Scenario: initial_access_persistence.yml
Date Generated: 2024-05-14T15:33:21

Instructions:
- Analyze the logs and artifacts in this folder
- Try to answer:
  • What was the initial attack vector?
  • Was persistence established? How?
  • What artifact should be remediated?
  • What alert would you create?
```

## 🔐 Ghost Mode Compatible

You can combine `--train` with `--ghost` to simulate and **then clean up** the artifacts on your local machine, while preserving them in the zipped training case.

```bash
python3 main.py --scenario scenarios/persistence.yml --train --ghost
```

## 🧠 Use Cases

- Blue team certification prep (e.g. GCFA, GREM)
- Building internal SOC training programs
- Creating real-world attack emulation exercises
- Red vs Blue roleplay exercises

---

Next: [Web UI](https://github.com/YOUR_USERNAME/ThreatWraith/wiki/Web-UI)
