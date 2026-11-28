# Browser checks: Asset Checkout (AC-04 to AC-13)

Status: approved with changes. Screen addresses filled in on 2026-11-28 after the screens publish (revision 3). Test accounts are ready. Not yet run.

These checks are run by Claude in Chrome against the Development stage of Asset Checkout after the screens publish. The results go in `Reports/browser-check-results.md`.

AC-02 (CreatedOn set on save) is checked inside Check 4, together with AC-11.

## Before you start

| Item | Value |
|---|---|
| Checkout_List address | `https://your-tenant-dev.outsystems.app/AssetCheckout/Checkout_List` |
| Checkout_Create address | `https://your-tenant-dev.outsystems.app/AssetCheckout/Checkout_Create` |
| Staff account | Test account that has the Staff role. Called "the Staff account" below. |
| No-Staff account | Test account that has no role. Called "the No-Staff account" below. |
| Run date | `<date>` in the form `YYYY-MM-DD`. Use the same date in every screenshot folder of one run. |

Made-up records used in these checks:

| AssetName | DueDate | Saved |
|---|---|---|
| Projector P-100 | 7 days after the run date | first |
| Laptop Demo-A | 5 days after the run date | second |
| Camera Kit-7 | 3 days after the run date | third |

## Rules for every check

1. **Sign-in is done by the user, personally.**
   - Never type, read, copy or store a password, one-time code or any other credential.
   - Sign in on the app's own sign-in page, with that account's own login.
   - Never choose "Continue with OutSystems Community". It reuses the account already signed in to outsystems.com and would hide a missing role.
   - When a step says "ask the user to sign in", stop and wait until the user says they are signed in.
2. **Read a result only after loading has settled.** An empty table and a table still loading can look the same.
   - After every page load, click or search, wait until no spinner, skeleton or "loading" text is visible.
   - Then read the page, wait 3 seconds, and read it again. Record the result only if both reads are identical.
   - If a list looks empty, apply the same two reads before calling it empty.
3. **Do not write personal details anywhere.**
   - No email, user name or other detail of either account in the results, in file names or in this folder. Call the accounts "the Staff account" and "the No-Staff account".
4. **Screenshots show the app content only.**
   - Capture the page content area, not the header or the user menu.
   - If a shot would show the signed-in user's details, do not save it. Write "not saved: shows user details" in the results and describe what was seen in text.
   - Claude in Chrome cannot save into the project folder. It takes each screenshot, in the order of the steps, and the user saves the files.
   - The user drops the files for each check into `Reports/screenshots/<date>-<check>/`. `<check>` is the folder name given in each check below. The file names the user gives them do not matter.
   - Kiro then numbers them `NN-short-description.png`, with NN counting from 01 in the order taken, using the names listed in each check.
   - To make that possible, Claude in Chrome lists the shots it took for each check, in order, in the results file ("Screenshot log" below). Kiro compares the count of files in each folder with that list. If the counts differ, Kiro stops and asks. It does not guess.
   - In the steps below, "Screenshot `NN-name.png`" means: take a screenshot at this step, and add it to the log as shot NN with that name.
5. **Stop on the first unexpected result.** Do not retry in a loop, do not try to fix the app, and do not edit anything in ODC. Write what was seen and ask the user.
6. **Use only the made-up records above.** The app has no edit or delete, so saved records stay. Do not enter any other names.

## Order of checks

The order matters. The list starts empty, and later checks need the three records from Check 4.

| # | Check | Account | Screenshot folder |
|---|---|---|---|
| 0 | Start state | Staff | `<date>-start-state` |
| 1 | AC-04 Staff can open | Staff | `<date>-AC-04-staff-can-open` |
| 2 | AC-10 Go to create | Staff | `<date>-AC-10-go-to-create` |
| 3 | AC-12 Mandatory fields | Staff | `<date>-AC-12-mandatory-fields` |
| 4 | AC-11 Save, AC-02 Created on save | Staff | `<date>-AC-11-AC-02-save` |
| 5 | AC-06 and AC-07 Newest first, columns | Staff | `<date>-AC-06-AC-07-order-columns` |
| 6 | AC-08 Search by name | Staff | `<date>-AC-08-search` |
| 7 | AC-09 Clear search | Staff | `<date>-AC-09-clear-search` |
| 8 | AC-13 Length limit | Staff | `<date>-AC-13-length-limit` |
| 9 | AC-05 Others blocked | No-Staff, then no sign-in | `<date>-AC-05-others-blocked` |

## Check 0: Start state

Purpose: the expected positions in later checks assume the list holds none of this run's records.

1. Ask the user to sign in with the Staff account, personally, in this browser window. Wait for the user to confirm.
2. Open `https://your-tenant-dev.outsystems.app/AssetCheckout/Checkout_List`. Wait until loading has settled (rule 2).
3. Count the rows. Screenshot `01-list-before-any-record.png`.
4. **Expected:** the list shows no rows, or only rows the user lists as left over from an earlier run. If there are other rows, stop and ask the user. Note the count in the results.

## Check 1: AC-04 Staff can open

Signed in as the Staff account.

1. Open `https://your-tenant-dev.outsystems.app/AssetCheckout/Checkout_List`. Wait until loading has settled. **Expected:** Checkout_List loads, with a search box and the create action visible. No sign-in page, no error and no no-access message. Screenshot `01-list-loaded.png`.
2. Open `https://your-tenant-dev.outsystems.app/AssetCheckout/Checkout_Create`. Wait until loading has settled. **Expected:** Checkout_Create loads with the AssetName and DueDate fields and a Save button. Screenshot `02-create-loaded.png`.
3. **Result:** passed when both screens load as described. Failed otherwise.

## Check 2: AC-10 Go to create

Signed in as the Staff account.

1. Open `https://your-tenant-dev.outsystems.app/AssetCheckout/Checkout_List`. Wait until loading has settled.
2. Select the create action on the list. Wait until loading has settled. Screenshot `01-after-create-action.png`.
3. **Expected:** Checkout_Create opens (AssetName and DueDate fields and a Save button visible).
4. **Result:** passed when Checkout_Create loads from the action.

## Check 3: AC-12 Mandatory fields

Signed in as the Staff account. The list should still have the Check 0 row count, because nothing has been saved yet.

Each case starts on Checkout_Create with both fields empty. Reload the screen between cases.

1. **Case A, both empty.** Select Save. Wait until loading has settled. **Expected:** nothing is stored, and a message shows next to AssetName and a message shows next to DueDate. Screenshot `01-both-empty.png`.
2. **Case B, only AssetName filled.** Reload `https://your-tenant-dev.outsystems.app/AssetCheckout/Checkout_Create`. Enter `Projector P-100` in AssetName, leave DueDate empty, select Save. **Expected:** nothing is stored, and a message shows next to DueDate. Screenshot `02-only-assetname.png`.
3. **Case C, only DueDate filled.** Reload `https://your-tenant-dev.outsystems.app/AssetCheckout/Checkout_Create`. Leave AssetName empty, enter a due date 7 days after the run date, select Save. **Expected:** nothing is stored, and a message shows next to AssetName. Screenshot `03-only-duedate.png`.
4. Open `https://your-tenant-dev.outsystems.app/AssetCheckout/Checkout_List`. Wait until loading has settled, using the two reads in rule 2. **Expected:** the row count is the same as in Check 0. Screenshot `04-list-unchanged.png`.
5. **Result:** passed when all three cases show a message next to each empty field, stay on the screen without leaving it for the list, and the list is unchanged. Failed if a row was added or a message is missing.

## Check 4: AC-11 Save and AC-02 Created on save

Signed in as the Staff account. Save the three records one at a time, in this order. Wait at least 5 seconds after each save before starting the next, so that CreatedOn differs.

For each record in turn (Projector P-100, then Laptop Demo-A, then Camera Kit-7):

1. Open `https://your-tenant-dev.outsystems.app/AssetCheckout/Checkout_Create` and wait until loading has settled.
2. Enter the AssetName and the DueDate from the table in "Before you start". Screenshot `NN-<record>-filled.png`.
3. **Record the local time just before Save.** Read the browser's current local date and time (for example with `new Date().toString()` on the page) as late as possible, then select Save straight away. Write the time, to the second, in the results as `T-save` for this record. Also write the browser's time zone name as shown by that call.
4. Select Save. Wait until loading has settled (rule 2).
5. **AC-11 expected:** the user returns to Checkout_List, and the record just saved is the first row. Screenshot `NN-<record>-list-after-save.png`.
6. **AC-02 expected:** read the CreatedOn of that first row from the page text, after loading has settled. It holds today's date, and its time is within one minute of `T-save`.
   - If the list shows seconds, the difference must be 60 seconds or less.
   - If it shows only hours and minutes, the shown minute must be the same minute as `T-save` or the next one.
   - If CreatedOn differs from `T-save` by a whole number of hours, or by more than a minute in any other way, do not mark it passed. Write both values and the time zone, and stop. A whole-hour difference means CreatedOn is shown in a different time zone from the browser, which the user needs to decide on.
   - Write the CreatedOn text as shown, and the difference in seconds or minutes, in the results.

Use these file names, in this order:

| Step | File |
|---|---|
| Projector P-100 filled | `01-projector-filled.png` |
| After saving Projector P-100 | `02-projector-list-after-save.png` |
| Laptop Demo-A filled | `03-laptop-filled.png` |
| After saving Laptop Demo-A | `04-laptop-list-after-save.png` |
| Camera Kit-7 filled | `05-camera-filled.png` |
| After saving Camera Kit-7 | `06-camera-list-after-save.png` |

**Result for AC-11:** passed when every save returns to the list and shows the new record at the top. The last one is the check from the spec: Camera Kit-7 first.

**Result for AC-02:** passed when all three rows have a CreatedOn within one minute of their own `T-save`. Failed if any row is outside that, or CreatedOn is empty.

## Check 5: AC-06 and AC-07 Newest first, columns

Signed in as the Staff account.

1. Open `https://your-tenant-dev.outsystems.app/AssetCheckout/Checkout_List` and reload it. Leave the search box empty. Wait until loading has settled (rule 2).
2. **AC-06 expected:** every record is shown, in this order from the top: Camera Kit-7, Laptop Demo-A, Projector P-100. Any rows left over from Check 0 are below them. Screenshot `01-list-order.png`.
3. **AC-07 expected:** each row shows AssetName, DueDate and CreatedOn. Compare each row with the values entered in Check 4:
   - AssetName and DueDate match what was entered.
   - CreatedOn shows the same values as were read in Check 4 (AC-02). The match to the save time is judged there, not here.
   - Write the three DueDate values and the three CreatedOn values, as text, in the results. Screenshot `02-row-columns.png`.
4. **Result:** AC-06 passed when the order is as expected. AC-07 passed when all three columns show for each row and the values match.

## Check 6: AC-08 Search by name

Signed in as the Staff account, on `https://your-tenant-dev.outsystems.app/AssetCheckout/Checkout_List`. For each term, type it in the search box, run the search, and wait until loading has settled (rule 2).

If there is no Search button, the list updates as you type. Wait for loading to settle before reading, using the two reads in rule 2. Read only after the last character is typed.

| Step | Search term | Expected rows, top to bottom | File |
|---|---|---|---|
| 1 | `laptop` | Laptop Demo-A only | `01-search-laptop.png` |
| 2 | `P-1` | Projector P-100 only | `02-search-p-1.png` |
| 3 | `LAPTOP` | Laptop Demo-A only (letter case ignored) | `03-search-laptop-upper.png` |
| 4 | `a` | Camera Kit-7, then Laptop Demo-A (newest first). Projector P-100 has no "a". | `04-search-a.png` |
| 5 | `zzz` | no rows | `05-search-zzz.png` |

For step 5, an empty list is the expected result, so apply rule 2 twice over: wait until no loading indicator shows, read, wait 3 seconds, read again, and only then call the list empty.

**Result:** passed when every step shows exactly the expected rows. Failed on any extra or missing row, or any wrong order.

## Check 7: AC-09 Clear search

Signed in as the Staff account, on `https://your-tenant-dev.outsystems.app/AssetCheckout/Checkout_List`, straight after Check 6.

1. Clear the search box so it is empty. Run the search again. If there is no Search button, the list updates as you clear the box, so wait for loading to settle before reading. Wait until loading has settled (rule 2).
2. **Expected:** all records are shown again, in the order Camera Kit-7, Laptop Demo-A, Projector P-100, with any Check 0 rows below. Screenshot `01-search-cleared.png`.
3. **Result:** passed when all three records return in that order.

## Check 8: AC-13 Length limit

Signed in as the Staff account. This runs after the list checks because a record may be stored, and it would appear at the top of the list.

The test text is 101 letters "A". Make it with `'A'.repeat(101)` if the tool can, or paste it from here:

`AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA`

1. Open `https://your-tenant-dev.outsystems.app/AssetCheckout/Checkout_Create` and wait until loading has settled.
2. Paste the 101 characters into AssetName. Read the field's value from the page, not from the picture, and count its characters. Write the count in the results. Screenshot `01-after-paste.png`.
3. **Expected:** the field holds at most 100 characters, or the entry is refused with a message.
4. Enter a due date 7 days after the run date and select Save. Wait until loading has settled (rule 2). Screenshot `02-after-save.png`.
5. Open `https://your-tenant-dev.outsystems.app/AssetCheckout/Checkout_List` and wait until loading has settled. Read the text of the top row from the page and count the characters of its AssetName. Screenshot `03-list-after.png`.
6. **Expected, one of these:**
   - The text was cut at 100, the save succeeded, and the top row's AssetName is exactly 100 "A". Passed.
   - The save was refused, and no new row exists. Passed.
7. **Failed** if any row's AssetName has 101 or more characters.
8. If a 100-character record was stored, say so in the results. It stays in the list.

## Check 9: AC-05 Others blocked

The three records from Check 4 exist now, so a leak would show their names. If any of the three names is visible in a blocked case, the check fails.

### 9a. Account without Staff

1. Ask the user to sign out of the Staff account, personally. Wait for the user to confirm.
2. Ask the user to sign in with the No-Staff account, personally, with its own login and not with "Continue with OutSystems Community". Wait for the user to confirm.
3. Type `https://your-tenant-dev.outsystems.app/AssetCheckout/Checkout_List` into the address bar. Wait until loading has settled (rule 2). Screenshot `01-nostaff-list.png`.
4. Type `https://your-tenant-dev.outsystems.app/AssetCheckout/Checkout_Create` into the address bar. Wait until loading has settled. Screenshot `02-nostaff-create.png`.
5. **Expected for each address:** the screen does not load, and either the user is sent to sign in, or a no-access message shows. None of Projector P-100, Laptop Demo-A or Camera Kit-7 is visible, and no table of Checkout records shows.
6. Ask the user to sign out of the No-Staff account.

### 9b. Not signed in

1. Open a new private window. It has no sign-in.
2. Type `https://your-tenant-dev.outsystems.app/AssetCheckout/Checkout_List` into the address bar. Wait until loading has settled (rule 2). Screenshot `03-private-list.png`.
3. Type `https://your-tenant-dev.outsystems.app/AssetCheckout/Checkout_Create` into the address bar. Wait until loading has settled. Screenshot `04-private-create.png`.
4. **Expected for each address:** same as 9a step 5.
5. Close the private window.

**Result:** passed when all four cases (two screens, two situations) show no Checkout screen and no Checkout data. Failed if any case loads either screen or shows any record.

## Results file

Write `Reports/browser-check-results.md` with one line per AC, in this form:

`AC-xx | passed / failed / not run | screenshot numbers, for example 01-03 | one-line note`

AC-02 gets its own line, from Check 4. AC-11 and AC-02 share the screenshot folder `<date>-AC-11-AC-02-save`.

Add under it, as text and without any personal detail:
- the run date,
- the row count from Check 0,
- for each of the three saves in Check 4: `T-save`, the CreatedOn text shown, the difference, and the browser's time zone name,
- the DueDate and CreatedOn values from Check 5,
- the character counts from Check 8,
- the number of page loads, searches and saves made, for the log check that follows.

### Screenshot log

For each check, list the shots taken in order, one per line, in this form:

`<check folder> | NN | name | step`

Example: `<date>-AC-04-staff-can-open | 01 | list-loaded | Check 1 step 1`

Also list any shot not saved because it showed user details. Kiro numbers the dropped files from this log.

## Open points

1. **Screen addresses.** The app's address is `https://your-tenant-dev.outsystems.app/AssetCheckout`, from the app info. The two screen addresses add the screen name to it. The graph shows no custom address on either screen (CustomURL false, no page name), so the screen name is the path. The app's default screen is Checkout_List, so the app address alone should open it. The first step of Check 1 confirms that the two addresses load. If either gives a not-found error, stop and ask.
2. **Leftover rows from Check 8.** A 100-character record may stay in the list. It is made-up data and cannot be deleted in this app.
