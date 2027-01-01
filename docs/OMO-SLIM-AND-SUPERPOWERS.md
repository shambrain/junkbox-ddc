# Agent workflow: OMO Slim and Superpowers

This repository provides project-local OpenCode guidance under `.opencode/agents/` and `.opencode/skills/`. Keep these files aligned with `AGENTS.md`.

## OMO Slim
Use the hardware-researcher agent for protocol, chipset, firmware and repair-forum investigations. Use the winui-engineer agent for the Windows application and interop implementation. The primary agent owns integration, safety review, tests and Git operations.

## Superpowers
When the Superpowers plugin/skills are available in the active OpenCode environment, follow their installed instructions for:
- brainstorming and requirements clarification before architecture changes;
- writing and reviewing an implementation plan;
- test-driven development for each vertical slice;
- systematic debugging when tests or hardware probes fail;
- verification before claiming completion;
- requesting code review and addressing findings.

Do not copy or impersonate Superpowers skill implementations. Invoke the installed skills through the user's actual OpenCode/Superpowers installation. If a skill is unavailable, state that limitation and follow the equivalent disciplined workflow manually.

## Required task sequence
1. Research and source ledger.
2. Architecture and safety threat review.
3. Tests first for passive transport behaviour.
4. Implement the smallest working vertical slice.
5. Build, test, inspect diff and run static analysis.
6. Review safety invariants and confirm no hardware writes exist.
7. Commit to the feature branch and open a PR; do not merge without approval.
