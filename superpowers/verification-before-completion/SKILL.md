---
name: verification-before-completion
description: Use before externally stating that work is complete, fixed or passing, and before commit, PR, merge or release. Require fresh evidence; reuse equivalent domain-owner evidence when relevant state is unchanged.
---

# Verification Before Completion

## Overview

**Core principle:** Evidence before claims, always.

**Violating the letter of this rule is violating the spirit of this rule.**

## The Iron Law

```
NO COMPLETION CLAIMS WITHOUT FRESH VERIFICATION EVIDENCE
```

If fresh, equivalent evidence is not available for the exact claim, run the
required verification now.

## The Gate Function

```
BEFORE making an external completion or correctness claim:

1. IDENTIFY: What command proves this claim?
2. RUN OR REUSE: Execute the full command, or reuse equivalent fresh domain-owner evidence
3. READ: Full output, check exit code, count failures
4. VERIFY: Does output confirm the claim?
   - If NO: State actual status with evidence
   - If YES: State claim WITH evidence
5. ONLY THEN: Make the claim

Skip any step = lying, not verifying
```

## Common Failures

| Claim | Requires | Not Sufficient |
|-------|----------|----------------|
| Tests pass | Test command output: 0 failures | Stale or out-of-scope run, "should pass" |
| Linter clean | Linter output: 0 errors | Partial check, extrapolation |
| Build succeeds | Build command: exit 0 | Linter passing, logs look good |
| Bug fixed | Test original symptom: passes | Code changed, assumed fixed |
| Regression test works | Red-green cycle verified | Test passes once |
| Agent completed | VCS diff shows changes | Agent reports "success" |
| Requirements met | Line-by-line checklist | Tests passing |

## Red Flags - STOP

- Using "should", "probably", "seems to"
- Expressing satisfaction before verification ("Great!", "Perfect!", "Done!", etc.)
- About to commit/push/PR without verification
- Trusting agent success reports
- Relying on partial verification
- Thinking "just this once"
- Tired and wanting work over
- **ANY wording implying success without fresh verification evidence**

## Rationalization Prevention

| Excuse | Reality |
|--------|---------|
| "Should work now" | RUN the verification |
| "I'm confident" | Confidence ≠ evidence |
| "Just this once" | No exceptions |
| "Linter passed" | Linter ≠ compiler |
| "Agent said success" | Verify independently |
| "I'm tired" | Exhaustion ≠ excuse |
| "Partial check is enough" | Partial proves nothing |
| "Different words so rule doesn't apply" | Spirit over letter |

## Key Patterns

**Tests:**
```
✅ [Run test command] [See: 34/34 pass] "All tests pass"
❌ "Should pass now" / "Looks correct"
```

**Regression tests (TDD Red-Green):**
```
✅ Write → Run (pass) → Revert fix → Run (MUST FAIL) → Restore → Run (pass)
❌ "I've written a regression test" (without red-green verification)
```

**Build:**
```
✅ [Run build] [See: exit 0] "Build passes"
❌ "Linter passed" (linter doesn't check compilation)
```

**Requirements:**
```
✅ Re-read plan → Create checklist → Verify each → Report gaps or completion
❌ "Tests pass, phase complete"
```

**Agent delegation:**
```
✅ Agent reports success → Check VCS diff → Verify changes → Report actual state
❌ Trust agent report
```

## When To Apply

**Apply before:**
- Externally stating that requested work is complete, fixed, or passing
- Committing, creating a PR, merging, or releasing
- Delivering a final artifact with a correctness or quality claim

**Do not trigger solely for:**
- Delegating to agents
- Moving between internal subtasks
- Progress updates or partial results
- Normal transitions inside a domain-owner workflow

## Evidence Reuse

Reuse domain-owner evidence instead of repeating the same validation when:
1. It directly covers the exact final claim
2. It records the target, method, and result
3. No relevant code, configuration, dependency, or artifact changed afterward
4. Its scope is equal to or broader than the final claim

If evidence is stale or incomplete, run only the missing checks. An agent's
success report alone is not evidence; inspect its diff, output, or recorded
evidence.
