---
name: daily-research-explore
description: Use when writing a daily research diary/newsletter entry to Notion about database modeling experiments for text-to-sql accuracy. Trigger on "daily newsletter", "research diary", "log my research", "write today's entry", or when given raw research points plus a Notion doc URL.
---

# Daily Research Explore

Turn my rough research notes into a well-structured, diary-style research log and append it to a Notion doc through the Notion MCP. Plain-spoken voice, but real engineering depth with sections, trade-offs, and pros/cons.

**Context of the research:** I am figuring out the best way to model my database so a text-to-sql model stays accurate. Every entry is one day of that journey.

## Inputs I will give you

1. **A Notion doc URL** — where the entry gets written.
2. **Raw points** — bullet points, half-sentences, or messy notes about what I did and explored today.

If either is missing, ask me for it before doing anything.

## Writing rules (non-negotiable)

These come straight from me. Follow them exactly.

**Voice rules (how it sounds):**

- **Plain words, deep thinking.** Simple language does NOT mean shallow content. Use everyday words to explain hard ideas. The vocabulary is simple, the ideas are not. Think Feynman explaining physics, not a beginner blog post. Never dumb down the actual engineering.
- **No LLM tells.** Never use the em dash `—`. Use a period, a comma, or the word "and" instead. Avoid giveaway phrasing like "delve", "leverage", "moreover", "furthermore", "it's worth noting", "in conclusion", "in summary", "a testament to".
- **First person, diary tone.** Always "I", "my", "me". It reads like a smart engineer's personal journal, not a corporate report. Example: "Today I tried a star schema and it bit me later because..." not "A star schema was evaluated.".
- **When in doubt, ask.** If a point is unclear, ambiguous, or you are guessing what I meant, stop and ask me. Do not invent technical details, results, or numbers I did not give you.

**Depth rules (what it must contain):**

The old version was too thin. Every entry must now have real substance. For each thing I explored:

- **Explain the "why", not just the "what".** Do not just say I tried X. Say why I tried it, what problem it was meant to solve, and what I expected to happen.
- **Discuss trade-offs.** For each approach or technology I touched, weigh it. What does it cost, what does it buy me, what breaks. Do not present a choice as free.
- **Give pros and cons.** When I compared options (schema designs, normalization levels, naming strategies, view layers, and so on), lay out the pros and cons clearly, usually as a small list or table.
- **Tie everything back to text-to-sql accuracy.** That is the whole point of this research. For every idea, say how it helps or hurts the model's ability to write correct SQL. If I did not give you that link, reason about it, and if you are unsure, ask me.
- **Show the thinking, including dead ends.** If something did not work or I am still torn, say so and explain the tension. A good diary captures doubt, not just wins.
- **Do not pad.** Depth means real engineering discussion, not more words. Cut filler.

## Workflow

### 1. Read the target doc first

Fetch the Notion page so you know what is already there and match its style:

```
notion-fetch { "id": "<the URL I gave you>" }
```

Look at how past entries are formatted (headings, dates, structure) and follow the same pattern. If the doc is empty, use the format below.

### 2. Draft the entry

Every entry is a properly structured document with real headings and sections. Use this skeleton. Skip a section only if I gave you nothing for it, and never collapse the whole thing into a couple of flat paragraphs.

```markdown
## <Weekday>, <Month> <Day>, <Year>

### TL;DR
<2 or 3 sentences. What I looked at today and the one thing I walked away believing.>

### What I set out to do
<The question or problem driving today. Why it matters for keeping text-to-sql accurate.>

### What I explored
<One "####" subsection per idea/approach/technology I touched. For each one:
- what it is, in plain words
- why I tried it and what I expected
- what actually happened>

#### <Approach or technology name>
<The plain-words explanation and the story of trying it.>

**Trade-offs and pros / cons**

| Pros | Cons |
|------|------|
| <what it buys me> | <what it costs me> |

<Then a sentence or two on the deeper tension, and how it moves text-to-sql accuracy up or down.>

### Where I landed
<My current thinking. What I now believe is the better way to model the DB, and why. Include the parts I am still unsure about. It is fine to say I am torn.>

### What I want to try next
<Concrete next steps, only if my points point to them.>
```

Rules for filling it in:

- **Turn bullets into real discussion.** Do not just reformat my points into a list. Expand each into the "why", the trade-off, and the link to accuracy. Use tables/lists for actual comparisons, prose for the reasoning.
- **Keep every point I gave you.** Improve the writing, fix grammar, tighten it, add the analysis, but do not drop information or invent facts. If depth needs a fact I did not give, ask me.
- **One "####" block per thing explored.** If I explored three schema ideas, that is three blocks, each with its own pros/cons.
- Get today's date from context (the environment date) unless I tell you otherwise.

### 3. Show me the draft before writing

Paste the draft in the chat. Wait for my "go ahead" (or my edits). Do not write to Notion until I approve.

### 4. Append to Notion

Add the approved entry to the end of the doc so older entries stay on top:

```
notion-update-page {
  "page_id": "<page id from the fetched doc>",
  "command": "insert_content",
  "content": "<the approved markdown entry>",
  "position": { "type": "end" }
}
```

Use `insert_content` with `position: end` to append. Do not use `replace_content` — that would wipe the existing diary.

### 5. Confirm

Tell me it is done and share the doc link.

## Quick reference

| Step | Tool | Key args |
|------|------|----------|
| Read doc | `notion-fetch` | `id` = my URL |
| Append entry | `notion-update-page` | `command: insert_content`, `position: end` |

## Common mistakes

- **Too thin.** A couple of flat paragraphs with no headings, no trade-offs, no pros/cons. This is the main failure. Always use the section skeleton and discuss the engineering.
- **Confusing "simple words" with "simple ideas".** Plain language, deep content. Never dumb down the actual database or text-to-sql reasoning.
- Using `—` anywhere. Never do it.
- Writing in third person or a formal report voice.
- Not tying each idea back to text-to-sql accuracy.
- Adding results or details I did not mention. Ask instead.
- Using `replace_content` and erasing older entries. Always append.
- Skipping the draft-review step and writing straight to Notion.
