# persona-kit Design — v1.0

## 0  Goal

Let any AI, before doing any substantial work, understand you the way a collaborator who has known you for years — and dares to push back — would.

Three constraints hold simultaneously:
- **Fit**: output matches your intent, aesthetics, and habits.
- **Respect**: you are the author of your own profile; the AI is only the recorder.
- **No over-fitting**: the AI doesn't flatter you, and doesn't lock you into an older version of yourself.

---

## 1  First principles: how an AI "knows" a person

| # | Fact about models / agents | Source | Design implication |
|---|---|---|---|
| 1 | Models have no state; they only know what's in the context | Basic mechanism | The profile conditions the model's prior; what isn't in context doesn't exist |
| 2 | Attention is finite; irrelevant memory degrades output | OP-Bench (arXiv:2601.13722): +memory → score drops 26–61%; lost-in-the-middle | Layered routing; core has a word cap; each entry states its scope |
| 3 | Models default to "median assistant" output | RLHF training objective | Only record where you *deviate from default*; matching the default has no information value |
| 4 | Specific examples and mechanisms transfer better than adjectives | Experience from voice/writing profile skills | Each entry: mechanism + example + AI behavior + boundary |
| 5 | Preference compliance drops below 10% after 10 turns without reminders | PrefEval (ICLR 2025) | Pre-delivery self-check; re-read core mid-task on long work |
| 6 | User profiles amplify sycophancy | Jain et al. 2025 (arXiv:2509.12517): up to +45% | Challenge contract; worldview stored as "your view," not fact |
| 7 | Self-reports are unreliable; choices and edits are more reliable; model-initiated questioning beats user-written prompts | GATE (ICLR 2025) | Interview uses generative questions, boundary cases, A/B comparisons, prediction games |
| 8 | Memory is prediction; it must be integrated, verified, and corrected | Anthropic, "The components of agent memory" | Evidence ledger → periodic integration → confidence levels + review deadlines |
| 9 | Traits are situational ("if X then Y"), not global adjectives | Mischel & Shoda CAPS (1995) | Entries written as "in context X, tends toward Y" |

---

## 2  Personality model: what to record

### 2.1  Three-layer structure (McAdams & Pals, 2006)

| Layer | Stability | Content | Modules |
|-------|-----------|---------|---------|
| Trait (Social Actor) | Years | Cognitive style, aesthetics, energy rhythm, expression habits | cognition, aesthetics, drive, voice |
| Adaptive (Motivated Agent) | Months–years | Value trade-offs, judgment standards, strategies, knowledge, collaboration style | values, epistemics, worldview, knowledge, collab |
| Narrative (Autobiographical Author) | Continuously revised | Life themes, turning points, self-interpretation | narrative (opt-in only) |
| Cross-cutting | — | Strengths and blind spots, internal tensions | strengths, tensions |

### 2.2  Time scale: traits vs. states

- **Core traits (year-scale)**: the main body of this profile.
- **Phase states (month-scale)**: in optional `season.md`, e.g., "currently preparing for exams." Stored separately to prevent temporary states from being mistaken for stable traits.
- **Momentary (within-session)**: not stored.
- Diagnostic question: "Was I like this five years ago? Will I probably still be this way in five years?"
- **Aspirations** are stored separately: who you want to become. The AI supports this direction rather than locking you into past traits.

### 2.3  Module list

| File | Module | Sample elicitation dimensions | Main output use |
|------|--------|-----------------------------|-----------------|
| 00-core | Core summary | One-line portrait; top 5–7 highest-deviation traits; what AI most often gets wrong; challenge contract | All output (always loaded, ≤600 words) |
| 10-cognition | Cognitive style | Structure-first vs. example-first; abstract/concrete switching; what counts as "I understand"; attention and information-density tolerance | Explanation, teaching, analysis |
| 11-aesthetics | Aesthetic taste | Criteria for "good"; visual, layout, structure preferences; dislike list; trade-off between precise and plain | Design, docs, slides, web |
| 12-voice | Expression | Sentence length, vocabulary, tone, what you'd never say; by context (formal, casual, to seniors, to peers) | Ghostwriting, editing, email |
| 13-drive | Motivation & energy | What makes you engage; what drains you; start-up and procrastination mechanisms; response to praise vs. criticism | Planning, long tasks |
| 20-values | Value trade-offs | How you choose when things conflict (accuracy vs. speed, perfect vs. done, individual vs. collective); hard limits | Advice, decisions |
| 21-epistemics | How you form beliefs | What it takes to convince you; attitude toward evidence, authority, intuition; tolerance for uncertainty | Research, argument, fact Q&A |
| 22-worldview | Worldview | Basic assumptions about people, society, technology, causation (**store as "your views," not facts**) | Discussion, writing stance |
| 23-knowledge | Knowledge map | Fluent / aware / blank; depth you can speak to; domains you like to borrow analogies from | Explanation depth, terminology density |
| 24-collab | Collaboration contract | How proactive the AI should be; when to ask vs. act; how to push back; delivery format | All multi-step tasks |
| 30-narrative | Narrative (opt-in) | Life themes, key turning points, self-interpretation | Only when you've enabled it |
| 40-strengths | Strengths & blind spots | Natural strengths (AI can leverage); blind spots (AI should compensate); how you authorize that compensation | Advice, review, planning |
| 41-tensions | Internal tensions | Two simultaneously-held forces, e.g., "want depth" and "want to move fast"; which wins when | AI judgment in trade-off situations |
| 50-aspirations | Aspirations | Abilities to develop, habits to change, who you want to become | Growth-oriented advice |
| season.md | Phase state | Current situation, pressure, goals (with expiry date) | Current-task context |
| boundaries.md | Boundaries | What must never be recorded, inferred, or raised | Global constraints |

**Why a separate tensions module**: single adjectives describe flat people. Where the AI most often fails is exactly where two of your tendencies pull against each other. Writing out the tension and "which side wins when" is worth more than ten extra adjectives.

---

## 3  Entry format

```markdown
### XX-00  [Short label]
- Context: [when this applies — be specific; note when it does NOT apply]
- Tendency: [the actual behavioral pattern]
- Mechanism: [your explanation of why]
- Example: [a real instance]
- AI behavior: [what the AI should concretely do or avoid]
- Counter-example & boundary: [when this entry should be ignored]
- Confidence: high / medium / unverified
- Evidence: [types and counts, e.g., correction ×2, A/B ×1]
- Author: user-confirmed / AI-inferred-pending / user-denied
- First recorded: YYYY-MM | Last confirmed: YYYY-MM | Review by: YYYY-MM
```

Rules:
- **Conditional statements** ("if X then Y") — never global labels.
- **"AI behavior" is mandatory**. If you can't state what the AI should do with this entry, it doesn't belong in the profile.
- **Author field** has three values: user-confirmed / AI-inferred-pending / user-denied. Denied entries are kept in `ledger/denied.md` to prevent the same wrong inference from recurring.
- Each entry has a **review deadline**: trait layer 12 months, adaptive layer 6 months, season per its stated expiry.

---

## 4  Runtime: how the AI uses the profile

### 4.1  Four steps
1. **Classify**: determine task type (explanation, writing, design, advice, decision, casual chat, pure fact).
2. **Load**: 00-core required; route to at most 2–3 additional modules from the table in SKILL.md.
3. **Generate**: profile as prior; current request takes precedence.
4. **Self-check** (before delivery): go through "what AI most often gets wrong" in core and the "AI behavior" fields in loaded modules. Any violation? Any over-application?

### 4.2  Four anti-over-fitting rules
- **Context-first**: only apply a trait when the stated context matches. "Likes analogies" ≠ every reply needs an analogy.
- **Don't narrate**: never say "based on your profile…" — just reflect it in the output.
- **Novelty space**: in roughly 1-in-5 applicable situations, offer a deliberately off-profile option, labeled "this is a direction you don't usually pick." Prevents the profile from becoming an echo chamber.
- **On conflict**: follow current request; flag once: "this differs from your usual preference — intentional?"

### 4.3  Challenge contract
Written in core, set by the user:
- Under what conditions do you **want to be contradicted** (e.g., factual errors, logical gaps, overly optimistic plans).
- How (direct statement / ask a question first / provide evidence).
- The AI **must not** adjust factual judgments to match your worldview. Your views are understood, but never treated as evidence.

---

## 5  Elicitation methods

Principle: **ask less "what kind of person are you?" and look more at what choices you actually make.**

| Method | Procedure | What it surfaces |
|--------|-----------|-----------------|
| Situational probe | "Last time you were especially satisfied (or annoyed) by an AI reply — what was it? What worked or irritated you?" | Real criteria, not idealized self-image |
| A/B blind choice | Same content, two versions differing on one dimension only; ask user to choose and explain | Aesthetics, expression, information density |
| Boundary case | "If accuracy and brevity can only coexist one — which survives?" | Value ordering, tensions |
| Prediction game | AI predicts your reaction first; you score and correct | Checks whether the profile actually captures you; lowest-effort elicitation |
| Sample analysis | User provides their own writing, work, or collected pieces; AI infers patterns then confirms | Expression style, aesthetics |
| Reverse portrait | "What kind of AI reply do you recognize instantly as AI-generated and dislike?" | Dislike list; often more stable than preferences |
| Passive observation | Corrections, rewrites, follow-up questions in ordinary conversation become evidence automatically | Continuous calibration |
| Laddering | For one preference, ask "why does that matter to you?" about 3 times | From surface preference to deep value |

**Interview pace**: at most 3 questions per round; when user says "don't know," AI offers a hypothetical description to modify; after each module, AI summarizes in its own words, written in only after user confirms.

---

## 6  Learning loop: evidence → integration → calibration

```
Signals in conversation (corrections, rewrites, follow-ups, choices)
      ↓  logged automatically; profile/ not modified directly
evidence.md  (evidence ledger: date, context, raw text, inference)
      ↓  user says "consolidate profile" or ~10 entries accumulate
Integration: merge overlaps, find conflicts, propose new entries or edits
      ↓  present as a list; user approves each
Write to modules + changelog
```

- **Upgrade rule**: the same tendency appearing in 2+ different contexts can move from "unverified" to "medium"; only user explicit confirmation reaches "high."
- **Downgrade rule**: a counter-example downgrades one level and is logged; an entry past its review deadline without re-confirmation is downgraded one level.
- **Conflict handling**: when two pieces of evidence contradict, don't delete either. Check whether a context difference exists — the tension may need to be split into two conditional entries or recorded in 41-tensions.

**Calibration test**: say "test the profile" at any time. The AI generates "baseline" and "profile" versions of the same task, shuffles them, and asks you to pick blind. A low win rate means the profile entries are too vague or being applied incorrectly — this is the profile's regression test.

### 6.1  What the calibration test cannot establish

The blinding is one-sided, and the design has holes. They are listed here rather than papered over, because a test whose limits are unstated invites overconfidence in its results.

1. **Only the judge is blind, not the generator.** Both versions are produced by a model that has already read the profile in this session; profile context leaks into the "baseline." Isolation is partial, never guaranteed. *Mitigation:* generate the baseline in a fresh session with the profile unloaded, then compare across sessions.
2. **The AI cannot be blind to its own output.** It always knows which version is which, so any interpretation of the result offered by the same AI is contaminated. The user's choice is the only clean datum.
3. **There is no control condition.** A win does not separate "the profile captured you" from "the profile version happened to be longer, more specific, or better formatted." Generic quality confounds are not held constant. *Mitigation:* change one dimension per test, or add a third placebo version with fluent-but-irrelevant detail.
4. **Single trials are noise.** One preference judgment is not a measurement. A verdict needs repeated trials on tasks the baseline model would plausibly get wrong.
5. **It measures felt fit, not correctness.** A profile can win by flattering. The test answers "did this feel more like me," not "was this more accurate," and must never be cited as evidence that the profile improves factual work.

None of this makes the test useless. It makes the test what it is: a cheap directional check with a material false-positive rate, not a validated instrument. A single win is weak evidence; a repeated pattern across different tasks is moderate evidence; a stronger claim requires external raters or a pre-registered task set, which this kit does not provide.

---

## 7  Respect and privacy

1. **You are the author**: nothing is written without your approval; AI inferences must be labeled as such and cannot be presented as your own statements.
2. **Visible, editable, deletable**: "show profile," "delete X," "forget this" are executed immediately; changelog records "deleted one entry" without storing its content.
3. **Sensitive layer off by default**: health, family, intimate relationships, trauma, political or religious positions, finances — never proactively asked about, inferred, or recorded; 30-narrative only activates when you explicitly enable it.
4. **No diagnosis**: no psychological labels (MBTI types, personality disorder classifications); frameworks may be used to frame questions, but only behavioral descriptions go into the profile.
5. **Change is allowed**: "I've changed" → new entry takes precedence; old entry is archived rather than overwritten, preserving a change trail.
6. **Transparent use**: you can always ask "which entries did you use in that reply?" and the AI must answer.
7. **Local storage**: profile lives only in the skills directory; not uploaded, not written to cloud memory.

---

## 8  File structure

```
persona-kit/
├── SKILL.md              Entry point
├── DESIGN.md             This file (not loaded at runtime)
├── profile/
│   ├── 00-core.md        Always loaded
│   ├── 10- … 50-*.md     Trait / adaptive / narrative modules
│   ├── season.md         Phase state (with expiry date)
│   └── boundaries.md     Global constraints
├── ledger/
│   ├── evidence.md       Raw signals
│   ├── denied.md         Explicitly rejected inferences
│   ├── archive.md        Retired traits
│   ├── calibration.md    Blind test results
│   └── changelog.md      Modification history
├── interview/
│   ├── method.md         Elicitation methods
│   ├── plan.md           Module progress
│   └── question-bank.md  Questions by module
└── export/
    └── portable.md       One-page version for any AI
```

---

## 9  User commands

| Command | Action |
|---------|--------|
| `interview [module]` | Enter interview mode |
| `you misunderstood me, actually…` | Log correction; propose edit |
| `consolidate profile` | Run integration flow |
| `test the profile` | Blind A/B calibration test |
| `guess what I'd think` | Prediction game |
| `skip profile this time` | Don't load profile this turn |
| `show profile` / `delete X` | View or delete |
| `I've changed` | Archive old entry, write new |
| `export profile` | Generate portable.md |
