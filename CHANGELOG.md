# Changelog

All notable changes to persona-kit are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
Versioning follows [Semantic Versioning](https://semver.org/).

---

## [1.0.1] — 2026-12-09

### Fixed

- **Blind calibration test: limits documented, not papered over.** §6.1 added to
  `DESIGN.md` (with a Chinese counterpart in `interview/method.md`) stating five
  specific weaknesses that were previously unstated:
  1. Only the judge is blind — both versions come from a model that has already
     read the profile, so the "baseline" is contaminated.
  2. The AI cannot be blinded to its own output, so its own post-hoc reading of
     the result is invalid; only the user's choice is clean data.
  3. No control condition — a win cannot be separated from length, specificity,
     or formatting differences.
  4. Single trials are noise; a verdict needs repeated trials on tasks the
     baseline would plausibly fail.
  5. It measures felt fit, not correctness; it can be won by flattery.

  Each limit now has an explicit mitigation (fresh-session baseline, one-variable
  tests, placebo version, repeated trials, external raters).
- `ledger/calibration.template.md` — added `生成端隔离` / `控制变量` / `安慰剂版`
  fields so a test record states whether these controls were actually applied,
  plus a pointer to §6.1 in the header.
- `README.md` / `README.zh.md` — one paragraph added to the calibration section
  noting that a win alone is weak evidence, and linking to §6.1.
- `PUBLISHING.md` — file count corrected from 24 to 33 (`CHANGELOG.md` and
  `PUBLISHING.md` were omitted from the manifest).

### Notes

No methodology change, hence patch rather than minor. The test itself is
unchanged; only the claims made about it are now accurate.

---

## [1.0.0] — 2026-12-08

### Summary

First public release. persona-kit is an evidence-based personal profile system
for AI assistants, designed around three constraints: fit, respect, and
no over-fitting. It treats the profile as a scientific instrument rather than
a preference list, with structural mechanisms to prevent sycophancy.

---

### Added

#### Core methodology

- **DESIGN.md** — full theoretical basis, 9 first principles, three-layer
  personality model (McAdams & Pals 2006), CAPS conditional entries
  (Mischel & Shoda 1995), entry format specification, runtime four-step
  procedure, anti-over-fitting rules, 8 elicitation methods, evidence
  integration loop, privacy rules, and user command reference.

- **SKILL.md** — runtime entry point for agent skill systems (WorkBuddy,
  Codex, etc.): trigger conditions, task-to-module routing table, usage
  principles, passive observation rules, full command dispatch, write rules,
  and sync procedure.

#### Profile templates (`profile/`)

Sixteen blank `.template.md` files covering all personality layers:

| File | Layer | Content |
|------|-------|---------|
| `00-core.template.md` | — | Always-loaded summary (≤600 words): one-line portrait, top traits, challenge contract |
| `10-cognition.template.md` | Trait | Cognitive style, structure vs. example preference, learning criteria |
| `11-aesthetics.template.md` | Trait | Aesthetic taste, dislike list, visual preferences |
| `12-voice.template.md` | Trait | Expression habits, ghostwriting target (better vs. similar) |
| `13-drive.template.md` | Trait | Motivation patterns, procrastination mechanism, feedback preferences |
| `20-values.template.md` | Adaptive | Value trade-offs under conflict |
| `21-epistemics.template.md` | Adaptive | Belief formation, evidence evaluation, uncertainty tolerance |
| `22-worldview.template.md` | Adaptive | Worldview (stored as views, never facts) |
| `23-knowledge.template.md` | Adaptive | Three-tier knowledge map: fluent / aware / blank |
| `24-collab.template.md` | Adaptive | AI collaboration contract, delivery format preferences |
| `30-narrative.template.md` | Narrative | Life themes and turning points (opt-in only) |
| `40-strengths.template.md` | Cross-cutting | Strengths to leverage; blind spots with compensation authorization |
| `41-tensions.template.md` | Cross-cutting | Internal tensions with context-dependent resolution |
| `50-aspirations.template.md` | Cross-cutting | Abilities to develop, habits to change |
| `season.template.md` | — | Current phase with mandatory expiry date |
| `boundaries.template.md` | — | Sensitive layer rules; custom no-go zones |

#### Ledger templates (`ledger/`)

Five `.template.md` files for the evidence and change tracking system:

- **`evidence.template.md`** — raw observed signals (corrections, rewrites,
  A/B choices, follow-up questions) logged during conversation; not modified directly into profile
- **`denied.template.md`** — permanently tombstoned wrong inferences; never
  deleted, prevents the AI from repeating the same mistakes
- **`archive.template.md`** — retired traits after "I've changed"; preserves
  change trail without overwriting
- **`calibration.template.md`** — blind A/B calibration test results with
  unblinding record and noted limitations
- **`changelog.template.md`** — every profile modification; deletions logged
  as "deleted one entry" without storing content

#### Interview scaffolding (`interview/`)

- **`method.md`** — 8 elicitation methods with rationale: situational probe,
  A/B blind choice, boundary case, prediction game, sample analysis, reverse
  portrait, passive observation, laddering
- **`question-bank.md`** — ready-to-use question prompts for every module,
  prioritizing situational and choice-based questions over self-report
- **`plan.md`** — module-by-module progress tracker with recommended
  sequencing and three pacing options (intensive / distributed / passive)

#### Export templates (`export/`)

- **`portable.template.md`** — ≤1500-word auto-generated summary suitable
  for pasting into any AI's system prompt (ChatGPT custom instructions,
  Claude Projects, etc.)
- **`full.template.md`** — full 16-module concatenation for agents that
  support long context windows (AGENTS.md, long-context sessions)

#### Documentation

- **`README.md`** — English main page: problem statement, three-layer model
  overview, CAPS entry example, anti-sycophancy design section, file
  structure, three quick-start paths (WorkBuddy / any AI / Codex), user
  command table, research basis table, philosophy section
- **`README.zh.md`** — full Chinese translation of README.md
- **`PUBLISHING.md`** — step-by-step GitHub publishing guide with Hacker
  News Show HN template (title, body outline, optimal posting time)
- **`LICENSE`** — MIT
- **`.gitignore`** — layered rules: `profile/*.md` and `ledger/*.md` ignored
  (personal data); `*.template.md` explicitly allowed (safe to commit);
  OS and editor artifacts ignored

---

### Design decisions

**Why `.template.md` instead of blank files**

Blank files would either be ignored by `.gitignore` (and thus absent from
the repo) or committed empty (noise). The `.template.md` convention ships
the scaffolding while keeping the gitignore rule simple: one pattern ignores
all filled personal versions, one `!` pattern allows all templates.

**Why CAPS conditional entries**

Global adjectives ("analytical," "creative") describe nobody accurately.
Mischel & Shoda (1995) showed that traits express as "if situation X, then
behavior Y" patterns. Entries written this way transfer to new contexts
without over-generalizing.

**Why denied.md is permanent**

If the AI infers something you explicitly rejected, and that inference is
only "forgotten" rather than tombstoned, it will re-emerge as soon as
similar context appears. Permanent storage prevents the same wrong inference
from recurring across sessions and profile resets.

**Why the challenge contract is in 00-core**

00-core is the only module loaded on every single task. Placing the challenge
contract there ensures the AI reads it before any output, not only during
advice or opinion tasks.

**Why passive observation does not modify profile/ directly**

Evidence logged to `ledger/evidence.md` requires a deliberate integration
step where the user reviews and approves proposed changes. This prevents
the AI from quietly drifting the profile based on ambiguous signals, and
keeps the user as the author at all times.

---

### Research basis

| Finding | Source |
|---------|--------|
| Personalized memory reduces task performance by 26–61% | OP-Bench (arXiv:2601.13722) |
| Preference compliance drops below 10% after 10 turns without reminders | PrefEval (ICLR 2025) |
| User profiles increase sycophancy by up to 45% | Jain et al. (arXiv:2509.12517) |
| Model-initiated questioning outperforms user-written prompts | GATE (ICLR 2025) |
| Traits are situational ("if X then Y"), not global adjectives | Mischel & Shoda CAPS (1995) |
| Three-layer personality model | McAdams & Pals (2006) |

---

### Known limitations

- **Calibration test generation is not fully blind**: when the profile is
  already loaded in the current session, the AI generating the "baseline"
  version may be influenced by profile context. For a clean test, generate
  the baseline in a fresh session before loading the profile.

- **Passive observation requires periodic consolidation**: evidence accumulates
  in `ledger/evidence.md` but does not automatically update the profile.
  Users should run `consolidate profile` every ~10 entries or the evidence
  becomes stale and loses context.

- **Template language is Chinese-primary**: `README.zh.md`, template headers,
  and interview instructions are in Chinese. English-speaking users may want
  to translate the template files.

- **No programmatic sync between agents**: if you use multiple AI agents
  (e.g., WorkBuddy and Codex), `export/portable.md` and `~/.codex/AGENTS.md`
  must be regenerated manually after each profile update.

---

### Upgrade path

This is the first release. Future versions will follow:

- **Patch** (1.0.x): template wording fixes, typos, clarifications with no
  structural change.
- **Minor** (1.x.0): new modules, new elicitation methods, new runtime rules
  that remain backward-compatible with existing filled profiles.
- **Major** (x.0.0): structural changes to the entry format or file layout
  that require migrating existing profiles.

[1.0.0]: https://github.com/YOUR_USERNAME/persona-kit/releases/tag/v1.0.0
