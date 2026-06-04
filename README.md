# gentle-project-lounge

Stop turning every thought into a task.

A calmer, more companionable way to work with coding agents.

Use `lm:` (or the alias `think:`) or a clear voice cue when you want thinking space before implementation. Clear work requests still proceed normally.

Part of the [gentle-ai-lab](https://github.com/gentle-ai-lab) family.

> **You stay in control.** This shapes the agent's disposition; it is not a hard gate and
> never blocks a clear work request. And it is not plan mode: plan mode plans a task,
> lounge mode asks whether it's a task yet.

## What It Is

`gentle-project-lounge` is an instruction-only lounge-mode skill for coding agents.

It creates a visible boundary between:

- **Thinking space:** explore uncertainty, taste, direction, constraints, and "should this become a task?"
- **Doing space:** edit files, write code, run commands, fix bugs, commit, push, publish, or create artifacts.

The experience should feel less like operating a task machine and more like working with a thoughtful collaborator: calm, bounded, team-like, and easy to hand off.

## Before / After

Same half-formed thought. Two very different responses.

**Without lounge mode**

```text
User:  I do not know yet, but the onboarding feels heavier than it should.

Agent: Good catch — let's fix it.
       - edited OnboardingWizard.tsx
       - removed two steps from steps.config.ts
       - updated onboarding.test.ts
       Done. Onboarding is now 3 steps instead of 5.
```

A passing feeling just became five file edits you never asked for.

**With lounge mode**

```text
User:  lm: I do not know yet, but the onboarding feels heavier than it should.

Agent: Lounge mode is on.
       I will treat this as thinking space, not an implementation request yet.

       Picked up:
       - The onboarding may feel too heavy before the user sees the value.
       - This reads as a pacing and copy concern, not a request to edit files.

       Status: Candidate task.
```

Nothing is changed yet. The thought is held, named, and ready to become work only when you say so.

## How This Differs From Plan Mode

Plan mode (and "ask" or "chat" modes in some tools) already assumes the thing *is* a task: it pauses editing to produce an ordered plan for work that is about to happen. Lounge mode sits one step earlier. It holds the question "should this even become a task yet?" open — so you can talk through a feeling, a direction, or a constraint without generating a plan, a diff, or a list of steps. Lounge mode is not a planner and not a binary edit lock; it is a labeled thinking space that ends the moment you ask to begin. The two compose well: think in lounge mode, then hand off into plan mode or implementation once the goal is clear.

## Activation

Default activation is explicit and conservative.

### Typed Trigger

Use `lm:` (or its alias `think:`) at the beginning of a message:

```text
lm: I am not asking for implementation yet, but I am unsure about this UX.
```

`think:` behaves identically to `lm:`. Use whichever you will actually remember.

### Voice Cues

Use a clear opening cue when dictating:

- "thinking out loud..."
- "not a task yet..."
- "I do not know yet, but..."
- "I am not sure yet, but..."
- "do not implement this yet..."
- 「考え中なんだけど...」
- 「まだ実装しないで...」

Users can use equivalent phrases in their own language. See [voice-triggers.md](skills/gentle-project-lounge/references/voice-triggers.md) for multilingual examples and customization patterns.

Topic-shift phrases such as "by the way" or 「ところで」 are weak signals. They should not be default lounge triggers. Users may configure them in guided or ambient mode if that matches their workflow.

### Accidental Activation Protection

Voice cues should not block clear work.

- "thinking out loud, go check the parser" means normal work.
- "by the way, update the README and run tests" means normal work.
- "I do not know yet, but do not implement this. Help me think it through" means lounge mode.

In strict mode, only `lm:` and explicitly configured cues activate lounge mode. Guided mode may use natural voice cues when no clear work request follows. Ambient mode may infer lounge mode from context, but it is advanced and should not be the default.

## Status Labels

Use three default labels:

- **Conversation only** - a feeling, observation, or uncertainty has been discussed, but no specific change is identifiable yet.
- **Candidate task** - a specific surface, behavior, or constraint has emerged that could become work later.
- **Ready for handoff** - the goal and constraints are clear enough to turn into implementation instructions.

## Leaving Lounge Mode

Lounge mode ends immediately when the user gives a clear implementation request, asks to begin work, or uses a configured implementation word such as `go`.

No ceremony is required. The agent should proceed with normal work once the user clearly moves to doing space.

```text
User: Okay, shorten the onboarding copy. go
Agent: Got it. I will shorten the onboarding copy and verify the change.
```

## Lounge Snapshot

When the user asks what has been captured, or when the conversation reaches a useful pause:

```text
Lounge snapshot

Picked up:
- ...

Not acting on:
- ...

Possible handoff:
- ...

Status:
Conversation only.
```

## Handoff

When the user asks to turn the lounge conversation into implementation instructions:

```text
Implementation handoff

Goal:
- ...

Change requests:
- ...

Files likely affected:
- ...

Important constraints:
- ...

Do not change:
- ...
```

Do not begin implementation from lounge mode unless the user explicitly asks to start the work.

## Installation And Adaptation

This repository is Markdown-only. It can be used as an Agent Skill where supported, or adapted into project instruction files for tools that do not use Agent Skills.

### Codex

Use the project skill path when your Codex environment supports project-scoped skills:

```sh
mkdir -p .codex/skills
cp -R skills/gentle-project-lounge .codex/skills/
```

Discovery behavior can vary by environment. If project skills are not picked up automatically, copy the contents of `skills/gentle-project-lounge/SKILL.md` into the project instructions your environment uses.

### Claude Code

Claude Code project skills live under `.claude/skills/<skill-name>/SKILL.md`:

```sh
mkdir -p .claude/skills
cp -R skills/gentle-project-lounge .claude/skills/
```

### Cursor

Cursor rules are not Agent Skills, so treat this as an adaptation. Create a project rule with Cursor-style `.mdc` frontmatter:

```sh
mkdir -p .cursor/rules
```

```md
---
description: Use lounge mode when the user explicitly asks for thinking space before implementation.
alwaysApply: false
---

# Gentle Project Lounge

Paste or summarize the guidance from `skills/gentle-project-lounge/SKILL.md` here.
```

`SKILL.md` is self-contained enough to use by itself. Supporting references are optional deep dives. If you want examples and multilingual trigger lists available in Cursor, copy `skills/gentle-project-lounge/references/` too and adjust paths, or paste the relevant sections into the `.mdc` file.

### GitHub Copilot

Copilot custom instructions are not Agent Skills. Use a supported project instruction path such as `.github/copilot-instructions.md` or `AGENTS.md`.

Append or paste the relevant guidance from `skills/gentle-project-lounge/SKILL.md` into an existing instruction file. When pasting into plain instruction files, remove the `--- name / description ---` frontmatter.

For a new Copilot instruction file only:

```sh
mkdir -p .github
cp skills/gentle-project-lounge/SKILL.md .github/copilot-instructions.md
```

Run that only when `.github/copilot-instructions.md` does not already exist. If it does, paste in the relevant lounge-mode guidance instead of overwriting the file.

`SKILL.md` is self-contained enough to use by itself. Supporting references are optional. If you want examples and multilingual trigger lists available, copy `skills/gentle-project-lounge/references/` too and adjust paths, or paste the relevant sections into the instruction file.

### Generic Markdown Instructions

For any other coding agent, copy `skills/gentle-project-lounge/SKILL.md` into the project instruction, rules, memory, or agent guidance file supported by that tool (for example `AGENTS.md`).

When pasting into a plain Markdown instruction file, remove the `--- name / description ---` frontmatter. Append to existing instructions rather than overwriting them.

`SKILL.md` is self-contained enough to use by itself. Supporting references are optional deep dives. If the target tool supports multiple instruction files, copy `skills/gentle-project-lounge/references/` too and adjust paths. Otherwise, paste the relevant examples or voice trigger sections into the target instruction file.

Clone the published repository:

```sh
git clone https://github.com/gentle-ai-lab/gentle-project-lounge.git
```

### First-Run Check

After installation or adaptation, try:

```text
lm: testing lounge mode
```

Expected: the agent replies with a short lounge boundary message and does not start implementation.

## Safety And Privacy

This skill is instruction-only:

- No scripts.
- No dependencies.
- No executable behavior.
- No telemetry.
- No network calls.
- No data collection.

It should not encourage agents to store private thoughts outside the current project context. It supports calm project collaboration, not therapy, diagnosis, dependency, or emotional roleplay.

## References

- [SKILL.md](skills/gentle-project-lounge/SKILL.md) - core behavior.
- [examples.md](skills/gentle-project-lounge/references/examples.md) - complete examples.
- [voice-triggers.md](skills/gentle-project-lounge/references/voice-triggers.md) - multilingual voice cues and configuration.
- [philosophy.md](skills/gentle-project-lounge/references/philosophy.md) - thinking space vs doing space.

## Related

Its companion is [gentle-sanity-check](https://github.com/gentle-ai-lab/gentle-sanity-check):
where lounge mode lets **you** ask to pause and think (`lm:`), sanity check lets the
**agent** gently push back when an instruction looks risky — and run it the moment you say
`go`. Two directions of one idea; they compose well. Both are part of the
[gentle-ai-lab](https://github.com/gentle-ai-lab) family.

## Compatibility

`gentle-project-lounge` is designed for Agent Skills style workflows and Markdown-based project instruction systems. It does not require a specific vendor, runtime, package manager, extension, or hosted service.

Use of this repository does not imply endorsement by any platform or agent provider.

## Contributing

Contributions are welcome when they preserve the core intent: explicit lounge mode, clear implementation boundaries, instruction-only portability, and a calm team-like working experience.

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT. See [LICENSE](LICENSE).
