# Codex Auto Route

Auto Route is a Codex skill that decides whether coding work should stay in the current task or be delegated to a lower-cost model and reasoning level.

The current task remains in charge. Auto Route only selects models for delegated agents, and the primary task verifies their work before reporting completion.

![Auto Route routing guide](media/codex-auto-route-social.png)

## Install

Ask Codex:

```text
Install the auto-route skill from:
https://github.com/garrettsiegel/codex-auto-route/tree/main/skills/auto-route
```

Or copy `skills/auto-route` into `~/.codex/skills/auto-route` and begin a new Codex task.

## Use

Start a coding request with `$auto-route`:

```text
$auto-route Fix the mobile navigation bug and verify it in the browser.
```

Auto Route will print the selected route before starting:

```text
Route: delegated / Terra / medium — bounded implementation with browser verification.
```

## How it routes work

| Work | Route |
| --- | --- |
| Tiny or tightly coupled | Keep it in the current task |
| Mechanical, repetitive, or fully specified | Luna with low effort |
| Normal implementation or debugging | Terra with medium effort |
| Cross-file or regression-prone work | Terra with high effort |
| Architecture, security, or repeated capability failure | Sol with high effort |

Auto Route raises capability only after verification exposes a real miss, the task expands, or important ambiguity remains. It never selects `xhigh`, `max`, or `ultra` automatically.

## License

MIT

Skill by [Garrett Siegel](https://garrettsiegel.com/).
