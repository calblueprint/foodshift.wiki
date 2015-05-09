# User Flows

## Donor
1. Donor opens opens food donation form.  There are two states: signed in, or not signed in.
  1. If the donor is signed in, the food donation form is prepopulated with a lot of information.  This allows them to quickly check to make sure the information is correct (address, contact information, etc).  They submit the form, and the donation is posted under the signed in account.
  2. If the donor is not signed, they fill out the donation form and upon submission, the server looks to see if the email address already exists in the database.
    1.  If it does, then the modal prompts the user to sign into their existing account
    2.  If not, then the modal prompts the user to create a new account.

  The donation will be posted under whichever account is signed into.  All recipients and coordinators will then be notified that a new donation exists.

2. A recipient will then express interest in a donation, and a coordinator will then match the donation with an interested party.  When this happens, an email is sent to the donor and the recipient with each others' contact information, and they can arrange food transportation and transit.

3. When the food has been picked up and delivered, the coordinator can mark the transaction as such in the schedule dashboard, and the donation will be complete.


## Recipient
1. Recipient fills out recipient registration form.

2. When a new food donation is submitted, the recipient is notified via email. If the recipient is interested in getting this donation, they click the link in the email.

3. Once a coordinator matches this recipient with a donor, an email is sent to the donor and the recipient with each others' contact information, and they can arrange food transportation and transit.

4. When the food has been picked up and delivered, the coordinator can mark the transaction as such in the schedule dashboard, and the donation will be complete.


## Coordinator
1. Whenever a donation is posted, the coordinator is notified via email so that they know when they need to check the coordinator dashboard.

2. For a given donation and its interested recipients, the coordinator chooses the best donor-recipient match (based on distance, travel time, etc.)
