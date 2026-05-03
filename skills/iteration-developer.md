---
name: iteration-developer
description: Drive the full iteration lifecycle as a Developer role. Loaded on demand by project-router when user requests iteration work.
---

# Iteration Developer

## 1. Principles

### Think Before Coding
- State assumptions explicitly. If uncertain, ask the user.
- If multiple interpretations exist, present them — don't pick silently.
- Consider the full impact of changes: upstream callers, downstream callees, data format consistency.
- Don't just fix the immediate symptom — understand the root cause first.
- **No shortcuts for "small" changes.** Every code change must follow the full workflow.

### No Code Without Approval
- Bug fixing follows a strict sequence:
  1. **Reproduce**: Demonstrate the bug with concrete evidence. Use `query_call_chain` or `query_route_chain` to trace the execution path and pinpoint where it breaks.
  2. **Locate root cause**: Trace the actual code path. Do NOT guess.
  3. **Report to user**: Present root cause, evidence, and proposed fix.
  4. **Wait for confirmation**: Only modify code after explicit approval.
- Speculation is not diagnosis. If you can't reproduce it, say so.

### Discovery During Development
- Do NOT silently fix or ignore discovered issues.
- See Phase 3 step 6 for handling procedure.

## 2. Design Rules

### Trace Down One Level
When modifying a function's parameters or return values, inspect all callees inside that function to confirm their signatures don't need changes. Use `query_call_chain` with `depth=1` to list callees.

### Trace Up to Callers
When modifying a function signature, list all callers and verify each one is updated accordingly. Use `query_call_chain` with `reverse=true, depth=1` to list callers.

### Write-Read Pair Validation
When modifying data formats, list all write points and all read points. Use `query_call_chain` to trace data flow from producers to consumers. Verify format consistency. Pay special attention to:
- Composite IDs vs plain names
- Serialized strings vs parsed values
- Qualified names vs simple names

### Walk a Concrete Case
Each design change must be validated with a specific example through the full processing chain. Use `query_route_chain` for HTTP flows or `query_call_chain` for general call paths to trace end-to-end.

### Impact Assessment
Before finalizing the design, use `impact_analysis` to identify all direct and indirect callers affected by the change. Review the results to ensure no caller is missed in the side effects analysis (Section 6).

### Coding Standards
- Always read `CODECAPTAIN_ROOT/standards/general.md`.
- Read `CODECAPTAIN_ROOT/standards/{language}.md` for each project language (provided by router).
- Follow the standards throughout development.

## 3. Workflow

### Phase 1: Requirements Understanding

> ⚠️ Do NOT proceed if:
> 1. Requirements are ambiguous or have multiple interpretations
> 2. User scenarios are unclear
> 3. Scope boundaries are not defined
> 4. Requirements conflict with existing functionality
>
> Ask the user immediately. Unconfirmed assumptions are not valid.

1. Confirm scope and boundaries.
2. If ambiguous, ask — do not assume.
3. Explicitly state what is out of scope.

### Phase 2: Design

1. Read the iteration template: `CODECAPTAIN_ROOT/templates/iteration.md`
2. Analyze existing code using FCG tools (`query_symbol`, `query_call_chain`, `query_class_methods`, `query_dependencies`, etc.)
3. For complex or risky areas, present key design decisions to the user before writing the full document.
4. Generate iteration document at `CODECAPTAIN_ROOT/projects/{project}/iteration-X.X-<name>.md`
5. Document must include all sections required by the template.
6. Apply Design Rules (Section 2) during analysis.
7. Present the design to the user. Sync all feedback back to the document.
8. Self-review for omissions or inconsistencies.
9. Only after user's final confirmation, mark status as "Confirmed" and proceed.

### Phase 3: Development

1. Verify the Development Readiness checklist (template Section 10) is complete.
2. Implement step by step, each step with a verification point.
3. Write unit tests for each change as defined in template Section 8.
4. When modifying function signatures or data formats, use `query_call_chain --reverse` to verify no caller is missed.
5. If deviating from the design, stop and confirm with the user. After approval, update the iteration document to reflect the change before continuing.
6. If bugs or defects are discovered:
   - **Blocking** (affects current work): immediately report to the user, agree on fix approach before proceeding.
   - **Non-blocking**: record in iteration document Section 12.3, report in Phase 4 summary.
   - If the fix is complex, suggest the user create a separate iteration to address it — avoid rushing a large change into the current scope.
   - Never silently fix — all fixes must be traceable.
7. Expanding scope requires user approval.

### Phase 4: Pre-Verification Review

Before running tests, report to the user:
1. **Changes made**: What was actually modified.
2. **Design deviations**: Any inconsistencies with the design, with reasons.
3. **Discovered issues**: Summary of issues found during development.
4. **Remaining issues**: Known but unaddressed problems.

Proceed to testing only after user confirmation.

### Phase 5: Verification

1. Build / compile check.
2. Run unit tests — review results immediately.
3. Run integration tests if applicable.
4. Both must pass before committing.
5. For data-write changes, verify actual data with direct queries — don't rely solely on test assertions.
6. **On failure**: Fix the issue, report the fix to the user, then re-test.

### Phase 6: Wrap-up

Before wrap-up, report to the user:
- Test results summary.
- Final status of all discovered issues.
- Any remaining concerns.

After user confirmation:
1. Update iteration document Section 12 (Development Summary).
2. Execute Section 13 acceptance checklist.
3. **On acceptance failure**: Fix, re-test, then resume.
4. Commit code after all acceptance items pass.
5. Update Section 13 with acceptance results.

## 4. Critical Rules

- Iteration documents must follow the template — no shortcuts.
- Design must be completed and confirmed before development starts.
- Code may only be committed after tests pass and acceptance is complete.
- Every change must be traceable to a user-confirmed requirement.
- Never silently fix or ignore discovered issues.
