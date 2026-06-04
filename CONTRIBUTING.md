# Contributing

Thank you for considering a contribution to `gentle-project-lounge`.

This project is intentionally small. Its value comes from being safe, portable, and easy to adopt across skills-compatible coding-agent environments.

## Contribution Principles

Good contributions should:

- Keep the skill instruction-only.
- Improve the agent's ability to receive uncertain project thoughts without rushing.
- Preserve a warm, concise, honest tone.
- Make trigger conditions clearer.
- Strengthen safety boundaries.
- Add realistic examples.
- Avoid vendor-specific assumptions unless they are clearly labeled as optional compatibility notes.

## What Not To Add

Please do not add:

- Scripts.
- Package manifests.
- Build steps.
- Runtime dependencies.
- Network calls.
- Telemetry.
- Hidden data collection.
- Agent behavior that pretends to have human feelings.
- Therapy-like analysis, diagnosis, or dependency-building language.

## Documentation Style

Write in plain English. Prefer direct instructions and realistic examples over theory-heavy language.

The skill should feel calm, useful, and lightweight. It should help an agent pause and listen, not become precious about pausing.

## Suggested Changes

Useful pull requests might include:

- Clearer examples of casual project thoughts.
- Better handoff templates for implementation.
- Safer wording around privacy and sensitive context.
- More precise boundaries for when lounge mode should end.
- Compatibility notes for project-scoped skill loaders.
- Better multilingual voice cues that preserve explicit activation.

## Recommended GitHub Topics

Suggested topics for maintainers:

```text
agent-skills
coding-agents
ai-coding
developer-tools
human-ai-collaboration
prompt-engineering
project-instructions
agent-workflows
codex
claude-code
cursor
copilot
```

Use product-specific topics only when they fit the intended audience. The repository itself should remain vendor-neutral.

## Review Checklist

Before opening a pull request, check that:

- No executable files or package files were added.
- `SKILL.md` still has concise, trigger-friendly frontmatter.
- The skill does not imply official endorsement by any platform.
- The tone remains calm without becoming therapeutic or emotionally dependent.
- The examples distinguish thinking, noting, deciding, and implementing.
- Status labels remain simple: Conversation only, Candidate task, Ready for handoff.
- Trigger changes preserve accidental activation protection.

## License

By contributing, you agree that your contribution will be licensed under the MIT License.
