# User Flows

## Donor
1. Donor fills out food donation form and clicks `Donate`
    1. If the donor is signed in, the donor is redirected to the landing page and is done with the submission process
    2. If the donor isn't signed in, modal opens to prompt user to create an account    
        1. If donor creates an account, take them to a second page where they can fill out additional information about their profile
        2. If donor doesn't create an account, donor is redirected to the landing page and is done with the submission process
3. Once a coordinator matches this donor with a recipient and a shifter is available to make the delivery, donor receives an email notifying them that a shifter will come to pick their food up.
4. When the shifter picks up the food, an email will be sent to the donor asking them to confirm that the food was picked up


## Recipient
1. Recipient fills out recipient registration form
2. When a new food donation is submitted, the recipient is notified via email. If the recipient is interested in getting this donation, they click the link in the email.
3. Once a coordinator matches this recipient with a donor and a shifter is available to make the trip, the recipient receives an email notifying them that a shifter will come to drop off the food
4. When the shifter drops off the food, an email will be sent to the recipient asking them to confirm that the food was dropped off
5. We eatin today fam


## Coordinator
1. (This first step is a maybe) Whenever a recipient expresses interest in receiving a particular donation, the coordinator is notified via email so that they know when they need to check the coordinator dashboard.
2. For a given donation and its interested recipients, the coordinator chooses the best donor-recipient match (based on distance, travel time, etc.)


## Shifter (aka Driver aka Volunteer)
1. Whenever a coordinator matches a donor-recipient pair, all shifters are notified via email that there is a new food delivery that needs to be made.
2. If the shifter can make this delivery, they click the link in the email to confirm.
3. The shifter drives to the donor's location and pick up the food. They click 'Confirm Pickup' (on the app? or an email link?).
4. The shifter drives to the recipient's location and drops off the food. They click 'Confirm Delivery (on the app? or an email link?)


## Issues
* How do we handle recipients who mark that they can pick up the food directly from the donor?
* Should the shifter interact with the web app at all while driving? Or should they just have the relevant links in an email? Should we send them emails corresponding to each step (e.g. Sending them an email with a 'Confirm Delivery' link once they click the 'Confirm Pickup' link)?
