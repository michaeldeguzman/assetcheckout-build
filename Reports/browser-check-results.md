# Browser check results: Asset Checkout

Run date: 2026-11-28. Run by Claude in Chrome. The user signed in personally with each test account. Browser time zone: Australia/Melbourne.

Status: all checks run. All acceptance criteria AC-02 and AC-04 to AC-13 passed on revision 4.

## History of this run
- First pass on revision 3, Check 3 Case A failed (Save with both fields empty went to Checkout_List with no message; nothing stored). Stopped per rule 5. Fixed in revision 4 (intervention I-1).
- Re-run from Check 3 on revision 4. Checks 0 to 2 were from the first pass on revision 3; revision 4 changed only Checkout_Create's Save action, so they were not repeated.

## Results
AC-04 | passed | 01-02 | Checkout_List and Checkout_Create both load for the Staff account (revision 3)
AC-10 | passed | 01 | New checkout on the list opens Checkout_Create (revision 3)
AC-12 | passed | 01-04 | Revision 4. Case A: "This field is required." under Asset name and "Enter a valid date." under Due date, stayed on Checkout_Create. Case B: "Enter a valid date." under Due date only. Case C: "This field is required." under Asset name only. List still 0 rows. (Revision 3 Case A failed, see History.)
AC-11 | passed | 01-06 | Each save returned to Checkout_List with the new record first; last save shows Camera Kit-7 first
AC-02 | passed | 01-06 | All three CreatedOn values in the same minute as T-save (list shows hours and minutes)
AC-06 | passed | 01 | Order from the top: Camera Kit-7, Laptop Demo-A, Projector P-100
AC-07 | passed | 01-02 | Columns Asset name, Due date, Created on; values match what was entered
AC-08 | passed | 01-05 | laptop, P-1, LAPTOP, a, zzz all gave exactly the expected rows; the list updates as you type (no Search button)
AC-09 | passed | 01 | Clearing the box shows all three records in order
AC-13 | passed | 01-03 | The field accepted only 100 characters (maxlength 100); saved; the top row's AssetName is exactly 100 "A"
AC-05 | passed | 01-02 | Not signed in: both addresses redirected to Login, no records visible. Signed in without Staff: both addresses redirected to InvalidPermissions ("You don't have the necessary permission to see this screen."), no records, no form inputs.

## Deviations in Check 9
- Not signed in: done in the same tab after sign-out, not in a private window.
- Account without Staff: no separate No-Staff test account with a local password was available. The user's own account, which has no Staff role, signed in through "Continue with OutSystems Community". The rule against that option exists to stop a reused session hiding a missing role on the Staff test; for this case the account has no Staff role, so it tests the block. Recorded as a deviation from browser-checks.md.
- Earlier on revision 3 the same account had also been blocked on Checkout_List (InvalidPermissions). Revision 4 changed only the Save action of Checkout_Create.

## Details
- Check 0 row count: 0.
- Check 4, T-save and CreatedOn (Australia/Melbourne):
  - Projector P-100: T-save 2026-11-28 16:28:49 GMT+1100; CreatedOn shown 2026-11-28 16:28; same minute.
  - Laptop Demo-A: T-save 2026-11-28 16:29:15 GMT+1100; CreatedOn shown 2026-11-28 16:29; same minute.
  - Camera Kit-7: T-save 2026-11-28 16:29:42 GMT+1100; CreatedOn shown 2026-11-28 16:29; same minute.
- Check 5 DueDate values: Camera Kit-7 2026-12-01, Laptop Demo-A 2026-12-03, Projector P-100 2026-12-05. CreatedOn values as above.
- Check 8: 101 characters typed, field held 100. Saved record AssetName length 100. A 100-character record stays in the list (no delete in this app).
- Counts on revision 4 so far: page loads 9, searches 6 (including the clear), saves 4 successful, 3 rejected by the form.
- Every result was read twice, 3 seconds apart, after loading settled, and both reads matched. The empty-list reads in Checks 3 and 6 were read three times.

## Screenshot log
Screenshots were taken of the content area only (no user menu). Claude in Chrome did not report a saved file path for any shot, so the files may not be on disk. If they are missing, the text results above stand on their own.

2026-11-28-start-state | 01 | list-before-any-record | Check 0 step 3
2026-11-28-AC-04-staff-can-open | 01 | list-loaded | Check 1 step 1 (same view as Check 0)
2026-11-28-AC-04-staff-can-open | 02 | create-loaded | Check 1 step 2
2026-11-28-AC-10-go-to-create | 01 | after-create-action | Check 2 step 2
2026-11-28-AC-12-mandatory-fields | 01 | both-empty | Check 3 step 1, revision 4 (the revision 3 shot showed Checkout_List)
2026-11-28-AC-12-mandatory-fields | 02 | only-assetname | Check 3 step 2
2026-11-28-AC-12-mandatory-fields | 03 | only-duedate | Check 3 step 3
2026-11-28-AC-12-mandatory-fields | 04 | list-unchanged | not taken; checked by text (0 rows, two reads)
2026-11-28-AC-11-AC-02-save | 01 | projector-filled | Check 4
2026-11-28-AC-11-AC-02-save | 02 | projector-list-after-save | Check 4
2026-11-28-AC-11-AC-02-save | 03 | laptop-filled | Check 4
2026-11-28-AC-11-AC-02-save | 04 | laptop-list-after-save | Check 4
2026-11-28-AC-11-AC-02-save | 05 | camera-filled | Check 4
2026-11-28-AC-11-AC-02-save | 06 | camera-list-after-save | Check 4
2026-11-28-AC-06-AC-07-order-columns | 01 | list-order | Check 5 (also serves as 02-row-columns)
2026-11-28-AC-08-search | 01 | search-laptop | Check 6
2026-11-28-AC-08-search | 02 | search-p-1 | Check 6
2026-11-28-AC-08-search | 03 | search-laptop-upper | Check 6
2026-11-28-AC-08-search | 04 | search-a | Check 6
2026-11-28-AC-08-search | 05 | search-zzz | Check 6
2026-11-28-AC-09-clear-search | 01 | search-cleared | Check 7
2026-11-28-AC-13-length-limit | 01 | after-paste | Check 8
2026-11-28-AC-13-length-limit | 02 | after-save | Check 8 (list after save; also serves as 03-list-after)
2026-11-28-AC-05-others-blocked | 01 | private-list-and-create | Check 9b, signed out: Login page (one shot for both addresses)
2026-11-28-AC-05-others-blocked | - | nostaff-list, nostaff-create | not saved: shows user details (user name in the header). Seen as text: InvalidPermissions for both.
