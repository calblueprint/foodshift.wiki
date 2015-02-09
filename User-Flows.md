# User Flows

## Donor
1. Donor opens opens food donation form.  They are prompted to sign in if they are a recurring donor:
  1. If the donor signs in, the donor is redirected to the food donation form, but it is prepopulated with as much data as possible.  We want to encourage them to sign in if they have an account!
  2. If the donor does not sign in, they can fill out the food form and a modal opens to ask user to create an account, or sign in.
    1. If donor creates an account, take them to a second page where they can fill out additional information about their profile, and they'll be redirected to their profile page.
    2. If donor signs in, the submitted form data is registered to their account (so it shows up on their profile page), and they are redirected to their profile page.
    3. If donor doesn't create an account, donor is redirected to the landing page and is done with the submission process
2. Once a coordinator matches this donor with a recipient and a shifter is available to make the delivery, donor receives an email notifying them that a shifter will come to pick their food up.
3. When the shifter picks up the food, an email will be sent to the donor asking them to confirm that the food was picked up.
4. Donor confirms that food was picked up (email has a link to toggle some boolean on their profile page).


## Recipient
1. Recipient fills out recipient registration form.
2. When a new food donation is submitted, the recipient is notified via email. If the recipient is interested in getting this donation, they click the link in the email.
3. Once a coordinator matches this recipient with a donor and a shifter is available to make the trip, the recipient receives an email notifying them that a shifter will come to drop off the food
4. When the shifter drops off the food, an email will be sent to the recipient asking them to confirm that the food was dropped off
5. makin' cheddar doe!! [](http://www.leeners.com/_img/prod/516x258/cheesegroup.jpg)


## Coordinator
1. Whenever a recipient expresses interest in receiving a particular donation, the coordinator is notified via email so that they know when they need to check the coordinator dashboard. (This first step is a maybe; depends on number of coordinators, how active they are, etc)
2. For a given donation and its interested recipients, the coordinator chooses the best donor-recipient match (based on distance, travel time, etc.)


## Shifter (aka Driver aka Volunteer)
1. Whenever a coordinator matches a donor-recipient pair, all shifters are notified via email that there is a new food delivery that needs to be made.
2. If the shifter can make this delivery, they click the link in the email to confirm.
3. The shifter drives to the donor's location and pick up the food. They click 'Confirm Pickup' (on their dashboard on the website, or via email).
4. The shifter drives to the recipient's location and drops off the food. They click 'Confirm Delivery (on their dashboard on the website, or via email)


## Issues
* How do we handle recipients who mark that they can pick up the food directly from the donor?
* Should the shifter interact with the web app at all while driving? Or should they just have the relevant links in an email? Should we send them emails corresponding to each step (e.g. Sending them an email with a 'Confirm Delivery' link once they click the 'Confirm Pickup' link)?
  * I think that in general, all the email interactions should be basically links to doing things on the website.  So we can choose to send an email with "Confirm Delivery" but it will just be some sort of request sent to the website which triggers the "Confirm Delivery" action. - Jason