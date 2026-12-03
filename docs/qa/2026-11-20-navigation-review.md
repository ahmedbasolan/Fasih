# Navigation review — 2026-11-20

**Build reviewed:** `dev` (after #81–#83) merged with `feat/phrase-audio` (#84). This is what `dev` will be once #84 lands. Tested on Expo web at 375×812.

**Method:**
1. Mapped every `router.*` call in the code.
2. Walked each path in the browser.
3. Used browser back to stand in for Android's back button and back gesture. *(This is an assumption; check it on a device.)*

## The map

```
/ (auth gate)
├─ onboarding ──► sign-up ──► / ──► (tabs)
├─ sign-in ⇄ sign-up, forgot-password
└─ (tabs): Home · Scenarios · Phrases · Profile
     Home ──gear──► Profile tab (same as the tab bar)
     Home ──mission card──► scenario/[id]            (full-screen modal)
     Home ──practise card──► practice                (full-screen modal)
     Scenarios ──row──► scenario/[id]
     Phrases ──pattern──► sentence-builder           (full-screen modal)
     scenario/[id]: Detail ──Start──► [Player: Intro → Scenes → Result]
                    Result ──pattern──► sentence-builder
```

`scenario/[id]` is one route that switches between Detail and Player using local state (`showPlayer`). Several of the problems below come from that.

## What works

- **Four tabs** with clear icons and labels, and a sensible top-level split (learn / play / reference / me).
- **Tabs remember where you were.** Scroll position survives switching tabs.
- **Immersive flows open as full-screen modals:** scenario, practice and sentence builder. That's the right call for focus.
- **Onboarding's back button** keeps your earlier answers.
- **Sentence Builder** comes back to wherever it was opened from.
- **Auth routing is coherent now (#81):** onboarding → sign-up → tabs.

---

## High: users get stuck or lose work

### 1. Locked Practice is a dead end *(introduced by #82)*
- **What happens:** with fewer than 2 scenarios done, the Home "Practise your phrases" card opens `/practice` as a full-screen modal. The gate screen has no close or back button and no tab bar. The only way out is "Go to Scenarios". iOS full-screen modals can't be swiped away.
- **Fix:**
  - Give `FeatureGate` an `onClose` (an X, top-left) when it's shown as a modal.
  - Also, either hide the card until Practice is unlocked, or show it as locked ("Finish 1 more scenario to unlock") so the tap isn't a surprise.

### 2. Leaving a scenario: two exits, two destinations, no confirmation
- **The X** (`ScenarioPlayer.tsx`) is 32×32, below the 44pt minimum. One tap throws the run away (`abandonScenario`) with no "Leave scenario?" prompt. It lands on the scenario's **intro**, not where you came from.
- **Back (Android button or gesture)** during play leaves the whole route and lands on **Home**. That also throws the run away with no prompt. Nothing in the app handles Android's back button.
- **"Continue" after either exit restarts from scene 1.** The intro's button reads "Continue" because `sceneProgress` > 0, but the run wasn't saved (`ScenarioDetailScreen.tsx:159-165`).
- **Fix:**
  - Confirm before leaving mid-run (X and Android back alike).
  - Make both exits go to the same place: wherever the learner came from (`router.back()`).
  - Label the button "Start again" until real resume exists.
  - Make the X at least 44×44.

### 3. The results screen's "Home" button doesn't go Home
- **What happens:** it calls the player's `onExit`, which only flips back to the Detail screen. Getting Home takes a second tap.
- **Fix:** have the results screen's exit call `router.back()`, or `router.replace('/(tabs)')` if there's no history. "Retry" already covers playing again.

## Medium: wayfinding and findability

### 4. The gear goes to Profile, and Settings is buried there
- **What happens:**
  - The Home gear is labelled "Settings", but it switches to the Profile tab, which is the same thing the tab bar already does.
  - Profile is about 2,450px tall (≈3.3 screens) and mixes progress stats, goals, milestones, journal, appearance, mode, Arabic forms, daily goal, subscription, account, about, a dev tool, data sharing, sign out and delete account.
  - The first setting (Appearance) starts about 1,060px down.
- **Fix:** split it.
  - **Profile tab:** progress, milestones, journal.
  - **Gear:** pushes a separate Settings screen with grouped sections (Learning · Appearance · Subscription · Account · About). Sign out and delete go last, in their own group.

### 5. Practice and Sentence Builder are hard to find
- **Practice:**
  - Its only way in is the Home card, and that card only appears after one scenario.
  - The Phrases tab, where a learner would look to "review my phrases", has no way in.
- **Sentence Builder:** reachable only from pattern rows (Phrases overview, results screen).
- **Fix:** add a "Practise" entry at the top of the Phrases tab next to the search box, and keep the Home card. A fifth tab isn't needed yet.

### 6. Phrases tab: tapping a category is hard to undo
- **What happens:**
  - Tapping a category turns the tab into a filtered list in place. There's no back control.
  - Android back leaves the tab entirely (to Home).
  - Re-tapping the Phrases tab doesn't reset it.
- **The way back** is a 54×31 "⊞ All" pill with no accessibility role.
- **The screen has three "All" controls that do three different things:**
  - the pill returns to the overview
  - the "All" category chip also returns to the overview, not all phrases
  - the "All" level chip clears the level filter
- **Fix:**
  - Give the filtered list a real back chevron in its header.
  - Make re-tapping the tab return to the overview.
  - Rename the pill "Categories". The category chip "All" should show all phrases.

### 7. Three taps before the first choice
- **What happens:** Scenarios list → Detail ("Start scenario") → Intro ("Begin Journey") → first scene. Detail and Intro repeat the same title, subtitle and endings count.
- **Fix:** merge Detail and Intro into one screen with one primary button.

## Low: polish

- **Re-tapping an active tab** doesn't scroll to the top (no `useScrollToTop`). This is the standard iOS and Android behaviour.
- **The `Layers` icon means three things:** the Scenarios tab, the Practise card, and the locked-gate progress icon. Give Practice its own icon (e.g. `RotateCcw` or `Repeat`).
- **Tab names don't match screen titles:**
  - "Phrases" tab → "Phrase Library" screen
  - "Scenarios" tab → "Master the Dialect" screen, with a "CAREER" eyebrow even for social-mode users
- **Tab titles are hardcoded** in `app/(tabs)/_layout.tsx` instead of coming from `STRINGS`.
- **Onboarding asks social-mode users "What's your role?"** with job roles. Skip it for Social, or ask something social.
- **Accessibility:**
  - Radio buttons (mode, role, plan) and the Scenarios "All / Favourite" tabs don't report which one is selected (`aria-checked` / `aria-selected` are null).
  - The gate's "Go to Scenarios" and the results screen's "Retry" and "Home" aren't announced as buttons.
- **Deep links skip the sign-in check.** Opening `/practice` or `/scenarios` directly renders the screen without going through `app/index.tsx`. Check this on native with a `fasih://` link before launch.

---

## Suggested order

1. **#1 (dead-end gate).** Small change, and I introduced it.
2. **#2 and #3 together.** Confirm before leaving, one exit destination, honest "Start again", 44pt X, results Home really goes Home.
3. **#4.** Split Settings out of Profile.
4. **#5 and #6.** Practice entry in Phrases, plus a back control for the category list.
5. **#7 and the polish items.**
