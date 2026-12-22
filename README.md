# Context watch: a hook that tells Claude how much room it has left

**Version:** v1.0
**Last updated:** 2026-12-22

## What is in this kit

| File | What it is |
|---|---|
| `README.md` | This page |
| `SETUP-PROMPT.md` | One prompt you paste into your Claude Code so it installs the hook |
| `context-watch.mjs` | The hook |
| `test-context-watch.mjs` | Its self-test (keep it in the same folder as the hook) |
| `context-budget.example.json` | A starting budget config |
| `CHANGES-FROM-ORIGINAL.md` | Every change made to the scripts to make them generic |

## What it does

Claude Code runs the script after each tool call. The script:

1. Reads the end (last 4 MiB) of the session's own transcript (`context-watch.mjs:L105-L118`).
2. Takes the last main-thread reply and adds its input, cache read, cache creation and output tokens. That is the "used" figure. Subagent entries are skipped (`context-watch.mjs:L121-L135`).
3. Finds your budget, from `context-budget.json` or a built-in 400,000 (`context-watch.mjs:L228-L244`).
4. Finds where auto-compact will happen, from an environment variable or your settings files (`context-watch.mjs:L189-L225`).
5. Works out the room left and, at set points, tells you and Claude (`context-watch.mjs:L349-L400`).

## What you see

Most of the time, nothing. A message appears only at these points, measured in tokens left in the budget (`context-watch.mjs:L81`, `context-watch.mjs:L271-L277`):

| Room left | What happens |
|---|---|
| 150,000 | One warning: size the next step before starting it, and write decisions to disk (`context-watch.mjs:L82-L86`) |
| 75,000 | One warning: start no step that will not fit, keep the restart prompt current (`context-watch.mjs:L82-L86`) |
| 40,000 or less | The hook raises the budget by 100,000 by itself and says so, as long as it is under the ceiling (`context-watch.mjs:L374-L385`) |
| 40,000 or less, at the ceiling | Claude is told to finish its step, write a restart prompt and hand off (`context-watch.mjs:L298-L300`) |
| Over budget, at the ceiling | The same words again each time usage grows another 10,000 (`context-watch.mjs:L388-L394`) |

A "restart prompt" is a short note that lets a fresh session carry on: what is done, what is next, and which files to read. "Hand off" means you start that fresh session with it.

Each message gives the figure used, the budget and where it came from, the ceiling, the auto-compact point and the session id (`context-watch.mjs:L280-L287`). You and Claude each get a copy (`context-watch.mjs:L396`).

If usage drops by more than 50,000 (usually a compaction), the warnings start again from the top. Raises already made are kept (`context-watch.mjs:L370`).

## What it does not do

- It never changes your settings or your budget file. The only file it writes is a small state file per session in a `claude-context-watch` folder in your temp folder (`context-watch.mjs:L102`, `context-watch.mjs:L327-L339`).
- It never stops, blocks or compacts a session. It only sends messages, and in hook mode every error is swallowed silently (`context-watch.mjs:L77`, `context-watch.mjs:L397-L399`).
- It does not do the hand-off. Claude does that when told.
- It does not guess how big the next step is. Claude has to.

## Checking every session (report mode)

Run this from your project folder:

```
node "<folder>/context-watch.mjs" --report 6
```

It lists each session of that project written in the last 6 hours: title, tokens used, model, compaction count, last turn time and a warning flag (`context-watch.mjs:L403-L440`). It finds the transcripts by the folder you run it from, or `CLAUDE_PROJECT_DIR`; `--transcripts <folder>` points it elsewhere (`context-watch.mjs:L403-L410`). `node context-watch.mjs --figure <transcript.jsonl>` prints the figure for one transcript (`context-watch.mjs:L483-L484`).

## The budget config

The file is `context-budget.json` in the `.claude` folder of your home folder. It stays there even if you set `CLAUDE_CONFIG_DIR` (`context-watch.mjs:L358`). An edit applies from the next tool call. JSON has no comments, so the keys are explained here:

| Key | Meaning |
|---|---|
| `default` | The working budget in tokens for every session. Missing or unusable means 400,000 (`context-watch.mjs:L228-L244`) |
| `sessions` | Per-session overrides, `{ "<session id>": 600000 }`. The id is in every warning (`context-watch.mjs:L234-L240`) |
| `autoRaiseCeiling` | The highest the automatic raises may go. It must be at or above the budget or it is ignored. It can never pass the auto-compact point while auto-compact is on. Without it the ceiling is the auto-compact point, or 1,000,000 with auto-compact off (`context-watch.mjs:L247-L261`) |

## Auto-compact: how the hook reads it

First match wins (`context-watch.mjs:L189-L225`): the `CLAUDE_CODE_AUTO_COMPACT_WINDOW` environment variable, then managed settings, project `.claude/settings.local.json`, project `.claude/settings.json`, and your user `settings.json`. A per-model `modelSettings.<model>.autoCompactWindow` comes before the top-level `autoCompactWindow`. If nothing sets it, or it is `"auto"`, the hook assumes 400,000 and labels that an estimate (`context-watch.mjs:L93-L94`).

A budget above the auto-compact point is cut down to it (`context-watch.mjs:L264-L269`). So **for automatic raises to happen, your auto-compact window must be higher than your budget**. With nothing set, the budget and the assumed window are both 400,000 and no raise happens.

## Limits

- **It is built for large context windows.** It does not read your model's real window size, and the warning points (150,000, 75,000, 40,000 left) are fixed (`context-watch.mjs:L81`). If your model has a 200,000 window, set `default` to about 180,000 and `autoCompactWindow` to match your model. The first warning then comes very early (at about 30,000 used). To change the points, edit that line; the self-test expects the shipped values.
- The 400,000 fallback is a value dated in the code (`context-watch.mjs:L94`). Claude Code's real default may differ on your version or plan.
- The model's own maximum window can be smaller than your setting; Claude Code then compacts earlier than the hook says.
- The figure is as of the last reply. It does not include the tool result that just came back.
- If the last 4 MiB of a transcript hold no main-thread usage entry, that call is silent (`context-watch.mjs:L105-L118`).
- Parallel tool calls run the hook at the same time and may show the same warning or raise twice.
- It does not read `--settings`, `managed-settings.d` or registry policies (`context-watch.mjs:L189-L201`).
- State files are never removed by the hook. If your temp folder is cleared, a session's raised total starts again at zero (`context-watch.mjs:L362`).
- Any process running as you can edit a state file; every warning shows the raised total.
- It relies on the transcript format of Claude Code, which can change with an update. If it goes quiet, run the self-test and `--figure`.
- Needs Node.js (tested with Node 24 on Windows). It is written to run on macOS too, but has **not been run on a Mac**.

## Optional: a line for your CLAUDE.md

The messages work better if Claude knows the habit behind them. You can add something like this to your `~/.claude/CLAUDE.md`:

## Easy Install

It’s pretty simple to use, just open SETUP-PROMPT.md, fill in the folder path, and paste it into Claude Code.

```
Context: decide at the start of each step, never in the middle of one. Before a step that reads a lot, estimate it against
the room the context-watch messages report. If it will not fit, do not start it: write the restart prompt (done, next,
files to read) and tell me to hand off. Write decisions to disk as they are made. Never change my auto-compact setting.
```
