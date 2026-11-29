# CIVITA instructions for Claude Code

The common workspace is the primary local CIVITA workspace, normally `%USERPROFILE%\Documents\CIVITA` on Windows. At session start, explicitly read `civita-project-management/AGENT_DEVELOPMENT_POLICY.md` from that workspace root. It is mandatory. Use the primary workspace path when working from a separate Git worktree. If the workspace has moved, identify the verified CIVITA workspace root from the current project or task and resolve the same relative path there. If the policy cannot be located, report the missing reference before editing.

- Read the workspace root `AGENTS.md` and applicable repository instructions. Verify the checkout, branch, remote, and Git status before modifying files.
- Consult the accepted CIVITA scientific decisions for the task. Preserve staged, unstaged, and untracked work.
- Use separate branches and worktrees for concurrent development in this repository.
- Obtain authorization before pushing, merging, or performing destructive Git operations.
- Run the relevant tests and provide the development report required by the shared policy.
