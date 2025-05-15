# Scenario Format

ThreatWraith scenarios are defined using simple YAML files. Each step in a scenario simulates a discrete action an attacker might take, and can include command execution, artifact generation, MITRE tags, and OS targeting.

## 🧩 Structure of a Scenario

A scenario is a list of steps. Each step includes:

| Field      | Required | Description |
|------------|----------|-------------|
| `id`       | ✅       | MITRE ATT&CK ID (e.g., T1059.001) |
| `name`     | ✅       | A short label for the step |
| `command`  | ✅       | The shell command to simulate or execute |
| `os`       | ❌       | `windows`, `linux`, or `any` (default) |
| `sleep`    | ❌       | Integer or range string (`3-5`) for delay |
| `tags`     | ❌       | List of behavior tags (e.g., `execution`, `C2`) |
| `artifacts`| ❌       | List of simulated forensic artifacts |

## ✅ Example

```yaml
- id: T1059.001
  name: PowerShell Reverse Shell
  command: powershell -enc <base64>
  os: windows
  sleep: 3-6
  tags: [execution, C2]
  artifacts:
    - type: eventlog
      source: GhostShell
      message: Reverse shell launched
    - type: file
      path: C:\Users\Public\ghost.exe
      contents: reverse shell placeholder
```

## 🧪 Artifact Types

| Type      | Fields                        |
|-----------|-------------------------------|
| `file`    | `path`, `contents`            |
| `registry`| `key`, `value`                |
| `eventlog`| `source`, `message`           |
| `network` | `host`, `port`                |

## 🧠 Tips

- Use `sleep: 3-8` to simulate delay between attacker actions  
- Use realistic file paths like `C:\Users\Public\tools\payload.exe`  
- Each step can include multiple artifacts  
- Use `os: windows` or `os: linux` to restrict platform-specific behavior

## 🔁 Where to Save Scenarios

All custom `.yml` scenarios should be saved in:

```
/scenarios/
```

You can then launch them from the command line or the web UI.

## ▶ Running a Scenario

```bash
python3 main.py --scenario scenarios/your_file.yml
```

---

Next: [Training Mode](https://github.com/YOUR_USERNAME/ThreatWraith/wiki/Training-Mode)
