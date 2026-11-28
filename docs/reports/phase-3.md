# Phase 3 report

**Date:** 2026-11-28  
**Integration:** `main` only (historical draft PR #5 / `phase-3` superseded; `phase-*` remotes deleted; day-to-day work merges to `main`)

## Delivered (engineering)

| Story | Status |
| --- | --- |
| EU-042 Tauri + SQLite StorageAdapter | Full invoke surface; web factory selects SQLite in desktop |
| EU-043 Import web export | `#/desktop-import` first-launch file pick + `importJson` |
| EU-044 Installers CI | `.github/workflows/release.yml` unsigned matrix: Linux deb/rpm/AppImage, universal macOS DMG, Windows x64 MSI/NSIS + ARM64 NSIS, draft checksums; Flatpak via `apps/desktop/flatpak/` stub (not a Tauri target) |
| EU-045 Signing | Conditional on secrets; names in runbook / owner checklist |
| EU-046 Auto-updates | Stub commands + between-session banner; real plugin waits on keys |
| EU-048 Window state | `window.json` restore; practice fullscreen toggle |
| EU-047 Reminders | Settings + desktop poll built; Tauri `show_reminder_notification` is a no-op stub; real `tauri-plugin-notification` waits on owner approval |
| EU-049 Matrix + stores | Owner checklist only |
| EU-050 Orient / Welcome design | Orient extracted; stepper + posture/zones/reach; key-sequence progression; Library replay; axe smoke |
| EU-051 Progress / Library / Settings visuals | HubShell side nav; heatmap + crossover; Settings Keyboard/Learning/Access/Data groups |

## Complete learner build (`5dab835`)

Landed on `main` after Orient / design fidelity (PR #6):

- Mastery wired into practice sessions (`recordKeyPress`, fade, unlocks, eyes-up points)
- Real Probe A/B keystroke scoring; Adaptive / Fluency key seeding; Result routes by track
- Library helpers for Coder (EU-034), Numbers (EU-035) and Ghost race (EU-038); reminders helpers (EU-047) as above
- Unsigned packaging matrix expanded (universal macOS, Windows ARM64) plus Flatpak stub docs under `apps/desktop/flatpak/`
- EU-053 Fire Typing Game remains parked (Future / Could) until Gate B and an explicit product-owner go

## CI and test hardening

- Welcome composition baselines: darwin and Linux under `tests/e2e/visual.spec.ts-snapshots/`
- Synthetic paint smoke in `tests/e2e/latency.spec.ts` is browser-aware (50 ms Chromium/Firefox, 200 ms WebKit); **not** NFR-01 — that remains Gate D / keyboard-test K14
- Pages subpath smoke asserts current Welcome headline, privacy line and CTA
- `.github/workflows/ci.yml` caches Playwright browsers and uploads `playwright-output` on e2e failure

## Design fidelity (engineering)

Screens 01–15 composition shells land against `docs/design/` sources. See [FIDELITY-CHECKLIST.md](../design/FIDELITY-CHECKLIST.md). **Signed** column and Playwright PNG baselines for 02–15 wait on product-owner visual pass.

## Phase 2 close-out

- Milestone writers (`first_blind_line`, `all_letters_unlocked`, `crossover_reached`, `first_30_wpm_blind`)
- Phase 2 report marked engineering-complete

## Gate status (do not invent passes)

| Gate | Status |
| --- | --- |
| Gate B (private beta / D1.3–D1.4) | **Open.** Needs 20+ real learners, JSON exports, `pnpm beta-report`. Not claimed from fixtures. |
| Gate C (a11y / metrics) | Engineering axe smoke on funnel routes; owner cohort metrics still required |
| Gate D (keyboard matrix) | Owner hardware only |

## Needs a person

See [docs/phase-3-owner-checklist.md](../phase-3-owner-checklist.md):

- Gate B / Gate C from real exports
- FIDELITY-CHECKLIST Signed column (light/dark/HC/RM)
- Signing secrets, notarization, Authenticode
- Keyboard matrix Gate D; Microsoft Store / Flathub
- Confirm ADR 0001; fill PRIVACY/SECURITY placeholders; second-person runbook test

## Handover (D3.5)

- [x] README status current
- [x] Engineering stop recorded: **no Phase 4 until Gate B decision and desktop owner gates**
- [ ] PRIVACY.md / SECURITY.md placeholders filled by product owner
- [ ] Release runbook tested by a second person
- [ ] CHANGELOG released section for first desktop version

## Explicitly out of scope until gates

- Phase 4 (accounts, classroom, more languages)
- Claiming public web v1 (D2.1) or signed store releases without owner checklist items
