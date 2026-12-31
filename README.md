# Tekk: the AI software factory for small teams

Run your AI software factory from your coding agent: specs, loop findings, board triage and night builds. [Tekk](https://tekk.coach) is the planning and control layer: plug in your repository, Tekk's loops find the work overnight, it becomes specs on your board, and your own coding agents build it. This repository holds 14 [Agent Skills](https://agentskills.io) and the Tekk MCP server.

> **Generated — do not edit here.** Every file is built from the Tekk repo and pushed on each release. A fix belongs upstream; an edit made here is overwritten by the next push. Issues and discussion are welcome.

## Install

The quickest way, from inside your repository — signs you in, connects the repository, and wires Claude Code, Codex and Cursor:

```bash
npx @tekk_coach/cli@latest init
```

Or by hand, one line per agent:

| Agent | Install |
| --- | --- |
| Claude Code | `/plugin marketplace add guccikudo92615/tekk-skills`, then `/plugin install tekk@tekk` (connects the MCP server too) |
| Codex | `npx skills add guccikudo92615/tekk-skills -a codex`, then add the MCP server below |
| Cursor | `npx skills add guccikudo92615/tekk-skills -a cursor`, then add the MCP server below |
| Gemini CLI | `gemini extensions install https://github.com/guccikudo92615/tekk-skills` (connects the MCP server too) |
| Any other agent | `npx skills add guccikudo92615/tekk-skills`, pick your agent, then add the MCP server |

The MCP server is `https://app.tekk.coach/api/mcp` (streamable HTTP). For Codex, in `~/.codex/config.toml`:

```toml
[mcp_servers.tekk]
url = "https://app.tekk.coach/api/mcp"
bearer_token_env_var = "TEKK_API_KEY"
```

For Cursor, in `~/.cursor/mcp.json`:

```json
{ "mcpServers": { "tekk": { "url": "https://app.tekk.coach/api/mcp" } } }
```

You need a Tekk account: these skills act on your board.

## What you get

| Skill | What it does |
| --- | --- |
| [`sweep`](skills/sweep/SKILL.md) | Work the whole inbox of loop findings in one pass: recheck each against today's code, judge it, decide the batch. |
| [`blitz`](skills/blitz/SKILL.md) | Turn the board into parallel coding sessions: the biggest batch that won't collide, one session per spec. |
| [`triage`](skills/triage/SKILL.md) | Reconcile your spec board with git: find work that shipped but stayed open, never started, or duplicates another. |
| [`grill-to-spec`](skills/grill-to-spec/SKILL.md) | Get grilled on an idea until no decision is left open, then get a spec your coding agent can actually finish. |
| [`write-spec`](skills/write-spec/SKILL.md) | Write a spec the board accepts: researched claims, checkboxes an agent can tick, acceptance as prose. |
| [`grill-to-steer`](skills/grill-to-steer/SKILL.md) | Get interviewed about your product, then hand your loops assignments for their next runs. |
| [`steer-loops`](skills/steer-loops/SKILL.md) | Run the factory floor: see what each loop costs, run one now, schedule a group, set cadence and autonomy. |
| [`grill-to-loop`](skills/grill-to-loop/SKILL.md) | Describe a problem that keeps happening and get a custom loop that watches for it. |
| [`ideate-loops`](skills/ideate-loops/SKILL.md) | Get a short, ranked list of loops worth building from the tools you have connected. |
| [`retro`](skills/retro/SKILL.md) | After a round lands, see what it found, built, merged and cost, then re-aim the loops from your answers. |
| [`night-shift`](skills/night-shift/SKILL.md) | Build your board while you sleep: triage, launch coding sessions that open PRs, get a morning report. Never merges. |
| [`set-up-tekk`](skills/set-up-tekk/SKILL.md) | Tell your agent about your product once and get to a goal agents build. Say it again to go on where things stand. |
| [`set-goal`](skills/set-goal/SKILL.md) | Say what you want to reach, get grilled until nothing is open, and store one goal an agent can prove. |
| [`change-goal`](skills/change-goal/SKILL.md) | Change, reorder or drop a goal. You see the change first, and an agreed goal changes only by your word. |

The board is what these act on: Tekk runs review loops over a connected repository and raises what it finds as proposals. `sweep` works that inbox, `blitz` turns the result into parallel coding sessions, `triage` keeps the board honest against git, `grill-to-spec` grills you about an idea until no decision is left open, then writes it as a spec ready to build, `write-spec` writes work that can actually be finished, `grill-to-steer` interviews you about your product and aims the loops at what you answer, `steer-loops` runs the loops — what is on, what it costs, the pitch queue, cadence and autonomy, `grill-to-loop` interviews you about a problem that keeps happening and writes the loop that watches for it, `ideate-loops` turns what you have connected into a shortlist of loops worth building, `retro` asks what the last round was worth once it lands and re-aims the loops from your answers, `night-shift` runs triage, build and watch every night with nobody watching and leaves a morning report of PRs ready to merge, `set-up-tekk` takes in what is known about your product, leads you to a goal and to the agent that builds it, and later goes on from where it stands, `set-goal` grills you on what your product should reach next and stores it once it is clear, and `change-goal` changes, reorders or drops a goal and shows you the change first.

## Grill me

`grill-to-spec` is a grill-me skill for specs: tell your agent "grill me" about something you want built, and it reads your board and your code, questions you in rounds until no decision is left open, and writes a spec your coding agent can build. Its round format is adapted, with credit, from the grilling skill in Matt Pocock's [`mattpocock/skills`](https://github.com/mattpocock/skills) (MIT). `grill-to-steer` grills you about your product and aims the loops at your answers; `grill-to-loop` grills you about a problem that keeps coming back and writes a loop that watches for it.

## Licence

MIT.
