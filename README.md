# Asset Checkout build

A small app built on OutSystems Developer Cloud (ODC). Kiro drove ODC Mentor through the OutSystems MCP, using SDD Base. The repo holds the specs, prompts, verification reports and the final model export, so you can follow how the build went.

## The app

Asset Checkout is a Reactive Web app where staff record which item they borrowed and when it is due back.

- One entity, `Checkout`: `AssetName` (Text, 100, mandatory), `DueDate` (Date, mandatory) and `CreatedOn` (Date Time, set when the record is saved).
- Two screens: `Checkout_List` (newest first, with a search on asset name) and `Checkout_Create` (a form with a Save button).
- One role, `Staff`. Users without it, and users who are not signed in, cannot open either screen.
- Development stage only. All data is made up.

## How it was built

Kiro wrote the requirements, design and tasks first, then built the app through Mentor with the spec-driven-build skill. SDD Base is the shared rule set and tooling: [github.com/michaeldeguzman/odc-mcp-base](https://github.com/michaeldeguzman/odc-mcp-base).

There were four publishes: the untouched template, the data model, the screens, and one fix. Every publish ran in the same order, and three checks were added around it:

- **Summary check.** Before each publish, Mentor's summary and pending changes are compared with the task prompt and the spec.
- **Graph diff.** The app's model graph is saved before each publish and compared with the new revision afterwards. It reports anything outside the spec's scope. This repo has three diffs, each with notes.
- **Log check.** The app's logs are read twice per publish: straight after it ("before use") and after the first real use of the changed screens ("after use"). It reports errors and which elements wrote entries.

Browser checks against the acceptance criteria were run by Claude in Chrome, with the author signing in with test accounts.

This build tested the summary check, the two log checks and the project scaffold's "Change it" path. Its lessons went into SDD Base commit 2c7c82b.

Other builds: [feedbacknotes-build](https://github.com/michaeldeguzman/feedbacknotes-build) and [employee-catalog-builds](https://github.com/michaeldeguzman/employee-catalog-builds).

## Correction (2026-11-29)

The notes and the build report in this repo say that the graph does not show Mandatory on the two inputs of `Checkout_Create`. That is wrong. In revisions 3 and 4, each input has an edge of type Mandatory to an expression node whose Boolean child has the value True. The value is on an edge, not in a field of the input node, and Kiro read only the fields. The default screen was also on an edge, so both misses had the same cause. Mentor was right that both inputs were already mandatory.

The build records are kept exactly as exported, so `Reports/graphdiff/2-to-3-notes.md`, `Reports/graphdiff/3-to-4-notes.md`, `Reports/interventions.md`, `Reports/build/build-report.md` and `.kiro/specs/asset-checkout/tasks.md` still contain the wrong statement, and so does `Prompts/007-fix-mandatory-inputs.md`, which is kept as it was sent. Each correction is listed in [corrections/CORRECTIONS.md](corrections/CORRECTIONS.md), with the line it refers to, and the evidence is in `corrections/mandatory-edges-rev3-rev4.txt`. The SDD Base graph diff skill now says to read an element's edges before writing that something is missing.

## Repository layout

```
.kiro/steering/             project rules for the Kiro agent
.kiro/specs/asset-checkout/ requirements, design and tasks
OML/                        model export of the final app
Prompts/                    the eight numbered prompts sent to Mentor
Reports/                    browser checks and results, interventions log
Reports/build/              working files of the spec-driven-build skill (spec.md, results, build report)
Reports/graphdiff/          graph diff comparisons between revisions, with notes
corrections/                corrections found after publishing, with a graph extract as evidence
```

Good places to start:

- Requirements: `.kiro/specs/asset-checkout/requirements.md`
- Rules the agent worked under: `.kiro/steering/project-assetcheckout.md`
- Fixes made after the first build, and how each was found: `Reports/interventions.md`
- Build outcome: `Reports/build/build-report.md`
- Browser check results: `Reports/browser-check-results.md`
- Graph diff of the template baseline: `Reports/graphdiff/1-template-notes.md`

## Notes on this copy

- This is a sanitized export. Tenant names and identifiers, local paths, and OutSystems keys (app, portfolio, environment, publication, run, Mentor session and revision keys) were replaced with placeholders such as `<APP_KEY>` and `<RUN_KEY_1>`. A URL such as `your-tenant-dev.outsystems.app` does not resolve to a real tenant. The same value has the same placeholder throughout this repo.
- The .oml file's author stamps contain the author's work email. Test account details and tenant identifiers were removed.
- The `.oml` file is included as exported and has not been edited.
- Corrections found after publishing are listed in [corrections/CORRECTIONS.md](corrections/CORRECTIONS.md). The build records in this repo are kept exactly as exported.
- Raw agent session logs and the saved model graphs (`.xre`) are not included.
- The files refer to SDD Base, which holds the generic steering and guides. It is not part of this repo.
- The build was done with the tools and skills available in November 2026. Treat the reports as a record of that run and not as a guaranteed recipe.

## Reproducing

This repo is documentation and not a runnable project. To redo a build you need an ODC tenant, the OutSystems MCP server and Kiro or a similar agent. Start from the requirements template in SDD Base (`templates/requirements.md`) and follow the flow in the steering files.
