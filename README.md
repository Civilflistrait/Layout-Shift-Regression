# Layout Shift Regression

Find the source of a jumping interface and compare the same route and interaction before and after the fix. The capture command runs a JSON scenario in Chromium. The reporter measures layout shifts during load and during the interaction.

> “The Apply filters button moves when the results arrive on mobile. Show me where the movement starts, fix it, and compare the same run.”

Give your coding agent the [skill](SKILL.md) and a route to reproduce. Copy [the sample scenario](assets/scenario.json) into a project with Playwright, then set the URL and selectors. Run these commands from the skill folder. Capture the second trace after the fix is running at the same URL.

```sh
node scripts/capture.mjs path/to/project/cls-scenario.json before.json
node scripts/capture.mjs path/to/project/cls-scenario.json after.json
node scripts/cls-report.mjs before.json after.json
```

Both commands require Node.js 20 or newer. The capture command uses the target project's Playwright. For an existing Chromium harness, inject the bundled observer and pass the resulting traces directly to the reporter. [Capture guide](references/capture.md)

## Origin and license

This independent MIT-licensed adaptation of Emil Kowalski's `fix-layout-shift` adds reproducible capture from a JSON scenario, a reusable observer, and a session-window reporter. [Original skill](https://github.com/emilkowalski/skills/tree/2f93ed7588b98677c9c7906ff60f9691dc4dd50a/skills/fix-layout-shift) · [MIT license](LICENSE)
