# Content Agent Team

A Claude Code subagent pipeline that mirrors the "AI team runs my content" workflow:
**Idea Agent → Hook Agent → Script Agent → Content Agent**.

Each stage is a separate subagent with its own focused system prompt, so it stays good
at one job instead of trying to do everything in one giant prompt.

## How it works

Claude Code subagents are just Markdown files with YAML frontmatter, stored in
`.claude/agents/`:

```
.claude/agents/
  idea-agent.md     # topic -> list of video ideas
  hook-agent.md      # idea -> ranked opening hooks
  script-agent.md    # idea + hook -> full timed script
  content-agent.md   # script -> caption, hashtags, cover text, posting notes
```

The frontmatter on each file sets:

- `name` — how the agent is referenced
- `description` — what triggers it; Claude Code auto-routes to a subagent when a
  request matches its description, or you can invoke one explicitly
- `tools` — which tools that subagent is allowed to use (kept minimal per stage)
- `model` — which model runs it (all set to `sonnet` here; bump to `opus` for a
  stage that needs more creative range)

Each agent only knows about its own stage — the idea agent doesn't write scripts,
the script agent doesn't write hashtags — so outputs stay focused and the context
each one reasons over stays small.

## Using it

**Run the whole pipeline in one shot:**

```
/content-pipeline home cooking on a student budget
```

This runs `.claude/commands/content-pipeline.md`, which calls all four subagents
in sequence, feeding each stage's output into the next, and returns one combined
brief (Idea → Hook → Script → Content Package).

**Or drive it stage by stage**, e.g. after generating ideas, ask specifically for
hooks on the idea you liked, then ask for the script, then the caption/hashtags.
Claude Code will route each request to the matching subagent based on its
`description`.

**List available agents** any time with the `/agents` command.

## Adapting this to your own niche/format

- Edit the system prompt body in each `.claude/agents/*.md` file — that's the
  agent's entire personality/instructions.
- Add a new stage (e.g. a **Thumbnail Agent** or **Repurpose Agent**) by dropping
  in another `.md` file with the same frontmatter shape, then reference it from
  `.claude/commands/content-pipeline.md`.
- Tighten or loosen `tools:` per agent — e.g. give `idea-agent` `WebSearch` to
  pull trending formats, but keep downstream agents tool-free since they only
  need to reason over text you hand them.
