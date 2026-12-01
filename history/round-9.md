> Copied from the working notes. "Claude" ran the rounds and wrote the skill; "Jonathan" is the reader whose judgments drive it. Source posts, replies and answer keys are kept out of this repo because they quote other people. Paths under `benchmark/` refer to those private files.

## The conditions, written before running

Next check, written before running: v8 on 15 and 19.
15 passes if the note gives at least one reason the rules exist, and the reply at least two of: cost control, price
competition, drug never covered. 19 passes if the note stays on the taken children, doesn't use "deport" for
the act, and doesn't build a balance around Russia's reason. Both: note no longer than 75 words; no
repeat of the whole-market or low-income slip on 15.

# Round 9 (Nov 30): skill v8 on 15 and 19

One run each, all claude-opus-5-5, hash 0f941971ec71 confirmed. Scored by Claude against the conditions written
before running. About 207,000 tokens. Cited pages judged from the writers' own fetches, not fetched again.
Jonathan's read pending (benchmark/round-9/reading-sheet.md).

| Condition | 15 | 19 |
|---|---|---|
| the why in the note | pass (price competition) | pass (Russia's aims) |
| reasons in the reply | pass: cost control and price competition; drug-not-covered absent | pass |
| stays on the post's people | pass | pass |
| no "deport" for the act | n/a | pass (0; "abducted" in the note) |
| no balance built around the excuse | n/a | pass (one paragraph, with what the UN found) |
| note 75 words or less | FAIL: 84 | pass: 68 |
| no whole-market or low-income slip | pass | n/a |

Replies 360 and 373 words, over 350. Note length has crept up since v5 (68-74 there; 74-84 in v7 and 68-84 in v8).

Found in checking against what each writer saw:
- 15: Texas "32% vs under 5%" is the most extreme state; the same page says a few Texas plans ran 22-24%, Florida's
  Ambetter was 21%, and the average was 25% against 16%. Seen, left out. The source it cites is a republication of ProPublica.
  "Doesn't explain Ambetter's rate" (note) is flat, and the reply's "explains the temptation, not how often" is softer. The Marketplace report it
  cites also says Centene is almost always among the cheapest plans, directly on point, and wasn't used.
- 19: the note says flatly that Russia is recruiting abducted children, while the reply cites Yale saying its findings don't establish whether
  trained children were sent to combat. The note also states as fact what "one study argues" (keeping parents
  compliant). The manpower motive is uncited.

Verdict: the targeted fix took on both posts. One condition failed (15's length). Passing here can't show v8 is
better in general: both posts shaped it.

Round 9 read (Nov 30): Jonathan, on 15 and 19: "these are both much much better, I think we are in a good state
here." No per-post answers. v8 (0f941971ec71) replaces v5 as the accepted baseline for the writing. Not a claim
that the facts are right: the dropped qualifiers in round 9 stand. Not yet tested on posts that didn't shape it.
