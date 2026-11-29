> Copied from the working notes. "Claude" ran the rounds and wrote the skill; "Jonathan" is the reader whose judgments drive it. Source posts, replies and answer keys are kept out of this repo because they quote other people. Paths under `benchmark/` refer to those private files.

# Round 1 (run Nov 28-29, 2026)

Skill vs the one-liner on all eight, one run each. Same model, tools and format.
Files in benchmark/round-1/ (git-ignored). Read reading-sheet.md; sealed/ holds
the answer keys, arm map and fact-checks. Unsealed Nov 29, after the picks.

Process notes:
- General-purpose subagents start with a copy of the memory index taken at session
  start, so blanking it mid-session does nothing. Explore agents start clean and
  were used for replies and fact-checks. The two key writers saw the index line.
- Claude Code's Explore prompt shaped both arms. A clean run needs the API.
- Put nothing but inputs in the run folder: four reply agents listed it and saw
  file names (keys, map, backup). None opened them.
- Fact-checkers were told to use another source when a site refused. All eight
  used curl with a browser User-Agent, at least two on pages that had refused.
  Next time, give checkers no shell.
- The post 1 checker hit a usage limit and left some searches unrun.
- Planted errors, one per post: 8 of 8 caught. All but one were a changed number
  (the other a changed state), so this says little about reasoning errors or
  misleading omissions.
- Keys are written but nothing has been scored against them yet.

### Results (picks read before unsealing)

| Post | Pick | That was | Strength and reason |
|---|---|---|---|
| 1 Musk | A | skill | More balanced; addresses the broader claim |
| 2 Eilish | A | one-liner | "slightly" |
| 3 Meta | tie | (A one-liner, B skill) | B credits the teams more |
| 4 Dead internet | A | skill | "a lot better"; core thing head on |
| 5 Medicare for All | A | skill | "by quite a bit" |
| 6 CISA | A | skill | Directly addresses the core fear |
| 7 Bail | A | one-liner | "better" |
| 8 Rent freeze | neither | (A one-liner, B skill) | Both poorly written |

Skill 4, one-liner 2, one tie, one neither.

- Order confound: all six decisive picks were the first reply. The skill was A on
  1, 4, 5, 6 and won all four; it was B on 2, 3, 7, 8 and won none. With six
  decisive picks, that can't be separated from preferring whatever is read first
  (all six landing on one side by luck: about 3%). Next time balance the order, and
  let each pair be read in both orders by someone, or repeat pairs swapped.
- Facts, after removing plants: skill 210 claims, 0 serious, 0 unsupported, 14
  minor. One-liner 225 claims, 2 serious, 1 unsupported, 14 minor. Checker counts;
  only one was re-verified: 7A (a pick) says a California rise in rearrests
  "faded" but omits that its source says felony rearrests did not subside (it also
  found no increase in violent felonies). The other "serious" is a two-word quote
  difference.
- Length: short versions ran 56-80 words and full replies 449-543 in both arms. The
  task file imposed "two or three sentences" and "250 to 550 words" on both, so
  the complaint about length is partly about the harness. It also gave neither
  arm any reason to stop early.
- Pre-reading reactions were left blank and can't be recovered. "Now I see" was
  filled once, so it isn't scored; blank doesn't mean "failed" here.

### What it showed

Main failure, both arms: fact-checking the details instead of answering the main
claim. The one-liner's audit is built in ("before accepting this"). The skill's
version is different: told to look for what would surprise you and for a hinge,
it went for clever finds (Tesla warrants, SpaceX shares for children, one data
scientist's testimony) over the plain point a reader needs. It also answered a
list of anecdotes with other anecdotes (7B).

The wins share one thing: 4A, 5A and 6A open on the post's main claim.

The keys have the same bias. They carry 2-4 pieces and a longer "facts to get
right" list, and miss some of what Jonathan wanted most: on 1, that a head start
doesn't guarantee that outcome and that losses aren't grift; on 8, that kinds of
rent control differ. So the replies have not been scored against them. Keys need
a "heart of it" line written first.

### The reader's feedback

Their words, shortened. These outrank the draft rubric where they differ.

- Missing the forest for the trees: too much fact-checking and minutiae, not
  enough of the bigger claim. It makes replies hard to read and follow.
- Short version should work like a Community Note: punchy, directly adds context
  showing where the post is exaggerated, biased or false.
- The longer reply can lead with "while this may be true" or "it's
  understandable that" and then give the detail.
- Good: adds context and balance "without overcorrecting" (1A); takes on the core
  thing head on (4A); addresses the core fear without dismissing the article (6A).
- Wanted tighter writing and tradeoffs explained plainly and directly (5A).

(Notes on the heart of each post are left out: they would contaminate later runs.)

Follow-up on the v2 skill, same day:

- Assess how valid the post's claim is before saying "fair enough". Agreement is
  a finding, so it can't be the template.
- The reply opens with empathy for the reader, not a concession: "I can see why
  you might think / feel that way", "some people might believe this". That's
  different from "you have a point". Empathy is about the person and always
  owed; agreement is about the claim and has to be earned by evidence.
- This also governs "while this may be true": use it only when it may be.

Changes for round 2:
- Skill v2: heart before research; judge how valid the claim is before taking a
  stance; open with empathy for the reader, not a concession; correct a fact only if it changes the
  conclusion; note of at most 45 words; reply 200-350 words; 3-5 sourced facts.
- Task file states no lengths, so the skill's own can be tested. Give the
  one-liner the same limits, or concision alone could explain a win.
- Replace "Now I see" with: did it get to the heart (yes / partly / no)? Add: did
  the opening understand the reader without agreeing too soon?
- These eight shaped v2, so they are now development posts. They can show whether
  the complaints are fixed, not whether v2 beats anything. Only fresh posts can.
