# Spec-driven build report

- **App:** `<APP_KEY>`
- **Generated:** 2026-11-28T05:19:30Z
- **Spec file:** `spec.md`

## Mentor turn: data

- **Run ID:** `<RUN_KEY_3>`
- **Status:** `succeeded`
- **Landed:** yes (succeeded, no validation errors)
- **Result file:** `result-data.json`

The data part of `Asset Checkout` is built. I didn't publish it.

### Created
- **Roles:** 1. I renamed the template's `AssetCheckout` role to `Staff`, so there is no second role.
- **Entities:** 1. `Checkout` has these attributes:
  - `Id` is a Long Integer, auto-numbered, and is the identifier.
  - `AssetName` is Text, max 100, mandatory.
  - `DueDate` is a Date, mandatory.
  - `CreatedOn` is a Date Time, not mandatory.
- **Static entities:** 0. The spec has none.
- **Bootstrap actions:** 0.

### Skipped
- **Sample data:** The spec says to skip it (Sections 8 and 10). I created no bootstrap actions, no `BootstrapData` action, no `BootstrapTimer` and no seed rows.
- **Screens, logic and navigation:** These come in the next turn.

### Manual steps
None. The only validation messages are offline-cache warnings about the template's font files, which I left alone.

## Mentor turn: screens

- **Run ID:** `<RUN_KEY_5>`
- **Status:** `succeeded`
- **Landed:** yes (succeeded, no validation errors)
- **Result file:** `result-screens.json`

I built both screens and the Save logic. I haven't published, as you asked. There are no errors, only the template's offline-cache font warnings. I haven't run the app, so none of this has been tested at runtime.

### Created
- **Screens (2):**
  - `Checkout_List` shows `AssetName`, `DueDate` and `CreatedOn`, newest first. Its search box matches part of the asset name in any letter case, and an empty box lists every record. A New checkout button opens `Checkout_Create`.
  - `Checkout_Create` has `AssetName` and `DueDate` inputs, both mandatory, with `AssetName` limited to 100 characters. Save validates the form, stores the record and returns to `Checkout_List`. Cancel goes back to the list.
- **Actions (3):** the `Refresh` action on the list, the `Save` action on the create screen, and the server action `CreateCheckoutRecord`. Save calls `CreateCheckoutRecord`, which sets `CreatedOn` to the current date and time. It stores nothing if `AssetName` is empty or longer than 100 characters, or if `DueDate` is empty.
- **Access:** both screens require the `Staff` role and none is anonymous. A user who isn't signed in or lacks `Staff` can't load either screen.
- **Navigation:** I added a Checkouts link to the template menu so the list is reachable.
- **Not added:** I added nothing to the data part, and no bootstrap action, timer or seed rows, since the spec says to skip sample data. I used the default OutSystems UI styling with no custom theme.

### Things to check
- The search box refreshes the list on change, not through a Search button, so the list updates as you type.
- If a server-side check rejects a save, the user returns to the list without a message. The form's own mandatory checks and the 100-character limit on the input run first and show messages next to the fields.
- The list has no record limit. I set the maximum to 100000 because the aggregate requires a value, so it behaves as unlimited. I made no paging, as the spec says.
- I haven't checked the layout in a browser, so please look at both screens in the preview.

### Manual steps
- Assign the `Staff` role to your users in the ODC Portal.

## Mentor turn: fix-mandatory

- **Run ID:** `<RUN_KEY_7>`
- **Status:** `succeeded`
- **Landed:** yes (succeeded, no validation errors)
- **Result file:** `result-fix-mandatory.json`

I added the validity check to the Save action. The Mandatory and label changes weren't needed because the screen already had them. I didn't publish.

### Changes on `Checkout_Create`
- **Save action:** I added a decision right after Start, with the condition `CheckoutForm.Valid`.
  - When the form is not valid, the action ends. `CreateCheckoutRecord` is not called, and there is no navigation to `Checkout_List`.
  - When the form is valid, the action calls `CreateCheckoutRecord` with the same arguments as before and then goes to `Checkout_List`.

### Points that needed no change
- **Mandatory (point 1):** `Input_AssetName` and `Input_DueDate` already had Mandatory set to True when I read the screen. Neither label contains a `*` (`Asset name`, `Due date`), so I left both alone.
- **Save button validation (point 3):** The only options for its built-in validation are `None` and `ValidateAndContinue`. Neither can stop the action, so I left it as it was and added the check inside the action instead.
- **Max length (point 5):** `Input_AssetName` still has a maximum length of 100.

I didn't touch anything else. I couldn't run the screen, so I haven't confirmed that the field messages appear and that the user stays on `Checkout_Create`.

## Finding for SDD Base (to act on after the build)
- **Raw graph files carry the signed-in user's email.** The saved graph files (`Reports/graphdiff/*.xre`) hold the user stamp, which includes the signed-in user's email, in their stamp fields.
- **Proposed change:** SDD Base should ignore these files by default, for example with `Reports/graphdiff/*.xre` in the project template's `.gitignore`.
- **Done in this project:** `.gitignore` now lists `Reports/graphdiff/*.xre`. SDD Base has not been edited.
- **Checked 2026-11-28:** a pattern search for email addresses found matches in `1.xre` and `2.xre` only. The `.diff`, `.json` and notes files in `Reports/graphdiff/` had none.

- **Second finding, 2026-11-28: "Absence of a property in the graph is not evidence it is unset. Some widget properties, such as Mandatory on inputs, are not in the graph."** In this build, the revision 3 graph showed no mandatory property on the two inputs of Checkout_Create, and prompt 007 was written on that basis. Mentor then said both inputs already had Mandatory set to True. The graph is still blind to the property in revision 4. The odc-graph-diff skill should say so, and should tell the reader to mark such a property "not shown by the graph" and leave it to the browser checks, not to write "not set". SDD Base has not been edited.
  - Correction, 2026-11-29: this finding is wrong. The graph does show Mandatory on both inputs, in revisions 3 and 4. Each input has an edge of type Mandatory (relationType Parent) to an ExpressionAST node, and that node has a Boolean child with the value True. The value is on an edge, not in a field of the input node, and Kiro read only the fields. The default screen (lesson 5) was also on an edge, so both misses had the same cause. The corrected rule is in lesson 2. The original text is kept above.

## Close-out (2026-11-28)
- **App:** Asset Checkout, key `<APP_KEY>`, Development only. Runtime URL https://your-tenant-dev.outsystems.app/AssetCheckout. The tenant has one environment, Development.
- **Publishes:** revision 1 (untouched template, 2026-11-27T20:52Z), revision 2 (data model, 21:05Z), revision 3 (screens, 2026-11-28T00:34Z), revision 4 (fix I-1, 05:23Z). Mentor turns: 001 create, 003 data, 005 screens, 007 fix. Prompts 002, 004, 006 and 008 were the publish turns. Every publish was confirmed by the user first. No unplanned publish.
- **Acceptance criteria:**
  - AC-01, AC-03, AC-14 and AC-17 passed on the model lookups (tasks 2.6, 3.7 and 5.7).
  - AC-02 and AC-04 to AC-13 passed in the browser. AC-12 failed on revision 3, Case A, and passed on revision 4 after intervention I-1. AC-04 and AC-10 were run on revision 3 only, because revision 4 changed only the Save action of Checkout_Create.
  - AC-05 passed with a deviation: the account without Staff was the user's own account, signed in through "Continue with OutSystems Community", because no separate No-Staff account with a local password was available. The account has no Staff role, so it tests the block. The two "Staff role required" log entries at 05:47Z and 05:48Z fit it. Not signed in was tested in the same tab after sign-out, not in a private window.
  - AC-15 passed: both screens exist and the Checkout entity is unchanged (graph diffs and `context_entities`), and AC-04 to AC-13 passed.
  - AC-16 passed: `env_list` returns one environment, Development. `env_app` shows revision 4 deployed there. `deploy_list` for the app returns no deployment operation, and no promotion was started. `env_deploy_history` for Development holds 73 ApplyConfigs rows, the newest from 2026-11-21, none for this app, so it does not show these publishes and was not used as evidence. The ODC Portal view was not opened.
- **Log checks:** before use, 0 entries on all four publishes (windows 2 min 54 s, 2 min 30 s, 3 h 15 min because of the sign-in lapse, and 1 min 40 s). After use: 0 entries for the template and the data publish. For revision 3, 1 Information and 7 Error entries "Staff role required", explained by the user as the account without Staff and a sign-in before Staff was assigned, so expected. For revision 4, 1 Information and 2 Error entries "Staff role required" from the AC-05 checks, expected. No warnings, and no entry from any element of ours.
- **Screenshots:** none are on disk. Claude in Chrome could not save files and `Reports/screenshots/` is empty. The screenshot log is in `Reports/browser-check-results.md`. The text results stand on their own.
- **Scaffold wording ambiguity (not an intervention):** the scaffold proposal described `Reports/` as holding `build/`, but its tree did not list `build/` as a folder, and the tree created after the user's "Change it" answer omitted it. The folder was created later by the spec-driven-build skill. The user's "Change it" answer added `Reports/screenshots/`.
- **Interventions:** I-1 (see `Reports/interventions.md`), one platform incident P-1 (sign-in lapse), one manual step M-1 (Staff role assigned in the ODC Portal by the user).

## Lessons for SDD Base (not applied; SDD Base has not been edited)
1. **Raw graph files carry the user stamp.** Ignore `Reports/graphdiff/*.xre` by default. The harness also keeps a copy of each large tool result under `~/.kiro/sessions/<id>/.../tool-outputs/`, outside the project, so a `.gitignore` does not cover it. The skill should say to copy the graph from that file and never paste it, and the user may want to delete those copies.
2. **Check edges before calling something missing.** A widget property can be stored on an edge, as an expression child of the element (for example Mandatory and Enabled on an input, or Visible on a container, link, icon or button). Read the element's edges before writing that something is missing or not set, and write "not found" only after checking both fields and edges, saying which you checked. Text values (labels, titles) are stored by hash, so they cannot be read from the graph. The notes template should have a "Not shown by the graph" list per publish, and each item on it should get a named browser check.
   Correction, 2026-11-29: this lesson replaces the original, which was titled "Absence from the graph is not evidence" and said "Mandatory on inputs is not in the graph". That sentence was wrong: Mandatory is in the graph, on an edge, and Kiro had read only the input's fields. The inputs were already mandatory in revision 3.
3. **A setting is not a behaviour.** The revision 3 Save button had `ValidateAndContinue` and Mentor said "Save validates the form". The browser showed it did not stop the action, which is the example already in the skill. It happened again. The summary check should treat a Mentor claim about runtime behaviour as unverified until the browser check passes.
4. **Write fix prompts from what the browser showed, not from what the graph lacks.** Prompt 007 said the inputs had no Mandatory property, taken from the graph, and Mentor said they did. Mentor fixed the real fault, the Save action, because points 2 and 3 of the prompt described the behaviour wanted.
   Correction, 2026-11-29: the graph did show Mandatory on the inputs, on an edge, so the prompt's statement came from a misread, not from a gap in the graph. The lesson stands: write the prompt from what the browser showed and the behaviour wanted. The original text is kept above.
5. **The script misses edge-only changes on an element.** The app element gained a DefaultScreen edge to Checkout_List in revision 3. The element's fields and stamps did not change, so `graphdiff.py` did not list it. It was found by hand. The script should report added or removed edges of an element that has no node change, and the skill should say that Mentor may set the default screen.
6. **Log check windows.** The skill says to aim at about 30 minutes and also to read straight after the publish. These conflict: three of the four before-use reads were 1 to 3 minutes, and the fourth was 3 h 15 min only because of the sign-in lapse. The 30 minutes never happened by design. State the real window, and say that the after-use read carries the weight. Log entries carry `assetVersion`, so the after-use read can be split by revision. The window of one revision ends at the next publish.
7. **Expected errors from access checks.** A negative access check (AC-05) writes Error entries with the message "Staff role required" (OS-CLRT-00000) by design. The entries carry no user and no screen. The skill says "stop on any error", so it should say to ask the user to declare the expected errors and times before the read.
8. **Sign-in lapse after a publish.** The OutSystems sign-in lapsed right after the revision 3 publish, and the graph save waited about 3 hours. `context_graph` serves only the latest revision, so this is safe only while nobody publishes again. The skill should say to save M.xre straight after the publish, and never to publish again while the new graph is not saved.
9. **AC-16 on a one-environment tenant.** On a Personal Edition tenant, "Development only" is true because no other environment exists. `env_deploy_history` did not show these publishes. The requirements template could say how to check it, and that a lookup of the environment list is enough on such a tenant.
10. **Browser checks on a personal tenant.** The rule asks for a test account that signs in with its own login. This build had no separate No-Staff account with a local password, so the user's own account was used through "Continue with OutSystems Community", and the deviation was recorded. The project steering could name this case. Claude in Chrome could not save screenshots, so the text results are the record, and the browser-checks template should say what to do then.
11. **Scaffold wording.** The project-scaffold rule's tree lists `Reports/` without `build/` and without `screenshots/`, while its text mentions `build/`, and the steering rules for browser checks need `Reports/screenshots/`. Put both folders in the tree.
12. **Two lists of ACs for the browser checks.** Task 4.2 named AC-02, AC-04 and AC-05, and AC-06 to AC-13, while the user's request said AC-04 to AC-13. The first browser-checks file followed the request and left out AC-02 until the user added it. The requirements template could mark which ACs need a browser check, so there is one list.

## GRAPH-DIFF.md, "Not yet run on a build", tested in this build
- **The summary check and the "Summary vs graph diff" section:** run on four publishes. It worked, and it found things Mentor's text did not mention (a default screen, the flow change, 14 library entries, the app element listed in the pending changes only) and claims the graph cannot show (Mandatory, label text, runtime behaviour). It did not catch the Save fault, which only the browser showed.
  - Correction, 2026-11-29: Mandatory does not belong in that list. The graph shows it, on an edge from each input. Label text (stored by hash) and runtime behaviour are still not shown. The original text is kept above.
- **The two log steps generated by the steering:** run on four publishes. Before-use reads found 0 entries each time. The after-use reads found only the expected role-check errors. See lessons 6 and 7.
- **The "No" answer:** tested, in the dry run at the start of this build (per the user). It passed and produced the conditional `Log check:` line in `templates/requirements.md`. At the start of this build the line was read again (SDD Base `192c832`, lines 15 to 17) and is conditional on the graph diff answer. This build itself answered yes, so the "No" path was not run on the Asset Checkout build.
- **The scaffold's "Change it" path:** tested. The user answered "Change it" with one addition (`Reports/screenshots/`), and the tree was created as changed. It exposed the wording ambiguity in lesson 11.
- **Also not tested:** the cumulative graph diff before promoting to another stage, because the tenant has only Development.

## Spec used (for reference)

<details>
<summary>Click to expand the full spec</summary>

# App Spec: Asset Checkout
## 1. Overview
**Purpose:** Small (S) internal app where staff record which item they borrowed and when it is due back. One entity, two screens, one role. A list screen shows the checkouts, newest first, with a search by asset name. A create screen saves a new checkout.
**Target users:** Staff.
**Target app:** Asset Checkout (new)
**Style direction:** Apply OutSystems UI defaults. No custom theme.
---
## 2. Roles
- **Staff**: opens the checkout list and the create screen, searches the list and saves new checkouts. This is the only role. Do not create any other role.
(No anonymous access to Checkout data.)
---
## 3. Data model
### Entities
| Entity | Attributes (name, type, constraint) | Relationships |
|---|---|---|
| Checkout | Id (Long Integer, mandatory), AssetName (Text, max 100, mandatory), DueDate (Date, mandatory), CreatedOn (Date Time, not mandatory) | None |
### Static enums
None.
---
## 4. Screens + RBAC
| Screen | Purpose | Accessible by (roles) |
|---|---|---|
| Checkout_List | Lists Checkout records, newest first by CreatedOn, showing AssetName, DueDate and CreatedOn. Has a search box for asset name and an action that opens Checkout_Create. | Staff |
| Checkout_Create | Form with AssetName and DueDate and a Save button. Save stores the record and returns to Checkout_List. | Staff |
---
## 5. Server actions (optional but recommended)
None named. Derive the actions from the screens. The required behavior is in Sections 4, 9 and 10.
---
## 6. Integrations (optional)
None.
---
## 7. UI/UX direction (optional)
- Theme: `OutSystems UI defaults`
- Layout style: the standard Web application template layout
- Branding constraints: none
---
## 8. Out of scope
- Sample data: skip the sample data. No bootstrap actions, no timer and no seed rows.
- Editing or deleting a Checkout
- Marking an item as returned
- Overdue highlighting
- Checking that DueDate is in the future
- Paging or a record limit on the list
- Any role other than Staff
- Mobile apps, custom code (C#, External Logic) and REST endpoints
---
## 9. Acceptance criteria (optional)
- CreatedOn holds the date and time of the save (AC-02).
- Only Staff can open Checkout_List and Checkout_Create. A user without Staff, or a user who is not signed in, cannot load either screen and sees no Checkout data (AC-04, AC-05).
- With an empty search box, all records are listed, newest at the top, showing AssetName, DueDate and CreatedOn (AC-06, AC-07).
- Searching part of an asset name, in any letter case, lists only records whose AssetName contains that text, still newest first. Clearing the search lists all records again (AC-08, AC-09).
- The list has an action that opens Checkout_Create (AC-10).
- A valid Save stores the record and returns to the list with the new record at the top (AC-11).
- An empty AssetName or DueDate stores nothing and shows a message next to the empty field (AC-12).
- An AssetName longer than 100 characters is never stored (AC-13).
---
## 10. Notes for Mentor (optional)
- Skip the sample data. Do not add any Bootstrap action, Bootstrap timer or seed rows. Test records are entered later through Checkout_Create.
- Use `Long Integer` for the Checkout Id column, explicitly.
- On Save, set CreatedOn to the current date and time (CurrDateTime()).
- Checkout_List default sort = `CreatedOn DESC` (newest first). The search matches part of AssetName and ignores letter case. An empty search box lists every record.
- Set AssetName and DueDate mandatory on the input widgets (IsMandatory = True) and leave the label text bare. The platform draws the asterisk. Set the AssetName input's maximum length to 100.
- Save validates the form first. If a field is empty, store nothing and show the message next to that field.
- Both screens are accessible by Staff only. Do not set any screen to Anonymous or Everyone.
- Create only the Staff role. Do not add other roles.
- The template's role AssetCheckout is renamed to Staff. Do not add a second role.


</details>
