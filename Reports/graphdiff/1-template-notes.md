# Graph diff: Asset Checkout revision (none) -> 1 (asset-checkout, task 2, template publish)
Recorded 2026-11-28 local time (2026-11-27 UTC) after the template publish (prompt 002). Read-only on the tenant: app_revisions, app_list, context_graph, context_roles, context_screens, context_entities, env_list, env_app, publish_status, app_logs.
## Files
| File | What it is |
|---|---|
| 1.xre | Graph of revision 1, saved after the template publish. Header: revision 1, latest revision 1, has_more false, page 1, blocks xre, xre_version 3.1. 3,013,687 bytes. It is the baseline for the data publish. |
| (none) | No before-graph and no .diff file: there was no earlier revision |
## Revisions in between
None. `app_revisions` (detailed) lists one revision: 1, 2026-11-27T20:52:28.796812Z, modelDigest `<REVISION_DIGEST_1>`. Before the publish, `app_revisions` for the key answered `OS-APPS-40401 Asset not found` (`revisions_rejected`), and `app_info` answered 404, so no revision existed to save as a baseline.
## Summary check (before publish)
Done after the creation turn (prompt 001, run `<RUN_KEY_1>`) and before the publish was confirmed. Mentor said it created the web app `Asset Checkout` in the portfolio given, from the standard web app template, with "the default layouts, menu blocks and login/user actions", that it was a draft and not deployed, and that it did nothing else. Its pending model changes event listed the new asset with an empty `changes` list. This matches prompt 001 on name, template and "do nothing else", and nothing mentioned Checkout, Checkout_List or Checkout_Create. Limits: Mentor did not repeat the portfolio key, the app could not be read before its first publish, and neither the summary nor the pending changes listed the template's elements. The run reported 0 validation errors and 18 warnings, with no messages listed. Nothing was wrong, so no correction was sent to Mentor.
## Result
No earlier revision, so no comparison and no `graphdiff.py` run.
Publish outcome: prompt 002, run `<RUN_KEY_2>`, `publishSucceeded` revision 1. Publication key `<PUBLICATION_KEY_1>`: `publish_status` says Finished, outcome success, application revision 1. `env_app` for the Development environment (`<ENV_KEY>`) says revision 1, deployment key `<PUBLICATION_KEY_1>`, deployed 2026-11-27T20:52:29.24Z, URL https://your-tenant-dev.outsystems.app/AssetCheckout. Mentor said (attributed to Mentor) it could not confirm the stage from its side. The tenant's `env_list` shows one environment, Development.
## In scope
Nothing to compare. For AC-17, the contents of the app as published, read from 1.xre by script (nothing was read into the chat as a whole) and from the context lookups:
- App element: `IESpace` AssetCheckout. One role: `IRole` AssetCheckout (key `<OBJECT_KEY_1>`).
- UI flows (4): Common, Emails, Layouts, MainFlow. Screens (6): ChangePassword, InvalidPermissions, Login, RecoverPasswordRequest, RecoverPasswordReset, UserProfile. Blocks (8): ApplicationTitle, Layout, LayoutBlank, LayoutSideMenu, LayoutTopMenu, Menu, MenuIcon, UserInfo. Server actions (3): SendChangeEmail, SendResetPasswordEmail, UpdateUser. Client actions (5): DoLogin, DoLogout, SendChangeEmail, SendResetPasswordEmail, UpdateUser. References: 4. Site properties: 2. Resources: 3. Images: 2.
- Entities: none. `context_entities` returned 0 owned entities, and the graph has no `IEntity`, `IStaticEntity` or `ITimer` element.
- Screen access (context_screens, `anonymousAccess`): Login, RecoverPasswordRequest, RecoverPasswordReset and InvalidPermissions are true (Everyone). UserProfile and ChangePassword are false (login required).
- No element named Checkout, Checkout_List or Checkout_Create. The only container elements that mention "checkout" carry the app name AssetCheckout.
## Out of scope
None found. There was no scope for this publish.
## Summary vs graph diff
Nothing could be compared, because there is no earlier graph. 1.xre contains elements that match what Mentor said: layouts (the Layouts UI flow and the Layout, LayoutBlank, LayoutSideMenu and LayoutTopMenu blocks), menu blocks (Menu, MenuIcon), a Login screen, and login and user actions (DoLogin, DoLogout, UpdateUser). The graph cannot show that the template is untouched. That is the limit of this publish. Inference: the app is as the standard template creates it, because the run reported no pending changes and said it did nothing else.
## Log check
Window start is the publish time, 2026-11-27T20:52:28Z (revision 1 at 20:52:28.8Z).
### Before use
Window 2026-11-27T20:52:28Z to 20:55:22Z, about 2 min 54 s, shorter than the 30 minutes aimed at. Stage Development, severities Debug, Information, Warning and Error, limit 1000. 0 entries at any severity, so none grouped by writing element, and no error or warning. Nobody had opened the app in the window, so none of its elements ran. No entries is not proof the app works.
### After use
Taken in task 3.3, just before the data baseline step, as planned. Window 2026-11-27T20:52:28Z to about 21:02:30Z, about 10 minutes since the publish. Stage Development, severities Debug, Information, Warning and Error, limit 1000. 0 entries at any severity, so none grouped by writing element, and no error or warning. The template publish changed no screen of ours, so no screen existed to use, and nobody opened the app. The only activity in the window was the Mentor session editing the data model (prompt 003), which is not published and does not run the app. Read side by side with "Before use": 0 entries then, 0 now. No entries is not proof the app works, and the browser checks still apply.
## Decision
Accepted by MdG, 2026-11-28.
