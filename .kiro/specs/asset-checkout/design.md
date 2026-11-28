# Design Document
## Overview
Asset Checkout is built on the ODC tenant (Personal Edition, Development stage only) as a new Reactive Web app, using the Power's outsystems-spec-driven-build skill and Mentor. The build runs in one Mentor session and has three publishes: the untouched template first (AC-17), then the data model (AC-14), then the screens (AC-15). Kiro does not write code. All logic is built by Mentor. Nothing is promoted beyond Development (AC-16).
This design follows `requirements.md` (AC-01 to AC-17). It adds no requirements.
## Data model
One entity, no relationships, no static entities.
| Entity | Attribute | Type | Length | Mandatory |
|---|---|---|---|---|
| Checkout | Id | Long Integer (automatic) | | yes |
| Checkout | AssetName | Text | 100 | yes |
| Checkout | DueDate | Date | | yes |
| Checkout | CreatedOn | Date Time | | no |
- CreatedOn is set by the Save logic on Checkout_Create to the current date and time (AC-02). It is not mandatory in the entity, as in the requirements.
- No bootstrap or seed data. The spec file for the skill says to skip sample data, so Mentor adds no Bootstrap actions and no timer.
## Roles and access
- One role, Staff (AC-03). The template already has one role, AssetCheckout (key `<OBJECT_KEY_1>`, read from the template publish). The data publish renames it to Staff and adds no second role. The request is in `spec.md` Section 10: "The template's role AssetCheckout is renamed to Staff. Do not add a second role."
- Checkout_List and Checkout_Create are both accessible by Staff only. Neither is Anonymous and neither is "All authenticated" (AC-04, AC-05).
- This spec makes no claim about the template's own screens, such as Login.
- Test accounts: one with Staff, one without. The user creates them and assigns Staff in ODC Portal, and signs in with each one. Kiro does not handle passwords. No emails or other personal details go in reports or screenshots.
## Screens
Built in the screens publish. Mentor chooses the implementation. Required behavior:
- **Checkout_List**
  - Table of Checkout with AssetName, DueDate and CreatedOn (AC-07).
  - Sorted by CreatedOn, newest first (AC-06).
  - A search box and a search action. With text, it shows records whose AssetName contains the text, ignoring case, still newest first. With the box empty, it shows all records (AC-08, AC-09).
  - A create action that opens Checkout_Create (AC-10).
- **Checkout_Create**
  - Inputs for AssetName (maximum 100 characters) and DueDate, and a Save button.
  - AssetName and DueDate are set mandatory on the input widgets, with bare labels. The platform draws the asterisk (AC-12).
  - Save validates the form first. If a field is empty it stores nothing and shows a message next to that field (AC-12).
  - On a valid Save it stores AssetName, DueDate and CreatedOn, then opens Checkout_List (AC-11, AC-02).
  - An AssetName over 100 characters is never stored (AC-13).
## Build approach
Follows the outsystems-spec-driven-build skill and the main outsystems skill. All Python runs with `/opt/homebrew/bin/python3.12`.
- **Working folder:** `Reports/build/`, which holds the skill's files: `spec.md`, `result-data.json`, `result-screens.json` and `build-report.md`. The folder does not exist yet. It is created when `spec.md` is written.
- **spec.md:** written in the skill's format from this design and `requirements.md`. Section 2 lists Staff only. Section 4 lists the two screens with Staff. Section 6 says "None". Section 8 lists the requirements' out-of-scope items and says to skip sample data. The skill's `validate-spec` runs before anything is sent.
- **Prompts:** every prompt sent to Mentor is saved in `Prompts/` with the exact text, in the order sent: 001 create the app, 002 publish the template, 003 data model, 004 publish the data model, 005 screens, 006 publish the screens. A fix turn takes the next number.
- **One Mentor session** for the whole build, one turn at a time. Each turn is polled to terminal, and the completion signals for the app are read before anything is reported as done.
- **Fix turns:** one per part, as the skill allows. Every fix after the first build, and any manual work in ODC Studio, is logged in `Reports/interventions.md`.
- **Model tier:** Sonnet for the whole build, as decided. The skill calls a Sonnet-class model marginal for multi-screen turns. If a turn does not converge, Kiro reports it and does not change tier on its own.
## Tenant writes and confirmations
Kiro asks the user before each of these and waits for an explicit yes:
1. Creating the app (Mentor turn 001), in the portfolio named below.
2. Each Mentor editing turn (003 data, 005 screens). This is stricter than the skill, which does not treat editing as a tenant write.
3. Each publish (002 template, 004 data, 006 screens).
Only Asset Checkout is touched.
Portfolio: key `<PORTFOLIO_KEY>`. Source: the outsystems MCP `app_list` with `detailed: true`, read-only, run on 2026-11-28 against `your-tenant.outsystems.dev`. It returned this `portfolioKey` for FeedbackNotes (app key `<OTHER_APP_KEY_1>`) and for EmployeeCatalogMCP (app key `<OTHER_APP_KEY_2>`). It also returned it for EmployeeCatalogMW and Employee Catalog. The same key is in FeedbackNotes' `Prompts/001-create-app.md`. In ODC, an asset stays in the portfolio it is created in, so prompt 001 names this key. The listing gives the key and no portfolio name.
No app named Asset Checkout exists on the tenant (`app_list` search "Asset" returned 0 rows on 2026-11-28). The search is run again before turn 001.
## Publishes and scope
| Publish | Contains | Scope for the graph diff |
|---|---|---|
| Template | The app as created from the standard Web application template, untouched | None. There is no earlier revision to compare with. Its saved graph is the baseline for the data publish. |
| Data | Checkout entity, and the template role AssetCheckout renamed to Staff | IEntity:Checkout, IRole:Staff (the renamed role, named by its name after the publish) |
| Screens | Checkout_List, Checkout_Create | IMobileScreen:Checkout_List, IMobileScreen:Checkout_Create |
- **Expected in the data publish because of the rename:** the role references that the rename changes on the template's screens, and on the app element (`IESpace:AssetCheckout`). The skill says a rename reaches every element that refers to the renamed one, for example the permission names on every screen that uses a role. These changes are expected, and the notes check each one. They are left out of the script's `--scope` on purpose, as the skill says, so the script lists them and none is hidden. The script then exits with code 2. The notes list every element the rename touched, say whether Mentor's summary mentioned each one, and say whether its change is only the role name or reference. A change on one of these elements that is more than that is out of scope.
- The data publish and the screens publish may also need other supporting elements, such as menu entries, Save and search logic, and possibly a UI flow. Their names are not known before the build. The scope is taken from this design, not from Mentor's summary, so the script lists them as outside the scope. They are not fixed or hidden. The notes file says for each whether the spec needs it, and Kiro stops for the user before the next step.
## Graph diff and log check
Follows the odc-graph-diff skill and `Graph diff: yes`, `Log check: yes` in `requirements.md`. The graph is never read into the chat. It is saved to files in `Reports/graphdiff/` and compared by `graphdiff.py`.
Each publish runs in this order:
1. **Summary check against the prompt and spec.** Before asking the user to confirm the publish, compare Mentor's summary and pending changes with the prompt sent and with this design's scope for that publish. Record "Matches", or each difference, in the notes under "Summary check (before publish)". If something is clearly wrong or missing, report it and ask before sending a correction to Mentor.
2. **Baseline graph.** Call `app_revisions` and note the latest revision N. Call `context_graph` for the whole app, no root, check `has_more` is false, and save it to `Reports/graphdiff/N.xre`. If that file exists and its header says N, reuse it.
3. **Publish**, after the user confirms.
4. **Graph diff against the previous revision.** Call `app_revisions` again and note M. If M is more than N + 1, say someone else published in between. Save `context_graph` to `Reports/graphdiff/M.xre`. Run `graphdiff.py N.xre M.xre --scope "<scope above>" --out N-to-M.diff`. Write `N-to-M-notes.md` from the skill's template, including "Summary vs graph diff": what the diff shows that Mentor's summary did not mention, and what the summary claimed that the diff does not show. Every statement comes from the diff or the saved files. Anything else is marked as an inference, and Mentor's claims are attributed to Mentor. If anything is out of scope or unexplained, stop for the user and fix nothing.
5. **Log check, before use.** Right after the publish and before the next publish or the browser checks, read the app's logs for Development from the publish time, aiming at about 30 minutes. Say how long the window was, and whether anyone had used the changed elements. Count entries by the element that wrote them and list every error and warning in full. Say which entries come from elements this publish changed and which do not.
6. **Log check, after use.** After the first real use of the changed screens, read the logs again from the publish time. Say how long the window was and what use it covers, for example the number of searches and saves. Report the same way. Both reads go side by side in the notes under "Log check". Any error in either read stops the build for the user. No entries is not proof the app works, and the browser checks still apply.
How this applies to the three publishes:
- **Template publish.** The app is created in the Mentor session and has no published revision, so there is no revision N and no before-graph. Order: the summary check (against the creation prompt: a new Web app from the standard template, nothing else), then the publish, then save the graph as `M.xre`. That `M.xre` is the baseline for the data publish, so the data publish reuses it. There is no graph diff. The notes file says so, and "Summary vs graph diff" says nothing could be compared. The log check before use runs as normal.
- **Data publish.** Normal order, with N being the template's M. The scope is IEntity:Checkout and IRole:Staff.
- **Screens publish.** Normal order, with N being the data publish's M. The scope is the two screens.
- **Log check, after use, for the template and data publishes.** Neither publish changes a screen, so nothing can use what they changed. For each, the "after use" read is taken just before the baseline step of the next publish, from the publish time, and the notes say that no screen existed to use. The data publish's read is as decided. The template publish gets the same treatment, which is an extension of that decision.
## Browser checks
- Kiro writes step-by-step instructions to `Reports/browser-checks.md`, one section per check, with the made-up sample data and the expected values from `requirements.md` (AC-02, AC-04 to AC-13).
- Claude in Chrome runs them when the user tells it to. The user signs in with each test account personally. Kiro does not handle passwords.
- Screenshots go in `Reports/screenshots/<date>-<check>/`, numbered in the order taken. Emails and other personal details must not appear in any screenshot or report, so shots show the app content only. A shot that shows the signed-in user's details is not saved.
- Results go in `Reports/`, one line per AC, with the screenshot numbers.
## Acceptance criteria coverage
| AC | How it is checked | When |
|---|---|---|
| AC-17 | Context lookups and the saved graph | After the template publish |
| AC-14 | Context lookups | After the data publish |
| AC-01 | Entity read through the MCP context lookups and the saved graph | After the data publish, again after the screens publish |
| AC-02 | Save a record, read CreatedOn in the list | Browser checks |
| AC-03 | Roles read through the MCP lookups | After the screens publish |
| AC-04, AC-05 | Browser checks with an account with Staff, an account without, and a private window | After the screens publish |
| AC-06 to AC-13 | Browser checks with made-up records (Projector P-100, Laptop Demo-A, Camera Kit-7) entered through Checkout_Create | After the screens publish |
| AC-15 | Context lookups and graph diff, then AC-04 to AC-13 | After the screens publish |
| AC-16 | App deployments read in ODC Portal or through the MCP | After the screens publish |
Check results go in `Reports/`.
## Decisions and open points
Decided by the user:
1. First publish: the untouched template is published first. Three publishes: template, data, screens.
2. The after-use log read for the data publish is taken just before the screens baseline, and the notes say so.
3. Browser checks: instructions in `Reports/`, run by Claude in Chrome, user signs in.
4. Model tier: Sonnet for the whole build.
   Template role: the template's role AssetCheckout is renamed to Staff, so Staff is the only role.
5. Portfolio: key `<PORTFOLIO_KEY>`, confirmed by the `app_list` check above.
Open:
1. Whether Claude in Chrome can save screenshots into `Reports/screenshots/`. If it cannot, the user drops them there and Kiro numbers them.
2. The template publish's after-use log read follows the data publish's treatment. This is Kiro's extension, for the user to confirm.
