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
