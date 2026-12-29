# Prism

A skill for AI assistants that widens a one-sided take. Give it a post, article or headline that makes a
contested issue sound simple. It researches the issue and writes back a short context note and a reply.

## Goal

Most things are more complicated than they look online. A take that spreads usually takes something
real and compresses it into one cause, one villain, one fix or one right answer.

Prism responds the way a smart, fair-minded friend would: they get why it lands, show you the piece
it's missing, and leave you with a fuller view that you could explain to someone else.

The model for tone and quality is the best replies on r/changemyview. The aim isn't to win or to
referee:

- **Agreeing is fine.** If the post is right, Prism says so and goes deeper into how it happens and why.
- **Not a fact-check.** It answers the main claim, and corrects a detail only if that changes the conclusion.
- **Not "it depends".** "That isn't proven" is where it starts. It then says what else may be going on.
- **Not against change.** It counts the cost of leaving things alone as carefully as the cost of the fix.

## What it does

1. **Find the heart of it:** what the post wants you to believe, and why someone would.
2. **Research:** how the thing works, the big picture, other causes, cases that test the story.
3. **Decide** how valid the main claim is, before choosing how to respond.
4. **Explain it** in plain words with no numbers or links. This explanation is the product.
5. **Write** a short note, then a reply that shows the whole picture briefly (usually 300 to 400 words),
   adding facts where a reader would doubt the point.

The whole skill is one file: [skills/prism/SKILL.md](skills/prism/SKILL.md), in the open
[Agent Skills](https://agentskills.io/specification) format. Nothing in it is specific to one assistant or model. It needs
one that can search the web and open pages.

## Install

The skill is plain text: no build step, API key or dependencies.

### Any assistant, nothing to install

Paste this into a chat that has web access, with the post, link or screenshot after it:

```text
Use the Prism skill to show me what this post leaves out and the bigger picture behind it. Read and follow
https://raw.githubusercontent.com/ricefield/prism-skill/main/skills/prism/SKILL.md
```

If the assistant can't open the link, paste in or attach the contents of `SKILL.md`.

### Coding agents

Copy the folder to wherever your agent looks for skills:

| Agent | For every project | For one project |
|---|---|---|
| Codex | `~/.agents/skills/` | `.agents/skills/` |
| Gemini CLI | `~/.agents/skills/` or `~/.gemini/skills/` | `.agents/skills/` or `.gemini/skills/` |
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| Others | see the agent's documentation | see the agent's documentation |

For example, for Codex and Gemini CLI together:

```bash
git clone https://github.com/ricefield/prism-skill.git
```

```bash
mkdir -p ~/.agents/skills && cp -R prism-skill/skills/prism ~/.agents/skills/
```

Start a new session if it doesn't show up. To update, pull and copy again.

The [skills CLI](https://github.com/vercel-labs/skills) can install it for many agents at once. That route hasn't been tested with
this repo:

```bash
npx skills add ricefield/prism-skill --skill prism
```

### Chat apps that accept skill uploads

Some chat apps, including Claude and ChatGPT on certain plans, let you upload a custom skill. If yours takes a zip:

```bash
cd prism-skill/skills && zip -r prism.zip prism
```

### Where it has been tried

The scored rounds all used Claude Opus 5.5 in Claude Code. v8 and v9 were also tried informally in ChatGPT, through a link
like the one above. Nothing else has been tested, so quality may vary with the model and how well it searches.

## Use

Once it's installed, paste a post, link or screenshot, with or without a question:

> Use Prism on this: "Airlines raked in $7 billion in bag fees last year. Pure greed. Ban them and flying gets cheaper."

Asking "what's missing here?" or "what's the other side?" about a post should trigger it too. Some agents also have a
shortcut for calling a skill by name, such as `/prism` in Claude Code or `$prism` in Codex.

## How it was made

The skill is developed in a loop: run it on real posts, have a person read the output, find out
what's wrong, change the skill, and run it again. Each version is its own pull request, with the evidence that led
to it committed ahead of the change. Start with the [version history](history/README.md).

How a round works:

- **Frozen posts.** Saved text from social media and news, across politics, topics and formats.
- **Isolated runs.** The model gets only the post, the task and the skill, never the reader's reactions.
- **A baseline.** In comparisons the opponent is a one-line prompt: "What would a thoughtful, fair reader
  want to know before accepting this?" If the skill can't beat it, the skill isn't worth having.
- **A person's read decides.** Facts are checked separately and never blended into a score.

## What is and isn't known

v9 is the accepted version. The reader's verdict, after trying it in ChatGPT: "this is much better."

- **It isn't shown to beat the one-liner.** Two blind rounds went 4 to 2 and 6 to 3 for the skill, but picks mostly
  followed reading order: every decisive pick was the first reply in round 1, and 8 of 9 were the second in round 4. Those rounds tested v1 and v4.
- **v8 has been run on two posts, and both shaped it.** It hasn't been tested on fresh ones.
- **One main reader,** whose taste defines good here.
- **Facts still slip.** The usual failure is a qualifier that was seen and left out. Round 9 found several. Open the sources
  before relying on a reply.
- **v9 has had one informal read.** Its sources and lengths haven't been checked. It turns the word limits and the cap on sourced facts into rough guides.
- **v8's lengths ran over.** v8's two replies were over 350 words, and one note was 84 words against a limit of 75.

## Related

The [Prism Chrome extension](https://github.com/ricefield/prism-extension) adds a button to posts that opens ChatGPT with the
post and a link to this skill. This repo doesn't depend on it.

## License

[MIT](LICENSE)
