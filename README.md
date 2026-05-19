# Claude Code Skills

A collection of custom skills for Claude Code to enhance workflows and productivity.

## Available Skills

### `opencode-compact`
Formats context compaction and handoffs using a highly structured template (inspired by the OpenCode dev stack). Prevents context loss by summarizing completed work, pending tasks, constraints, and goal alignment in a strict format.

**Usage:**
When context gets full, trigger it via:
```text
/compact Please summarize using the opencode-compact skill template
```

## How to Install

You can copy these skills into your local `~/.claude/skills/` directory.

```bash
cp -r opencode-compact ~/.claude/skills/
```
