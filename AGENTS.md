## Worktree hygiene and push closeout (Ted, 2026-12-20)

Follow [Lunar worktree policy](../Lunar/docs/WORKTREE-HYGIENE.md). Keep manual worktrees in
`<Repo>-Worktrees/<task>/` beside the primary repo; use isolation only when needed.
Before finishing, validate, commit and push your own completed work to the intended
non-deploying task branch; preserve others' edits and report exact blockers. Never
push secrets or unrelated commits, force-push, merge, release or deploy under this rule.
Remove a worktree only after its exact tip is merged, it has no active/resumable owner,
and tracked, untracked and ignored content is safe to remove. Use ordinary Git/tool
lifecycle commands, never force deletion. Delete only merged unused local task branches.
Unknown ownership, squash-merge ambiguity or unique ignored data means retain/report.
The weekly audit flags dirty/unpushed work; it never auto-commits someone else's work.
If the linked Lunar checkout is unavailable, these safeguards still apply.

Canonical reference: [Lunar policy at 22b2d94](https://github.com/Tedcharlesbrown/Lunar/blob/22b2d94b285dd6f9d9468ec3ab7c4e78669bb989/docs/WORKTREE-HYGIENE.md).
