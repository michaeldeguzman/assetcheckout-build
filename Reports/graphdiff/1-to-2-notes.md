# Graph diff: Asset Checkout revision 1 -> 2 (asset-checkout, task 3, data publish)
Recorded 2026-11-28 local time (2026-11-27 UTC) after the data publish (prompt 004). Read-only on the tenant: app_revisions, context_graph, context_entities, context_roles, publish_status, env_app, app_logs.
## Files
| File | What it is |
|---|---|
| 1.xre | Baseline graph of revision 1, saved after the template publish (reused, not fetched again). Header: revision 1, latest revision 1, has_more false. |
| 2.xre | Graph of revision 2, saved after this publish. Header: revision 2, latest revision 2, has_more false, whole app, no root, one page. 3,023,575 bytes. |
| 1-to-2.diff | Output of graphdiff.py. |
| 1-to-2.json | Full result of graphdiff.py as JSON (extra, from `--json`). |
The .xre files hold the signing-in account's email in their created-by and modified-by stamp fields. They are saved raw, mode 600, and nothing from them is copied into this file.
## Revisions in between
None. Before the publish, `app_revisions` showed revision 1 (digest `<REVISION_DIGEST_1>`) as the only and latest revision, which is the template's M. After it, revision 2 (digest `<REVISION_DIGEST_2>`, 2026-11-27T21:05:20.6Z) is the latest. M = N + 1. Publication key `<PUBLICATION_KEY_2>`: `publish_status` Finished, success, revision 2. `env_app` for Development shows revision 2, deployed 2026-11-27T21:05:21Z. The `revisionUserKey` is a user key on revision 1 and `ide-service` on revision 2. Inference: this is a stamp difference between the two publish paths. It is not a finding on its own.
## Summary check (before publish)
Done after the data turn (prompt 003, run `<RUN_KEY_3>`) and before the publish was confirmed. Mentor said: 1 role, the template's AssetCheckout renamed to Staff, no second role; 1 entity, Checkout, with Id (Long Integer, auto-numbered, identifier), AssetName (Text 100, mandatory), DueDate (Date, mandatory) and CreatedOn (Date Time, not mandatory); 0 static entities; 0 Bootstrap actions, no BootstrapData, no BootstrapTimer, no seed rows; no screens; not published; the only validation messages are offline-cache warnings about the template's font files. Its pending model changes listed three elements: Created IServerEntity Checkout; Modified IAppRole Staff; Modified IMobileScreen Login. The Staff and Login global keys equal those of the template role and the Login screen in `context_roles` and `context_screens`, so the role was renamed and not duplicated. This matches prompt 003 and the scope. Differences found before the publish: Login is in the pending changes but not in Mentor's text; the app element is in neither; the 18 validation warnings (the same count as after creation) are not itemised. No correction was sent.
## Result
Command: `graphdiff.py 1.xre 2.xre --scope "IEntity:Checkout,IRole:Staff"`. Exit code 2, which was expected for the rename's reference changes only.
- Nodes 11,114 -> 11,148: 34 added, 0 removed, 14 changed (13 in content, the rest layout or stamps only).
- Edges 20,411 -> 20,469: 58 added, 0 removed, 216 with a changed sibling index.
By element:
- IESpace:Asset Checkout: added 1, changed content 1
- IEntity:Checkout: added 25
- IMobileScreen:ChangePassword: changed content 1
- IMobileScreen:InvalidPermissions: changed content 1
- IMobileScreen:Login: changed content 2, changed stamps 1
- IMobileScreen:RecoverPasswordRequest: changed content 1
- IMobileScreen:RecoverPasswordReset: changed content 1
- IMobileScreen:UserProfile: changed content 1
- IRole:Staff: changed content 5
- LIBRARY/2UmDme: added 8
Out of scope, as listed by the script: IESpace:Asset Checkout, and IMobileScreen ChangePassword, InvalidPermissions, Login, RecoverPasswordRequest, RecoverPasswordReset and UserProfile.
## In scope
Values read from 1.xre and 2.xre by script. Nothing was read into the chat as a whole.
- **IEntity:Checkout, 25 added:** the entity, 4 attributes, 1 identifier type, 8 entity actions and 11 parameters of those actions.
  - Id: Long Integer, auto-number Yes, mandatory.
  - AssetName: Text, length 100, mandatory.
  - DueDate: Date, mandatory.
  - CreatedOn: Date Time, not mandatory.
  - Entity actions: CreateCheckout, CreateOrUpdateCheckout, CreateOrUpdateSomeCheckouts, DeleteCheckout, DeleteAllCheckouts, GetCheckout, GetCheckoutForUpdate, UpdateCheckout.
  - All match the spec. `context_entities` agrees: one owned entity, with the same names, types, lengths and mandatory flags, and Id as the identifier. The entity has `ExposeReadOnly` true and no `IsPublic` value. The spec says nothing on either. Inference: these are platform defaults.
- **IRole:Staff, 5 changed:** the role node and 4 of its generated actions, all renamed. The role keeps its key `<OBJECT_KEY_1>`, so it is the template's role renamed, not a new one. `context_roles` returns Staff as the only role.
## Out of scope
The script lists the app element and the six template screens. Each change is explained below under "Summary vs graph diff". All are the rename's reference changes, except one change on the app element that comes from the new entity.
Not in the diff: no node removed, no new screen, no new role, no timer, no new server action, and no Bootstrap element. After the publish the graph has one `IRole` (Staff), one `IEntity` (Checkout), no `ITimer`, no `IStaticEntity`, the same 6 screens, the same 4 UI flows and the same 3 server actions as revision 1.
## Summary vs graph diff
Every element the rename touched, with whether Mentor's summary mentioned it. "Text" is Mentor's final message. "Pending" is its pending model changes list.
| Element (container) | Change in the diff | Only role name or reference? | Mentor text | Mentor pending |
|---|---|---|---|---|
| IRole Staff (IRole:Staff) | Name and DisplayName AssetCheckout -> Staff, plus modified stamps | Yes | Yes ("renamed ... to Staff") | Yes (Modified IAppRole Staff) |
| ReferenceIAction CheckStaffRole, 2 nodes (IRole:Staff) | CheckAssetCheckoutRole -> CheckStaffRole, Name and DisplayName | Yes | No | No |
| ReferenceIAction GrantStaffRole (IRole:Staff) | GrantAssetCheckoutRole -> GrantStaffRole | Yes | No | No |
| ReferenceIAction RevokeStaffRole (IRole:Staff) | RevokeAssetCheckoutRole -> RevokeStaffRole | Yes | No | No |
| IRoleException (IESpace:Asset Checkout) | DisplayName "Not AssetCheckout" -> "Not Staff" | Yes | No | No |
| IPermission on ChangePassword | DisplayName AssetCheckout -> Staff | Yes | No | No |
| IPermission on InvalidPermissions | same | Yes | No | No |
| IPermission on Login | same | Yes | No | Yes, at screen level (Modified IMobileScreen Login) |
| IExecuteClientActionNode CheckStaffRole on Login | Name and DisplayName CheckAssetCheckoutRole -> CheckStaffRole. It sits inside the LoginOnClick screen action | Yes | No | Yes, at screen level (Login) |
| IClientScreenAction LoginOnClick on Login | Stamps only (modified by, modified date). No content change | Stamps only | No | No |
| IPermission on RecoverPasswordRequest | DisplayName AssetCheckout -> Staff | Yes | No | No |
| IPermission on RecoverPasswordReset | same | Yes | No | No |
| IPermission on UserProfile | same | Yes | No | No |
Answers to the questions about Login and the app element:
- Login appears in the diff (content 2, stamps 1). Its pending-changes entry is the only rename-touched element Mentor listed besides the role itself, and it did not appear in Mentor's text.
- The app element `IESpace:Asset Checkout` appears in the diff. Its rename-related change is the role exception name. Mentor did not mention it, either in the text or in the pending changes.
- Five other screens changed (ChangePassword, InvalidPermissions, RecoverPasswordRequest, RecoverPasswordReset, UserProfile), each by one permission name. Mentor mentioned none of them.
Changes the rename does not explain, all from the new entity:
| Element | Change | Mentor text | Mentor pending |
|---|---|---|---|
| IEntity:Checkout | 25 added, listed above | Yes (entity and attributes) | Yes (Created IServerEntity Checkout) |
| Entity actions and parameters (inside IEntity:Checkout) | 8 actions and 11 parameters | No, not individually | No, not individually |
| LIBRARY/2UmDme | 8 added: structure Checkout Record, list type Checkout Record List, 6 runtime properties | No | No |
| IESpace:Asset Checkout | 1 added: IAttribute Checkout, the attribute of structure Checkout Record, typed as entity Checkout | No | No |
Inference: the actions, parameters, record structure, list type, runtime properties and the attribute are types the platform derives from the new entity, and the generated role actions, the role exception and the permission names follow the role name. The graph shows the elements and their names, not why they exist. The 216 changed sibling indexes and 58 added edges were not examined. Inference: they follow from adding elements among existing siblings.
What Mentor's text claimed that the diff does not show: nothing. The text said "no second role", "no Bootstrap actions", "no screens", and the graph agrees. The font-file explanation for the 18 warnings cannot be checked from the graph.
## Log check
Publish time is revision 2 at 2026-11-27T21:05:20.6Z.
### Before use
Window 2026-11-27T21:05:20Z to about 21:07:50Z, about 2 min 30 s, shorter than the 30 minutes aimed at. Stage Development, severities Debug, Information, Warning and Error, limit 1000. 0 entries at any severity, so none grouped by writing element, and no error or warning. Nobody had opened the app in the window, and this publish changed no screen. No entries is not proof the app works.
### After use
Read on 2026-11-28 at about 00:13Z, in task 5.3. Window 2026-11-27T21:05:20Z (the data publish) to about 2026-11-28T00:13Z, about 3 hours 8 minutes. Stage Development, severities Debug, Information, Warning and Error, limit 1000. 0 entries at any severity, so none grouped by writing element, and no error or warning. No screen of ours existed to use the Checkout entity, and the app has no timer, so no entries were expected. This window covers no use. No entries is not proof the entity works; AC-01 was checked through the context lookups in task 3.7.
## Decision
Accepted by MdG, 2026-11-28.
