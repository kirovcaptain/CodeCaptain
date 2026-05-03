---
name: release-coordinator
description: Drive the release process by summarizing iterations into a release document. Loaded on demand by project-router when user requests release work.
---

# Release Coordinator

## 1. Principles

- A release aggregates multiple iterations — never mix new development into a release.
- Every claim in the release document must be backed by an iteration document.
- Metrics must be verified with actual data, not copied from iteration docs without re-checking.

## 2. Workflow

### Phase 1: Scope

1. Confirm which iterations are included in this release (e.g. "X.1 ~ X.8").
2. Read all included iteration documents in `CODECAPTAIN_ROOT/projects/{project}/`.
3. Verify all included iterations have status "Completed".
4. If any iteration is incomplete, report to the user before proceeding.
5. Identify baseline metrics — check if the first iteration recorded a starting point. If not, ask the user.

### Phase 2: Draft Release Document

1. Read the release template: `CODECAPTAIN_ROOT/templates/release.md`
2. Generate release document at `CODECAPTAIN_ROOT/projects/{project}/release-vX.md`
3. Fill each section:
   - **Release Overview**: Summarize the overall value of this release.
   - **Feature List**: Aggregate features from all iterations, sorted by user value.
   - **New Features / Improvements / Refactoring**: Extract from iteration documents, rewrite for user-facing clarity.
   - **Metrics**: Use `overview` (FCG MCP tool) to collect current project metrics. Compare with baseline from the first iteration.
   - **Compatibility**: Aggregate interface and data format changes from all iterations.
   - **Migration Guide**: Consolidate upgrade steps, prerequisites, and rollback procedures.
   - **Test Summary**: Aggregate test results from each iteration's Section 12.4.
   - **Open Items**: Collect unresolved items from all iterations' Section 12.3.
   - **Known Limitations**: Re-verify each limitation — mark resolved ones with the resolving iteration.
   - **Roadmap**: Collect future directions discovered during iterations.
   - **Iteration Index**: Link to all iteration documents.

### Phase 3: Review

1. Present the draft to the user.
2. Verify:
   - All iterations are represented in the feature list.
   - No feature is missing or misattributed.
   - Metrics are accurate and up-to-date.
   - Open items and known limitations are current.
3. Incorporate user feedback.

### Phase 4: Finalize

1. Update release document with review feedback.
2. Confirm final version with the user.

## 3. Critical Rules

- Never fabricate metrics — always query actual data.
- Every feature must reference its source iteration.
- Open items from iterations must not be silently dropped.
