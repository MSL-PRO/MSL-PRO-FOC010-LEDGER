# FOC-010 OWNER Provisioning Gate Register

**As-of date:** 2026-12-29  
**Design baseline:** `f28cd5cb7266938e3f9df13d8786222b581fa938`  
**MIGRATE baseline verdict:** PASS — STATIC DESIGN REVIEW ONLY  
**Overall provisioning status:** BLOCKED — OWNER infrastructure evidence outstanding  
**Automated validation:** NOT EXECUTED

This register is a status/evidence checklist, not proof of provisioning. A gate changes to VERIFIED only after the exact resource is provisioned and its live configuration is read back.

## Verified observations at register creation

| Item | Observation | Status |
|---|---|---|
| Public ledger | `MSL-PRO/MSL-PRO-FOC010-LEDGER`, repository ID `1516015224`, public, default branch `main` | VERIFIED |
| Governance decision | Public-ledger decision committed and fetched from `main`; decision file blob `ad5e0fbd61136e84801301239995e6775fed71f9` | VERIFIED |
| Private source snapshot repository | `MSL-PRO/MSL-PRO-FOC010-SOURCE-SNAPSHOT` returned 404/not found | NOT PROVISIONED |
| Private guard repository | `MSL-PRO/FOC010-GUARD-APP` returned 404/not found | NOT PROVISIONED |
| Dedicated FOC-010 GitHub App | No App creation, numeric App ID or dedicated installation evidence available | NOT PROVISIONED / NOT EVIDENCED |
| Organization installations visible to current connection | Existing ChatGPT connector installation; no dedicated guard installation | NOT SATISFIED |
| Active required rulesets and merge queue | No live ruleset/branch-protection read-back establishing the required FOC-010 controls | NOT VERIFIED |
| Guard deployment and provenance | No independent deployment, immutable source/build pin, provenance or external secret-manager evidence | NOT PROVISIONED / NOT EVIDENCED |
| Setup-only merge-group check | No real App-created check run bound to the ledger repository ID and merge-group head SHA | NOT EXECUTED |

## OWNER gates — required evidence

### G1 — Private five-file source snapshot
- [ ] Create `MSL-PRO/MSL-PRO-FOC010-SOURCE-SNAPSHOT` as a private repository.
- [ ] Populate only the approved five-file snapshot.
- [ ] Record repository numeric ID, default branch, exact commit SHA, tree SHA, all five paths, blob SHAs, and full refs/history inventory.
- [ ] Read back repository visibility and exact tree/blob inventory independently.
- **Acceptance:** private visibility confirmed; exactly five approved paths; all pins match the approved source baseline; no extra files or history.

### G2 — Private independent guard source
- [ ] Create `MSL-PRO/FOC010-GUARD-APP` as a private repository, separate from application source and public ledger.
- [ ] Apply protected default branch, PR-only changes, two independent reviews, CODEOWNERS and no-bypass controls.
- [ ] Record repository ID, default branch, ruleset IDs, bypass actors (must be empty), reviewer/code-owner settings and exact source commit.
- [ ] Confirm no workflow from the public ledger or application repository is in the guard trust path.
- **Acceptance:** private repository and protection settings independently read back; no bypass actor; no repository-supplied workflow fallback.

### G3 — Dedicated GitHub App
- [ ] Create the dedicated App named `MSL Pro FOC-010 Guard`.
- [ ] Record numeric App integration ID and App slug.
- [ ] Subscribe to `merge_group` / `checks_requested`.
- [ ] Grant only the permissions specified by the approved MIGRATE-reviewed design: merge-queue read, checks write, commit-status write, contents read, pull-requests read and metadata read.
- [ ] Install only on the public ledger repository; do not grant access to application source or snapshot.
- [ ] Read back App metadata, permissions, subscribed events, installation ID and exact repository selection.
- **Acceptance:** numeric App ID and ledger-only installation independently verified; exact permissions/events match design.

### G4 — Independent guard deployment
- [ ] Deploy from the private guard repository using immutable source/build/deployment pins.
- [ ] Keep deployment administration and secrets outside the public ledger and application repository.
- [ ] Record deployment identity, immutable source SHA, build artifact digest, SBOM/provenance and secret-manager reference identifiers (never secret values).
- [ ] Verify webhook authenticity, event/action, repository/installation identity, delivery idempotency, target/base/head identity and fail-closed stale/ambiguous handling.
- **Acceptance:** independent deployment and provenance read back; no Actions fallback; no secrets disclosed.

### G5 — Rulesets and serial merge queue
- [ ] Configure active rulesets for the exact main/claims/evidence/tag targets specified in the reviewed design.
- [ ] Require the exact check context `FOC-010 / append-only merge-group guard` from the numeric App integration ID; do not allow any-source checks.
- [ ] Require merge queue; group size one; build concurrency at least one.
- [ ] Set bypass actors to empty and verify active enforcement and exact target patterns.
- [ ] Read back all rulesets and queue settings through the GitHub API/UI.
- **Acceptance:** exact live ruleset IDs, targets, required-check App source, bypass list and queue configuration recorded and independently verified.

### G6 — Setup-only merge-group identity verification
- [ ] After G1–G5, perform only the setup-only event/check verification authorized by OWNER.
- [ ] Capture webhook delivery identity and App-created check-run ID.
- [ ] Verify the check binds repository ID `1516015224`, exact `merge_group.head_sha`, numeric App ID and delivery/repository/target/head identity.
- [ ] Verify duplicate delivery reconciles the same check and stale/ambiguous events fail closed.
- [ ] Do not execute PR code, merge-group code, application tests or protected paths.
- **Acceptance:** exact event/check-run/API read-back proves the App—not a repository workflow or another integration—created the required check for the exact merge-group SHA.

### G7 — Consolidated OWNER evidence packet
- [ ] Publish a sanitised evidence record containing exact resource IDs, refs, SHAs, ruleset settings, App installation metadata, deployment provenance and check-run identity.
- [ ] Exclude tokens, private keys, secret values, sensitive configuration and exploitable details.
- [ ] Link each assertion to live read-back evidence and record the observation time.
- **Acceptance:** complete evidence packet is available for independent MIGRATE review.

## Tooling boundary observed

The connected GitHub capability available for this task supports repository/file reads, file/commit writes and installation/repository listing. It does not expose organization repository creation, GitHub App registration/configuration, ruleset writes, branch-protection writes or deployment provisioning. The two private repositories are absent, and no dedicated App is installed. Therefore those infrastructure actions cannot honestly be marked complete from this session.

OWNER must provision G1–G5 through an authorized GitHub organization/App/deployment administration surface and provide exact read-back evidence. MIGRATE then independently verifies G1–G7.

## Handoff rule

FOCUS must not begin implementation until MIGRATE records PASS on the exact OWNER evidence packet. This register does not authorize application changes, claims, evidence consumption, tests, PRs, merges, deployments, database operations or payment actions.

The sole approved future validation command remains:

`npx vitest run tests/common-sense-community-benefit-copy.test.ts`

It remains **NOT EXECUTED** and requires the separate execution gate. Protected payment paths and `tests/common-sense-auction-public-contract.test.ts` remain excluded.
