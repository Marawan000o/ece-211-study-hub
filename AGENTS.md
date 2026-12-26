# ECE211 Study Hub · Codex and Antigravity

Read [HANDOFF.md](HANDOFF.md) before changing this project. Both editors use that one log. Keep it useful to the next person, even if they have no chat history.

## Before editing

1. Check `git status -sb`, `git branch -avv` and the latest commits. Fetch `origin` if available. Compare the working branch with `origin/main` and read any newer handoff entries. A clean, up-to-date checkout of the main branch is the starting point for new work.
2. Check the active work and local drafts listed in the log. For overlapping edits, inspect the actual diff by function and question ID. Keep unrelated edits intact. Never replace a newer `index.html` with an older export.
3. For a multi-step change, record a brief claim in the active work section with editor, branch, base commit, files and functions. Use a separate local branch or worktree if work overlaps. Local notes are visible only to editors sharing that checkout until synced.

## Before finishing each change

- Update the active work section and add a dated entry to `HANDOFF.md` in the same change. Write in clear Arabic, retain English code names and identify the actual editor. Record intent, UI and code changes, affected data or state, verification, limits and next action. Use the template. Preserve prior entries. If editing an exported copy, update the project checkout's log too.
- Distinguish local, pushed and live. Check the diff and fetch again before integrating. Reconcile concurrent entries and code together. Do not force-push or discard another editor's work. A local draft may be absent from GitHub. Treat an absent draft as unresolved, never as deployed.
- The repository is public. Keep credentials, private links, local machine paths, student data and raw counter values out of the log. Only publish the work authorized by the owner. GitHub Pages serves the root of `main`. Verify deployment before recording a release as live.

## Protect existing behavior

- Keep stable `q.id` values, saved progress, notes, drawings, flags, history, filters and both quiz modes. Handle old saved data when extending its shape. Preserve the formula guide, Salawat gate and the three counters unless the task changes them.
- Test the relevant flows in a fresh profile with external requests blocked so practice runs do not affect live counts. Check light and dark themes, desktop and mobile, and any changed print behavior. Verify links and image paths. Record what actually ran.
- For course content, keep English terms with Arabic reasoning. Use original source diagrams, check units and signs, and record assumptions and accepted source rounding.
