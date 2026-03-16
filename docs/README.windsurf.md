# Superpowers for Windsurf

Complete guide for using Superpowers with [Windsurf](https://windsurf.com).

## Quick Install

Tell Windsurf Cascade:

```
Fetch and follow instructions from https://raw.githubusercontent.com/obra/superpowers/refs/heads/main/.windsurf/INSTALL.md
```

## Manual Installation

### Prerequisites

- Windsurf Editor installed
- Git installed

### Steps

1. Clone the repo:
   ```bash
   git clone https://github.com/obra/superpowers.git ~/.codeium/windsurf/superpowers
   ```

2. Create the skills symlink:
   ```bash
   mkdir -p ~/.codeium/windsurf/skills
   ln -s ~/.codeium/windsurf/superpowers/skills ~/.codeium/windsurf/skills/superpowers
   ```

3. Set up the global rule (see [.windsurf/INSTALL.md](../.windsurf/INSTALL.md#installation) for detailed steps)

4. Restart Windsurf.

### Windows

For Windows installation steps, see [.windsurf/INSTALL.md](../.windsurf/INSTALL.md).

## How It Works

Windsurf has native skill discovery — it scans `~/.codeium/windsurf/skills/` at startup, parses SKILL.md frontmatter, and loads skills on demand. Superpowers skills are made visible through a single symlink:

```
~/.codeium/windsurf/skills/superpowers/ → ~/.codeium/windsurf/superpowers/skills/
```

The global rule at `~/.codeium/windsurf/memories/global_rules.md` enforces skill usage discipline — ensuring Cascade checks for and uses relevant skills before taking action.

### How the Global Rule Works

The installation adds a small instruction to your `global_rules.md` that points Cascade to the full Superpowers discipline rules. This avoids the 6,000 character limit and keeps rules up-to-date when you `git pull`.

### Cross-Platform Compatibility

Windsurf also discovers skills in `.agents/skills/` and `~/.agents/skills/` for cross-agent compatibility with Codex and OpenCode.

## Usage

Skills are discovered automatically. Cascade activates them when:
- You mention a skill by name (e.g., "use brainstorming")
- The task matches a skill's description
- The superpowers discipline rule directs Cascade to use one

### Manual Invocation

You can explicitly activate a skill by typing `@skill-name` in Cascade (e.g., `@brainstorming`, `@test-driven-development`).

### Available Skills

All skills from the Superpowers library are available:

**Testing**
- `test-driven-development` - RED-GREEN-REFACTOR cycle

**Debugging**
- `systematic-debugging` - 4-phase root cause process
- `verification-before-completion` - Ensure it's actually fixed

**Collaboration** 
- `brainstorming` - Socratic design refinement
- `writing-plans` - Detailed implementation plans
- `executing-plans` - Batch execution with checkpoints
- `requesting-code-review` - Pre-review checklist
- `receiving-code-review` - Responding to feedback
- `using-git-worktrees` - Parallel development branches
- `finishing-a-development-branch` - Merge/PR decision workflow

**Meta**
- `writing-skills` - Create new skills following best practices
- `using-superpowers` - Introduction to the skills system

### Personal Skills

Create your own skills in `~/.codeium/windsurf/skills/`:

```bash
mkdir -p ~/.codeium/windsurf/skills/my-skill
```

Create `~/.codeium/windsurf/skills/my-skill/SKILL.md`:

```markdown
---
name: my-skill
description: Use when [condition] - [what it does]
---

# My Skill

[Your skill content here]
```

The `description` field is how Cascade decides when to activate a skill automatically — write it as a clear trigger condition.

### Project Skills

Create project-specific skills in `.windsurf/skills/` within your project:

```bash
mkdir -p .windsurf/skills/my-project-skill
```

Create `.windsurf/skills/my-project-skill/SKILL.md` following the same format.

## Skill Locations

Windsurf discovers skills from these locations (in priority order):

1. **Project skills** (`.windsurf/skills/`) - Highest priority
2. **Global skills** (`~/.codeium/windsurf/skills/`)
3. **Cross-platform skills** (`~/.agents/skills/`)

## Limitations

### Subagent Skills Not Supported

Windsurf Cascade currently does not support spawning independent parallel subagents like Claude Code does. The following skills are **not compatible** with Windsurf:

- `dispatching-parallel-agents` - Requires parallel subagent execution
- `subagent-driven-development` - Requires subagent dispatch and review

**Recommended Alternative:** Use `executing-plans` instead, which provides sequential task execution with human checkpoints.


## Updating

```bash
cd ~/.codeium/windsurf/superpowers && git pull
```

Skills update instantly through the symlink.

## Uninstalling

```bash
rm ~/.codeium/windsurf/skills/superpowers
```

Optionally delete the clone: `rm -rf ~/.codeium/windsurf/superpowers`.

**Note:** To fully remove Superpowers, also delete the global rule reference. See [.windsurf/INSTALL.md](../.windsurf/INSTALL.md#uninstalling) for details.

## Troubleshooting

### Skills not showing up

1. Verify the symlink: `ls -la ~/.codeium/windsurf/skills/superpowers`
2. Check skills exist: `ls ~/.codeium/windsurf/superpowers/skills`
3. Restart Windsurf — skills are discovered at startup

### Windows junction issues

Junctions normally work without special permissions. If creation fails, try running PowerShell as administrator.

### Rule not being applied

1. Check rule file exists: `ls ~/.codeium/windsurf/memories/global_rules.md`
2. Verify the global rule file is properly formatted
3. Restart Windsurf to reload rules

## Getting Help

- Report issues: https://github.com/obra/superpowers/issues
- Main documentation: https://github.com/obra/superpowers
- Windsurf documentation: https://docs.windsurf.com
