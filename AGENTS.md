# Agent instructions

## Worktree cleanup

- Work in the current checkout by default. Create a worktree only when several agents will edit this repo at the same time.
- After a change is finished, remove every worktree you or your subagents created for it. The agent that started the work does this once its subagents are done; never remove the worktree you are running in.
- Before removing one, confirm that no process or agent is using it, `git status --porcelain` is empty, and its commits are pushed (or merged into the main branch if the repo has no remote). Check ignored files for anything worth keeping, such as `.env` files or local data.
- Remove it with `git worktree remove <path>`, then run `git worktree prune`. Never use `--force` or `rm -rf`, and keep the branch.
- Leave worktrees you did not create alone. In your final message, list any worktree you kept and why.
