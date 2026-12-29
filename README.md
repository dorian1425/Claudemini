# Claudemini

Two-way collaboration between **Claude Code (Opus)** and local **Antigravity (Gemini 4)**:

- **Claude → Gemini**: Claude delegates read-heavy, short-answer tasks and long-form writing to Gemini 4 Neon to save Opus tokens and produce more readable prose.
- **Gemini → Claude**: When chatting with Gemini in Antigravity (desktop or the `agy` CLI), Gemini can delegate careful code edits and debugging to Claude. Claude points out flaws in Gemini's plan, and Gemini explains the results back to you in its own words.
- **No infinite loops**: Both directions are guarded by environment variables, and the guards have been tested.

> **Measured results**: On papers and long documents, Opus token usage drops by 40–62% with no loss in accuracy. On code reading, it does not save tokens, so the rules keep coding tasks on Opus. See [REPORT.md](REPORT.md).

## How it works

```
You ──► Claude Code (Opus)
          │  decides whether to delegate via ~/.claude/CLAUDE.md
          ▼
        gemini-cli MCP (gemini-mcp-tool + PR#108 patch)
          │  env GEMINI_DELEGATED=1
          ▼
        agy  --model gemini-4-neon-high  -p "..."
          ✗  Gemini here cannot call back to Claude (ask-claude refuses, exit code 3)

You ──► Antigravity / agy (Gemini 4)
          │  via ~/.gemini/GEMINI.md + ask-claude skill
          ▼
        ask-claude  (read-only by default; --write allows edits in the current directory)
          │  env ASK_CLAUDE_ACTIVE=1, --strict-mcp-config (no Gemini tools)
          ▼
        claude -p --model opus  → ends reply with Result / Objections / Unverified
          ✗  Claude here has no Gemini tools; even if it runs agy itself, any call back is refused
```

## Installation

Prerequisites: macOS or Linux, Node.js 18+, git, a signed-in Claude Code installation, poppler (`brew install poppler`; without it, Claude cannot read PDFs), and Antigravity CLI:

```bash
curl -fsSL https://antigravity.google/cli/install.sh | bash
```

```bash
agy            # run once and sign in to your Google account
```

Then:

```bash
git clone https://github.com/dorian1425/Claudemini.git && cd Claudemini
./install.sh --dry-run   # preview what it will do
./install.sh
```

The installer is additive: existing `~/.claude/CLAUDE.md`, `~/.gemini/GEMINI.md`, and agy's `settings.json` are backed up to `*.bak.<timestamp>` before appending, rather than overwritten. To pick a different model: `CLAUDEMINI_MODEL=gemini-4-carbon-high ./install.sh`.

## Usage

**In Claude Code** (start a new session):

- "Use Gemini to read src and summarize what each module does in 10 bullet points or fewer."
- "Have Gemini write a README to docs/README.md based on these points."

**In Antigravity desktop or `agy`**:

- "Have Claude check the average function in stats.py for edge cases."
- "Have Claude refactor this function for me." (Gemini will pass `--write`.)

The first time the desktop app invokes `ask-claude`, it prompts you to approve the command. Choose "Always allow".

## When quota runs out

Claudemini keeps working when one side hits its usage limit:

| Situation | What happens |
|---|---|
| Gemini is out (Claude Code is driving) | The same `ask-gemini` call is repeated with your Google API key, and the reply says so. If that fails too, Claude does the work itself. |
| Claude is out (Gemini is driving) | `ask-claude` exits with code 4; Gemini does the task itself. |
| Both are out | Run the task with `claudemini`. It falls back to the Gemini API with your own key, then to Claude inside Antigravity. |

`claudemini` runs a task on the first AI that still has quota:

1. Claude Code (Opus), on your Claude plan
2. Antigravity Gemini (`gemini-4-neon-high`)
3. Gemini through the Google AI Studio API, on your API key, which may be billed
4. Claude inside Antigravity (newest Opus), on Antigravity's Claude quota

```bash
claudemini "summarize the PDFs in ./papers, 5 bullets each"   # headless, read-only
claudemini --write --dir ~/project "fix the failing test"      # may edit files
claudemini --prefer gemini "..."                               # try Gemini first
claudemini chat                                                # interactive, on the first AI that answers
claudemini status                                              # what is out of quota right now
```

A backend that reports a usage limit is skipped until the reset time in its message, or for 30 minutes (`CLAUDEMINI_COOLDOWN_MIN`) if it gives none; `claudemini reset` clears that.
Other failures, such as a login error, also fall through to the next backend, but without a cooldown.
Workers started by `claudemini` cannot call `ask-claude` or `claudemini` again, so there are no loops.

The API step needs a key from [Google AI Studio](https://aistudio.google.com/api-keys).
Store it in the macOS Keychain; you will be prompted, and nothing is echoed or written to disk in plain text:

```bash
security add-generic-password -a "$USER" -s claudemini-gemini-api-key -w
```

`$GEMINI_API_KEY`, if set, takes precedence. The key is passed only to the API step, never to Claude or to the signed-in Antigravity runs.

The chat apps cannot switch their own model. When Gemini runs out in the Antigravity app, pick Claude in its model menu to use Antigravity's Claude quota.

## Watching a delegation live

While Claude waits on Gemini, the app only shows "waiting for the result".
Run this in a terminal to see what is happening:

```bash
claudemini watch
```

It follows every running Gemini (agy) job, and every Claude job started by `ask-claude` or `claudemini`.
For each step it prints the thinking summary, each tool call (file, command), a short result, the tokens used, and the final answer.
When Antigravity runs out of quota, it also shows the switch to the API key.
The bottom line updates live: the current step, how long it has been running, the tool in use, and the answer as it is being written.
The Claude desktop app itself only shows elapsed time for an MCP tool, so this view is the place to look; the rules tell Claude to open it for you.
It only reads the transcripts that agy and Claude Code already write, so it changes nothing about how they run.

## Turning MCP servers off and on

Every MCP server's tool list is sent with every request, so servers you rarely use cost tokens all the time.

```bash
claudemini mcp-list          # what is on, what is off
claudemini mcp-off rea       # turn off; its settings are kept in ~/.claudemini/mcp-off/
claudemini mcp-on rea        # turn back on, then start a new Claude Code session
```

## Video workflow

A gated workflow for making videos with AI: Gemini writes the Blender, editing and audio scripts; Claude reviews and runs them; you make every judgement of taste and every spending decision.
Ask Claude Code to make a video and it follows the `ai-video` skill.

- **Ten stages, each with a gate**: brief, reference measurement, script, style frames, animatic, assets and scenes, render, edit and sound, full check, delivery. Claude stops at every gate and waits for you.
- **Gemini writes, Claude reviews**: every scene script must pass a ten-item checklist. It must run headless, be reproducible, keep parameters in one place, use no machine-specific paths, stay in bounds, use one scene for both aspect ratios, be timed, match the script, use only licensed assets, and be documented.
- **Nothing is published, uploaded or paid for without your explicit yes.** Paid services are quoted first.

`claudemini-video` automates the parts that can be measured:

```bash
claudemini-video new my-film --title "My film" --lang zh    # project layout and templates
claudemini-video measure reference.mp4 --save-targets my-film  # shots, shot length, fps, colour, loudness
claudemini-video lint my-film/scenes/*.py                  # review checklist, static part
claudemini-video time my-film/scenes/shot01.py --shot-frames 1-120  # headless run, timing, reproducibility
claudemini-video version my-film                           # next renders/vN folder
claudemini-video log my-film "new music" --version v3 --cost 0 --approved-by me
claudemini-video check final.mp4 --aspect 9x16 --project my-film  # delivery spec, targets, licenses
```

`check` fails when the file is not H.264/MP4/yuv420p, not 1920×1080 or 1080×1920, not within 1 LU of −14 LUFS, has no cover image, misses the reference frame rate, or has any empty cell in `LICENSES.md`.
It needs [Blender](https://www.blender.org/) and [ffmpeg](https://ffmpeg.org/) (`brew install blender ffmpeg`).

## Repository layout

| Path | Contents |
|---|---|
| `claude/CLAUDE.md` | Rules for when and how Claude delegates to Gemini |
| `gemini/GEMINI.md` | Global rules for Gemini (working with Claude and writing style) |
| `gemini/skills/ask-claude/` | Skill for Gemini to invoke Claude |
| `gemini/settings.json` | Allowlists only `ask-claude` in agy unattended mode |
| `bin/ask-claude` | Gemini → Claude bridge command (including loop guards) |
| `bin/agy-fallback` | Stand-in for `agy` used by `ask-gemini`: Antigravity first, then your Google API key |
| `bin/claudemini` | Quota fallback: runs a task on the first AI that still has quota |
| `bin/claudemini-video` | Video workflow checks: project layout, script lint, render timing, measurement, delivery check |
| `claude/skills/ai-video/` | Claude skill: the ten-stage video workflow with gates |
| `gemini/skills/video-coder/` | Gemini skill: how to write video scripts from a brief |
| `patches/gemini-mcp-tool-pr108.diff` | Patch so gemini-mcp-tool forwards `--model` to agy |
| `experiment/` | Token-savings A/B experiment: tasks, rubrics, runner script, and raw answers |
| `REPORT.md` | Experiment report |

## Dependencies

- [Antigravity CLI](https://antigravity.google/) (Google): runs Gemini 4 locally; install it yourself.
- [gemini-mcp-tool](https://github.com/jamubc/gemini-mcp-tool) (MIT): MCP server that lets Claude Code call `agy`; fetched by `install.sh` at commit `588e73d` and patched with `patches/gemini-mcp-tool-pr108.diff`.

## Security notes

- In unattended mode, `agy` runs tools **without a sandbox** using your own user permissions. `CLAUDE.md` instructs Claude to tell Gemini not to modify files on read-only tasks, but that is only an instruction, not enforced isolation.
- `ask-claude` disables Claude's file-writing tools by default. With `--write`, it auto-approves edits only within the current directory and rejects any other command that requires approval.
- Anything delegated to Gemini is sent to Google. Do not let Claude send secrets or private data to Gemini (this is stated in the rules).

## Uninstall

```bash
claude mcp remove gemini-cli -s user
rm -rf ~/.claudemini ~/.local/bin/ask-claude ~/.local/bin/claudemini ~/.local/bin/agy-fallback ~/.local/bin/claudemini-video ~/.claude/skills/ai-video ~/.gemini/config/skills/video-coder ~/.gemini/config/skills/ask-claude
```

Then manually remove the "# Delegating to Gemini" section from `~/.claude/CLAUDE.md` and the "## Working with Claude" section from `~/.gemini/GEMINI.md`.
