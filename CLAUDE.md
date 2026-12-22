# BetterDesk

Remote access between Windows and Android, simple enough for a nontechnical accountant to use without help. The decisions are in [PRODUCT.md](PRODUCT.md), [DESIGN.md](DESIGN.md) and [SECURITY.md](SECURITY.md).

- Both apps change together, through the shared code, in English and European Portuguese.
- No capture or input without local approval or a saved Always allow grant. Remote input never operates BetterDesk's own approval controls.
- No telemetry, recording, microphone, autostart or silent updates. Codes, tickets, screen contents and typed text never reach logs or commits.
- Build, test and release locally ([RELEASING.md](docs/RELEASING.md)): no cloud builds, GitHub Actions or dev servers. Keep the app identity and signing key, or updates stop installing.
- Say what was not tested. An emulator is not a phone, and 60 FPS is a target, not a result.
- This repository is public; the website and infrastructure ones are private.
- `CLAUDE.md` and `.claude.md` are copies of this file: run `./scripts/check-agent-instructions.ps1 -Sync` after editing.
