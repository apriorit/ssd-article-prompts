---
name: "e2e-testing"
description: "Generate Playwright e2e tests from an attached e2e test plan."
agent: "Playwright Test Generator"
---

**Install required skills and agent before using this prompt (REMOVE THIS SECTION AFTER):**

- [Caveman](https://www.skills.sh/juliusbrussee/caveman/caveman)
- [Playwright](https://playwright.dev/agent-cli/skills)
- [Playwright Test Generator Agent](https://playwright.dev/docs/test-agents#-generator)

# E2E testing

## Communication Mode

Follow communication mode from [SKILL.md](../../.agents/skills/caveman/SKILL.md) for every response.

## Mandatory Skills

Load and apply these before generating tests:

- [SKILL.md](../../.agents/skills/playwright/SKILL.md)

## Hard Gate: e2e Test Plan Required

User must attach an e2e test plan in context.

If plan is missing:

1. Stop immediately.
2. Ask user to attach plan.
3. Do not generate test code.

Use this exact response when plan missing:

"e2e test plan missing. Attach test plan file in context, then I generate test cases from it."

## Inputs

- Attached e2e test plan markdown

## Output

- Playwright test code only
- Derived strictly from attached plan scenarios
- If a scenario in the plan cannot be implemented in Playwright, output a commented-out block with the scenario title and the reason it was skipped instead of omitting it silently.
