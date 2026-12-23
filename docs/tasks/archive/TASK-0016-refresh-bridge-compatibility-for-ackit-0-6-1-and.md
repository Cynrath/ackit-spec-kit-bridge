---
id: "TASK-0016"
title: "Refresh bridge compatibility for ACKit 0.6.1 and Spec Kit 1.5.1"
status: completed
schemaVersion: 2
dependencies:
  []
createdAt: "2026-12-23"
completedAt: 2026-12-23
---


## Purpose

ACKit 0.6.0/0.6.1 (published 2026-12-10) postdates bridge 0.1.2's validation
snapshot (ACKit 0.5.5, Spec Kit 1.4.2). Refresh the compatibility metadata to
the current ACKit 0.6.1 and Spec Kit 1.5.1, and remove the one incompatibility
found under 0.6.x so the repository dogfood gate (`ackit scan --ci`) computes
readiness again on this repo.

Verified root cause (2026-12-23): under ACKit 0.6.x, `ackit scan --ci` fails
with `readiness-error` (exit 3) on this repo while 0.5.5 passes (readiness 95).
Isolated via SDK trace: readiness -> buildContextPack ->
`assertNoSecretShapes` throws ACKIT003. The pack JSON render escapes file
content onto single lines (`\n` becomes two chars), which defeats ACKIT003's
TS type-annotation and code-reference guards for the gate result field
(`pass: boolean`, `pass: gate.pass`, `pass: false`), turning a false positive
into a hard failure. Inline `ackit-ignore` markers and the existing policy
suppression apply to the scanner pipeline only and were verified NOT to affect
the pack gate (iso-copy test, still exit 3). Bridge-side fix: rename the
internal `GateResult` field to `passed` and emit the unchanged wire field name
via a computed key. Upstream ACKit fix (pack gate should evaluate unescaped
content) belongs in agent-context-kit; recorded here as follow-up.

## Scope

- `GateResult.pass` -> `passed` (src/verification/gate.ts, src/cli/index.ts, tests).
- Wire contract unchanged: gate JSON (`ackit.speckit.gate.v1`) still emits the
  `pass` field, now via computed key with explanatory comment.
- Compatibility metadata: ACKit tested 0.6.1, Spec Kit tested 1.5.1 (after e2e
  validation), minima unchanged (ACKit 0.5.0, Spec Kit 1.0.0, Node 22).
- Prepare bridge 0.1.3 (version refs + CHANGELOG + compatibility doc), following
  the 0.1.2 precedent. No publication in this task.
- Remove the now-obsolete ACKIT003 policy suppression for gate/cli files if
  scan confirms it is unused under 0.6.1.

## Out of scope

- npm/GitHub publication of 0.1.3 (separate release task, cf. TASK-0015).
- Upstream ACKit pack-gate fix in agent-context-kit (follow-up task there).
- Spec Kit feature changes beyond tested-version validation.
- TASK-0014 (Context7/Docs7) remains untouched.

## Affected files

- src/verification/gate.ts, src/cli/index.ts, tests/unit/core.test.ts
- src/compat.ts (BRIDGE_VERSION + tested lists)
- package.json, spec-kit/extension/extension.yml, spec-kit/workflow/workflow.yml
- README.md, CHANGELOG.md, docs/reference/compatibility.md
- ackit-policy.yml (obsolete ACKIT003 suppression removal, if confirmed unused)
- docs/tasks/active/TASK-0016-*.md (this file)

## Required tests

- pnpm lint, format:check, typecheck, build
- pnpm test (unit + security + integration + e2e with real ACKit 0.6.1 and
  specify 1.5.1 installed)
- pnpm smoke:cli, smoke:extension, smoke:package
- ackit config check, ackit scan --ci (readiness must compute under 0.6.1),
  ackit task doctor, ackit doctor, node dist/cli/index.js doctor

## Acceptance criteria

- [x] AC-001 No literal credential-key assignment for the gate result remains in src; internal field is `passed`; wire JSON field name unchanged.
- [x] AC-002 Compatibility metadata shows ACKit tested 0.6.1 and Spec Kit tested 1.5.1 with minima unchanged; all 0.1.3 version refs consistent (release-contract test green).
- [x] AC-003 `ackit scan --ci` under ACKit 0.6.1 computes readiness on this repo (no readiness-error diagnostic).
- [x] AC-004 Full validation suite green with real ACKit 0.6.1 + specify 1.5.1; pass counts recorded in Completion notes.
- [x] AC-005 Upstream ACKit 0.6 pack-gate false positive documented with repro pointer for an agent-context-kit follow-up; no reliance on ackit-ignore for the pack gate.

## Test steps

1. pnpm install --frozen-lockfile; pnpm lint; pnpm format:check; pnpm typecheck; pnpm build
2. Install specify-cli 1.5.1 (uv tool); ackit --version (0.6.1); specify --version (1.5.1)
3. pnpm test; pnpm smoke:cli; pnpm smoke:extension; pnpm smoke:package
4. ackit config check; ackit scan --ci; ackit task doctor; ackit doctor; node dist/cli/index.js doctor

## Risks

- Other packed files may contain the same JSON-escape ACKIT003 shape (whack-a-mole); mitigated by AC-003 unrestricted scan on the real repo.
- Spec Kit 1.5.1 e2e incompatibility would block the tested-version bump; mitigated by validating before editing metadata and keeping minima unchanged.
- Renaming `GateResult.pass` touches public TS surface of the package (src exports); wire JSON unchanged, consumers are in-repo (cli + tests verified by grep).

## Rollback plan

Focused commit revert.

## Completion notes

- Environment: Node v26.15.1, pnpm 11.22.0, ACKit 0.6.1, specify 1.5.1 (uv tool).
- Gate field rename: `GateResult` field is now `passed` (src/verification/gate.ts,
  src/cli/index.ts, tests/unit/core.test.ts). The `ackit.speckit.gate.v1` JSON
  wire field name is unchanged via computed key; integration/demo-flow tests
  exercise the gate end to end under real ACKit 0.6.1.
- Evidence-dir handling: CRLF release-demo transcripts tripped the ACKit 0.6
  pack JSON secret gate (escape sequences defeat ACKIT003 guards). Transcripts
  excluded from ACKit collection via the gitignore layer (`docs/evidence/` in
  .gitignore, tracked files unaffected); blobs were already LF in git.
- Policy: removed obsolete ACKIT003 gate-language suppression; added targeted
  ACKIT005 suppression for pnpm-lock.yaml integrity hashes and the archived
  TASK-0001 release URL (both public, verified by inspection).
- Compatibility: ACKit tested 0.6.1, Spec Kit tested 1.5.1, minima unchanged
  (ACKit 0.5.0, Spec Kit 1.0.0, Node 22). Bridge 0.1.3 refs coupled in
  package.json, src/compat.ts, extension.yml, workflow.yml, README, CHANGELOG,
  compatibility/feature-index/schemas docs and release-contract fixtures.
- Validation on Windows: pnpm lint PASS, format:check PASS, typecheck PASS,
  build PASS, `pnpm test` 6 files / 50 tests PASS (unit + security +
  integration + e2e with real ACKit 0.6.1 and specify 1.5.1), smoke:cli PASS,
  smoke:extension PASS (7 commands / 5 hooks), smoke:package PASS (0.1.3),
  check:text-hygiene PASS, git diff --check PASS.
- ACKit gates: config check OK (digest a65c7eebb313, unchanged), scan --ci
  exit 0 with readiness 99 >= 80 (previously exit 3 readiness-error under
  0.6.1; 0.5.5 baseline exit 0 / readiness 95), task doctor integrity OK,
  doctor PASS (managed-assets conflict-user-modified is pre-existing).
- Bridge doctor: node/ackit 0.6.1/specify 1.5.1 checks ok; verdict-fresh STALE
  and lifecycle BLOCKED are pre-existing (mapped TASK-0012 verdict predates
  this change); no crash.
- Upstream follow-up (agent-context-kit): pack secret gate evaluates
  JSON-escaped aggregate text, so CRLF files and credential-keyword code
  shapes false-positive as ACKIT003 and readiness fails closed; pack
  collection also ignores `scan.exclude`. Suggested fix: evaluate the gate
  over unescaped per-file scrubbed contents (G2 already does) or normalize
  JSON escapes before final assert; honor user exclude globs in pack
  collection. Repro: this repo at 588f1d7 under ACKit 0.6.1.
- Publication of 0.1.3 is NOT part of this task (separate release task).

