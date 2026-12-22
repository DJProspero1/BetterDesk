# BetterDesk

Remote access between Windows and Android, in both directions, simple enough for a nontechnical accountant to use without help.

Read [PRODUCT.md](PRODUCT.md) and [DESIGN.md](DESIGN.md) before changing the experience, [SECURITY.md](SECURITY.md) before changing capture, control or transport, and [CONTRIBUTING.md](CONTRIBUTING.md) for setup. Work on direct Internet connections starts from the [handoff](docs/plans/DIRECT_CONNECTIONS_HANDOFF.md); keep its status current.

## Product

- Every change applies to both apps, through the shared Kotlin/Compose code. Make a platform exception only when asked or when the OS requires it, and document why.
- Keep it small: fewer steps, plain words, automatic setup. No accounts, roles, invitation links, dashboards or extra settings.
- Change English and European Portuguese copy together.
- A connection survives app switches and rotation. When it ends or fails, revoke input and release capture, sockets, codecs, wake locks and services.
- Icons come from `assets/icon-paths.json` through `scripts/generate-icons.ps1`.

## Security

- No capture or input without local approval or a saved Always allow grant. Never bypass, fake or automate an OS permission, and never let remote input operate BetterDesk's own approval controls.
- Never weaken pairing, TLS pinning, input validation or protocol limits, not even to make a test pass.
- Never log or commit codes, credentials, tickets, screen contents, audio or typed text. Use synthetic content in test screenshots.
- No telemetry, screen recording, microphone, autostart, silent updates or silent file overwrites.
- This repository is public; the website and infrastructure ones are private. Never publish them or their secrets from here.

## Build, test and release

- Build, test, sign and package locally. Never use cloud builds or GitHub Actions. Start a development server only when asked.
- Test what the change affects, on both platforms when the code is shared. If the owner paused tests, wait for a new request before running any.
- Say what was not tested. An emulator is not a physical device, and the 60 FPS target is not a measured result.
- Update the affected documentation in the same change.
- Release with [RELEASING.md](docs/RELEASING.md). Verify the new release before removing the old one, and keep the app identity and signing key so updates still install.

## These instructions

`AGENTS.md` is the source; `CLAUDE.md` and `.claude.md` are identical copies. After editing, run `./scripts/check-agent-instructions.ps1 -Sync` and commit all three. Enable the hook once per clone: `git config core.hooksPath .githooks`.
