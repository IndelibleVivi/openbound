# Current state

2026-12-02: [IndelibleVivi/openbound](https://github.com/IndelibleVivi/openbound) is the independent public canonical source, with its own `main` history and no fork parent. No Release, package publication or deployment is claimed.

The canonical installation unit remains `skills/openbound/`: one body, seven references, three stdlib runtime tools and optional Codex metadata, 12 files in this distribution. Source changes precede installation changes. No global installation or named-Host activation is claimed for this revision.

The current source provides install/update/doctor profiles for seven Hosts (`codex`, `claude-code`, `opencode`, `pi`, `gemini-cli`, `cursor`, `antigravity`), synthetic trial preparation/assessment and recovery records, explicit `--update` / `--replace-stale` / `--ack-file` / `--terms-file` workflows, hardlink and external-alias compatibility (preserving strict internal `O_NOFOLLOW`), semantic Git index verification, streaming executable hashing, actionable stale/cache diagnostics, `remaining_human_review` guidance, and expanded workflow/secret scanner rules (`pull_request_target`, Anthropic/PyPI/npm/Telegram tokens).

The [architecture](architecture.md) has English and Chinese SVG, PNG and editable Excalidraw editions sharing one semantic model. The Chinese README uses the Chinese diagram.

Local validation on macOS/Python 3.13.3/Git 2.49.0 checks all 176 unit tests, structure/links, relocated CLI checks and `skill-validate`. [Validation](validation.md) separates deterministic checks from Host discovery, activation and full-task evidence layers.

[Hosted CI](https://github.com/IndelibleVivi/openbound/actions/workflows/ci.yml) runs the same provider-neutral gate on Linux/Python 3.10 and macOS/Python 3.13. Results belong to the exact commit shown in each run.

Seven installation profiles are documented routes, not accepted Host integrations. Named-Host explicit/implicit activation, method use, complete outcomes, authorization, live recovery and comparative benefit remain unaccepted until separately observed.

Licensed under [SUL-1.0](../LICENSE) (source-available, not OSI open source); fixture MIT notices remain fixture-scoped. See [license status](../LICENSE-STATUS.md).
