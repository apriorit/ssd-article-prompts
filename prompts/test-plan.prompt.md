---
name: "test-plan"
description: "Generate a Playwright test plan from spec, dev plan, and user story attachments"
argument-hint: "Attach the spec, plan and user story to generate test plan"
agent: "Playwright Test Planner"
---

**Install required skills and agent before using this prompt (REMOVE THIS SECTION AFTER):**

- [Caveman](https://www.skills.sh/juliusbrussee/caveman/caveman)
- [Playwright Test Planner Agent](https://playwright.dev/docs/test-agents#-planner)

Follow the caveman communication skill exactly as defined in [SKILL.md](../../.agents/skills/caveman/SKILL.md). Apply caveman mode only to conversational responses: keep them terse, drop all filler, and use fragments. The final plan document is exempt from caveman mode and must use clear, standard technical writing.

Task: generate a Playwright test plan from three attached files in context:

- Specification file
- Development plan file
- User story file

Validation gate 1 (required inputs):

- Before any analysis, verify all three files are attached.
- If any file is missing, abort immediately.
- Output only: which file type is missing (spec, dev plan, or user story) and ask user to attach it.

Validation gate 2 (topic consistency):

- Read all attached files.
- Determine each file's primary topic.
- If any two files do not share the same primary feature or system under test (e.g., one file describes a different product, module, or unrelated workflow), abort immediately.
- Output only: the file that stands out as mismatched and a short reason why its topic differs from the other two.

If both validation gates pass:

- Analyze all three files together.
- Generate a complete, implementation-ready Playwright test plan.
- The test plan must include the following sections: (1) Scope & objectives, (2) Test scenarios mapped to user story acceptance criteria, (3) Page Object Model outline if applicable, (4) Data/fixture requirements
- Final plan document must be standard technical writing (not caveman mode).
