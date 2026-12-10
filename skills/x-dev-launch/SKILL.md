---
name: x-dev-launch
description: "Use when drafting, structuring, or reviewing a dev tool launch post, benchmark post, or 45-second product demo script for X."
license: MIT
---

# X Dev Launch

Structure developer tool launch posts, benchmark posts, and 45-second product demo scripts for X so strangers stop scrolling, verify the numbers, and bookmark or try the tool.

## Before drafting

Gather the concrete facts from the user or repo:
- What the tool does in one plain sentence
- The specific workflow annoyance it replaces
- Real numbers (latency, cold start, bundle size, dollar cost, or side-by-side benchmark results)
- The GitHub repo, live URL, or install command for the reply

Never invent benchmarks, prices, or metrics. If a real number is missing, leave a `[measure: ...]` placeholder and tell the user what to benchmark before posting.

## 1. Write line 1 for a stranger

A stranger does not know or care what your repo is called yet. Line 1 has one job: stop the scroll and point their eyes at the media.

**Cut from line 1:** `"Introducing..."`, `"Excited to announce v0.2..."`, `"Built a modern open-source..."`, and version numbers.

Pick the opener pattern that fits the launch:

1. **The annoying problem everyone hits**
   - Line 1: State the exact pain in plain words (no product name yet).
   - Line 2: Name the tool.
   - Line 3: Explain what it does in ~7–10 words.
2. **The test you ran so they don't have to**
   - Line 1: State exactly what you measured.
   - Body: Vertical bullet list comparing/tagging the providers or tools.
   - Media: Put all key charts or the comparison table into one readable frame.
3. **The one-sentence capability**
   - Best for visual tools or new agent/workflow capabilities.
   - State what a user can now do in one plain, concrete sentence.

## 2. Replace adjectives with real math

Skip empty claims like `"blazingly fast"`, `"lightweight"`, `"modern"`, or `"way cheaper"`. Anyone can type adjectives; readers bookmark and debate concrete numbers they can verify.

- **Anchor on one concrete scenario** (a specific model, tier, dataset, or workload), not vague `"up to 80% cheaper"` ranges.
- **Stack comparisons vertically** so they scan on a phone (e.g., exact cold-start times `0.50s` → `2.63s`, exact markup percentages, bundle sizes, or monthly cost gap).
- **For free or open-source tools**, use latency, memory, binary/bundle size, setup steps, or self-hosting cost.
- **Always draft the immediate reply** with the GitHub repo, live URL, or reproducible benchmark repo so skeptical engineers can run the numbers themselves.

## 3. Script the 45-second demo word for word

Videos on X autoplay muted. Unscripted screen recordings that open with `"Hey everyone, today I wanted to show you..."` lose viewers in the first 3 seconds.

A 45-second demo is **~105 words max**. Write every word before recording and cut strictly to this clock:

| Time | Visual | Purpose |
|------|--------|---------|
| **0:00–0:03** | Already mid-action showing the payoff (file converting, terminal printing results, UI output live) | Hook muted viewers on frame 1 |
| **0:03–0:12** | The old annoying workflow (6 tabs, slow upload bar, messy config) | Establish the pain fast |
| **0:12–0:38** | Fast demo zoomed tight for phone screens, zero pauses or loading spinners | Prove the tool works cleanly |
| **0:38–0:45** | Freeze on the live URL or install/run command (e.g., `npx ...`) — never a blank logo card | Give an instant next step |

## 4. Plan launches as a weekly habit

Reach on X swings heavily based on timing and who is online in the first 20 minutes—even the same hook and chart format can land at a fraction of a previous post's views.

When planning a launch roadmap or advising on scope, break big multi-month builds into **small, demoable weekly ships** (individual features, benchmarks, or standalone utilities) so no single quiet day makes or breaks the launch.

## Output format

When asked to draft a launch, deliver:
1. **Main post** (plus 1 alternate opener if two angles are strong)
2. **Immediate reply** (repo / live URL / benchmark reproduction link)
3. **45-second demo script** (timestamped visual + word-for-word VO, with total word count ≤105)
4. **Pre-post check** confirming every item below

## Pre-post checklist

- [ ] Line 1 makes sense to a stranger (zero `"introducing"`, hype adjectives, or version numbers)
- [ ] Every `"fast"` / `"cheap"` claim replaced with real latency, size, speed, or dollar math (or explicitly flagged to measure)
- [ ] Frame 1 of the video opens directly on the result happening
- [ ] Terminal or UI is zoomed tight enough to read on a phone without pinching
- [ ] Voiceover script is ≤105 words for a 45-second cut
- [ ] GitHub repo, live URL, or benchmark repo is ready in the immediate reply

## Source

Adapted from `@leodev`'s *"how i structure x launches to go viral"* (Dec 2026).
