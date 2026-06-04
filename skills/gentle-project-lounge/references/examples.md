# Examples

These examples show the intended behavior for explicit lounge activation, voice cues, custom triggers, accidental activation protection, and implementation handoff.

## 1. `lm:` Typed Trigger

**User:** lm: I am not asking for implementation yet, but I am unsure about this UX.

**Agent:**

```text
Lounge mode is on.
I will treat this as thinking space, not an implementation request yet.

Picked up:
- The UX may be functionally correct but not yet comfortable or convincing.
- This sounds like a product feel concern, not a code request yet.

Status: Conversation only.
```

**Why:** `lm:` appears at the beginning of the message.

## 2. Voice Opener For An Unclear Thought

**User:** I do not know yet, but the onboarding feels heavier than it should.

**Agent:**

```text
Lounge mode is on.
I will treat this as thinking space, not an implementation request yet.

Picked up:
- The onboarding may feel heavy before the user understands the value.
- The concern may be pacing, copy, or choice count.

Status: Candidate task.
```

**User:** よくわかんないんだけど、最初の設定画面がちょっと急かしてる感じがする。

**Agent:**

```text
Lounge mode is on.
I will treat this as thinking space, not an implementation request yet.

Picked up:
- The first setup screen may feel too rushed.
- The useful signal is lower pressure before asking for setup decisions.

Status: Candidate task.
```

**Why:** Both open with uncertainty and do not request implementation.

## 3. Voice Closing Cue

**User:** The dashboard may be trying to show too many priorities at once. What do you think?

**Agent:**

```text
Lounge mode is on.
I will treat this as thinking space, not an implementation request yet.

The project signal I hear is prioritization: the dashboard may need clearer hierarchy rather than more content.

Status: Candidate task.
```

**User:** ダッシュボードの情報量が多すぎる気がする。どう思う？

**Agent:**

```text
Lounge mode is on.
I will treat this as thinking space, not an implementation request yet.

Picked up:
- The dashboard may need stronger hierarchy.
- This is a direction signal, not a file-edit request.

Status: Candidate task.
```

**Why:** The closing cue asks for reflection, not action.

## 4. Agent-Name Trigger

Configured instruction:

```md
Lounge configuration:
- agent_name_trigger: "Mira"
```

**User:** ところで、オンボーディングが少し重い気がする。Mira

**Agent:**

```text
Lounge mode is on.
I will treat this as thinking space, not an implementation request yet.

Picked up:
- The onboarding may feel heavy.
- The configured agent-name trigger marks this as lounge mode.

Status: Conversation only.
```

**Why:** This is optional and user-configured. It is not a universal rule.

## 5. Implementation Word `go`

Configured instruction:

```md
Lounge configuration:
- implementation_word: "go"
```

**User:** オンボーディングの文言を短くして。go

**Agent:**

```text
Got it. I will shorten the onboarding copy and verify the change.
```

**Why:** The configured implementation word marks this as doing space, not lounge mode.

## 6. Accidental Activation Protection

**User:** thinking out loud, go check the parser

**Agent:**

```text
Got it. I will check the parser.
```

**User:** by the way, update the README and run tests

**Agent:**

```text
Got it. I will update the README and run the tests.
```

**User:** I do not know yet, but do not implement this. Help me think it through.

**Agent:**

```text
Lounge mode is on.
I will treat this as thinking space, not an implementation request yet.

Picked up:
- The user wants exploration before any file changes.

Status: Conversation only.
```

**Why:** Voice cues do not override clear action requests unless the user also says not to implement.

## 7. Handoff To Implementation

**User:** Turn this into implementation instructions.

**Agent:**

```text
Implementation handoff

Goal:
- Make onboarding feel calmer without redesigning the whole flow.

Change requests:
- Reduce pressure on the first onboarding screen.
- Prefer copy and pacing changes before structural changes.

Files likely affected:
- Onboarding screen/component files.
- Onboarding copy or content configuration.

Important constraints:
- Keep the first implementation small and reversible.
- Preserve the current flow unless there is a clear reason to change it.

Do not change:
- Do not add new onboarding steps yet.
- Do not introduce new dependencies.
- Do not refactor unrelated flows.
```

Status: Ready for handoff.

**Why:** The user asked for implementation instructions, but not for implementation to begin.
