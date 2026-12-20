# sage-pai-skills

Public Claude Code marketplace of PAI skills. Single source of truth: GitHub `main` on `RubyWolff27/sage-pai-skills`. Never push directly to `main`; every change goes through a pull request.

## Branch and handover

Work on `agent/<tool>/<slug>`. Open a **draft** PR on first push. Keep the PR body current: **Done / Next / Decisions / How to verify**. Do not merge or publish unless Ruby asks.

## Layout (verified)

`.claude-plugin/marketplace.json` registers each plugin. On disk: `plugins/<name>/.claude-plugin/plugin.json` plus `plugins/<name>/skills/<SkillName>/SKILL.md`. Marketplace `source` must match the plugin folder; `plugin.json` `name` must match the marketplace entry; each plugin needs at least one `SKILL.md`.

## Validate before you push

No package manager or test suite in this repo. From the root, confirm marketplace JSON parses and every registered plugin has a matching `plugin.json` and a `SKILL.md`:

```bash
python3 -c 'import json,os,sys; m=json.load(open(".claude-plugin/marketplace.json")); e=[]
for p in m["plugins"]:
 s,n=p["source"],p["name"]; pj=os.path.join(s,".claude-plugin","plugin.json")
 if not os.path.isfile(pj): e.append("missing "+pj); continue
 if json.load(open(pj)).get("name")!=n: e.append("name mismatch: "+n)
 if not any("SKILL.md" in f for _,_,f in os.walk(os.path.join(s,"skills"))): e.append("no SKILL.md in "+s)
sys.exit("\n".join(e) or 0) if e else print("OK: %d plugins"%len(m["plugins"]))'
```

Claude Code: `/plugins marketplace add github.com/RubyWolff27/sage-pai-skills` then `/plugins install <name>`.

## Public repo boundary

Never commit secrets, tokens, credentials, personal data, private hostnames, server paths, IP addresses, or internal infrastructure. Keep skills distributable: no private accounts or machine-specific paths.
