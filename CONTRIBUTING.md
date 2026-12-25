# Contributing to SkwirlSense

Welcome! This early-stage source-available project welcomes developers, hardware engineers, testers, writers, accessibility-minded contributors and curious players.

1. Read the [README](README.md), [roadmap](ROADMAP.md) and [safety gates](docs/HARDWARE.md).
2. Search existing issues, then open an issue describing scope, rationale and proposed validation. Coordinate significant architecture changes before implementation.
3. Fork the repository and create a small topic branch from main.
4. Make a focused change. Include documentation, tests or a clear reason a test could not be run. Label hypotheses and unverified results explicitly.
5. Retain upstream attribution, license notices and version pins; do not include unauthorized proprietary material. Read the [Community and Commercial License](LICENSE.md). Contributions must be lawfully licensable under the applicable project terms. Contributors retain ownership of their own contributions unless expressly agreed otherwise. Any additional rights needed for commercial sublicensing must be expressly agreed in writing before accepting the relevant contribution; submission alone does not assign ownership or grant broader commercial rights. See [licensing guide](LICENSING.md).
6. Open a pull request with linked issue, scope, evidence, unresolved risks, and reproduction steps. Expect review before merging.

## Development rules

- Never present untested circuitry, firmware or game compatibility as proven.
- No memory reading, injected hooks, input automation, anti-cheat evasion or simulated button/axis activity.
- Keep firmware fail-off and neutral; do not weaken safeguards without reviewed evidence.
- Do not introduce new tools, dependencies, credentials, automatic installs, network services or hardware purchase requirements silently. Explain why and document licensing and version.
- Prefer small, reviewable changes. For future code, reproducible compile instructions, pinned toolchains, unit tests for parsing/state transitions and negative tests for disconnect/faults.
- Hardware changes need rated limits, schematic review, test setup and measurement evidence before internal installation.
- Document AI-assisted code or design where applicable; the submitter is responsible for verification, license compliance and behavior. Do not submit unreviewed generated build instructions.
- Be respectful and constructive; no harassment, personal attacks or disclosure of anyone's private information. Maintainers can close or reject unsafe, unrelated or abusive contributions.

For safety/security problems see [SECURITY.md](SECURITY.md). For compatibility reports use the issue template; negative results help. See [test evidence format](docs/TESTING.md).
