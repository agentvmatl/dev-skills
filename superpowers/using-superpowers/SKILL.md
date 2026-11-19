---
name: using-superpowers
description: Use when explicitly requested to select skills and respect the active workflow and invocation policies.
disable-model-invocation: true
---

<SUBAGENT-STOP>
If you were dispatched as a subagent to execute a specific task, ignore this skill.
</SUBAGENT-STOP>

## Select an entry

Start with the user's requested workflow and its accepted phase. A user who
requests MDD analysis, for example, has already selected the owner and the
deliverable. Use that entry and its verification rules.

For a skill restricted to explicit invocation, require the user to request
the skill or its specific workflow. Asking for this dispatcher, beginning
a conversation, or entering plan mode does not select any other restricted
skill. You may recommend a relevant next workflow. Leave its invocation to
the user's decision.

For skills eligible for implicit invocation, match the actual task against
the description and its exclusions. Reuse an equivalent check from the
active workflow when its scope and evidence still apply. An unresolved bug
without a domain-specific owner, for example, can use systematic-debugging.

## Platform Adaptation

If your harness appears here, read its reference file for special instructions:

- Claude Code: `references/claude-code-tools.md`
- Codex: `references/codex-tools.md`
- Pi: `references/pi-tools.md`
- Antigravity: `references/antigravity-tools.md`
- Hermes Agent: `references/hermes-tools.md`
- Muse: `references/muse-tools.md`

## User Instructions

User instructions (CLAUDE.md, AGENTS.md, GEMINI.md, etc, direct requests) take precedence over skills, which in turn override default behavior. Keep platform-specific tool instructions within the selected workflow and the user-authorized scope.
