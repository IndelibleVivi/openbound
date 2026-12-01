# OpenBound — Repository Contract

Canonical public repository for the `openbound` Skill (`skills/openbound/`). Root `SKILL.md` / `agents/` are retired; `provenance/baseline/` is fixture reference only.

## Hard Invariants

1. **Fact-driven method selection:** Select methods by concrete unresolved facts rather than forcing every `A/B/C/D` branch mechanically.
2. **Paired architecture renders:** When updating `docs/architecture-model.json`, regenerate both language SVGs, Excalidraw sources, and PNG renders together.
3. **Privacy & handoff exclusion:** Keep raw trials, private continuity, and handoff notes (`CODEX_HANDOFF.md`) outside Git. Preserve `.gitattributes` unified-diff rules.
4. **No unapproved public license:** Keep current `LICENSING`/fixture posture intact; do not grant a public license without Faye's explicit decision.

## Verification

```bash
python3 -B tools/validate.py
skill-validate skills/openbound
git diff --check
```
