# AGENTS.md

## Cursor Cloud specific instructions

This is a **content-only repository** — a Claude Code plugin marketplace. There is no executable application code, no build system, no test framework, no package manager, and no services to run.

### Repository structure

- `.claude-plugin/marketplace.json` — master registry defining all 66 plugins (valid JSON, ~2000 lines)
- `plugins/` — 66 plugin directories, each with optional `agents/`, `commands/`, and `skills/` subdirectories
- `docs/` — documentation (architecture, usage, agents, plugins, agent-skills)
- All content is Markdown (299+ `.md` files in `plugins/`, 5 in `docs/`)

### Validation (in lieu of lint/test/build)

Since there is no linting, testing, or build tooling configured in the repository, validate changes with:

```bash
# Validate marketplace.json is valid JSON
python3 -c "import json; json.load(open('.claude-plugin/marketplace.json')); print('OK')"

# Cross-check that every plugin in the registry has a matching directory
python3 -c "
import json, os
data = json.load(open('.claude-plugin/marketplace.json'))
for p in data['plugins']:
    d = p['source'].replace('./plugins/', '')
    assert os.path.isdir(f'plugins/{d}'), f'Missing: {d}'
print('All plugin directories exist')
"
```

### Contributing changes

- When adding or modifying a plugin, update both the Markdown files in `plugins/<name>/` **and** the corresponding entry in `.claude-plugin/marketplace.json`.
- Plugin directories must contain at least `agents/` or `commands/` (one exception: `developer-essentials`).
- Follow hyphen-case naming for directories and files.
- See `docs/architecture.md` and `.github/CONTRIBUTING.md` for full guidelines.
