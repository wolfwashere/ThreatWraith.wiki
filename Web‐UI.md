# Web UI

ThreatWraith includes an optional Flask-based web interface for building, launching, and reviewing attack scenarios. It's designed for ease of use, especially during demonstrations, tabletop exercises, or training labs.

## 🎯 Features

- Dropdown to run any scenario from `/scenarios/`
- Visual timeline of executed steps
- Live scenario editor (form-based YAML builder)
- Artifact preview and YAML export
- Future-ready for replay and scoring integration

## 🚀 Starting the UI

Run the following command from your project root:

```bash
python3 webui/app.py
```

Then open your browser and navigate to:

```
http://127.0.0.1:5000
```

## 🧪 Timeline View

Once a scenario has run, the timeline will display:

- Step ID and name
- Command executed
- Status (success, fail, skipped)
- Tags
- Timestamp

The view updates on each new scenario run.

## 🛠 Editor View

Navigate to:

```
http://127.0.0.1:5000/create
```

Features:
- Add as many steps as you like
- Each step includes fields for: ID, name, command, OS, sleep, tags
- You can also add multiple artifacts per step

## 💾 Saving Scenarios

After filling out the form:
1. Enter a `.yml` filename
2. Click “Save Scenario”
3. Your file will be stored in `/scenarios/`
4. You can immediately run it from the dropdown on the homepage

## 🧠 Notes

- Ghost Mode and Train Mode can only be used via CLI (for now)
- The UI editor ensures valid structure, reducing YAML syntax issues
- A future update will support:
  - Scenario editing of existing `.yml`
  - Scenario duplication/cloning
  - Web-based replay of `.zip` training cases

---

Next: [Ghost Mode](https://github.com/YOUR_USERNAME/ThreatWraith/wiki/Ghost-Mode)
