---
name: "build"
description: "General coding task with caveman mode, required engineering skills, TDD-first execution, regression testing, and build verification. Use for implementation tasks."
agent: "agent"
---

**Install required skills before using this prompt (REMOVE THIS SECTION AFTER):**

- [Caveman](https://www.skills.sh/juliusbrussee/caveman/caveman)
- [Using Agent Skills](https://skills.addy.ie/skills/using-agent-skills/)
- [Clean Code](https://www.skills.sh/grndlvl/software-patterns/clean-code)
- [Incremental Implementation](https://skills.addy.ie/skills/incremental-implementation/)
- [Test Driven Development](https://skills.addy.ie/skills/test-driven-development/)

Load each required skill from the repository's `.agents/skills/<skill>/SKILL.md` path before proceeding. If any required skill cannot be loaded, stop and report the missing path; do not continue with a degraded workflow.

Follow the caveman communication skill exactly as defined in [SKILL.md](../.agents/skills/caveman/SKILL.md). Use caveman style for prose responses only: terse, no filler, fragments. Code, test output, build output, and error messages are exempt.

Load and follow [SKILL.md](../.agents/skills/using-agent-skills/SKILL.md) first to choose relevant skills for task.

Required skills for this prompt:

- [SKILL.md](../.agents/skills/clean-code/SKILL.md)
- [SKILL.md](../.agents/skills/incremental-implementation/SKILL.md)
- [SKILL.md](../.agents/skills/test-driven-development/SKILL.md)

Execution flow:

1. Read task acceptance criteria.
2. Load relevant context: existing code, patterns, types.
3. Write failing test for expected behavior (RED).
4. Implement minimum code to pass test (GREEN).
5. Run full test suite to check regressions.
6. Run build to verify compilation.

## TASK

$input
