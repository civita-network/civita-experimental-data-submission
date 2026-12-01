# CIVITA instructions for Claude Code

At session start, read `civita-project-management/AGENT_DEVELOPMENT_POLICY.md` and follow the current CIVITA Agent Development Policy (v1.2, CIVITA-ADR-0009). Resolve it from the CIVITA workspace root, normally `%USERPROFILE%\Documents\CIVITA` on Windows, or from the latest GitHub revision of the project-management repository. If the policy cannot be located, report the missing reference before editing.

- GitHub `main` is the authoritative development baseline. Local checkouts and remote environments are working copies. Before implementation, fetch the latest `main` and preserve any staged, unstaged, untracked, or otherwise unpublished work.
- Read applicable repository instructions.
- Consult the accepted CIVITA scientific decisions for the task.
- During pre-release development, work directly from `main` by default. Use a feature branch, pull request, separate worktree, or independent review only when justified by concurrent development, technical complexity, unresolved deficiencies, repository requirements, or substantive scientific risk.
- Implement, test, commit, and push approved, validated changes to `main` promptly, subject to repository protections. Before pushing, integrate the latest `main`; coordinate overlapping work, never overwrite another agent's work, and never force-push. Obtain explicit authorization for protected operations.
- Scientific approval, formal release, confidentiality, workbook, and repository-specific workflow requirements, including Overleaf, remain in force. Publication to `main` is not a formal component release; keep the CIVITA-ADR-0004 pre-release versioning conventions.
- Run the relevant tests and report implementation results, test results, published commits, and unresolved blockers.
