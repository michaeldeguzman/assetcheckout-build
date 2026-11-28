# Graph diff: Asset Checkout revision 3 -> 4 (asset-checkout, task 5A, intervention I-1 publish)
Recorded 2026-11-28 (UTC) after the fix publish (prompt 008). Read-only on the tenant: app_revisions, context_graph, publish_status, env_app, app_logs.
## Files
| File | What it is |
|---|---|
| 3.xre | Baseline graph of revision 3, saved after the screens publish (reused, not fetched again). Header: revision 3, latest revision 3, has_more false, whole app, no root. |
| 4.xre | Graph of revision 4, saved after this publish. Header: revision 4, latest revision 4, has_more false, whole app, no root, one page. 3,107,759 bytes. |
| 3-to-4.diff | Output of graphdiff.py. |
| 3-to-4.json | Full result of graphdiff.py as JSON (extra, from `--json`). |
The .xre files hold the user stamp in their created-by and modified-by stamp fields. They are saved raw, mode 600, and listed in `.gitignore`. A pattern search found no email address in the .diff or the .json. Nothing from the stamp fields is copied into this file.
## Revisions in between
None. Before the publish, `app_revisions` showed revision 3 (digest `<REVISION_DIGEST_3>`) as the latest. After it, revision 4 (digest `<REVISION_DIGEST_4>`, 2026-11-28T05:23:10.98Z) is the latest, so M = N + 1. Publication key `<PUBLICATION_KEY_4>`, run `<RUN_KEY_8>`: `publish_status` Finished, success, revision 4. `env_app` for Development shows revision 4, deployed 2026-11-28T05:23:11Z. Mentor said it could not confirm which stage it published to. `env_app` on the Development environment settles that.
## Summary check (before publish)
Done after the fix turn (prompt 007, run `<RUN_KEY_7>`) and before the publish was confirmed. Mentor said it added a decision right after Start in the Save action on `CheckoutForm.Valid`. If the form is not valid, the action ends without calling CreateCheckoutRecord or leaving the screen. If valid, it behaves as before. It also said both inputs already had Mandatory set to True and neither label contains a `*` ("Asset name", "Due date"), so it changed neither. It said the Save button's built-in validation offers only None and ValidateAndContinue, so it left it and put the check inside the action. It said Input_AssetName's maximum length is still 100, that it touched nothing else, and that it did not run the screen.
Its pending model changes listed one element: Modified IMobileScreen Checkout_Create. This matches the scope of prompt 007. Differences found before the publish, all reported to the user:
- Mentor said Mandatory was already True. The revision 3 graph showed no mandatory property on the inputs, and prompt 007 said the inputs had none. Mentor's statement contradicts the prompt's. The graph cannot settle it (see below).
  Correction 2026-11-29: the graph does settle it. In revisions 3 and 4, each input has a Mandatory edge to an expression node whose Boolean child is True. Mentor's statement was right, and the statement in prompt 007 was wrong because Kiro read only the input's fields. The original text is kept above.
- The new decision is not visible in the pending changes list. It is visible only in the graph diff.
- The label text is stored by hash in the graph, so "no `*` in the labels" cannot be checked there.
- Mentor did not run the screen, so the messages next to the fields and staying on the screen are not confirmed.
No correction was sent to Mentor.
## Result
Command: `graphdiff.py 3.xre 4.xre --scope "IMobileScreen:Checkout_Create"`. Exit code 0: nothing changed outside the scope.
- Nodes 11,473 -> 11,478: 5 added, 0 removed, 3 changed (0 in content, the rest layout or stamps only).
- Edges 21,114 -> 21,126: 13 added, 1 removed, 2 with a changed sibling index.
By element:
- IMobileScreen:Checkout_Create: added 5, changed layout 2, changed stamps 1
Out of scope: None.
## In scope
Values read from 3.xre and 4.xre by script. Nothing was read into the chat as a whole.
- **Save action on Checkout_Create, 5 nodes added:** an If node `CheckoutForm.Valid?`, a second End node, and the condition expression with its identifier parts. The condition refers to the runtime property Valid of the form widget CheckoutForm.
  - The Save action now runs: Start, then the If node. True goes to the server action node CreateCheckoutRecord, which then goes to the destination Checkout_List. False goes to the new End node.
  - The edge from Start straight to CreateCheckoutRecord was removed. This is the one removed edge.
  - Nothing on the False branch navigates, shows a message, or calls CreateCheckoutRecord. The graph shows no node on that branch other than End.
- **Layout and stamps:** the Y position of the CreateCheckoutRecord node and of the destination node changed, and the Save action's modified date changed. Inference: the two nodes moved down to make room for the If node.
- **Unchanged:** the nodes SaveButton, CancelButton, Input_AssetName and Input_DueDate are identical in both revisions, stamps included. SaveButton still has the setting `ValidateAndContinue`, and Input_AssetName still has maximum length 100. No label node is in the diff.
- **Mandatory:** the graph still shows no mandatory property on either input, as in revision 3. Mentor said both are already mandatory. The input nodes did not change between the two revisions, so the graph neither supports nor contradicts that. The graph does not show this property.
  Correction 2026-11-29: wrong. The graph does show it, in both revisions: each input has an edge of type Mandatory (relationType Parent) to an ExpressionAST node, and that node has a Boolean child with the value True. The value is on an edge, not in a field of the input node, and Kiro read only the fields. The graph therefore supports Mentor's statement, and the caveat in the next bullet is settled: both inputs were already mandatory before the fix. The original text is kept above.
- **Caveat on the fix, an inference:** the new condition reads the form's Valid property. If the inputs were not mandatory, Valid would stay true on an empty form, and the empty Save would still go through. The fix therefore depends on Mentor's statement that both inputs are mandatory. The AC-12 browser check tests this.
## Out of scope
None. The diff lists no node of Checkout_List, CreateCheckoutRecord, the Menu, the Checkout entity, the Staff role, the app element or the template screens.
## Summary vs graph diff
"Text" is Mentor's final message. "Pending" is its pending model changes list.
| Element or claim | What the graph shows | Mentor text | Mentor pending |
|---|---|---|---|
| Decision after Start on CheckoutForm.Valid | Added: If node, condition on the form's Valid property | Yes | Only at screen level (Modified IMobileScreen Checkout_Create) |
| Invalid form ends the action, no call to CreateCheckoutRecord, no navigation | True branch only reaches CreateCheckoutRecord. False branch reaches the End node and nothing else | Yes | No |
| Valid form behaves as before | CreateCheckoutRecord then Checkout_List, with those two nodes unchanged apart from Y | Yes | No |
| Save button validation left as it was | SaveButton node identical, still `ValidateAndContinue` | Yes | No |
| Inputs and labels not changed | Input nodes identical. No label node in the diff | Yes | No |
| Maximum length 100 kept | Input_AssetName node identical, maximum length 100 | Yes | No |
| Second End node, layout moves of two nodes, the Save action's modified date | Present | No | No |
| Both inputs already mandatory | Not shown. The graph does not show this property | Yes | No |
| No `*` in either label | Not checkable. Label text is stored by hash | Yes | No |
| Messages next to empty fields, user stays on Checkout_Create | Not shown by the graph | Said it was not confirmed | No |
Matched element for element on everything the graph can show. Differences: the End node, the two layout moves and the stamp change are in the diff and not in Mentor's text. What Mentor claimed that the diff does not show: the mandatory flags, the label text, and the runtime behaviour.
Correction 2026-11-29: the row "Both inputs already mandatory" and the mandatory flags in the sentence above are wrong. The diff does not list them because the inputs did not change between revisions 3 and 4, but the saved graphs show both inputs as Mandatory True on an edge, in both revisions (see the correction under "Mandatory" above). The label text is still stored by hash and cannot be read. The original text is kept above.
## Log check
Publish time is revision 4 at 2026-11-28T05:23:10.98Z (deployed 05:23:11Z).
### Before use
Window 2026-11-28T05:23:10Z to about 05:24:50Z, about 1 min 40 s, shorter than the 30 minutes aimed at. The read was taken straight after the publish, before the browser checks are re-run. Stage Development, severities Debug, Information, Warning and Error, limit 1000. 0 entries at any severity, so none grouped by writing element, none from the element this publish changed, and no error or warning. Nobody had used revision 4 in the window: no browser check has run since the publish. No entries is not proof the app works.
### After use
Read on 2026-11-28 at about 05:50Z, after the browser checks. Window 2026-11-28T05:23:10Z (the revision 4 publish) to about 05:50Z, about 26 min 50 s. Stage Development, severities Debug, Information, Warning and Error, limit 1000. The use in this window is the re-run of the browser checks on revision 4. From `Reports/browser-check-results.md` (counts "so far" at the time of writing): 9 page loads, 6 searches including the clear, 4 successful saves and 3 saves rejected by the form, plus the AC-05 visits in Check 9 (not signed in, and signed in without Staff).
3 entries, all with assetVersion 4 and all written by the app's runtime. None is grouped under an action, screen or timer of ours:
- **1 Information**, 05:27:20Z, category VersionsManager: "New application version detected, starting upgrade from version 'K+alaMqrLZ7MSaczk6lpQQ' to 'o0da7ZZk6hC8UCs+CwqZvA'...". This is the first request to revision 4, about four minutes after the publish. It is after the "Before use" read ended (about 05:24:50Z), so it agrees with that read's 0 entries.
- **2 Error**, 05:47:32Z and 05:48:00Z, message "Staff role required", exception `AssetCheckout.NotStaff`, error code OS-CLRT-00000, thrown in the client-side permission check. The stack traces are the same as in the revision 3 read and name no screen or user. These are the expected errors from the AC-05 checks (Check 9), which the user expected between 16:46 and 16:48 local (05:46 to 05:48Z). Expected, not a finding. Inference: the two entries match the two visits to the screens by the signed-in account without Staff. The not-signed-in visits redirected to Login and wrote no entry. The log does not show this.
No warnings. No other error. No entry from the Save action of Checkout_Create, the one element this publish changed. Actions of ours that run without error write no entries, so this is not proof they ran. The browser checks, which passed, are the proof. No entries from elements this publish did not touch other than the two role-check errors above.
## Decision
Accepted by MdG, 2026-11-28.
