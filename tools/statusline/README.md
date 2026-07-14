# Cache-aware status line

A Claude Code `statusLine` script that adds prompt-cache telemetry on top of
the usual model / version / context / branch / cwd segments:

- `⚡NN%` — cache hit rate on the last request (`cache_read / total input`).
  High is cheap, low means most of the prompt was freshly processed.
- `↻N.N×` — cumulative cache-rewrite ratio: total tokens ever spent writing
  new cache entries this session, divided by current context size. Below 1
  is healthy.
- `⚠BURST+Nk` — appears only when an established cache (previous request's
  `cache_read > 20k`) collapses (`< 60%` of that) while a large rewrite
  happens (`cache_creation > 15k`). Flags the exact moment a warm cache got
  invalidated and rebuilt at full price — usually from an idle session past
  the ~1hr cache TTL, an edit to an early message, or a context compaction.
- `$N.NN` — total session cost so far.

This is a plain settings-level asset, not a plugin component — Claude Code's
`statusLine` setting is per-machine/user config in `settings.json`, so
installing it isn't wired through `/plugin install`. This repo just keeps the
script version-controlled so it survives machine resets and can be reused
elsewhere.

## Install

```bash
cp tools/statusline/statusline.sh ~/.claude/statusline.sh
chmod +x ~/.claude/statusline.sh
```

Then merge this into `~/.claude/settings.json` (don't overwrite other keys):

```json
{
  "statusLine": {
    "type": "command",
    "command": "~/.claude/statusline.sh"
  }
}
```

Restart Claude Code (or start a new session) to see it take effect.

## Requirements

`jq` and `python3` must be on `PATH`. The cache/cost segment fails silently
(prints nothing) if either is missing or the transcript path isn't available
yet — everything else in the line still renders.
