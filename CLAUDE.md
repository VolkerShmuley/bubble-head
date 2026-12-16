# CLAUDE.md

Guidance for Claude (and any AI agent) working in this repository.

## What this project is

A tiny static website: a bouncy cartoon "bubble head" landing page.
It is also a **learning project**: two people use it to practise Claude Code,
Git, GitHub and working together with a proper development workflow.

- `index.html` is the whole site (HTML + CSS + JS in one file, no build step).
- The site is hosted on **GitHub Pages** from the `main` branch.
  Whatever is on `main` is live at the URL in the README, usually within a minute.

## Who you are working with

The person you are talking to may be new to coding, Git and the terminal.
- Explain what you are doing in plain language, briefly, as you go.
- When you run a Git command, say in one line what it does and why.
- Never assume they know jargon (branch, commit, push, merge): explain it the first time.

## The workflow (always follow this)

1. **Start fresh.** Before any change:
   ```bash
   git checkout main
   git pull
   ```
   This makes sure you have your teammate's latest work.

2. **Always work on a branch. Never commit directly to `main`.**
   Create a branch with a short, descriptive name:
   ```bash
   git checkout -b feature/short-description
   ```

3. **Make the change.** Keep it small and focused on what was asked.
   Commit with a clear message describing *what* changed and *why*.

4. **Let them see it.** Open `index.html` in the browser (e.g. `open index.html`)
   so the person can look at the result before anything goes live.

5. **Ask before shipping.** When the work is done, always ask exactly:
   > **"Should I ship it?"**

   Do not merge or push to `main` until the person clearly says yes.

6. **Ship it** (only after a yes):
   ```bash
   git checkout main
   git pull
   git merge --no-ff feature/short-description
   git push origin main
   git branch -d feature/short-description
   ```
   Pushing to `main` automatically deploys to GitHub Pages.
   Tell them the live URL and that it may take ~1 minute to update.

7. **If `git pull` or `git merge` reports a conflict:** stop, explain in plain
   words that both people changed the same lines, show both versions, and ask
   which to keep. Never resolve a conflict silently.

## Rules

- Never force-push (`git push --force`) and never rewrite history on `main`.
- Never delete files you did not create without asking.
- Don't add build tools, frameworks or dependencies unless asked: keep it one simple HTML file.
- Keep the site working: after any change, check `index.html` still opens without errors.
