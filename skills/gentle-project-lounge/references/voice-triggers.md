# Voice Triggers

Voice input should feel natural, but lounge mode should remain explicit and safe.

Use this reference to adapt Gentle Project Lounge for dictated messages, multilingual teams, and user-defined trigger preferences.

## Trigger Layers

### Typed Trigger

Default:

```text
lm:
```

Only treat it as lounge mode when it appears at the beginning of the user message.

### Voice Opening Cues

Opening cues appear at the beginning of a spoken message and mean "this is thinking space" when no clear work request follows.

### Voice Closing Cues

Closing cues appear at the end of a spoken message and keep the message in lounge mode when the message is exploratory.

### User-Defined Triggers

Users can customize:

- typed trigger
- voice openers
- voice closers
- agent-name trigger
- implementation word
- activation mode

This is not an executable config file. It is a copyable instruction block users can place in project instructions or skill notes.

```md
Lounge configuration:
- activation_mode: strict
- typed_trigger: lm:
- voice_openers:
  - "thinking out loud"
  - "I don't know yet, but"
  - "よくわかんないんだけど"
  - "考えがまとまってないんだけど"
- voice_closers:
  - "what do you think?"
  - "どう思う？"
- agent_name_trigger: "Mira"
- implementation_word: "go"
```

## Activation Modes

- **Strict:** Only `lm:` and explicitly configured cues activate lounge mode. Recommended default.
- **Guided:** Natural voice cues can activate lounge mode if no clear work request follows.
- **Ambient:** The agent may infer lounge mode from context. Advanced and not recommended as the default.

## Accidental Activation Protection

If a voice cue is followed by a clear action request, normal work should proceed unless the user also says not to implement.

Examples:

- "thinking out loud, go check the parser" means normal work.
- "by the way, update the README and run tests" means normal work.
- "I don't know yet, but don't implement this. Help me think it through" means lounge mode.

## Weak Cues And User-Configured Cues

Topic-shift phrases are weak signals. They should not be default lounge triggers because they are often followed by normal work requests.

Examples:

- English: "by the way"
- Japanese: 「ところで」
- Chinese Simplified: “顺便说一下”
- Spanish: “por cierto”
- French: “au fait”
- German: “übrigens”
- Portuguese: “a propósito”
- Korean: “그런데”
- Hindi: “वैसे”
- Arabic: “بالمناسبة”
- Indonesian: “ngomong-ngomong”
- Vietnamese: “nhân tiện”

Users may configure these in guided or ambient mode if that matches their workflow, but strict mode should not treat them as defaults.

## Multilingual Voice Opening Cues

### English

- "thinking out loud"
- "not a task yet"
- "I don't know yet, but..."
- "I'm not sure yet, but..."
- "I don't have this figured out yet..."

### Japanese

- 「考え中なんだけど」
- 「まだ実装しないで」
- 「よくわかんないんだけど」
- 「まだわかってないんだけど」
- 「考えがまとまってないんだけど」

### Chinese Simplified

- “我先想一想”
- “先别实现”
- “我还不太清楚，但是...”
- “我还没想明白，但是...”
- “我现在想法还没整理好...”

### Spanish

- “estoy pensando en voz alta”
- “todavía no lo implementes”
- “no lo tengo claro todavía, pero...”
- “no estoy seguro todavía, pero...”

### French

- “je réfléchis à voix haute”
- “ne l’implémente pas encore”
- “je ne sais pas encore, mais...”
- “je n’ai pas encore les idées claires, mais...”

### German

- “ich denke laut nach”
- “noch keine Aufgabe”
- “ich weiß es noch nicht, aber...”
- “ich bin mir noch nicht sicher, aber...”

### Portuguese

- “estou pensando em voz alta”
- “ainda não implemente”
- “ainda não sei bem, mas...”
- “ainda não tenho certeza, mas...”

### Korean

- “생각을 정리하는 중인데”
- “아직 구현하지 마”
- “아직 잘 모르겠는데”
- “아직 확실하지 않은데”

### Hindi

- “मैं ज़ोर से सोच रहा हूँ”
- “अभी इसे लागू मत करो”
- “मुझे अभी साफ़ नहीं है, लेकिन...”
- “मैं अभी निश्चित नहीं हूँ, लेकिन...”

### Arabic

- “أفكر بصوت عال”
- “لا تنفذ هذا بعد”
- “لست متأكدًا بعد، لكن...”
- “لم تتضح الفكرة بعد، لكن...”

### Indonesian

- “aku sedang berpikir keras”
- “jangan implementasikan dulu”
- “aku belum yakin, tapi...”
- “aku belum punya gambaran jelas, tapi...”

### Vietnamese

- “tôi đang nghĩ thành lời”
- “đừng triển khai vội”
- “tôi chưa rõ lắm, nhưng...”
- “tôi chưa chắc, nhưng...”

## Multilingual Voice Closing Cues

### English

- "what do you think?"
- "just thinking"
- "not a task yet"

### Japanese

- 「どう思う？」
- 「考えただけ」
- 「まだタスクじゃない」

### Chinese Simplified

- “你怎么看？”
- “我只是先想想”
- “还不是任务”

### Spanish

- “¿qué opinas?”
- “solo estoy pensando”
- “todavía no es una tarea”

### French

- “qu'en penses-tu ?”
- “je réfléchis seulement”
- “ce n'est pas encore une tâche”

### German

- “was denkst du?”
- “nur ein Gedanke”
- “noch keine Aufgabe”

### Portuguese

- “o que você acha?”
- “só pensando”
- “ainda não é uma tarefa”

### Korean

- “어떻게 생각해?”
- “그냥 생각해본 거야”
- “아직 작업은 아니야”

### Hindi

- “तुम्हें क्या लगता है?”
- “बस सोच रहा हूँ”
- “अभी यह काम नहीं है”

### Arabic

- “ما رأيك؟”
- “مجرد تفكير”
- “ليست مهمة بعد”

### Indonesian

- “bagaimana menurutmu?”
- “cuma sedang berpikir”
- “belum jadi tugas”

### Vietnamese

- “bạn nghĩ sao?”
- “chỉ đang nghĩ thôi”
- “chưa phải là nhiệm vụ”

## Agent Name Trigger And Implementation Word

Optional pattern for voice users:

```text
ところで、オンボーディングが少し重い気がする。Mira
```

Means lounge mode if `Mira` is configured as the agent-name trigger.

```text
オンボーディングの文言を短くして。go
```

Means implementation request if `go` is configured as the implementation word.

These are optional user-defined conventions, not universal rules.
