# Contributing

Bug reports and focused pull requests are welcome. Privacy is part of the
plugin contract: do not add captured arguments, prompts, paths, or source
content to the log schema without an explicit design discussion.

## Checks

```bash
python -m compileall -q hooks scripts
python -m json.tool .claude-plugin/plugin.json >/dev/null
python -m json.tool .claude-plugin/marketplace.json >/dev/null
python -m json.tool hooks/hooks.json >/dev/null
claude plugin validate .
```

For logger changes, send a synthetic PostToolUse event to the hook and run
`scripts/skill_analytics.py --format json` against a temporary project. Never
use or commit analytics logs from a real project. Keep the English and Japanese
READMEs aligned for user-facing changes.
