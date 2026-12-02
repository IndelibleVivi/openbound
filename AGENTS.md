# OpenBound — Repository Contract

Canonical public repository for the `openbound` Skill (`skills/openbound/`). Root `SKILL.md` / `agents/` are retired; `provenance/baseline/` is fixture reference only.

## Hard Invariants

1. **Fact-driven method selection:** Select methods by concrete unresolved facts rather than forcing every `A/B/C/D` branch mechanically.
2. **Paired architecture renders:** When updating `docs/architecture-model.json`, regenerate both language SVGs, Excalidraw sources, and PNG renders together.
3. **Privacy & handoff exclusion:** Keep raw trials, private continuity, and personal handoff notes outside Git. Preserve `.gitattributes` unified-diff rules.
4. **License boundary (SUL-1.0):** Keep repository-wide [LICENSE](LICENSE) (`SUL-1.0`, source-available, not OSI open source) and fixture-scoped MIT notices intact; do not call this repo OSI open source or relicense without the maintainer's explicit decision.

## Verification

```bash
python3 -B tools/validate.py
skill-validate skills/openbound
git diff --check
```
