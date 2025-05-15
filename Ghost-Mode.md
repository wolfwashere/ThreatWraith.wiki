# Ghost Mode

Ghost Mode is an execution setting in ThreatWraith that allows you to simulate attacks **without leaving any traces** on the host system. It’s ideal for stealth testing, secure environments, or when building forensic cases without residual artifacts.

## 👻 What It Does

When `--ghost` is enabled:

- Simulated artifacts (files, registry keys, logs) are deleted after execution
- Timeline logs and run output are preserved
- Training case output (if using `--train`) remains intact
- No forensic remnants are left behind on the local system

## ✅ Supported Cleanup Targets

| Artifact Type | Cleanup Behavior |
|---------------|------------------|
| `file`        | Deleted via `os.remove()` |
| `registry`    | Keys/values removed via `reg delete` (Windows only) |
| `eventlog`    | Cleared via `wevtutil` (Windows only) |
| `network`     | No cleanup needed (connection is ephemeral) |

## 🚀 Example Usage

```bash
python3 main.py --scenario scenarios/persistence.yml --ghost
```

Ghost Mode can be combined with Training Mode:

```bash
python3 main.py --scenario scenarios/lateral_movement.yml --train --ghost
```

This creates a clean `.zip` training case but removes all traces locally.

## 🔒 Use Cases

- Live demo environments where you don’t want to dirty the machine
- High-trust production clones or simulations
- Forensics labs where only zipped cases should exist
- Validating EDR bypasses or stealthy behavior patterns

## 🧠 Tips

- Ghost Mode only cleans up artifacts simulated via ThreatWraith
- If your command manually drops files or installs tools, those are NOT auto-cleaned
- Combine with short sleep delays (`1-2 sec`) to minimize simulation window

---

Return to: [Home](https://github.com/YOUR_USERNAME/ThreatWraith/wiki)
