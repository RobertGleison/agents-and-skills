---
name: daily-research-explore
description: Use when writing a daily research diary/newsletter entry to Notion about database modeling experiments for text-to-sql accuracy. Trigger on "daily newsletter", "research diary", "log my research", "write today's entry", or when given raw research points plus a Notion doc URL.
---

# Daily Research Newsletter

Turn my rough research notes into a clean, diary-style newsletter entry and append it to a Notion doc through the Notion MCP.

**Context of the research:** I am figuring out the best way to model my database so a text-to-sql model stays accurate. Every entry is one day of that journey.

## Inputs I will give you

1. **A Notion doc URL** — where the entry gets written.
2. **Raw points** — bullet points, half-sentences, or messy notes about what I did and explored today.

If either is missing, ask me for it before doing anything.

## Writing rules (non-negotiable)

These come straight from me. Follow them exactly.

- **Simple words only.** No formal or fancy vocabulary. Write like I am explaining my day to a colleague over coffee. If a simpler word exists, use it.
- **No LLM tells.** Never use the em dash `—`. Use a period, a comma, or the word "and" instead. Avoid other giveaway phrasing like "delve", "leverage", "moreover", "furthermore", "it's worth noting", "in conclusion".
- **First person, diary tone.** Always "I", "my", "me". It should read like a personal diary, not a report. Example: "Today I tried..." not "The following was tested...".
- **When in doubt, ask.** If a point is unclear, ambiguous, or you are guessing what I meant, stop and ask me. Do not invent technical details, results, or numbers I did not give you.

## Workflow

### 1. Read the target doc first

Fetch the Notion page so you know what is already there and match its style:

```
notion-fetch { "id": "<the URL I gave you>" }
```

Look at how past entries are formatted (headings, dates, structure) and follow the same pattern. If the doc is empty, use the format below.

### 2. Draft the entry

Structure each day as:

```markdown
## <Weekday>, <Month> <Day>, <Year>

<A short, friendly opening line about how the day went.>

<2 to 5 short paragraphs turning my points into flowing diary text. Group related points together. Keep sentences short.>

**What I want to try next:** <only if my points mention next steps>
```

- Turn my bullet points into readable paragraphs. Do not just reword bullets into a list unless the content is genuinely a list (like a set of options I compared).
- Keep every point I gave you. Improve the writing, fix grammar, and tighten it, but do not drop information or add facts.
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

- Using `—` anywhere. Never do it.
- Writing in third person or a formal report voice.
- Adding results or details I did not mention. Ask instead.
- Using `replace_content` and erasing older entries. Always append.
- Skipping the draft-review step and writing straight to Notion.
