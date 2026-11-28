Fix one problem on the screen Checkout_Create of the Asset Checkout application, and change nothing else.

Problem: when the user selects Save with AssetName and DueDate both empty, the user leaves Checkout_Create and lands on Checkout_List, no message shows and nothing is stored. The two inputs have no Mandatory property set, and the Save button's built-in validation is set to Validate and Continue, so the Save action runs on an empty form.

Required behavior on Checkout_Create:
1. Set the Mandatory property to True on the input widget Input_AssetName and on the input widget Input_DueDate. If either label's text contains a literal *, remove it, so the label shows only the platform's marker once the input is mandatory. This is the only change allowed on the labels.
2. When the user selects Save and AssetName or DueDate is empty, the form is validated, a message shows next to each empty field, and the user stays on Checkout_Create. The Save action must not call CreateCheckoutRecord and must not go to Checkout_List.
3. To get point 2, set the Save button's built-in validation so that a validation error stops the Save action. If that setting cannot stop the action, add a check at the very start of the Save action that ends the action when the form is not valid, before CreateCheckoutRecord is called.
4. When both fields are valid, Save behaves exactly as it does now: it calls CreateCheckoutRecord, then goes to Checkout_List.
5. Keep the maximum length of Input_AssetName at 100.

If the input widgets do not offer a Mandatory property, change nothing and say so in your summary.

Change nothing else. Do not touch Checkout_List, the server action CreateCheckoutRecord, the Checkout entity, the Staff role, the role assignment of any screen, the Menu, the default screen, the Cancel button, the other widgets on Checkout_Create, or any template screen. Do not add a role, an entity, a timer or a Bootstrap action. Do not add any action beyond what point 3 allows.

Do NOT publish the app in this turn.

At the end, summarize exactly which properties and nodes you changed on Checkout_Create, and anything you could not do.
