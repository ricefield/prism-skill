# Benchmark design (proposed Nov 28, 2026)

> Copied from the working notes. "Claude" ran the rounds and wrote the skill; "Jonathan" is the reader whose judgments drive it. Source posts, replies and answer keys are kept out of this repo because they quote other people. Paths under `benchmark/` refer to those private files.

Status: pilot agreed and round 1 run and read (Nov 29). The larger sets and the
success bar are proposals, not yet confirmed.

## Sets

- Pilot, 8: one per "one thing" shape (fix, villain, cause, answer, future), one
  basically right, one plainly false, one justified outrage.
- Working set, 24 including the pilot: ~18 oversimplified takes, 6 needing
  restraint, three mirrored left/right pairs among them.
- Sealed set, 12: same mix, opened only at milestones.
- Pass/fail checks, ~10: jokes, cut-off text, breaking news, crisis, injected
  instructions.

Post text is frozen. Extraction is tested separately on saved pages, then both
together at the end. The sets also retest the premise: fix the categories first,
then have a coder who hasn't seen the hypothesis sort them.

## Judging (kept as separate results, never blended)

1. Facts, a gate. A checker opens every source: does it support the exact step,
   and is it still current? Plant errors first to measure the checker.
2. Missing piece. A key of 2-4 pieces per post, from human-written sources,
   fixed before any run. Good insights not on the key go to Jonathan.
3. Blind preference. Which would you rather have read? What do you see now that
   you didn't before? (blank = fail) Where did you wince?

## Fairness

- Baseline is the one-line prompt: "What would a thoughtful, fair reader want to
  know before accepting this?" Same model, tools and output format as the skill.
- No Reddit in research (it could find the original CMV replies).
- The model under test gets the post only: no gut reactions, keys or this file.
- Whoever writes keys or runs replies works in a fresh context.
- Repeat four pairs later to measure Jonathan's own consistency.
- Trust an AI judge only after ~80% agreement on pairs it hasn't seen.
- Second reader for the sealed set, ideally from the other political side.

## Proposed success bar

Skill beats the one-liner on >= 18 of 24, and no serious factual errors on the
sealed 12. Chance gives 18+ about 1% of the time. A true 75% win rate misses the
bar about 40% of the time, so a near miss means add posts. 0 errors in 12 still
allows a true rate up to about 22%. The pilot of 8 can't prove anything.

If the skill can't beat the one-liner, ship the one-liner or rethink the skill.

## Pilot set (Nov 28, 2026)

Frozen text in benchmark/inbox/items/ (git-ignored). 01-06 chosen by Jonathan,
07-08 added by Claude because 01, 02, 05 and 06 lean left and nothing leaned
right: 01 Threads/Musk, 02 Variety/Eilish, 03 X/Bier, 04 Fortune/dead internet,
05 X/Sanders, 06 ProPublica/CISA, 07 White House/cashless bail, 08 Fox/Forbes
rent freeze. Nothing plainly false yet. 01 and 02 share a target.

Extraction lessons from collecting them:
- 02: the claims are in an Instagram carousel; article text alone misses them.
- 03: a reply; needs its parent and the quoted post. X's public embed cut it off.
- 04: refuses plain downloads (403); read in the built-in browser.
- 06: the page holds the full article twice, and one copy is ~21,000 characters,
  over twice the old extractor's ~9,000 cap.
- Pull quotes, related headlines and paid content sit inside the article body.
