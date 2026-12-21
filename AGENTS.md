# Agent brief — sitekit

Made by Maria. Licence: Apache-2.0 (LICENSE, NOTICE). Credit name is "Maria" only.

1. Follow docs/ARCHITECTURE.md. Implement **v1 scope only**; roadmap/future items stay out (write them in ROADMAP.md if useful).
2. MT5 / MetaTrader: **strictly read-only**. No order placement, modification, closing or any trading call. Not affiliated with MetaQuotes; MT5 is a MetaQuotes trademark.
3. Tests are required for every module: unit tests for core logic, golden/fixture tests for parsers. Work is done only when build and tests pass; report the exact commands and results in STATUS.md.
4. Node/Python: `npm test` (and `pytest` if Python is used) must pass on Linux.
5. No network publishing: no git push, no git remote, no package publishing, no uploads, no telemetry. Network use at runtime only where the architecture requires it, opt-in and documented.
6. Stay inside this repository directory. Do not read or modify anything outside it (other than toolchain caches). Never read or print credentials.
7. Keep LICENSE and NOTICE unchanged. README must keep "Made by Maria" as its first line. UI apps show "Made by Maria" in an About screen. Store copy: "free and open source (Apache-2.0)". Add SPDX-License-Identifier: Apache-2.0 headers to source files. Third-party deps: MIT/BSD/ISC/Apache-2.0/Zlib only; record them in THIRD_PARTY.md; no GPL code.
8. Commit locally in small, meaningful commits (author Maria). At the end write STATUS.md: what is built, build/test commands and results, LOC, tests needing real Windows, open issues.

<!-- uika:law:begin -->
## Uika estate law (generated; never this block)
- **Session start:** on open-ended resumption or multi-file edits, run mtime freshness scan and read `WORKSTACK.md` (`LEARNINGS.md` before heavy builds if present); skip on scoped/named targets.
- **Posture:** near-autopilot, secrets locked, self-edit lock full (governance files locked; `WORKSTACK.md` thread edits allowed, never its `Verification` section).
- **Git & names:** `<harness>.<role>` ({claude, codex, opencode, cline, gemini, commandcode, dsh, freebuff, mimo, hermes}; {tower, scout, impl, review, judge}; model is a field); branch `<feat|fix|docs|chore>/<kebab>` (<= 4 words). Never push or rewrite main.
- **Prose (ADR-0062):** direct claims with numbers and file names, noun-phrase headers, no metaphors (`skills/plain-prose`).
- **Native rendering (ADR-0077):** Chromium/WebView2 for prototyping/testing only; ship native rendering in live builds (`skills/native-rendering`).
- **Incidents & finish (ADR-0071):** log Encore SIM in `LEARNINGS.md` (if present) on failures, OOM, timeouts, or workarounds; update `WORKSTACK.md` with `From→To / Done / Next / Files / Verify / Blockers` and run repo tests (or `uika session check` if `uika` is on PATH).
<!-- uika:generated from estate.json; edit the source, not this file -->
<!-- uika:docs v1 · sha256:122c69acf9d1 -->
<!-- uika:law:end -->
