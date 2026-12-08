# persona-kit

**An evidence-based personal profile system for AI assistants.**

Instead of telling an AI "I like concise answers," persona-kit builds a structured, verifiable record of *how you actually think, work, and communicate* — then loads the right parts into context at the right time.

---

## The problem

Most "personalize your AI" approaches fall into one of two traps:

1. **Self-report bias** — you describe an idealized version of yourself, not how you actually behave.
2. **Sycophancy amplification** — the more an AI "knows" you, the more it tells you what you want to hear. Research shows personalized profiles can increase sycophantic responses by up to 45% (Jain et al., 2025).

persona-kit is designed around both constraints. It treats your profile as a *scientific instrument*, not a preference list.

---

## How it works

### Three-layer personality model (McAdams & Pals, 2006)

| Layer | Stability | What it captures | Modules |
|-------|-----------|-----------------|---------|
| Trait (Social Actor) | Years | Cognitive style, aesthetics, energy, expression | cognition, aesthetics, drive, voice |
| Adaptive (Motivated Agent) | Months–years | Values, epistemics, worldview, knowledge, collaboration | values, epistemics, worldview, knowledge, collab |
| Narrative (Autobiographical Author) | Continuously revised | Life themes, turning points, self-interpretation | narrative (opt-in only) |
| Cross-cutting | — | Strengths, blind spots, internal tensions | strengths, tensions |

### CAPS-style conditional entries (Mischel & Shoda, 1995)

Every trait is written as **"In situation X, tends toward Y"** — not global adjectives like "analytical" or "creative." This matches how personality actually works.

```markdown
### C-07  Needs structure before detail
- Context: when learning or understanding an unfamiliar domain
- Tendency: wants the overall structure first, then dives into sections
- Mechanism: needs to know "where this piece fits in the whole"
- Example: (a real instance you fill in)
- AI behavior: give a 3–5 line structural overview first; don't open with definitions
- Counter-example: when in a hurry and only needs the conclusion, skip the overview
- Confidence: high | Evidence: correction ×1, A/B ×2 | Author: user-confirmed
- First recorded: YYYY-MM | Last confirmed: YYYY-MM | Review by: YYYY-MM
```

### Evidence ledger

Every entry must be supported by observed signals. Entries you explicitly deny are stored permanently in `ledger/denied.md` so the AI never makes the same wrong inference twice.

### Calibration testing (blind A/B)

Run `测一下档案` ("test the profile") at any time: the AI generates two versions of the same task — one with your profile loaded, one without — shuffles them, and asks you to pick. If the profile version doesn't win, the entries are too vague.

A win, on its own, is weak evidence. The generator cannot be blinded to its own output, and no control condition holds generic quality constant. `DESIGN.md` §6.1 states five specific limits and how to mitigate each.

---

## Anti-sycophancy design

Three mechanisms work together:

1. **Challenge contract** — written into `00-core.md`: when and how you want to be contradicted. Your worldview is stored as "your view," not as fact. The AI's factual judgments are never adjusted to match your beliefs.
2. **Blind calibration tests** — you can't tell which version came from the profile when you choose.
3. **denied.md** — wrong inferences are tombstoned, never resurrected.

---

## File structure

```
persona-kit/
├── SKILL.md              # Entry point: routing table, runtime rules, trigger conditions
├── DESIGN.md             # Full methodology (not loaded at runtime)
│
├── profile/
│   ├── 00-core.md        # Always loaded (≤600 words): one-line portrait, top traits, challenge contract
│   ├── 10-cognition.md   # How you think and learn
│   ├── 11-aesthetics.md  # Aesthetic judgment and taste
│   ├── 12-voice.md       # How you express yourself; ghostwriting rules
│   ├── 13-drive.md       # Motivation, energy, procrastination patterns
│   ├── 20-values.md      # Value trade-offs under conflict
│   ├── 21-epistemics.md  # How you evaluate evidence and form beliefs
│   ├── 22-worldview.md   # Your views on people, society, causation (stored as views, not facts)
│   ├── 23-knowledge.md   # Three-tier knowledge map: fluent / aware / blank
│   ├── 24-collab.md      # Collaboration contract with AI
│   ├── 30-narrative.md   # (Opt-in) Life themes and turning points
| 40-strengths.md   # Strengths the AI can leverage; blind spots it should cover for
│   ├── 41-tensions.md    # Internal tensions: two forces that pull in opposite directions
│   ├── 50-aspirations.md # Who you want to become
│   ├── season.md         # Current phase with expiry date (temporary context)
│   └── boundaries.md     # What the AI must never record, infer, or raise
│
├── ledger/
│   ├── evidence.md       # Raw observed signals from conversations
│   ├── denied.md         # Inferences you explicitly rejected
│   ├── archive.md        # Retired traits
│   ├── calibration.md    # Blind test results
│   └── changelog.md      # Every profile modification
│
├── interview/
│   ├── method.md         # 8 elicitation methods
│   ├── plan.md           # Module-by-module interview progress
│   └── question-bank.md  # Question prompts per module
│
└── export/
    └── portable.md       # ≤1500 words, paste into any AI's system prompt
```

---

## Quick start

### Option A — WorkBuddy / agent with skill support

1. Copy this repo to `~/.workbuddy/skills/persona-kit/` (or your agent's skills directory).
2. The AI will load it automatically when you ask for writing, design, analysis, or advice.
3. Run your first interview: tell the AI `访谈 cognition` or `let's interview cognition`.

### Option B — Any AI (ChatGPT, Claude, Gemini…)

1. Fill in `export/portable.md` manually, or run the interview process first.
2. Paste `portable.md` into the system prompt / custom instructions.

### Option C — Codex / local agent

1. Create a symlink from `~/.agents/skills/persona-kit` to this directory.
2. Copy `export/portable.md` content into `~/.codex/AGENTS.md`.

---

## User commands

| Say | Effect |
|-----|--------|
| `interview [module]` | Start structured interview for that module |
| `you misunderstood me, actually…` | Log as correction evidence, propose a fix |
| `consolidate profile` | Run the integration flow: merge signals → propose changes → you approve |
| `test the profile` | Generate blind A/B calibration test |
| `guess what I'd think` | Prediction game: AI predicts, you score and correct |
| `export profile` | Regenerate `export/portable.md` |
| `show profile` / `delete X` | Inspect or remove entries |
| `I've changed` | Archive old entry, write new one |
| `skip profile this time` | Don't load profile for this turn |

---

## Research basis

| Finding | Source | Design response |
|---------|--------|----------------|
| Personalized memory reduces task performance by 26–61% | OP-Bench (arXiv:2601.13722) | Layered loading with token budget; core capped at 600 words |
| Preference compliance drops below 10% after 10 turns without reminders | PrefEval (ICLR 2025) | Pre-delivery self-check; re-read core mid-task |
| User profiles increase sycophancy by up to 45% | Jain et al. (arXiv:2509.12517) | Challenge contract + blind calibration tests |
| Model-initiated questioning outperforms user-written prompts | GATE (ICLR 2025) | Structured interview with elicitation methods |
| Traits are situational ("if X then Y"), not global adjectives | Mischel & Shoda CAPS (1995) | All entries written as conditional statements |

---

## Philosophy

**The profile is a scientific instrument, not a mirror.**

A profile that only reflects what you want to hear is worse than no profile. The evidence ledger, blind tests, and challenge contract exist to keep the AI useful rather than pleasant.

Your self-reports are treated as one data source among several. What you *do* (corrections, rewrites, A/B choices) is weighted more heavily than what you *say* about yourself.

---

## Contributing

The methodology templates and interview scaffolding are open for community improvement. Personal profile data is of course yours and should not be committed.

See [DESIGN.md](./DESIGN.md) for the full theoretical basis.

---

## License

MIT
