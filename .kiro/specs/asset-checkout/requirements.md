# Requirements Document
## Introduction
Asset Checkout is a small Reactive Web app where staff record which item they borrowed and when it is due back. It has one entity, two screens and one role (Staff). It is the app Asset Checkout on the ODC tenant (Personal Edition, Development stage only), built by Kiro through the OutSystems MCP. The build has three publishes: the untouched template first, then the data model, then the screens.
## Glossary
- **Checkout**: One record of a borrowed item. Attributes:
  - AssetName: Text, length 100, mandatory.
  - DueDate: Date, mandatory.
  - CreatedOn: Date Time, not mandatory. Set to the current date and time when the record is saved.
  - Id: the entity's automatic identifier. No foreign keys.
- **Staff**: The only role in the app. A signed-in user with this role can open both screens.
- **Checkout_List**: Screen that lists Checkout records, newest first, with a search box for asset name.
- **Checkout_Create**: Screen with the fields AssetName and DueDate and a Save button.
## Requirements
### Requirement 1: Checkout data model
**User Story:** As a staff member, I want each borrowed item stored with its due date, so that I can see what is out and when it is due back.
#### Acceptance Criteria
1. AC-01 (Entity shape): Given the data publish is done, When the Checkout entity is inspected, Then it has AssetName (Text 100, mandatory), DueDate (Date, mandatory) and CreatedOn (Date Time), and no other attributes besides the automatic Id.
   - Check by hand: open the app's data model in ODC Studio or read it through the MCP. Confirm the three attributes, their types, the length 100 and the two mandatory flags.
2. AC-02 (Created on save): Given a Checkout is saved from Checkout_Create, When the record is read back, Then CreatedOn holds the date and time of the save.
   - Check by hand: save "Projector P-100" due in 7 days. Open it in Checkout_List and confirm CreatedOn is today and the time is within a few minutes of now.
### Requirement 2: Staff-only access
**User Story:** As the app owner, I want only staff to use the app, so that nobody else can see or add checkouts.
#### Acceptance Criteria
1. AC-03 (One role): Given the screens publish is done, When the app's roles are listed, Then Staff exists and no other role is defined by this spec.
   - Check by hand: open the app's roles. Confirm Staff is the only role this spec created.
2. AC-04 (Staff can open): Given a user signed in with the Staff role, When the user opens Checkout_List and Checkout_Create, Then both screens load.
   - Check by hand: sign in with a test account that has Staff. Open both screens.
3. AC-05 (Others blocked): Given a signed-in user without the Staff role, or a user who is not signed in, When the user opens either screen by its address, Then the screen does not load and either the user is sent to sign in and no Checkout data is shown, or the user is shown a no-access message and no Checkout data is shown.
   - Check by hand: use a separate account with no Staff role, then a private window with no sign-in. Try both screen addresses. In each case confirm the screen does not load and no Checkout record is visible.
### Requirement 3: Checkout list
**User Story:** As a staff member, I want to see the newest checkouts first and search by asset name, so that I can find an item quickly.
#### Acceptance Criteria
1. AC-06 (Newest first): Given several Checkout records exist, When Checkout_List loads with an empty search box, Then every record is shown, ordered by CreatedOn with the newest at the top.
   - Check by hand: save "Projector P-100", then "Laptop Demo-A", then "Camera Kit-7". The list order is Camera Kit-7, Laptop Demo-A, Projector P-100.
2. AC-07 (Columns): Given Checkout_List shows records, When a row is read, Then it shows AssetName, DueDate and CreatedOn.
   - Check by hand: compare one row with the values entered on Checkout_Create.
3. AC-08 (Search by name): Given records exist, When the user types part of an asset name in the search box and searches, Then only records whose AssetName contains that text are shown, ignoring upper and lower case, still newest first.
   - Check by hand: with the three records above, search "laptop" and see only Laptop Demo-A. Search "P-1" and see only Projector P-100. Search "zzz" and see an empty list.
4. AC-09 (Clear search): Given a search is applied, When the user clears the search box and searches again, Then all records are shown again.
   - Check by hand: clear the box after AC-08 and confirm all three records return.
5. AC-10 (Go to create): Given Checkout_List is open, When the user selects the create action, Then Checkout_Create opens.
   - Check by hand: select the create action on the list and confirm Checkout_Create loads.
### Requirement 4: Create a checkout
**User Story:** As a staff member, I want to record a borrowed item and its due date, so that the return date is on file.
#### Acceptance Criteria
1. AC-11 (Save): Given AssetName and DueDate are filled in with valid values, When the user selects Save, Then a Checkout is stored and the user returns to Checkout_List, where the new record appears at the top.
   - Check by hand: enter "Camera Kit-7" and a due date 3 days ahead, then Save. Confirm the list opens with Camera Kit-7 first.
2. AC-12 (Mandatory fields): Given AssetName or DueDate is empty, When the user selects Save, Then nothing is stored and a message shows next to each empty field.
   - Check by hand: Save with both empty, then with only AssetName, then with only DueDate. Confirm no new row appears in the list and a message shows each time.
3. AC-13 (Length limit): Given AssetName is longer than 100 characters, When the user tries to enter or save it, Then the text is cut or refused at 100 characters, and no record with a longer name is stored.
   - Check by hand: paste 101 characters of "A". Confirm a record is not stored with 101 characters.
### Requirement 5: Delivery in three publishes
**User Story:** As the app owner, I want the untouched template published first, then the data model, then the screens, so that each publish has a baseline and each step can be checked on its own.
#### Acceptance Criteria
1. AC-14 (Data publish): Given the data publish is done, When the app is inspected, Then the Checkout entity exists, and neither Checkout_List nor Checkout_Create exists.
   - Check by hand: read the app through the MCP after the data publish. Confirm the Checkout entity is there and that Checkout_List and Checkout_Create are not.
2. AC-15 (Screens publish): Given the screens publish is done, When the app is inspected, Then Checkout_List and Checkout_Create exist, and the Checkout entity is unchanged.
   - Check by hand: read the app after the screens publish. Confirm both screens exist and the Checkout entity still matches AC-01. Then run AC-04 to AC-13.
3. AC-16 (Development only): Given the template, data and screens publishes are done, When the app's deployments are checked, Then the app is deployed to Development only.
   - Check by hand: open the app's deployments in ODC Portal. Confirm no Test or Production revision.
4. AC-17 (Template publish): Given the app has been created from the standard template, When the template publish is done, Then the app has a published revision, and the Checkout entity, Checkout_List and Checkout_Create do not exist yet. This publish comes first. It is numbered last to keep AC-01 to AC-16 unchanged.
   - Check by hand: read the app through the MCP after the template publish. Confirm a published revision exists and that Checkout, Checkout_List and Checkout_Create are not there.
## Verification
Graph diff: yes
Log check: yes
## Notes
- Sample data is made up. No real people, phone numbers or addresses.
- Mobile apps and custom code (C#, External Logic) are out of scope unless the project steering says otherwise.
- Approved assumptions:
  1. CreatedOn is set automatically on save.
  2. Search matches part of the name and ignores case.
  3. AC-05 accepts either behaviour: a redirect to sign-in, or a no-access message. In both, no Checkout data is shown.
  4. Out of scope: editing or deleting a Checkout, marking an item returned, overdue highlighting, checking that DueDate is in the future, paging or a record limit on the list, and any role other than Staff.
- Test data: test records are entered through Checkout_Create during the browser checks. There is no bootstrap or seed data. Any test data is made up.
- Every tenant write and every publish needs the user's confirmation first. Only Asset Checkout is touched.
