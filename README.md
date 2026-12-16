# Bubble Head

A bouncy cartoon bubble-head landing page, and a playground for learning
Claude Code + Git + GitHub together.

**Live site:** https://volkershmuley.github.io/bubble-head/

## Get started (copy this into Claude Code)

1. Install [Claude Code](https://claude.com/claude-code) and open it.
2. Paste this prompt:

```
Help me set up the project https://github.com/VolkerShmuley/bubble-head on my computer.
I'm new to this, so explain each step in plain language.

1. Check that git and the GitHub CLI (gh) are installed. If not, help me install them.
2. Check I'm logged in to GitHub with `gh auth status`. If not, walk me through `gh auth login`.
3. Clone the repo into a folder called bubble-head in my home directory, then move into it.
4. Read CLAUDE.md and follow its workflow from now on.
5. Open index.html in my browser so I can see the site.
6. Tell me the live GitHub Pages URL, and summarise in a few sentences how we will
   work together: branches, "Should I ship it?", and shipping to main.
```

> To push changes you need to be a collaborator on the repo: accept the
> invite email from GitHub (or github.com/notifications) first.

## How we work

See [CLAUDE.md](CLAUDE.md). Short version:

1. Pull the latest `main`.
2. Make changes on a new branch.
3. Preview locally.
4. Claude asks **"Should I ship it?"**
5. On yes: merge into `main` and push → GitHub Pages updates automatically.
