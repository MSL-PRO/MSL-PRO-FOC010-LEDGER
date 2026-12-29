# FOC-010 Public Ledger Governance Decision

**Decision date:** 2026-12-29  
**Decision authority:** MSL Pro project owner (explicit direction in the project conversation)  
**Scope:** Visibility and publication boundary for the FOC-010 educational engineering ledger.

## Decision

The repository `MSL-PRO/MSL-PRO-FOC010-LEDGER` is intentionally **public**. Its purpose is to let students and the public observe authentic engineering work as it happens, including agent responsibilities, delegation, independent review, corrections, approvals, evidence and validation history. The ledger is an educational record of the real development process, not merely a polished showcase.

The earlier suggestion to make this ledger private is withdrawn. The ledger must not be made private merely because it documents development activity.

## Publication boundary

| Material | Required visibility / handling |
|---|---|
| Sanitised FOC-010 governance records, agent decisions, review history and safe audit evidence | Public ledger |
| Application source | Private |
| Five-file source snapshot | Private |
| Independent guard source and implementation | Private |
| Secrets, credentials, tokens, private keys, sensitive infrastructure details and exploitable security information | Never publish |

Before any record is published, its contents must be checked against this boundary. Public records must not expose credentials, sensitive deployment configuration, exploitable implementation details or private application material.

## Separation of duties and controls

1. The public ledger is a documentation and learning surface; it is not the trust anchor for the merge-group guard.
2. The guard implementation and deployment must be independently administered and remain outside the public ledger and application source trust path.
3. The source snapshot remains private and is limited to the approved five-file scope.
4. A public record or a design-review PASS does not constitute infrastructure provisioning, OWNER approval of unrelated controls, implementation authorization, claim authorization or test-execution authorization.
5. Provisioning and enforcement claims require exact identifiers and independent read-back evidence.
6. No application implementation, claim publication/consumption, evidence creation, tests, PRs, merges, deployments, database changes or payment actions are authorized by this visibility decision.

## Educational intent

The intended learning model is:

**Watch → Understand → Question → Reproduce → Build**

Students should be able to inspect a genuine, sanitised engineering history and learn how AI-supervised engineering uses role separation, scoped delegation, independent review, GitHub controls, validation, failure analysis and correction.

## Current FOC-010 execution boundary

- MIGRATE review of `f28cd5cb7266938e3f9df13d8786222b581fa938` is **PASS — STATIC DESIGN REVIEW ONLY**.
- Automated validation remains **NOT EXECUTED**.
- The sole approved future command remains `npx vitest run tests/common-sense-community-benefit-copy.test.ts`, and it is not authorized to run until all gates and the separate execution authorization are satisfied.
- Protected payment paths and `tests/common-sense-auction-public-contract.test.ts` remain excluded.
- The public-ledger decision does not waive any OWNER provisioning gate.

## Outstanding provisioning gates

The following are not evidenced as provisioned by this record:

- Private five-file source snapshot repository and exact snapshot inventory.
- Private independent guard repository and protected source controls.
- Dedicated GitHub App creation, numeric App ID, exact permissions and ledger-only installation.
- Independently pinned and protected guard deployment, provenance and secret-manager configuration.
- Active rulesets with exact App-bound required check, no bypass actors, and required serial merge queue.
- Setup-only merge-group event and real App-created check-run identity read-back.
- Complete repository, ruleset, installation, snapshot and deployment read-back evidence.

Each gate must be marked complete only after the responsible OWNER provisions it and supplies exact identifiers and read-back evidence. MIGRATE independently verifies that evidence before FOCUS is authorized to begin implementation.

## Ownership

- **FOCUS:** maintain the scoped design and prepare implementation only after all gates are verified.
- **OWNER:** make the outstanding infrastructure and governance provisions and supply read-back evidence.
- **MIGRATE:** independently verify OWNER evidence and record PASS or BLOCKED.
- **Tamina:** not the integration owner for this workflow.

This record establishes the public-ledger visibility decision only. It does not claim that any outstanding infrastructure gate has been completed.
