# Tester walkthrough — 2026-11-20

**Build:** `feat/phrase-audio` (14 commits ahead of `dev`, not merged), Expo web at 375×812, fresh install.
**Path:** welcome → onboarding (Career, masculine, Office/Admin) → paywall → Home → *The First Morning* (one full run) → results → app reopen → Phrases → Practice → Profile.
**Caveat:** this was tested on web, not on a device. Items marked *(web)* may not happen on native. Every other item is either confirmed in the code (file:line given) or seen on screen.

---

## What works

- The **scenario loop is the product, and it's good.** Branching works, the Trust/Respect/Culture meters move in a way you can feel, and the misstep feedback ("زين is a real Gulf word, but on its own…") teaches something real. The endings collection gives a reason to replay.
- The onboarding café mini-scenario is a strong hook: Layla's reaction actually changes with your choice.
- The gender choice carries through (Faisal says `tfaddal`, the cards show `shloonak`).
- Sign-in screen is clean. Subscription state is re-checked on launch, so it can't be faked by editing local storage. That's good.
- The Practice hub works once you reach it (4 modes, and the quiz runs).

---

## Launch blockers

1. **New users get locked out after onboarding.** Onboarding ends in the tabs as a guest and never offers an account. The next time the app opens, `app/index.tsx:64-68` sends them to `/sign-in`. The only way back is to find "Sign Up" and hope local progress merges.
2. **The free tier is a dead end.** Free users can play 1 scenario per mode (`FREE_SCENARIOS_PER_MODE = 1`), so 2 in total. Phrase Library and Practice both need **3** completions (`app/(tabs)/library.tsx:21`). They stay locked forever, while the screen says "Complete 2 more scenarios". The "3 completions = full access" rule (`useAppStore.ts:58`) can't be reached either.
3. **Practice (the SRS drill) has no entry point.** Nothing in `src/` or `app/` links to `/practice`. One of the six advertised features can't be reached.
4. **The paywall promises things that don't exist or can't be kept:**
   - "Voice Practice — unlimited sessions": there is no voice feature.
   - "AI-powered retention": it's an SRS algorithm, not AI.
   - "7-day money back guarantee" / "Full refund if you're not satisfied": refunds go through Apple and Google, so you can't promise this.
   - Prices are hardcoded in AED (`PaywallSteps.tsx:184, 208, 234, 249, 264`), which breaks the CLAUDE.md rule. Any storefront outside the UAE will show the wrong price.
   - The Privacy and Terms URLs are empty (`src/constants/legal.ts:19-20`), so those links are hidden everywhere. Both stores reject a subscription app without them.
   - `.env` has no `EXPO_PUBLIC_REVENUECAT_*` keys. They may be EAS secrets; I didn't check.
5. **The app promises audio and there isn't any.** `assets/audio/` contains only `SOURCES.json`, no clips.
   - In onboarding, "Tap to hear it" plays silence, then says *"You just said it the way Dubai says it."*
   - The recap screen says "✓ Heard your first Gulf phrase".
   - The results screen says "Tap any card to hear the pronunciation". This text isn't gated on `hasClip` (`ScenarioResultPhase.tsx:415`), so **the audio branch missed it**.
   - The phrase primer on the scenario intro is hidden completely because there are no clips (`ScenarioIntroPhase.tsx:93`), so the intro looks empty.

## Bugs

6. **Streak and Home never move for guests.** `recordDailyActivity()` runs only at launch for signed-in users (`app/index.tsx:56`). After finishing a scenario, Home still says "No progress yet — start your first scenario" with a 0-day streak. Onboarding had just said "Day 1 — your streak starts here".
7. **English notes that start with an Arabic word render right-to-left.** The punctuation flips and sentences get scrambled:
   - *"is an invitation, not a status شلونك ,Gulf"*
   - *".Getting the pair right…"*

   This happens in onboarding notes and in every Cultural Insight. On device it is likely the same, because the first strong character sets the paragraph direction. Worth checking on Android.
8. **The "Home" button on the results screen** goes back to the scenario intro, not the Home tab.
9. **Profile:**
   - The stats row appears twice (Days active / Studied / Mastered / Scenarios, then Days learning / Mastered / Scenarios).
   - The first row runs off the right edge ("SCENARIO…").
   - "Studied 0" shows after 8 phrases were unlocked.
   - Version shows "v—".
   - Dates are raw ISO ("2026-11-20").
   - A guest sees "Sign Out" and "Delete Account" but no "Create account".
10. **The onboarding unlock card says "law samaht — you learned this in your first exchange"**, but I never said it (I picked plain "gahwa"). It also shows the masculine form, while the scene used `law samahti` to Layla.
11. **The relationship arc says "Neutral → Neutral"** in a run that ended at Trust +12.
12. **The hidden ending isn't hidden:** "Other endings to look for" prints its hint, labelled "Hidden: …".
13. **"Continue to App"** appears halfway through onboarding, and 5 more steps follow it.
14. **The daily goal options are 250, 500 and 750 XP/day.** At 50 XP per scenario, that's 5–15 scenarios a day, and the app has 6 scenarios.

## UX and content

- **Onboarding is long:** about 10 steps plus **3 paywall screens in a row**, and Skip opens a guilt dialog. Every step lands scrolled past its own header, which cuts off the title *(may be web only)*.
- **The scenario has two intro screens** that repeat the same title, subtitle and "sets the tone" line. The "Cultural note" on the second one is just the description again.
- **Feedback screens are inconsistent:** sometimes "Correct" with an Impact card, sometimes "Faisal's reaction" without one.
- **After a misstep, the app never shows what you should have said.**
- **Romanisation varies between screens.**
  - `shloo-nak` vs `shloonak`.
  - Dialogue writes `sabaah il-khair` / `il-hamdu`, but the unlocked-phrase cards write `sabaah al-khair` / `al-hamdu`.
  - Because `al-` is the MSA-style article, run this past `docs/language/authority.md`. I'm not making a linguistic call here. It's a consistency issue that a learner will notice.
- **Translation Quiz:** the description says "choose the English translation", but the quiz asks you to match the romanisation. It also draws phrases I never learned.
- **Home:**
  - The Quick Challenge reveal has no "got it / missed it", so it's a dead end.
  - "Use today" is a checkbox you mark yourself, and it resets on reload.
- **The Scenarios header subtitle** is a random fact ("The oldest guest is served coffee first"), which reads like a bug.
- **There are no scenario images.** `assets/images/` is deleted in the working tree (uncommitted), and `src/constants/images.ts` is dead code that nothing imports.
- **Content is thin for a paid app:** 6 scenarios (3 career, 3 social).

## Accessibility

Several buttons have no accessible name, or aren't announced as buttons:
- the sub-role chips ("radio" with no name)
- both paywall "Skip for now" buttons
- "Maybe later"
- "Begin Journey"
- "Retry" and "Home" on the results screen (not buttons at all)

## Web only (not bugs on native)

- "Skip for now" on the paywall does nothing on web, because `Alert.alert` with buttons is a no-op there.

---

## Suggested order

1. Put account creation at the end of onboarding, before the tabs, or let guests reopen the app without the sign-in wall.
2. Make the free tier self-consistent: lower the gate to 2, or give one Practice mode for free. Add a Practice entry point on Home.
3. Clean the paywall copy: remove Voice, AI and the refund promise. Read prices from RevenueCat. Fill in the legal URLs.
4. Remove every "hear it" claim until clips exist. This includes `ScenarioResultPhase.tsx:415` and the onboarding "You just said it" copy.
5. Fix the bidi on notes (`writingDirection: 'ltr'` + `textAlign: 'left'` on the English note text) and the guest streak.
