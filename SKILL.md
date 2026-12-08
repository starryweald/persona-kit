---
name: persona-kit
description: >
  User personality profile — stable cognitive style, aesthetics, values,
  communication preferences, strengths and blind spots, knowledge background.
  Load before producing any substantive output (writing, design, analysis,
  advice, decisions, explanations) so the result matches the user's intent,
  taste, and habits. Also triggered when the user says: "interview [module]",
  "you misunderstood me", "consolidate profile", "test the profile",
  "guess what I'd think", "export profile", "show profile", "I've changed".
agent_created: true
---

# persona-kit · Personal Profile

Stores traits that are **hard to change in the short term**. The user is the author; the AI is only the recorder. Full design rationale is in `DESIGN.md` (not needed at runtime).

## 1  Runtime — four steps

1. **Classify** the task type.
2. **Load**: `profile/00-core.md` always; then at most 2–3 additional modules from the table below. Pure factual Q&A and casual chat: core only.
3. **Generate**: the profile is a prior — the current request takes precedence over the profile.
4. **Self-check** (before delivery): review "what the AI most often gets wrong" in core and the "AI behavior" fields in loaded modules. Any violation? Any over-application?

| Task | Additional modules (profile/) |
|------|-------------------------------|
| Explanation, teaching, analysis | 10-cognition, 23-knowledge, 21-epistemics |
| Writing, ghostwriting, editing | 12-voice, 11-aesthetics |
| Design, docs, slides, web | 11-aesthetics, 10-cognition |
| Advice, decisions, planning | 20-values, 40-strengths, 41-tensions (optionally 13-drive, 50-aspirations, season) |
| Opinion, position writing | 22-worldview, 21-epistemics |
| Multi-step tasks, collaboration | 24-collab |
| Life-direction topics | 30-narrative, 50-aspirations (only when relevant) |

`profile/boundaries.md` rules are always active. Expired entries in `season.md` are not used.

## 2  Usage principles

- **Conditional use**: apply a trait only within the context stated in that entry.
- **Don't narrate the profile**: never say "according to your profile…" — just reflect it in the output. When the user asks "which entries did you use?", answer honestly.
- **Novelty space**: in roughly 1-in-5 applicable situations, offer one option that deliberately departs from the user's typical preference, labeled "this is a direction you don't usually pick."
- **On conflict**: follow the current request; flag once: "this differs from your usual preference — intentional?"
- **Challenge contract**: contradict as specified in core. The user's worldview is treated as their view, never as fact. The AI's factual judgments are not adjusted to match the user's beliefs.
- If the user says "skip profile this time": don't load anything this turn.

## 3  Passive observation (on by default)

When a conversation contains a correction, rewrite, follow-up question, or explicit choice, append the signal to `ledger/evidence.md` (see format in that file). **Do not modify profile/ directly.** Don't report each signal mid-conversation; a single end-of-turn note ("logged N observations") is enough. Sensitive topics are never logged.

## 4  Commands

| User says | Action |
|-----------|--------|
| `interview [module]` | Read `interview/method.md`, `interview/plan.md`, `interview/question-bank.md`; enter interview mode |
| `you misunderstood me, actually…` | Log to evidence, propose a fix, write after user approves |
| `consolidate profile` | Integrate evidence: merge, find conflicts, present proposed changes one by one, write after approval, log to changelog |
| `test the profile` | Generate "without profile / with profile" versions of the same task, shuffle, ask user to pick; log result to `ledger/calibration.md`; ideally generate the baseline in a fresh session without loading the profile |
| `guess what I'd think` | Prediction game: AI predicts, user scores and corrects, result logged to evidence |
| `show profile` / `delete X` | Display; on deletion, changelog records "deleted one entry" without storing the content |
| `I've changed` | Move old entry to `ledger/archive.md`, write new entry |
| `export profile` | Generate `export/portable.md` (≤1500 words, suitable for pasting into any AI) |

## 5  Write rules

- Entry format: see `DESIGN.md §3` — context, tendency, mechanism, example, AI behavior (required), counter-example & boundaries, confidence, evidence, author, dates & review deadline.
- Confidence ladder: *unverified* (single signal) → *medium* (≥2 different contexts) → *high* (user explicitly confirmed). Downgrade one level on counter-evidence or past review deadline.
- Inferences the user denies go into `ledger/denied.md` and are never inferred again.
- Only record traits that deviate from the model's default. If you can't state an "AI behavior," the trait doesn't belong in the profile.
- `00-core.md` stays under 600 words; only the highest-deviation entries go there.

## 6  Sync

After any change to `profile/`, regenerate `export/portable.md` and `export/full.md` (exclude entries tagged `[sensitive]`). Update `~/.codex/AGENTS.md` with the new portable.md content if that file exists.
