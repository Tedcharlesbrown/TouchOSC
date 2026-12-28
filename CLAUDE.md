<!-- lunar-worktree-policy:2026-12-28 -->
## Current worktree hygiene and session closeout (Ted, 2026-12-28)

Follow the [Lunar worktree policy](https://github.com/Tedcharlesbrown/Lunar/blob/main/docs/WORKTREE-HYGIENE.md) and
[starting brief](https://github.com/Tedcharlesbrown/Lunar/blob/main/docs/generated/BRIEF.md). These current closeout safeguards supplement
older summaries above; preserve this project's safety rules and required checks.
These canonical links work from any checkout. For local reads, use
`git worktree list` to locate the primary checkout and resolve the host's Lunar
checkout beside the repository group. If Lunar is unavailable, retain the
safeguards below and fail closed for deletion.

- Start project work from the host's Lunar workspace by default. Name the product
  repo, exact base ref and working directory; read its instructions and the brief.
  Check the owning project's current documents and prior revision/results before
  repeating tests. Record what changed and why another run is needed. Preserve
  evidence and surviving reading pointers before retiring branches.
- Use the current checkout for reading or small changes when isolation is not
  needed. When isolation is needed under Paseo, use its managed workspace lifecycle;
  otherwise group manual worktrees in `<Repo>-Worktrees/<task>/` beside the primary
  repo. Preserve existing sessions and their worktrees until their owners finish.
- At task start record branch, HEAD, dirty/staged paths and worktree ownership.
  Preserve others' edits and stage only explicit attributable paths or reviewed
  hunks. Never auto-commit or push unknown work, secrets, captures or unrelated
  parent commits.
- Before closeout run the required checks, inspect the staged diff, commit and push
  your own completed work to the intended non-deploying task branch, and verify the
  remote contains the exact commit. Ordinary task publication does not authorize
  force-push, merge, release or deployment. Report authentication, hook and review
  blockers rather than bypassing them.
- For unfinished work record host, repo, branch, dirty paths, last commit, validation,
  next step and the exact publication blocker. A clearly labeled private WIP commit
  is only for attributable, secret-free work; do not call it tested or merge-ready.
  Record intended merge target, exact tip, whether the owner will resume, and the
  owner/next cleanup check when a merge is pending. Pushed is not the same as merged.
- Remove only a registered secondary worktree after resolving its absolute path and
  Git common directory. Never remove the primary/current checkout, service checkout,
  submodule, another repo or a symlink/junction escape. Establish inactive CLOSED
  ownership with no running or resumable agent, terminal, build, service or registered
  workspace dependency; an idle agent or unknown owner is not abandonment.
- Before deletion enumerate tracked, staged, untracked and ignored content and prove
  it disposable. Retain unknown ignored files, captures, `.env`, test media, exports
  and databases. Freshly fetch the intended remote and prove the exact HEAD is an
  ancestor of the actual intended merged target, which may be `dev`, not `main`.
  Closed PRs, missing branches, age, names and squash/rebase similarity are not proof.
- Immediately recheck HEAD, status and ownership before ordinary `git worktree remove`
  from outside the worktree. Tool-managed workspaces require their owning lifecycle
  after the same checks. Delete only unused merged non-protected local task branches
  with `git branch -d`; retain on refusal. Prune metadata only for confirmed absent
  paths on mounted, reachable storage. Do not delete remote branches in this audit.
- Never use forced removal, `git clean`, `reset --hard`, `branch -D`, recursive folder
  deletion or stash pop/drop for hygiene. The weekly coordinator inventories repos,
  policies, branches, stashes and owners, requests owner closeout, and reports exact
  blockers. Vendor mirrors and deployed service checkouts stay outside automatic
  mutation; do not wake show machines or create duplicate recurring schedules.
- Report your commit, branch, exact push verification and retained worktrees/reasons.
  Closed-ownership and disposable-content gates govern deletion; they do not alone
  block an authorized reversible append-only policy repair. Such a repair must
  preserve existing bytes and staged work, detect concurrent edits, and publish only
  its own additions from an already-published base on a non-deploying task branch.
<!-- /lunar-worktree-policy:2026-12-28 -->
