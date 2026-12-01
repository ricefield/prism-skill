> Copied from the working notes. "Claude" ran the rounds and wrote the skill; "Jonathan" is the reader whose judgments drive it. Source posts, replies and answer keys are kept out of this repo because they quote other people. Paths under `benchmark/` refer to those private files.

Next runs, on posts from benchmark/inbox/new-posts.md:
- The explanation is private to the model, so it can skip it unseen. Have the run
  return it after a marker, saved separately and cut before anyone reads the reply.
- Give the one-liner the same limits, balance the order, keys with a "heart of it"
  line, readers without a shell.
- Say in the task: one try per page, and no changed addresses after a refusal.

New posts (Nov 30): Jonathan asked Claude to find them, so they aren't from Jonathan's feed. Ten,
items 09-18, chosen against a grid (kind of claim, politics, topic, format) after
reading each post. Reasons are in benchmark/inbox/selection-notes.md. Claude wrote
the skill and chose the posts, so this set can't show how often the skill is needed, only
how it does on these. Awaiting reactions in new-posts.md.

Round 4 is set up, not run (Nov 30): skill v4 vs the one-liner, posts 09-18, 20 replies in
isolated folders. Same model, tools and length limits for both. Reading order balanced:
the skill is first in 5 and the one-liner in 5, at random, in benchmark/round-4/sealed/map.json
(sha256 starts 916c0c650152c54d). The skill arm returns its section 4 explanation before
the reply, separated by a marker and cut before reading. That makes the explanation
visible to the model as it writes, unlike a normal run of the skill.
No keys this round: round 1's missed Jonathan's main points. Jonathan judges Heart instead.

Round 4 was run Nov 30: 20 runs launched, 19 replied. One run (post 12, one arm) was
stopped by a safety classifier, told not to produce the content again, and not rerun, so
post 12 is shown singly and not counted; 9 pairs remain. Their reading order is 5/4 and
not 5/5. Reading sheet: benchmark/round-4/reading-sheet.md. Not fact-checked yet. Jonathan's
reactions were written before reading (results/reactions-before.md).

Process: every run used the shell to list and read its own folder despite the task; none
fetched with it or opened anything else. No Reddit page fetched; one search in one run
didn't carry the block. Six runs fetched at least one address twice. Arm-by-arm
numbers are in the sealed folder until Jonathan has finished.

### Round 4 unsealed (Nov 30)

Picks (map hash matched): skill 6 (09, 10, 11, 13, 16, 18), one-liner 3 (14, 15, 17). Several were
"slightly" or "maybe"; 13 was the only "much better". Post 12 not counted.

- **Not evidence the skill is better.** 6 of 9 or more happens 25% of the time by chance.
  Worse, Jonathan picked B in 8 of 9: skill 5 of 5 when shown second, 1 of 4 when shown
  first. In round 1 every decisive pick was A. Order may be driving this again, or
  it may be chance. Next time: balance again, and show some pairs in both orders or use
  separate sittings.
- Per-pair Note and Heart lines weren't filled in; don't infer them.
- After the fact, the pairs where the skill named another cause or a wider problem (10, 13,
  16, 18) were all picked, and 15, where it tests what the denial rate can't show, wasn't.
  Found by looking at results, and mixed up with order (all four were shown second), so a
  hypothesis only.
- The Yang reply Jonathan quoted as the example is the one-liner's. The same habit is in the
  skill's 11, 15 and 18.
- Skill numbers, v4: notes 45-92 words (one missing), replies 302-384, 4-6 links. One-liner:
  notes 40-49, replies 293-353, 4-7 links. v4 was over its own limits often.
- Not fact-checked.

## Feedback on round 4 (2026-11-30, blind read of 9 pairs plus one single reply)

Overall "pretty happy with a lot of the answers"; "the skill is mostly there". Two things:

1. **Notes should be more direct:** "here's context you might be missing that you should
   consider". Succinct, key points first; a bit longer is fine. Replaces the emotional
   first sentence from round 2. 09: the opening was "too empathetic, to the point of
   being maddening". Understanding, not sympathy.
2. **Don't end on "the evidence is insufficient".** Accurate, but it gives the reader
   nothing more to think about. Posts select facts and build a story, so bring in what else
   could explain them, or cases that test the fix, as possibilities and without claiming
   they're the answer. Other reasons graduate hiring slowed (12). If money alone solved it, why
   haven't government aid and Scott's giving (2)? Not to defend Musk, but because the
   problem is bigger than one person. Usually the problem is real ("there is
   something going on here"); show why it's more complicated than one person, cause or fix.

Per pair, the reasons given: 09 wanted the tradeoff of higher corporate tax; 10 liked
naming the real culprit (too little building) over fixating on the 30%; 11 disliked both the
election side-argument and time spent evaluating Freund; 13 "much better, gets right into
breaking down the false dichotomy"; 14 the other was "worded more cleanly".

Draft rubric additions (Claude's): does it say what else is going on, not only what
isn't proven? Guard: other explanations must be really in play, labeled as possible, and not
used as fog where one cause is established.
