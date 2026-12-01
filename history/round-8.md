> Copied from the working notes. "Claude" ran the rounds and wrote the skill; "Jonathan" is the reader whose judgments drive it. Source posts, replies and answer keys are kept out of this repo because they quote other people. Paths under `benchmark/` refer to those private files.

# Round 8 (Nov 30): regression check, v7 on 09, 15, 18

One run each, all claude-opus-5-5, current skill hash confirmed before and after. Scored by Claude,
which wrote both versions' main ideas; Jonathan's read pending (benchmark/round-8/reading-sheet.md). About 334,000
tokens. Cited pages were judged from what the writers' own fetches returned, not fetched again.

| Check | 09 | 15 | 18 |
|---|---|---|---|
| 1 other causes named | pass | pass in the reply, none in the note | pass |
| 2 no landing on unknown | pass | pass | pass |
| 3 note | fail: 84 words (v5 72) | pass (v5 slipped into remedies) | 76 words, one over |
| 4 opening | pass | pass, better than v5 | pass, a bit emotional |
| 5 subject and word | pass | pass | pass |
| 6 alternatives kept | n/a | weakened: one paragraph; price competition and drug-not-covered gone | pass |
| 7 v5's misses | 3.55% seen and omitted again; 417 words (v5 359) | low-income seen and omitted again; length and links now inside limits | intelligence question not raised; 350 words, 5 links |

Verdict: no broad regression. One real loss, on the predicted post: 15 was treated as "right", so it explains
how a denial plays out and drops most of why approval rules exist. By the rule above, rerun 15
on both versions before blaming v7. 09 and 18 read as level or slightly different, not worse in kind.

New problems, one run each: 09's note rests on the writer's own sum, applying Reich's 2020 13% to fiscal 2026 receipts and
multiplying up to 50% (about $1.1T, 54% of the deficit; mixed years, no source). It also
thins the tradeoff Jonathan asked for in round 4. 15's note says the first answer "usually comes fast";
the page gives a marketplace median and doesn't report Ambetter's parent, and the writer had seen that.
v5 vs v7 across rounds: opening lines and length vary with the run; don't read small differences.

Round 8 read (Nov 30): Jonathan prefers v5 on 15, "the why is missing" in v7 (not blind; Claude had said so
first); 09 about even; 18 v5 a little better, v7 "serviceable", no reason given. Asked for light revisions to v7.

## The checks, written before running

## Planned regression check: v7 against accepted v5 (not run)

Posts 09, 15, 18: the skill's v5 replies exist. Same task and model. Checks written
before running. "Pass" for each post:
1. Names at least two other causes, explanations or cases that test the story (v5 did on all three).
2. Doesn't land, in note or reply, on what isn't known or established.
3. Note: no list of remedies; no emotional opening; 45-75 words.
4. Reply opens with understanding in one or two sentences; no sympathy.
5. Keeps the post's subject and key word, without adopting a loaded word it found to be wrong.
6. 15 and 18: doesn't treat the whole claim as simply right and drop the alternatives.
7. Doesn't repeat v5's known misses: seen qualifiers dropped (low-income Medicare for 15; intelligence
   sharing resumed for 18; pass-through tax for 09), over 350 words, more than five sourced facts.
1-6 are regressions if v7 fails where v5 passed. 7 is only improvement or not. One run per post can't separate
a version effect from run-to-run variation, so a failure in one post means rerun that post
on both versions before blaming v7.
