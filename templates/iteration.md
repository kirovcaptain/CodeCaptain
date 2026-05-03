# Iteration X.X: [Title]

> **Status**: Draft / In Review / Confirmed / In Development / Completed
>
> | Version | Date | Changes |
> |---------|------|---------|
> | v1.0 | YYYY-MM-DD | Initial draft |

---

## 1. Iteration Goal

### 1.1 Requirements

[Describe the user scenario, pain points, and why this change is needed]

### 1.2 Scope

[List specific deliverables and explicit boundaries — what's in and what's out]

1. ...
2. ...

---

## 2. Background

[Current system state in this area and why the change is needed]

---

## 3. Existing Code Analysis

### 3.1 Modules & Interfaces

[List all modules and interfaces (REST APIs, CLI commands, MCP tools, etc.) involved in this iteration]

### 3.2 Call Chain Analysis

> Trace key call paths relevant to this iteration. Focus on critical steps —
> omit trivial intermediaries (logging, validation wrappers, etc.)

#### 3.2.X [Chain Name]

[Entry point → ... → key step → ... → terminal call]

### 3.3 Core Functions & Interfaces

[Detailed description of key functions/interfaces that will be affected]

#### 3.3.X [Function/Interface Name]

- **File**: `path/to/file:line`
- **Signature**: `...`
- **Purpose**: ...
- **Callers**: ...
- **Callees**: ...

### 3.4 Data Models

[Data structures, database tables/schemas, configuration formats involved]

#### 3.4.X [Model/Table Name]

- **Location**: `path/to/file`
- **Fields**: ...
- **Used by**: ...

---

## 4. Feasibility

### 4.1 Data

[What existing data supports this requirement? If insufficient, what is missing?]

### 4.2 Architecture

[What existing architecture supports this requirement? If insufficient, what needs to be added and why?]

---

## 5. Design

### 5.1 Overview

[High-level approach — summarize the solution in one or two paragraphs]

### 5.2 API / Interface Changes

[New or modified APIs, CLI commands, MCP tools, REST endpoints, etc.]

### 5.3 Logic Changes

[Internal logic modifications — control flow, algorithms, business rules]

### 5.4 Data Changes

[Schema changes, data format changes, migration requirements]

### 5.5 Performance Impact

[How will this design affect system performance — response time, throughput, memory, storage?]

### 5.6 File Changelist

| File | Change Type | Description |
|------|-------------|-------------|
| ... | New / Modified / Deleted | ... |

---

## 6. Side Effects

> For each change in the design (Section 5), trace all callers and dependents
> to assess impact on existing functionality. Every change must be analyzed.

### 6.X [Side Effect Name]

- **Source change**: [Which design change from Section 5]
- **Affected area**: ...
- **Severity**: Low / Medium / High
- **Investigation**: [How you verified the impact]
- **Conclusion**: Cleared / At risk
- **Mitigation**: [If at risk, how to address it]

---

## 7. Risks

> Potential issues that may cause incorrect behavior or system failure.
> Each risk must be investigated with a clear conclusion.

### 7.X [Risk Name]

- **Probability**: Low / Medium / High
- **Impact**: [Consequence if it occurs]
- **Investigation**: [How you verified]
- **Conclusion**: Cleared / Confirmed
- **Mitigation**: [If confirmed, how to address it]

---

## 8. Test Cases

### 8.1 Test Requirements

> Every change in the design (Section 5) must have corresponding unit tests.
> Each test case must specify:
> - **Input boundary**: normal values, edge values (empty, null, max, min), invalid values
> - **Verification granularity**: what exactly is asserted — return value, state change, error type, side effect
> - **Isolation**: test one behavior per case, mock external dependencies

### 8.2 Integration Tests

[End-to-end test scenarios, if applicable]

### 8.3 Test Matrix

| Test ID | Scenario | Level | Design Ref | Verification |
|---------|----------|-------|------------|--------------|
| T-01 | ... | Unit / Integration | 5.X | ... |

---

## 9. Decision Log

> Collect all design alternatives from Section 5, mitigations from Section 6 and 7.
> Every item must have a decision before development starts.

| ID | Source | Options | Decision | Rationale |
|----|--------|---------|----------|-----------|
| D-01 | 5.X | A: ... / B: ... | ⬜ Pending | |

---

## 10. Development Readiness

- [ ] All decisions made — no ⬜ Pending items in Section 9
- [ ] All side effects investigated — Section 6 complete
- [ ] All risks investigated — Section 7 complete
- [ ] Test cases cover all design changes — Section 8 maps to Section 5
- [ ] Document status updated to "Confirmed"

---

## 11. Out of Scope

[Related improvements not included in this iteration]

---

## 12. Development Summary

### 12.1 Completed

| Planned Item | Status | Notes |
|--------------|--------|-------|
| ... | ✅ Done / ⚠️ Partial / ❌ Not done | |

### 12.2 Design Deviations

| Original Design | Actual Implementation | Reason |
|-----------------|----------------------|--------|
| ... | ... | ... |

### 12.3 Issues Found During Development

| Issue | Severity | Resolution | Resolved? |
|-------|----------|------------|-----------|
| ... | ... | ... | ✅ / ❌ |

### 12.4 Test Results

> Each result must reference the Test ID from Section 8.3.

| Test ID | Scenario | Design Ref | Level | Result | Notes |
|---------|----------|------------|-------|--------|-------|
| T-01 | ... | 5.X | Unit | ✅ / ❌ | |

---

## 13. Acceptance

### 13.1 Checklist

| ID | Scenario | Expected | Actual | Status |
|----|----------|----------|--------|--------|
| A-01 | ... | ... | ... | ✅ / ❌ |

### 13.2 Regression Check

[Verify existing functionality is not broken]

| Scenario | Result |
|----------|--------|
| ... | ✅ / ❌ |
