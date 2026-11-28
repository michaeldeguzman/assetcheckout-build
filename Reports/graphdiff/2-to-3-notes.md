# Graph diff: Asset Checkout revision 2 -> 3 (asset-checkout, task 5, screens publish)
Recorded 2026-11-28 (UTC) after the screens publish (prompt 006). Read-only on the tenant: app_revisions, context_graph, context_screens, context_roles, context_entities, publish_status, env_app, app_logs.
## Files
| File | What it is |
|---|---|
| 2.xre | Baseline graph of revision 2, saved after the data publish (reused, not fetched again). Header: revision 2, latest revision 2, has_more false, whole app, no root. |
| 3.xre | Graph of revision 3, saved after this publish. Header: revision 3, latest revision 3, has_more false, whole app, no root, one page. 3,106,583 bytes. |
| 2-to-3.diff | Output of graphdiff.py. |
| 2-to-3.json | Full result of graphdiff.py as JSON (extra, from `--json`). |
The .xre files hold the user stamp in their created-by and modified-by stamp fields. They are saved raw, mode 600, and listed in `.gitignore`. A pattern search found no email address in the .diff, the .json or this file. Nothing from the stamp fields is copied into this file.
## Revisions in between
None. Before the publish, `app_revisions` showed revision 2 (digest `<REVISION_DIGEST_2>`) as the latest. After it, revision 3 (digest `<REVISION_DIGEST_3>`, 2026-11-28T00:34:11.8Z) is the latest, so M = N + 1. Publication key `<PUBLICATION_KEY_3>`: `publish_status` Finished, success, revision 3. `env_app` for Development shows revision 3, deployed 2026-11-28T00:34:12Z. A second `app_revisions` call, made after the sign-in was restored and before the graph was saved, still showed revision 3 as the latest, so the saved graph is revision 3.
## Summary check (before publish)
Done after the screens turn (prompt 005, run `<RUN_KEY_5>`) and before the publish was confirmed.
Mentor said: 2 screens (Checkout_List and Checkout_Create); 3 actions (Refresh on the list, Save on the create screen, and the server action CreateCheckoutRecord, which sets CreatedOn to the current date and time and stores nothing if AssetName is empty or longer than 100 characters, or DueDate is empty); both screens need Staff and none is anonymous; a Checkouts link added to the template menu; nothing added to the data part; no bootstrap action, timer or seed rows; not published; it ran and tested nothing.
Its pending model changes listed five elements: Created IMobileScreen Checkout_List, Created IMobileScreen Checkout_Create, Created IServerAction CreateCheckoutRecord, Modified IMobileBlock Menu, Modified IESpace Asset Checkout. The Checkout entity, the Staff role and any timer were not in the list.
This matches prompt 005 and the scope on the two screens, on both being Staff-only, and on the entity and the role being untouched. Differences found before the publish, all reported to the user:
- Mentor disclosed three extras that the spec does not ask for. These are Mentor's statements, not the user's requirements:
  1. Mentor said it added a Checkouts link to the template menu.
  2. Mentor said it added a Cancel button on Checkout_Create that goes back to the list.
  3. Mentor said it set the list's record maximum to 100000 because the aggregate needs a value, and that this behaves as unlimited. The spec puts a record limit out of scope.
  The user decided to keep the menu link and the Cancel button. The 100000 maximum stays as Mentor set it.
- Mentor said that if a server-side check rejects a save, the user returns to the list with no message. This is recorded as a known behaviour, as decided by the user, and is not a failure. The form's own checks run first.
- Mentor said the search refreshes the list on change, with no Search button. `Reports/browser-checks.md` Checks 6 and 7 now say so.
- The app element is in the pending changes but not in Mentor's text.
- The Staff-only assignment is Mentor's statement. The pending changes do not show roles, so it is checked below on the graph.
No correction was sent to Mentor.
## Result
Command: `graphdiff.py 2.xre 3.xre --scope "IMobileScreen:Checkout_List,IMobileScreen:Checkout_Create"`. Exit code 2. The script lists two elements as out of scope, both supporting elements of the screens.
- Nodes 11,148 -> 11,473: 325 added, 0 removed, 2 changed (0 in content, the rest layout or stamps only).
- Edges 20,469 -> 21,114: 645 added, 0 removed, 185 with a changed sibling index.
By element:
- IMobileBlock:Menu: added 9, changed stamps 1
- IMobileFlow:MainFlow: changed stamps 1
- IMobileScreen:Checkout_Create: added 107
- IMobileScreen:Checkout_List: added 158
- IServerAction:CreateCheckoutRecord: added 37
- LIBRARY/2UmDme: added 7
- LIBRARY/CurrDa: added 1
- LIBRARY/Format: added 3
- LIBRARY/NullDa: added 1
- LIBRARY/ToLowe: added 2
Out of scope, as listed by the script: IMobileBlock:Menu and IServerAction:CreateCheckoutRecord.
## In scope
Values read from 2.xre and 3.xre by script, and from `context_screens`, `context_roles` and `context_entities`. Nothing was read into the chat as a whole.
- **IMobileScreen:Checkout_List, 158 added:**
  - Access: the screen has AccessibleBy false and Public false, and one permission, which points to the role Staff. `context_screens` returns `anonymousAccess` false and the role list `Staff`. Title "Checkouts".
  - Data: the aggregate GetCheckouts fetches at start from the entity Checkout. Its sort is Checkout.CreatedOn, descending. Its maximum is the integer 100000.
  - Search filter: `SearchText = "" Or ToLower(Checkout.AssetName) Like <1-character text> + ToLower(SearchText) + <1-character text>`. Inference: the 1-character texts are the wildcard "%", because the graph stores text literals by length and hash only. An empty box matches every row, as the first branch shows.
  - Search box: SearchInput, input type Search, maximum length 50, placeholder text "Search by asset name", bound to the local variable SearchText. Its On Change event calls the screen action Refresh, which refreshes GetCheckouts. The screen has no other button besides NewCheckoutButton. Inference: no Search button exists, as Mentor said.
  - Table: CheckoutTable has three header cells and three row cells. The row cells show AssetName, DueDate with the format text `yyyy-MM-dd`, and CreatedOn with the format text `yyyy-MM-dd HH:mm`. The header texts are stored by hash, so the column titles were not read.
  - NewCheckoutButton: On Click goes to Checkout_Create.
- **IMobileScreen:Checkout_Create, 107 added:**
  - Access: same as Checkout_List (AccessibleBy false, Public false, one permission to the role Staff, `anonymousAccess` false). Title "New checkout".
  - Form: CheckoutForm holds two labelled inputs. Input_AssetName has input type Text, maximum length 100, and is bound to the local variable AssetName. Input_DueDate has input type Date, and is bound to DueDate.
  - The graph has no property named mandatory on either input. Mentor said both are mandatory. This is not shown by the graph and is left to the AC-12 browser check.
    Correction 2026-11-28: after the fix turn (prompt 007), Mentor reported that both inputs were already mandatory (Mandatory set to True) in revision 3. So the graph does not show this property, and its absence in the graph was not evidence that it was unset. The original text is kept above.
    Correction 2026-11-29: both statements above are wrong. The graph does show Mandatory on both inputs, in revisions 3 and 4. Each input has an edge of type Mandatory (relationType Parent) to an ExpressionAST node, and that node has a Boolean child with the value True. The value is on an edge, not in a field of the input node, and Kiro read only the input's fields. Mentor was right. The original text and the 2026-11-28 correction are kept above.
  - SaveButton: On Click has the setting `ValidateAndContinue` and goes to the screen action Save. Save runs Start, then CreateCheckoutRecord, then the destination Checkout_List. The Save action has no node that tests the form. The setting is only a setting. Whether the form is checked is decided by the AC-12 browser check.
  - CancelButton: On Click has no validation and goes to Checkout_List.
- **IServerAction:CreateCheckoutRecord, 37 added:** input parameters AssetName and DueDate, both mandatory. An If node tests `Trim(AssetName) = "" or Length(AssetName) > 100 or DueDate = NullDate()`. The True branch goes straight to End, with no message and no error. The False branch calls the Checkout entity's CreateCheckout with a record. The record's fields are CreatedOn = `CurrDateTime()`, AssetName = the input AssetName and DueDate = the input DueDate, each paired with its attribute through the graph's edges. This matches the spec's CreatedOn rule (AC-02), and the 100-character rule on the server side (AC-13). The test also rejects a name of only spaces, because of Trim. That goes slightly beyond the spec and is in its spirit (inference).
- **Checkout entity and Staff role: unchanged.** The Checkout entity's owned nodes (25) and the Staff role's owned nodes (10) are identical in both revisions, ignoring stamps. The diff lists no node of either as added or changed.
## Out of scope
- **IMobileBlock:Menu:** 9 added, 1 changed in stamps only. The added nodes are a link widget CheckoutsLink with its text, its Enabled and Visible expressions (both the constant True) and its On Click, which goes to Checkout_List. The link has no role condition in the graph. Inference: every user who sees the menu sees the link.
- **IServerAction:CreateCheckoutRecord:** the supporting action described above. The spec says to derive actions from the screens, so it is expected.
- **IESpace:Asset Checkout (the app element), not listed by the script.** The element's own fields and stamps did not change. Its edges did: a new DefaultScreen edge to Checkout_List (revision 2 had none), one more ServerActions edge (CreateCheckoutRecord) and one more ListTypes edge (Checkout List).
- **IMobileFlow:MainFlow:** its modified date and modified-by stamps changed, and it now holds Checkout_Create and Checkout_List. In revision 2 it held nothing.
- **Library entries:** CurrDateTime, FormatDateTime (and its two parameters), NullDate, ToLower (and its parameter), and the list type Checkout List with its 6 runtime properties. They are built-in functions and a type derived from the entity. Inference.
Not in the diff: no node removed, no new role, no new entity, no timer and no Bootstrap element. After the publish the graph has one `IRole` (Staff), one owned entity (Checkout), no `ITimer`, 8 screens (the template's 6 and the 2 new), and 4 server actions (the template's 3 and CreateCheckoutRecord).
## Summary vs graph diff
"Text" is Mentor's final message. "Pending" is its pending model changes list.
| Element | What the graph shows | Mentor text | Mentor pending |
|---|---|---|---|
| IMobileScreen Checkout_List | Added, 158 nodes | Yes | Yes |
| IMobileScreen Checkout_Create | Added, 107 nodes | Yes | Yes |
| IServerAction CreateCheckoutRecord | Added, 37 nodes. Behaviour matches Mentor's description | Yes, with its behaviour | Yes |
| IClientScreenAction Refresh (list) and Save (create) | Added inside their screens | Yes | No, not individually |
| Cancel button on Checkout_Create | Added, goes to Checkout_List | Yes, as an extra | No, not individually |
| Checkouts link in IMobileBlock Menu | 9 added, 1 stamps only | Yes | Yes (Modified IMobileBlock Menu) |
| IESpace Asset Checkout (app element) | No change in its own fields or stamps. New DefaultScreen edge to Checkout_List, plus edges to the new action and list type | No | Yes (Modified IESpace Asset Checkout) |
| IMobileFlow MainFlow | Stamps changed. Now holds the two screens | No | No |
| Library entries | 14 added: CurrDateTime, FormatDateTime, NullDate, ToLower and the Checkout List type with its properties | No | No |
| Screen titles "Checkouts" and "New checkout", SearchInput maximum length 50, the DueDate input type Date, the two date format texts | Present | No | No |
Answers to the questions on the three elements asked about:
- **CreateCheckoutRecord:** Mentor's text and the graph agree. Mentor described it as setting CreatedOn to the current date and time and storing nothing for an empty or over-long AssetName or an empty DueDate. The graph shows the same, plus the Trim on the name.
- **Menu:** Mentor said it added a Checkouts link and listed the Menu block as modified. The graph shows the link, with no role condition.
- **App element:** Mentor listed it as modified in the pending changes and did not mention it in the text. The graph shows no change to the element itself. What changed is its edges, and one of them is new: Checkout_List is now the app's default screen. The spec does not mention a default screen. Mentor did not say it.
What Mentor's text claimed that the graph does not show:
- "Both inputs are mandatory": not shown. The inputs carry no mandatory property in the graph.
  Correction 2026-11-28: after the fix turn (prompt 007), Mentor reported that both inputs were already mandatory (Mandatory set to True) in revision 3. So the graph does not show this property, and its absence in the graph was not evidence that it was unset. The original text is kept above.
  Correction 2026-11-29: wrong. The graph shows this claim: each input has a Mandatory edge to an expression node whose Boolean child is True (see the correction under Checkout_Create above). Kiro read only the input's fields, not its edges.
- "Save validates the form": only the `ValidateAndContinue` setting on the Save button is shown. No node in the Save action tests the form.
- "Both screens require the Staff role": the graph shows login required (AccessibleBy false) and Staff as the only role in each screen's permission list, the same shape as the template's UserProfile and ChangePassword. The tool description for `context_screens` says the role list alone does not say which role a login-required screen needs. So whether a signed-in user without Staff is blocked is shown only by the AC-05 browser check.
- The 18 validation warnings cannot be checked from the graph.
Inference: the 185 changed sibling indexes and the added edges follow from adding elements among existing siblings. They were not examined one by one.
## Log check
Publish time is revision 3 at 2026-11-28T00:34:11.8Z (deployed 00:34:12.5Z).
### Before use
Window 2026-11-28T00:34:11Z to about 03:49Z, about 3 hours 15 minutes. This is longer than the 30 minutes aimed at. After the publish, the OutSystems sign-in lapsed. The next tool calls failed with "OAuth not completed within 300s", and the graph and log steps waited until the user signed in again. The read was then taken at the end of that wait. Stage Development, severities Debug, Information, Warning and Error, limit 1000. 0 entries at any severity, so none grouped by writing element, none from the elements this publish changed, and no error or warning. Nobody used the app in the window: the user confirmed that no browser checks had run, and the log has no entries from any element. A longer window can only add entries, and there are none. No entries is not proof the app works.
### After use
Partial read, taken on 2026-11-28 at about 05:25Z, after revision 4 was published. Window 2026-11-28T00:34:11Z (the revision 3 publish) to 05:23:10Z (the revision 4 publish), about 4 hours 49 minutes. Stage Development, severities Debug, Information, Warning and Error, limit 1000. The use in this window is the first browser run, which stopped at Check 3 (AC-12, Case A): 5 page loads, 0 searches and 1 save attempt, from `Reports/browser-check-results.md`. The log has no times for those steps, so entries cannot be matched to them one by one.
8 entries, all with assetVersion 3 and all written by the app's runtime, none by a named element of ours:
- **1 Information**, 03:54:12Z, category VersionsManager: "New application version detected, starting upgrade ...". This is the first request to revision 3 after the publish. It is after the before-use read ended (about 03:49Z), so it agrees with that read's 0 entries.
- **7 Error**, all with the message "Staff role required" and the exception `AssetCheckout.NotStaff` (error code OS-CLRT-00000), thrown in the client-side permission check (`checkPermissions`). Times: 03:54:34Z, 03:55:16Z, 03:55:18Z, 03:56:34Z, 03:56:35Z, 03:57:35Z and 05:09:37Z. The stack traces are the same each time and name no screen. Entries carry no user.
The seven errors are written by the role check, not by an action or screen of ours. `NotStaff` is the template role exception renamed with the role in revision 2. Revisions 3 and 4 did not change it. The log names no screen and no user.
Explained by the user on 2026-11-28, so they are recorded as expected and not as a finding:
- The six errors from 03:54Z to 03:57Z (14:54 to 14:57 local) came from Claude in Chrome signed in with the user's own account, which has no Staff role.
- The error at 05:09:37Z (16:09 local) came from a sign-in attempt before Staff was assigned.
The explanation comes from the user. The log itself does not show who or which account. Check 1 of the first browser run, where the Staff account opened both screens, is not contradicted by it.
The entries are from revision 3. They do not describe revision 4. The "After use" read for revision 4 is in `3-to-4-notes.md`.
## Decision
Accepted by MdG, 2026-11-28.
