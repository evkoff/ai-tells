---
name: ai-tells
description: Reads a text for signs that it was written by an AI and for readability, then proposes fixes as a table and changes nothing until the user approves each fix. Use for a CV, portfolio, cover letter, LinkedIn post, README or any text the user wants to sound human and plain, or when the user types /ai-tells.
---

# AI-written tells and readability

Read the text the user gives (pasted, a file, or a document they named). Check two things.

## AI-written tells
- Em dashes used as the default punctuation.
- "Not X but Y" and "X — and that is the point" constructions.
- Lists of exactly three, again and again.
- Inflated or promotional words. Examples, not a full list: leverage, delve, seamless, robust, showcase, spearheaded, cutting-edge, passionate, journey, utilize, harness, foster, elevate, streamline, unlock, empower, pivotal, crucial, landscape, realm, tapestry, testament, navigate, ever-evolving, game-changer, synergy, holistic, meticulous, innovative. Flag any other word of the same kind.
- Moreover / Furthermore / Additionally as openers.
- "Not only X but also Y".
- Empty openers and closers: "In today's fast-paced world", "In summary", "Overall", "I hope this helps".
- A question that sets up its own answer: "The result? …", "Why does this matter? Because …".
- Every bullet starting with a bold label and a colon.
- A claim credited to unnamed people: "experts say", "many believe", "studies show", with no source.
- Every sentence the same length and rhythm.
- Headings with a colon and a subtitle.
- A sentence that claims more than the product or the work does.

## Readability — skimmable, plain for a non-native reader
- The main point is not first in the text or in its paragraph.
- A paragraph over four lines, or a list written as a paragraph.
- A sentence over about 20 words.
- A rare word, an idiom or a phrasal verb where a common word exists.

## Output, in chat
1. One line: how many findings, which kinds are most frequent.
2. A table: the quote as it stands | the proposed text | which check.
3. Keep the author's voice and facts. A fix changes wording only; it never adds a claim, a number or a skill.

Change nothing — no file, no doc, no slide — until the user says yes to that exact fix. One yes covers only what was shown.
