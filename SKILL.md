---
name: inkwell
description: Zectrix e-ink display (400×300) — push images, render dashboards, control via Python SDK
---

# inkwell — Zectrix E-Ink Display Control

## When to use
Control the Zectrix e-ink display (400×300, MAC 20:6E:F1:B5:9E:0C), push images, render dashboards, manage pages.

## Critical path rule
**Hermes skill symlink** must point to `skill/` subdirectory, NOT project root:
```
~/.hermes/skills/creative/inkwell → ~/Coding/inkwell/skill/
```
**pip editable install** must target project root `~/Coding/inkwell/`, NOT `skill/`:
```
pip3 install -e ~/Coding/inkwell
```

Breaking this causes `ModuleNotFoundError: No module named 'inkwell'` in scripts that import the SDK.

## Token Dashboard
- Daily push: hourly via cronjob `Token Dashboard Daily` (job_id: `07ec9810f6b1`)
- Weekly push: hourly via cronjob `Token Dashboard Weekly` (job_id: `5e5221cc36b1`)
- Manual run: `cd ~/Coding/inkwell && python3 -m skill.scripts.token_dashboard`
- Weekly: `cd ~/Coding/inkwell && python3 -m skill.scripts.token_dashboard --weekly`
- Dry run (no push): `--dry-run`

## Commands
```bash
# Push an image directly
cd ~/Coding/inkwell
python3 -c "
from inkwell import ZectrixClient
client = ZectrixClient()
client.display.push_image(open('image.png','rb').read(), page_id='1')
print('pushed')
"

# Check if module loads
python3 -c "from inkwell import ZectrixClient; print('OK')"
```

## Skill structure
- Hermes-loaded SKILL.md lives in `~/Coding/inkwell/skill/` (this file is the project-level reference only)
- Run history for the token dashboard: `~/Coding/inkwell/skill/references/run-log.md`
- Python SDK source in `~/Coding/inkwell/src/inkwell/`
- Token dashboard: `~/Coding/inkwell/skill/scripts/token_dashboard.py`

## If `from inkwell import ZectrixClient` fails
1. `pip3 show inkwell | grep -E "Location|Editable"` — check install root
2. Fix pip: `pip3 install -e ~/Coding/inkwell`
3. Fix symlink: `rm ~/.hermes/skills/creative/inkwell && ln -s /home/jerry/Coding/inkwell/skill ~/.hermes/skills/creative/inkwell`
4. Verify: `python3 -c "from inkwell import ZectrixClient; print('OK')"`
