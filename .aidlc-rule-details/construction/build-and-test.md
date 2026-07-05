# Build and Test

## Purpose
Execute comprehensive quality validation across all units through a structured process.

## Prerequisites
- Code Generation must be complete for ALL units
- All unit code and tests must be generated
- Build dependencies and configuration must be in place

## Overview
The Build and Test stage establishes comprehensive quality validation through a structured process. This stage generates instruction documents that guide the build and test execution.

## Steps to Execute

### Step 1: Analyze Testing Requirements

Analyze testing requirements across all dimensions:
- **Unit Tests**: Test individual components in isolation
- **Integration Tests**: Test interactions between components
- **Performance Tests**: Benchmark response time, throughput, error rates
- **End-to-End Tests**: Test complete user workflows
- **Contract Tests**: Test API contracts between services
- **Security Tests**: Test for common security vulnerabilities

### Step 2: Generate Build Instructions

Create `aidlc-docs/construction/build-and-test/build-instructions.md`:
- Build prerequisites and environment setup
- Step-by-step build procedures for each unit
- Dependency installation commands
- Build verification commands
- Expected outputs and success criteria
- Troubleshooting guidance for common build failures

### Step 3: Generate Unit Test Instructions

Create `aidlc-docs/construction/build-and-test/unit-test-instructions.md`:
- How to execute unit tests for each unit
- Coverage thresholds and expectations
- How to interpret test results
- Expected pass/fail counts
- Troubleshooting guidance

### Step 4: Generate Integration Test Instructions

Create `aidlc-docs/construction/build-and-test/integration-test-instructions.md`:
- Integration test scenarios between components
- Environment setup required for integration testing
- How to execute integration test suites
- Expected outcomes for each test scenario
- Troubleshooting guidance

### Step 5: Generate Performance Test Instructions (if applicable)

Create `aidlc-docs/construction/build-and-test/performance-test-instructions.md`:
- Performance benchmarking scenarios
- Response time targets
- Throughput requirements
- Load testing configuration
- Performance thresholds and pass/fail criteria

### Step 6: Generate Additional Test Instructions (if applicable)

Create additional test instruction files as needed:
- `security-test-instructions.md` - Security scanning and vulnerability testing
- `e2e-test-instructions.md` - End-to-end test execution
- `contract-test-instructions.md` - API contract test execution

### Step 7: Generate Build and Test Summary

Create `aidlc-docs/construction/build-and-test/build-and-test-summary.md`:
- Summary of all build artifacts
- Test pass/fail counts per category
- Overall build and test readiness assessment
- Known issues or limitations
- Recommended next steps

### Step 8: Update State Tracking

Update `aidlc-docs/aidlc-state.md` to mark Build and Test complete.

### Step 9: Present Completion Message

```markdown
# Build and Test Complete

[AI-generated summary of build and test instructions created]

> **REVIEW REQUIRED:**
> Please examine the build and test artifacts at: `aidlc-docs/construction/build-and-test/`

> **WHAT'S NEXT?**
>
> **You may:**
>
> **Request Changes** - Ask for modifications to build or test instructions
> **Approve & Continue** - Approve and proceed to **Operations** (or project completion)

---
```

### Step 10: Wait for Explicit Approval
- Ask: "**Build and test instructions complete. Ready to proceed?**"
- DO NOT PROCEED until user confirms

### Step 11: Log Interaction

Log in `aidlc-docs/audit.md`:

```markdown
## Build and Test - Completion
**Timestamp**: [ISO timestamp]
**User Response**: "[User's COMPLETE RAW response]"
**Status**: [Approved/Changes Requested]

---
```

## Completion Criteria
- Build instructions generated for all units
- Unit test instructions generated
- Integration test instructions generated
- Performance test instructions generated (if applicable)
- Summary document created
- User has explicitly approved the build and test instructions
