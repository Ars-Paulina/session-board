# session-board

One calm card above the prompt: what this session is about, whose turn it is, what is pending and the next step.

## Install

```
/plugin install session-board --marketplace Ars-Paulina/claude-mods
```

## Use

The card fills itself after each turn, from Claude's reply:

- **Goal and Now**: a small model call, in the background, writes these two lines. If it fails, the card keeps its last content and says `stale` in its header.
- **Pending**: kept by code, never by the model. A numbered `⏳` list in the reply replaces the card's list. Between full lists, a one-line change is applied exactly: `⏳ +#7 new item · ✓#3 done · ~#2 new wording` opens item 7, closes item 3 and rewords item 2 (it keeps its number). If a change does not fit the card, the card stops counting its list as live until the next full list.
- **Light and Next**: read from the reply's `👉` line. `👉 You:` means blocked.

Claude can also update the card directly with the `set` tool the plugin registers. A short note in the prompt asks Claude to call it only when it is blocked, when the stage changes (nothing else fills the stage), or to pass what the card cannot read from a reply: pending without a `⏳` line, next without a `👉` line, topic without either, the goal when the user changes the purpose, and only when the value changed. Once a reply has carried a `⏳` line, `set` no longer changes the pending list, so it cannot wipe open items.

When a Stop hook makes Claude reply twice in one turn, the `⏳` lines of both replies count.

Prompts and replies are screened for secrets before anything is stored or sent to the small model.

Settings in `/plugin`: "Show the session card" (off switch), "Card model", and "Keep the pending list on the card".

`hooks/detect.ts` is a byte-identical copy of `plugins/prompt-secret-screen/hooks/detect.ts` in [claude-mods](https://github.com/Ars-Paulina/claude-mods); its checks fail if the two differ.

## Release

1. Bump `version` in `.claude-plugin/plugin.json` and merge to main here.
2. In claude-mods, set `sha` (and `version`) of the session-board entry in `.claude-plugin/marketplace.json` to that commit.

## Test

```
claude plugin validate . && claude plugin test .
```

This code lived in claude-mods until 0.3.4; its history came along.
