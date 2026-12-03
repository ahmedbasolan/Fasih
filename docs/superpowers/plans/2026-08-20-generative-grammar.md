# Generative Grammar — Sentence Builder Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Give learners the ability to *create* novel sentences, not just recognise frozen phrases. A three-step Sentence Builder powered by grammar patterns that are discovered from — and gated on — phrases the learner has already heard in scenarios and unlocked. Grounded in the verified SLA developmental sequence *formula → low-scope pattern → construction* (Bardovi-Harlig 2002; Wray 2002).

**Architecture:** A new pure engine `src/engine/sentenceBuilder.ts` (no React, no store) mirrors `scenarioEngine.ts`. Content lives in a new `src/constants/grammar.ts` whose word pool references *existing* phrase IDs and scenario dialogue lines only — nothing invented. `useAppStore` gains `patternProgress` and `secretEndingsEarned`. A new `src/screens/SentenceBuilder.tsx` screen + `app/sentence-builder.tsx` route compose it. A separate pre-task primer (listen-only phrase chips) touches `ScenarioPlayer`.

**Tech Stack:** TypeScript 5.x strict, Zustand 5, Expo Router v4, React Native, jest-expo for engine tests.

**Canonical codebase:** All code paths below are in the **root** tree (`app/`, `src/`). The root tree is the live app: its source files carry the most recent edits (Aug 19–20, 2026), and all git history/branches live here. A duplicate copy existed at `fasih-mobile/` (untracked), but it was a stale snapshot missing root's newer work — see Phase 0.

---

## Phase 0: Consolidate the codebase (DONE — 2026-08-20)

The repo contained a stale duplicate app at `fasih-mobile/` — **untracked** in git (`?? fasih-mobile/`), ~1.2 GB, with its own `.git` and a nested `.worktrees/engagement-psychology` worktree. A file-by-file comparison proved it was **older** than root: root's source was last edited Aug 19–20 and included new work (`WeeklyXP.tsx`) and deletions (`useReducedMotion.ts`) that fasih-mobile lacked. Root is canonical; the duplicate was a hazard (work done there would not be in git, and it confused tooling — test runs picked up its files).

**Outcome (completed this session):**
- [x] Pre-flight diff of all 32 modified/untracked root files against `fasih-mobile/` — confirmed root was newer (0 files identical; `WeeklyXP.tsx` missing in fasih-mobile; `useReducedMotion.ts` still present there after root deleted it).
- [x] Root verified healthy: `npx tsc --noEmit` exit 0; `npx jest` → 14 suites / 326 tests passed.
- [x] Moved the entire `fasih-mobile/` tree to `C:\Users\ahmed\AppData\Local\Temp\opencode\fasih-mobile-backup-2026-08-20` (163,495 files verified, including `src/engine/scenarioEngine.ts` and `app/index.tsx`).
- [x] Removed the empty `fasih-mobile/` shell from the working tree. No tracked files changed — nothing to commit. The uncommitted root changes remain untouched (the user's WIP, per Git Discipline, was never staged or modified).

No further action required for Phase 0 before proceeding to Phase 1.

---

## Phase 1: The learning loop (product design, already decided)

Scenario-first. Research basis (verified sources):

1. **Input precedes output** (Gass's SLA model; Krashen's comprehension hypothesis) — learners can't meaningfully produce what they haven't understood in context.
2. **Formulas are born in use, not in lists** (Wray 2002; Myles & Cordier 2017) — adult learners acquire whole chunks from communicative episodes. Flashcards before context reproduce the Yorio (1989) failure mode: "can flip cards, can't speak."
3. **Task-based language teaching** (Willis 1996; Long) — the validated cycle is *task → noticing → post-task practice*. The scenario is the task; post-scenario unlock + pattern discovery is the noticing; the Sentence Builder is the practice.
4. **Episodic memory** — a phrase encoded with a story, an NPC, and a tone meter binds better than an isolated card. SRS *preserves* rich encoding, it does not create it.

| Phase | SLA stage | Product |
|---|---|---|
| Pre-task | input priming | 2–3 listen-only phrase chips in the scenario intro (tap-to-play TTS, **no quiz**) |
| Scenario | formula exposure | existing butterfly engine + secret endings |
| Post-task | formula → pattern | scenario end card: "You unlocked the pattern" |
| Sentence Builder | pattern → construction | Step 1 Notice → Step 2 Swap → Step 3 Build free |

Replays are **fluency practice**: second playthroughs run on already-unlocked phrases (spaced retrieval at scenario level), and alternative endings provide new input. The secret ending unlocks one advanced pattern per scenario, giving replays a grammar reward beyond the ending.

---

## Phase 2: Verified grammar set

### Romanisation conventions (from `scenarios.ts` header)
`'` = ع · `kh` = خ · `gh` = غ · `g` = ق · `h` = ح · `sh` = ش · `aa/ii/uu` = long vowels · no tashkeel in Arabic strings.

### The 9 MVP patterns + 1 deferred

Every example is **traceable to a source** (phrase ID or scenario scene/choice line). Grammar facts verified against: mo3jam.com (Emirati/Gulf dialect dictionary), Persson (Lund University, b-prefix corpus study), aminacademy "Future tense in Gulf Arabic", aquascript.com Emirati verb tables, Routledge *Emirati Arabic: A Comprehensive Grammar* (mub as negative coordinator), and the app's own library/dialogue.

| # | Pattern | Examples (with source) | Soft-skill |
|---|---|---|---|
| 1 | أنا + adj/noun | أنا يديد هني — phrase `fm-s1-5` | identity |
| 2 | أبي + verb | أبي آكل — `f8`; أبي أنزل — gym scene 2 neutral (`scenarios.ts:442`); أبي أبدأ — gym warm (446); أبي أعرف — checkup warm (642) | request |
| 3 | بـ + verb (future) | **derived only:** بنبدا ← ونبدا خفيف (gym scene, line 483). No b-prefixed form exists in any dialogue — this is the single derived example, flagged `needsNativeReview` | suggest |
| 4 | ~~قاعد + verb (continuous)~~ | **DEFERRED.** No قاعد/continuous form exists in any library or dialogue entry (grep-verified). Ships only when a scenario's dialogue naturally contains one | — |
| 5 | ما + verb | ما أدري — `a5`; ما يخالف — `s7`; ما عليه — `a1` | reassure |
| 6 | مب + adj | مب زين — `e16` | soften complaint |
| 7 | [noun]-i/-ak/-ich (possessive) | يدي — `fm2`; البيت بيتك — `h3`; شلونج — `g3` pronTip | connection |
| 8 | كم/وين/شو + noun (question) | كم وزنك الحين — `gym-9`; كم طولك — `checkup-2`; question words شو/وين/ليش/متى/شلون — `e9`–`e12` | question |
| 9 | عطني/تفضل/خلني + verb (imperative/polite) | عطني — `a6`; تفضل — `h1`; خلني أجهز لك عرض سعر — `gym-13-secret` (secret-unlocked) | request/offer |
| 10 | يلا + verb | يلا نشرب قهوة — `s1`; يلا بينا — `s2`; يلا بالتوفيق — `fm-s1-8` | action |

### Source rule (non-negotiable)
Every pattern example and every slot option must carry a `source` field: either a `phraseId` that resolves in `phrases.ts`, or a `scenarioId:sceneId` reference to a dialogue line. **No invented content.** Derived sentences (pattern #3) are the only exception and are flagged `needsNativeReview: true` and listed in an exported `REVIEW_QUEUE`.

### Native-review gate (release-blocking)
Before the UI branch merges, every string in `REVIEW_QUEUE` must be signed off by a native Gulf Arabic speaker. This is a checklist item, not optional. Ship nothing with un-reviewed derived content.

---

## Phase 3: Content model — `src/constants/grammar.ts`

**Files:**
- Create: `src/constants/grammar.ts`
- Modify: `src/types/index.ts`

- [x] **Step 1: Add types to `src/types/index.ts`**

  Append after the Phrase section (line ~218):

  ```typescript
  // ─── Generative Grammar ─────────────────────────────────────────────────────
  export type SoftSkill = 'offer' | 'request' | 'suggest' | 'confirm' | 'reassure' | 'question' | 'identity' | 'action';

  export interface GrammarSlot {
    id: string;
    label: string;                 // e.g. "verb you want to do"
    accepts: 'verb' | 'noun' | 'adjective' | 'questionWord' | 'phrase';
    /** Phrase IDs that may fill this slot. All must exist in phrases.ts or be flagged needsNativeReview. */
    options: string[];
  }

  export interface GrammarPattern {
    id: string;
    title: string;                 // e.g. "أبي ___ — I want to ___"
    titleFeminine?: string;        // rendered when user.gender === 'female'
    unlockedByScenario: string;    // scenario ID; empty string = available from library basics
    secretUnlock?: boolean;        // true = requires the scenario's secret ending (one per scenario)
    softSkill: SoftSkill;
    goodImpressionNote: string;    // the cultural "impression" lesson
    examples: { phraseId: string }[];       // 2-3 already-unlocked phrases that reveal the slot
    slots: GrammarSlot[];
    needsNativeReview?: boolean;   // true = listed in REVIEW_QUEUE
    source?: string;               // provenance for derived patterns
  }

  export interface SentenceResult {
    arabic: string;
    roman: string;
    english: string;
    valid: boolean;
  }

  export interface PatternProgress {
    correctBuilds: number;         // pattern "masters" at 3 correct builds
    lastBuilt?: string;            // ISO date
  }
  ```

- [x] **Step 2: Create `src/constants/grammar.ts`**

  - `GRAMMAR_PATTERNS: GrammarPattern[]` — the 9 MVP patterns from Phase 2, each with:
    - `examples` referencing only unlocked-library phrase IDs
    - `slots` whose `options` are phrase IDs that resolve to `phrases.ts` entries or a scenario dialogue word (rule: word pool = `phrasesUnlocked` ∪ function words seen in that scenario's dialogue)
    - `goodImpressionNote` — soft-skill framing tied to the impact meters (e.g. request pattern: *"A request with لو سمحت lands differently than عطني alone — same words, different trust impact."*)
    - feminine variants via `titleFeminine` + per-slot feminine options rendered by `user.gender`, mirroring `ScenarioChoice.arabicFeminine`
  - `REVIEW_QUEUE: string[]` — every derived/new Arabic string (starts with pattern #3's بنبدا examples; grows whenever content is added)
  - One **worked profession pool**: barista/coffee, sourcing existing Food & Drink words (قهوة `f1`, شاي `f2`, ماي `f3`, أبي آكل `f8`, يلا نشرب قهوة `s1`) — demonstrates how future scenarios (barista, sales) feed the mechanism.

---

## Phase 4: Engine — `src/engine/sentenceBuilder.ts`

**Files:**
- Create: `src/engine/sentenceBuilder.ts`
- Create: `src/engine/__tests__/sentenceBuilder.test.ts`
- Create: `src/engine/__tests__/grammarContent.test.ts`

Pure functions only — no React, no Zustand. Mirrors `scenarioEngine.ts` style.

- [x] **Step 1: Implement the five functions**

  - `getAvailablePatterns(unlockedPhraseIds, completedScenarios, secretEndingsEarned)` → `GrammarPattern[]`
    Gate on: `unlockedByScenario` ∈ `completedScenarios`; `secretUnlock` requires `secretEndingsEarned[scenarioId]` present (never un-gates on replay).
  - `getWordPool(availablePatterns, unlockedPhrases)` → candidate tiles per slot (the phrase's `wordTiles` if present, else split `arabic` — same fallback as `PhraseBuilder.tsx:75`).
  - `buildSentence(pattern, slotChoices, speakerGender)` → `SentenceResult`
    Assembles Arabic/roman/English; selects feminine variants when `speakerGender === 'female'`; sets `valid = false` and returns a plain-language hint if a slot has no matching option.
  - `validateBuild(pattern, assembledTiles)` → `{ valid: boolean; explanation?: string }`
    Exact-string match against the pattern's canonical forms (masculine + feminine). Deterministic and unit-testable — the "Build free" step is a *rearrange into correct order from a mixed tile bank (with distractors)*, not free typing, so validation stays exact.
  - `classifySoftSkill(pattern)` → `SoftSkill` (used by the good-impression feedback loop).

- [x] **Step 2: Unit tests (`sentenceBuilder.test.ts`)**

  - `getAvailablePatterns`: pattern locked until its scenario is completed; secret pattern gated on `secretEndingsEarned` only; stays available after a replay with a different ending.
  - `buildSentence`: masculine output; feminine output when `speakerGender === 'female'`; invalid-slot → `valid: false`.
  - `validateBuild`: accepts the correct ordering; rejects wrong order and distractor tiles.

- [x] **Step 3: Content consistency tests (`grammarContent.test.ts`)**

  Mirror the discipline of `scenarioContent.test.ts`:
  - every pattern's `examples[].phraseId` resolves in `phrases.ts`
  - every slot `option` resolves (phrase ID or scenario dialogue word)
  - `unlockedByScenario` resolves to a script in `scenarios.ts`
  - every `secretUnlock` pattern maps to a scenario that has a `secret: true` ending
  - every pattern with `needsNativeReview` is listed in `REVIEW_QUEUE`
  - at least one non-secret pattern is always available to a new learner (onboarding path works)

---

## Phase 5: Store — `src/store/useAppStore.ts`

**Files:**
- Modify: `src/store/useAppStore.ts`

- [x] **Step 1: Add persisted state**

  - `patternProgress: Record<string, PatternProgress>` — set `correctBuilds + 1` on a successful build; pattern masters at 3.
  - `secretEndingsEarned: Record<string, string>` — set `{ [scenarioId]: endingType }` when `ending.secret === true` inside `completeScenario`/the scenario end path. **Critical:** `completeScenario` currently *overwrites* `completedScenarios[id]` per replay (`useAppStore.ts:619-623`); `secretEndingsEarned` is never overwritten, so secret-gated patterns never un-gate.
  - Add both to the AsyncStorage `partialize` allowlist and to `syncToSupabase`/`hydrateFromSupabase` mirror fields.

- [x] **Step 2: Reuse the existing review action for SRS**

  A successful sentence build calls the existing review-recording action (currently at `useAppStore.ts:594-609`) once per component phrase ID — it already updates `phraseReviews`, `stats.phrasesStudied/phrasesMastered`, and `categoryMastery`. No new SRS logic is written.

---

## Phase 6: UI — Sentence Builder screen + primer

**Files:**
- Create: `src/screens/SentenceBuilder.tsx`
- Create: `app/sentence-builder.tsx`
- Modify: `src/constants/strings.ts`
- Modify (primer): `src/constants/scenarios.ts` + `src/screens/ScenarioPlayer.tsx`
- Modify: scenario end card in `src/components/scenario/ScenarioResultPhase.tsx`

- [x] **Step 1: `app/sentence-builder.tsx` route**

  Thin route rendering `SentenceBuilder` (no logic in route files, per architecture).

- [x] **Step 2: `src/screens/SentenceBuilder.tsx` — three steps**

  - **Step 1 — Notice:** show 2–3 phrases the learner already owns with the shared slot highlighted (e.g. أبي آكل / أبي أنزل / أبي أبدأ reveal "أبي ___"). Tap-to-play TTS (existing `useArabicTTS`).
  - **Step 2 — Swap:** tap-to-place with 2–3 given options (reuses the `PhraseBuilder` tile mechanic).
  - **Step 3 — Build free:** rearrange the target sentence from a mixed tile bank including 1–2 distractor tiles (same-category unlocked words); validation via `validateBuild`; TTS speaks the result; success feeds the SRS review action and increments `patternProgress`.

  Follow existing screen conventions: `useTheme()` + `useMemo(StyleSheet.create)`, `C.*` tokens, font constants from `src/theme`, `STRINGS.*` copy, Moti entrance animations, GeoPattern header.

- [x] **Step 3: Entry points (MVP scope only)**

  - Scenario end card in `ScenarioResultPhase.tsx`: "You unlocked the pattern: أبي ___" (post-task). Taps into the builder.
  - Library tab: a "Patterns" section listing available patterns per category.
  - **Not in MVP:** home-screen suggestion (deferred).

- [x] **Step 4: Strings**

  Add `STRINGS.sentenceBuilder.*` (step labels, hints, mastery toast, empty state) and `STRINGS.scenarios.primer*` to `src/constants/strings.ts`. No hardcoded copy.

- [x] **Step 5: Pre-task primer (separate branch: `feat/scenario-primer`)**

  - `ScenarioScript` gains `primerPhrases: string[]` — a subset of that scenario's `phrasesUnlocked` (hear now → earn later loop).
  - `ScenarioPlayer` intro renders 2–3 tap-to-play phrase chips. Listen-only, **no quiz**, no gating, no paywall interaction.

---

## File Map

| Action | Path (root) | Responsibility |
|--------|------|----------------|
| Done | repo root (Phase 0) | Stale `fasih-mobile/` backed up + removed; root is canonical |
| Create | `src/constants/grammar.ts` | 9 patterns + REVIEW_QUEUE + barista pool |
| Modify | `src/types/index.ts` | `GrammarPattern`, `GrammarSlot`, `SentenceResult`, `PatternProgress` |
| Create | `src/engine/sentenceBuilder.ts` | 5 pure functions |
| Create | `src/engine/__tests__/sentenceBuilder.test.ts` | Engine unit tests |
| Create | `src/engine/__tests__/grammarContent.test.ts` | Content consistency tests |
| Modify | `src/store/useAppStore.ts` | `patternProgress`, `secretEndingsEarned`, review reuse |
| Create | `src/screens/SentenceBuilder.tsx` | 3-step builder screen |
| Create | `app/sentence-builder.tsx` | Route |
| Modify | `src/constants/strings.ts` | Builder + primer copy |
| Modify | `src/components/scenario/ScenarioResultPhase.tsx` | "You unlocked the pattern" card |
| Modify | `src/constants/scenarios.ts` + `src/screens/ScenarioPlayer.tsx` | `primerPhrases` + chips (Phase 7 branch) |

## Branches

1. ~~`feat/phase0-consolidation`~~ — **DONE 2026-08-20.** No commit was needed (fasih-mobile was untracked; no tracked files changed). Verified: `tsc` exit 0, jest 14 suites/326 tests passed, backup at `C:\Users\ahmed\AppData\Local\Temp\opencode\fasih-mobile-backup-2026-08-20`.
2. `feat/grammar-engine` — Phases 2–5 (types, grammar.ts, engine, tests, store). PR → merge to `dev`.
3. `feat/sentence-builder-ui` — Phase 6 Steps 1–4 (screen, route, strings, entry points). PR → merge to `dev`.
4. `feat/scenario-primer` — Phase 6 Step 5 (ScenarioPlayer + scenarios.ts). PR → merge to `dev`.

Each branch verifies `npx tsc --noEmit` from a clean checkout before PR (CLAUDE.md Git Discipline).

## STATUS: COMPLETE (verified 2026-09-08)

All of Phases 0–6 are built, committed, and merged to `dev` **and** `main`. The checkboxes
above were stale only because this plan file is untracked (`?? docs/superpowers/plans/`), so no
session ever ticked them. Verified against the tree, not the boxes:

| Phase | Evidence |
|---|---|
| 3 | `src/types/index.ts:320-362` — all 5 types; `src/constants/grammar.ts` (294 lines, `REVIEW_QUEUE` + `PROFESSION_POOLS`) |
| 4 | `src/engine/sentenceBuilder.ts` — all 5 specified functions (plus `canonicalForms`, `getProfessionPool`) |
| 4 | `npx jest` on both grammar suites → **35 tests passed** |
| 5 | `useAppStore.ts:336-337` state; `:761` `recordPatternBuild`; `:941-946` `secretEndingsEarned` (write-once, never un-gates) |
| 6 | `app/sentence-builder.tsx`; `src/screens/SentenceBuilder.tsx` (1098 lines); `STRINGS.sentenceBuilder` (`strings.ts:232`) |
| 6 | Entry points live: `ScenarioResultPhase.tsx:328` and `PhraseLibrary.tsx` |
| 6 Step 5 | Primer shipped on the **same** branch, not the separate `feat/scenario-primer` — `primerPhrases` on all 7 scenarios, rendered by `ScenarioIntroPhase.tsx:97` |

`npx tsc --noEmit` → exit 0.

### What is genuinely left (both blocked on a human, not an agent)

1. **Native-speaker sign-off on `REVIEW_QUEUE`** — release-blocking, per the Phase 2 gate. Two
   derived strings await it: `بنبدا خفيف` and `بنبدا حديد`. Per CLAUDE.md Language Authority
   rule 5, Ahmed's approval is a *product* decision and cannot close this gate — it needs an
   actual Gulf Arabic speaker. No agent can resolve this.
2. **Pattern #4 (قاعد, continuous)** — deferred by design until a scenario's dialogue naturally
   contains a continuous form. Content is not invented; this unblocks itself when a future
   scenario supplies one.

## Risks / open items

- **Continuous pattern (قاعد) deferred** until a scenario's dialogue naturally contains a continuous form — the data model is specified but content is not invented.
- **Derived content** (pattern #3 future examples) blocked on native-speaker sign-off via `REVIEW_QUEUE`.
- **Profession pools (barista, sales)** are mechanism-only in MVP; each future scenario feeds its own pool from its own dialogue/phrasesUnlocked.
- **Feminine options** double the content-authoring surface; MVP keeps feminine variants to pattern titles + high-frequency slots, expanding per content capacity.