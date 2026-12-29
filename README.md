# Agent Reliability Skills

Seven agent skills learned the hard way: each one exists because a real personal-agent workflow failed in a specific, repeatable way, and a passive note in memory did not stop it from happening again.

These are not capability skills. They do not teach an agent a new API or framework. They are guardrails for the moments where agents most often lose a user's trust: stating a fact before checking it, asking for information they already hold, acting on the wrong account, burning approval prompts, cancelling approved work on an ambiguous message, retrying a login a site has already blocked, and splitting one support claim into duplicate cases that go nowhere.

## The skills

| Skill | The failure it prevents |
| --- | --- |
| [first-answer-verification](skills/first-answer-verification/SKILL.md) | A confident first answer built on memory, a search snippet, a sibling product variant, a benefit that resets on a different date, or a booking called confirmed without a confirmation record. Check the primary source first, cross-check triggers with two live sources, and verify checkout and booking prerequisites before involving the user. |
| [self-serve-before-asking](skills/self-serve-before-asking/SKILL.md) | Handing steps back to the user: asking for a detail already in their records, reporting a device offline after one failed attempt, calling a found workaround done without testing it, or mixing done, not done, and planned work in one status report. |
| [social-account-identity-gate](skills/social-account-identity-gate/SKILL.md) | Acting on the wrong account when a user holds two, logging one out to reach the other, or a compliance cleanup that edits beyond the agreed line. Verify two identifiers before any action, stop on mismatch, and treat delete as delete, with no substitute wording. |
| [approval-prompt-planning](skills/approval-prompt-planning/SKILL.md) | Wasting expiring approval prompts on setup and status checks, reporting work stuck from a timeout alone, or retrying an expired prompt unchanged. Check real state first, budget approvals before starting, and spend each approval on a full round. |
| [cross-chat-instruction-conflicts](skills/cross-chat-instruction-conflicts/SKILL.md) | Cancelling approved work because a short dismissal in another chat was read as covering it. Scope every approval and dismissal to the proposal it answered, and clarify in the topic chat before tearing anything down. |
| [cloud-browser-login-blocks](skills/cloud-browser-login-blocks/SKILL.md) | Retrying a password against a site that silently blocks cloud browsers, then asking the user to change a password that was never wrong. Recognize the silent loop, stop, and move to a browser on the user's device. |
| [support-case-escalation](skills/support-case-escalation/SKILL.md) | Chasing a refund or missing points by resubmitting the chatbot form, which opens a new case and splits the history. Keep one case number as the single thread, carry the full facts in every follow-up, and escalate by email or phone instead. |

## Install

Each skill is a single `SKILL.md` with standard `name` and `description` frontmatter, so it works with any agent runtime that supports the Agent Skills format.

Copy the skills you want into your agent's skills directory. For example, with Claude Code:

```bash
git clone https://github.com/MicahMa0528/agent-reliability-skills.git
cp -r agent-reliability-skills/skills/* ~/.claude/skills/
```

Or copy a single skill:

```bash
cp -r agent-reliability-skills/skills/first-answer-verification ~/.claude/skills/
```

For other runtimes, place each `skills/<name>/SKILL.md` wherever your agent loads skills from, or paste the body into your system prompt or project instructions.

## How these were written

Every rule here traces back to an observed failure and the correction that followed it. Rules were kept only when they name a checkable trigger, a source to check, a prohibited action, and the evidence that proves the step worked. Vague advice such as "be careful" or "double-check" was rewritten until an agent could tell, from the rule alone, whether it had complied.

The skills are deliberately runtime-neutral. They refer to approval prompts, paired devices, connectors, and delegated workers in general terms, so the same text applies whether your agent runs in a chat app, a coding harness, or a scheduled job.

## License

MIT. See [LICENSE](LICENSE).
