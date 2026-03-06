# AGENTS.md

## Cursor Cloud specific instructions

This is a **content-only repository** — a Claude Code plugin marketplace. There are no runnable services, no build system, no package dependencies, and no automated test suite.

### Repository structure

- `.claude-plugin/marketplace.json` — Plugin registry (66 plugins). This is the single source of truth for all plugin metadata.
- `plugins/<name>/` — Each plugin directory contains `agents/`, `commands/`, and/or `skills/` subdirectories with Markdown definitions.
- `docs/` — Five reference documentation files (plugins, agents, agent-skills, usage, architecture).
- `README.md` — Project overview and quick-start guide.

### Validating changes

Since there are no linters, tests, or build steps configured in the repo, the primary verification for any change is:

1. **JSON validity** — Ensure `.claude-plugin/marketplace.json` is valid JSON after edits.
2. **Reference integrity** — Every `source`, `agents`, `commands`, and `skills` path in `marketplace.json` must resolve to an existing directory or file under `plugins/`.
3. **No empty files** — All Markdown files should contain meaningful content.

A quick validation script (Python 3):

```bash
python3 -c "
import json, os
with open('.claude-plugin/marketplace.json') as f:
    data = json.load(f)
ok = True
for p in data['plugins']:
    src = p['source'].replace('./', '')
    if not os.path.isdir(src):
        print(f'MISSING dir: {src}'); ok = False
    for a in p.get('agents', []):
        path = os.path.join(src, a.replace('./', ''))
        if not os.path.isfile(path):
            print(f'MISSING agent: {path}'); ok = False
    for c in p.get('commands', []):
        path = os.path.join(src, c.replace('./', ''))
        if not os.path.isfile(path):
            print(f'MISSING command: {path}'); ok = False
    for s in p.get('skills', []):
        path = os.path.join(src, s.replace('./', ''))
        if not os.path.isdir(path) and not os.path.isfile(path):
            print(f'MISSING skill: {path}'); ok = False
print('ALL OK' if ok else 'ISSUES FOUND')
"
```

### Key notes

- No `npm install`, `pip install`, or any dependency step is needed.
- Contributing guidelines are in `.github/CONTRIBUTING.md`.
- When adding a new plugin, create its directory under `plugins/`, add the Markdown files, and register it in `marketplace.json`.
