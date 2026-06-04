# gentle-project-lounge

Stop turning every thought into a task.

A calmer, more companionable way to work with coding agents.

Use `lm:` or a clear voice cue when you want thinking space before implementation. Clear work requests still proceed normally.

## What It Is

`gentle-project-lounge` is an instruction-only lounge-mode skill for coding agents.

It creates a visible boundary between:

- **Thinking space:** explore uncertainty, taste, direction, constraints, and "should this become a task?"
- **Doing space:** edit files, write code, run commands, fix bugs, commit, push, publish, or create artifacts.

The experience should feel less like operating a task machine and more like working with a thoughtful collaborator: calm, bounded, team-like, and easy to hand off.

## Quick Example

**User**

```text
lm: I do not know yet, but the onboarding feels heavier than it should.
```

**Agent**

```text
Lounge mode is on.
I will treat this as thinking space, not an implementation request yet.

Picked up:
- The onboarding may feel too heavy before the user understands the value.
- This sounds like a pacing and copy concern, not a request to edit files yet.

Status: Candidate task.
```

## Activation

Default activation is explicit and conservative.

### Typed Trigger

Use `lm:` at the beginning of a message:

```text
lm: I am not asking for implementation yet, but I am unsure about this UX.
```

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

### Accidental Activation Protection

Voice cues should not block clear work.

- "thinking out loud, go check the parser" means normal work.
- "by the way, update the README and run tests" means normal work.
- "I do not know yet, but do not implement this. Help me think it through" means lounge mode.

In strict mode, only `lm:` and explicitly configured cues activate lounge mode. Guided mode may use natural voice cues when no clear work request follows. Ambient mode may infer lounge mode from context, but it is advanced and should not be the default.

## Status Labels

Use three default labels:

- **Conversation only** - nothing has become a task.
- **Candidate task** - there may be something worth doing later.
- **Ready for handoff** - the discussion is ready to become implementation instructions.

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

Cursor rules are not Agent Skills, so treat this as an adaptation. Copy the skill guidance into a project rule file:

```sh
mkdir -p .cursor/rules
cp skills/gentle-project-lounge/SKILL.md .cursor/rules/gentle-project-lounge.mdc
```

If your project already has rule structure or frontmatter conventions, keep those and paste in the relevant guidance from `SKILL.md`.

### GitHub Copilot

Copilot custom instructions are not Agent Skills. Use a supported project instruction path such as `.github/copilot-instructions.md` or `AGENTS.md`.

For a new project instruction file:

```sh
mkdir -p .github
cp skills/gentle-project-lounge/SKILL.md .github/copilot-instructions.md
```

Run that only when `.github/copilot-instructions.md` does not already exist. If it does, paste in the relevant lounge-mode guidance instead of overwriting the file.

### Generic Markdown Instructions

For any other coding agent, copy `skills/gentle-project-lounge/SKILL.md` into the project instruction, rules, memory, or agent guidance file supported by that tool.

If cloning before publication:

```sh
git clone https://github.com/OWNER/gentle-project-lounge.git
```

Replace `OWNER` with the actual GitHub username or organization.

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

## Compatibility

`gentle-project-lounge` is designed for Agent Skills style workflows and Markdown-based project instruction systems. It does not require a specific vendor, runtime, package manager, extension, or hosted service.

Use of this repository does not imply endorsement by any platform or agent provider.

## Contributing

Contributions are welcome when they preserve the core intent: explicit lounge mode, clear implementation boundaries, instruction-only portability, and a calm team-like working experience.

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT. See [LICENSE](LICENSE).
