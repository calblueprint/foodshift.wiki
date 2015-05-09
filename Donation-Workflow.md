There are two starting states: no user signed in, and user signed in.

### No user signed in

When a user visits the donate page, they fill in a bunch of information.  There is client-side validation that prevents the form from being submitted unless all the fields are filled out.  Afterwards, when the user hits submit, they are prompted to create a new Donor account, or to sign into an existing Donor account if the email address they provided already exists in the database.  Afterwards, they submit the new donation and it is stored under the account they either just created, or just signed into.

### User signed in

When a user visits the donate page, almost all the information will be pre-filled out, except for information regarding the actual donation.  This allows users to quickly check over and make sure everything is correct.  Afterwards, they submit the new donation and it is stored under the account they are signed into.