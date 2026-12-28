# AGENTS.md — Sovereign SMS

Canonical instruction file for this repository. `CLAUDE.md`, `GEMINI.md`, and `.cursor/rules/agents.mdc` point here; do not duplicate rules in those files.

## Purpose & Stack
- **Purpose:** Offline Android SMS/MMS fork of Fossify Messages `1.10.3` (GPL-3.0) with an encrypted local vault, non-destructive quarantine/archive rules, local contact cards, and advisory draft guards.
- **Stack:** Kotlin, Android, Gradle (`gradlew`), Detekt.

## Invariants
- Keep the app strictly offline: **no `INTERNET` permission** and no telemetry.
- Never silently discard messages (blocked/unknown senders are kept read/archived or quarantined).
- Preserve encrypted vault data, migrations, and signing continuity.
- Draft guards warn; they never silently destroy user writing.
- Preserve GPL-3.0 attribution and provenance in `docs/PROVENANCE.md`.

## Commands
```sh
./gradlew :app:testDebugUnitTest
./gradlew :app:lintDebug
./gradlew :app:assembleDebug
./gradlew detekt
```

## Context, Checkpoints & Step Caps
- Scope each session to one concrete task; stop once verified.
- Read targeted files or line ranges; after 8–10 tool calls or before a phase shift, output a brief 3–5 bullet checkpoint (done, next, key files/lines).
- If blocked after 2 failed approaches, pause and escalate.
- Report only failing test names and root error lines; mark unrun checks `NOT_RUN`.

## Secret Boundaries
- Never read, print, paste, or commit `.env*`, `*.jks`, `*.keystore`, `*.pem`, `*.key`, `*.p12`, `keystore.properties`, `signing.env`, or auth files.
- Use synthetic fixtures only (no real phone numbers, contacts, or message contents).

## Git Safety
- Inspect `git status` and branch first; preserve unrelated dirty work.
- Use feature branches or `git worktree` when running two agents in parallel.
- Never force-push `main`, rewrite history, or commit/push/release without explicit owner authorization.
