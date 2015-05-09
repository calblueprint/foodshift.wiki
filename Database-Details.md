The database consists of the following tables:
- Donations
- Interests
- Transactions
- Donor Profiles
- Recipient Profiles
- Users

There are 3 types of users: Donors, Recipients, and Coordinators.  The Donor/Recipient Profile tables just store associated information for a particular user.  There is no Coordinator Profile table because we don't store any useful information about Coordinators.

Donations are straightforward, Interests are objects indicating that a particular Recipient is interested in a Donation, and Transactions are objects that bind Donations and Recipients together more tightly, with delivered/pickup dates.  In the workflow, a Donation is posted by a donor, a recipient will express Interest through the email link, and when the coordinator matches them together, a Transaction is created.