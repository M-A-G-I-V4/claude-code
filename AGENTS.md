# Claude Code · Fork workflow v1

This section governs work on this fork. Existing project constraints still apply. Inherited examples, schedules and role descriptions do not authorize any action.

Keep the existing workflow hardening intact. Verify documentation separately from any installation or workflow run.

1. Read README.md, STATUS.md and applicable project instructions. Verify the current branch, base commit, existing changes and open work. Coordinate overlaps before editing. Keep the upstream project separate.
2. Turn the request into one usable outcome with acceptance criteria, environment, limits, one implementer, one review owner and one task branch. For precise tasks follow the specification. For creative tasks compare two options and build one. For review tasks deliver findings with evidence and make no edits.
3. Within approved scope make reversible choices, test, correct and demonstrate. Preserve existing work. Stop at a permission boundary or blocking dependency. No secrets, private data, spending, force pushes, default branch changes, publication, upstream PRs, merges, deletions or permission changes without separate approval.
4. Lead with the result and how to try it. Link the exact change, purpose, evidence, missing checks, local versus remote state and next decision in the task or STATUS.md. One writer updates the handoff at a milestone. The independent reviewer checks that revision without editing.
5. On a model change repeat three fixed tasks against the same baseline. Vary one instruction, record quality, intervention and measured usage. Require clear benefit and owner approval before changing shared rules.

Optional Claude Code check in a supported session:

```text
/goal Report the branch, verified baseline and one acceptance check using only public project documentation and git metadata. If unavailable, identify the gap and stop. No edits or external actions.
```

---

# CLAUDE.md

Guidance for Claude Code and other coding agents working in this repository.

## Security hardening for GitHub Actions

Workflow jobs in this repository that call Claude run with three protections.
Keep them when you add or edit a workflow.

1. **Egress-firewall runner.** The job has `runs-on: ubuntu-24.04-firewall`,
   a GitHub-hosted runner that filters the job's outbound network traffic. Do
   not move a job that calls Claude to another runner.
2. **Network allow list.** `.github/egress-firewall.yaml` lists the hosts
   those jobs may reach, besides any that GitHub's firewall allows by default.
   Keep `mode: enforce`, which is what makes the firewall block the rest. Follow
   that file's header when you add a host.
3. **Auto permission mode.** Every step that runs the Claude Code action
   (`uses: anthropics/claude-code-action`, or a local action with a
   `claude_args` input) passes `--permission-mode auto` in `claude_args`. A tool
   call that needs permission and that the allowed tools do not cover then runs
   only if Claude Code's safety review passes it. Allow only the tools the job
   needs, and keep any `--disallowedTools` list a step has. Use `claude-opus-4-6`
   or a newer model: on an older one Claude Code falls back to its default
   permission mode.

`claude.yml` answers `@claude` mentions. The Claude Code action sets
`--permission-mode acceptEdits` for those, and the `--permission-mode auto` in
the workflow's `claude_args`, which comes after it, replaces it.

`.github/workflows/workflow-hardening.yml` fails when a job that runs the Claude
Code action or mentions `ANTHROPIC_FEDERATION_RULE_ID` breaks protection 1 or 3,
or when the allow list is missing, empty, not `mode: enforce`, or names a host
with `*`. It cannot see a job that calls Claude another way, so check new
workflows by hand too. If a job cannot meet protection 1 or 3, add it with the
reason to the matching exemption table in
`.github/scripts/check_workflow_hardening.py`. A job in `EXEMPT_FROM_AUTO_MODE`
must set no permission mode at all. Do not skip or weaken the check.

Keep each workflow's `permissions:` block minimal, and never print tokens or
environment variables in workflow logs.
