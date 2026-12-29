@AGENTS.md

## Claude Code

The shared rules for all agents are in `AGENTS.md` (imported above). Put new project rules there, not here, so every tool gets them. This section is only for Claude-specific habits.

- **Always open the PR.** The owner has given standing permission: when a task is done, open the PR against `tomline-firmware` without asking (this overrides Claude Code's "only open a PR when asked" default).
- **Plan first for risky areas.** Use plan mode for anything touching flash layout, calibration, saved settings (`tomline/ui.cc`) or the bootloader, and wait for approval.
- **Keep the context small.** Stay in `tomline/`. Read stock code (`streams/`, `stmlib/`) only for the part Tomline uses.
- **Show proof.** Before saying something is done, run the render test and report its numbers, and say whether the firmware built.
- Personal, uncommitted preferences go in `CLAUDE.local.md` (gitignored).
