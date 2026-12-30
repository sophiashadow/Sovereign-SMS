# Agent instructions

Canonical for this repository. `CLAUDE.md`, `GEMINI.md`, and `.cursor/rules/agents.mdc` point here; do not duplicate rules in those files. Follow the latest explicit owner instruction.

## Execution
- Check branch, git status, and relevant files first; preserve unrelated work.
- Make the smallest reversible change. Conserve tokens: narrow searches/reads; no broad repo tours, repeated searches, subagents, web research, dependency installs, or broad test suites unless required.
- Test changed behavior first. Never claim tests, builds, device checks, or release status that did not happen.
- Public repo: work on a branch and PR; no direct default-branch pushes, force-pushes, or history rewrites.
- No merge, signing, release, or publication without explicit owner authorization.
- Never read, print, paste, or commit secrets, `.env*`, `*.jks`, `*.keystore`, `*.pem`, `*.key`, `*.p12`, `keystore.properties`, `signing.env`, auth files, personal identity/location/contact data, client records, or private operational details. Use synthetic fixtures.
- Report exact commit/branch, checks/results, skipped checks, blockers, and artifact status.

## Security and data invariants
- Phone-only, local-first app. No `INTERNET` permission or telemetry. Do not add network behavior or permissions without explicit owner approval.
- Contact cards and app records stay in the encrypted local vault; never write them to Android Contacts or cloud backup.
- Carrier SMS/MMS are not end-to-end encrypted. Never imply this app changes carrier-message transport security.
- Preserve messages. Blocked/unknown messages are archived or quarantined per existing behavior, never silently discarded.
- Notification rules affect announcements, not message storage. Draft guard warns; it must not silently block sending.
- Template insertion, availability review, and queue preparation never send messages. Sending requires the user's explicit tap.
- Preserve backup/restore validation, checksums, undo/recovery, and data-safety boundaries. Never claim restore success after a partial/failed write.
- Do not expose aliases, notes, ledger entries, or private app records in logs, notifications, exports, or fixtures beyond the documented user-controlled flows.
- Preserve upstream GPL-3.0 notices and provenance; update `docs/PROVENANCE.md` and third-party notices when dependencies change.

## Validation
- Focused unit tests first; primary local command: `./gradlew testFossDebugUnitTest lintFossDebug assembleFossDebug`.
- Read relevant `docs/STATUS.md`, `THREAT_MODEL.md`, `BACKUP_RESTORE.md`, and `BUILD_AND_SIGNING.md` only when the task touches those areas.
- A successful build is not physical-device acceptance. Report unrun device tests as `NOT_RUN`.
