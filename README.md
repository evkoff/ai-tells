# ai-tells

A Claude Code skill that reads your text for signs of AI writing and for readability. It proposes fixes in a table and changes nothing until you approve each one.

I use it on my CV, LinkedIn posts and READMEs, this one included.

## What it checks

**Signs of AI writing**
- Em dashes as the default punctuation
- "Not X but Y" constructions
- Lists of exactly three, again and again
- Inflated words such as leverage, delve, seamless, spearheaded
- Moreover, Furthermore or Additionally at the start of a sentence
- "Not only X but also Y"
- Empty openers and closers such as "In today's fast-paced world" or "In summary"
- A question that sets up its own answer: "The result? …"
- A bold label and a colon at the start of every bullet
- Claims credited to unnamed people: "experts say", "studies show"
- The same sentence length and rhythm throughout
- Headings with a colon and a subtitle
- Claims bigger than the work behind them
- A setup that sells a plain point as a secret: "What most teams miss…"
- A colon that stages a reveal in running text: "The trick: one shared backlog."
- "Serves as" where "is" says the same
- A trailing -ing clause that claims a meaning: "…, highlighting our focus on quality"
- A line that tells the reader what to notice: "The takeaway is…"
- Short dramatic fragments and negative lists: "That's it.", "No slides. No meetings. Just code."
- One thing named by several words in turn: the tool, the assistant, the platform
- Bold words scattered inside sentences, emoji in headings, a slogan as the last line

**Readability for non-native readers**
- The main point is not first (skipped for a text you call a story)
- Paragraphs over four lines
- Sentences over about 20 words
- Idioms, rare words and phrasal verbs where a common word exists

## What you get

1. One line with the number of findings and the most frequent kinds.
2. A table with three columns: the quote, the proposed text, the check it failed.

Fixes change wording only. They never add a claim, a number or a skill.

## Install

As a plugin, inside Claude Code:

```
/plugin marketplace add evkoff/ai-tells
/plugin install ai-tells@ai-tells
```

Or copy the skill folder:

```
git clone https://github.com/evkoff/ai-tells
cp -r ai-tells/skills/ai-tells ~/.claude/skills/
```

Other agents that read the Agent Skills format (tested in Antigravity CLI; Codex reads the same folder). From your project folder:

```
mkdir -p .agents/skills
cp -r ai-tells/skills/ai-tells .agents/skills/
```

## Use

Ask Claude to "check this text for AI tells" and paste the text, or type `/ai-tells`.

## Related

[ai-output-auditor](https://github.com/evkoff/ai-output-auditor) checks whether an AI answer stays inside the document you gave it.

## License

MIT
