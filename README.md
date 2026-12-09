# crm-build
I've had the opportunity to build a CRM tool over the past few months, and here is a version with fake data to hide client data. This version is a snapshot on November 1, 2026, to prevent the need for new data upload over time.

There are three databases tracking various datapoints:
* Membership Payments - This database contains a list of members, the months when they were active, the payment amounts, and more. All the members and payment dates listed here are fake.
* Luma Events - This database contains a list of events hosted by my company, and which members attended each event. All the events listed here are fake.
* Ramp Payments - Each member is given a debit card for $60 at the start of their payment cycle that works only at our partner venues. This database details each of the debit card transactions at our partner locations. All the partner locations listed here are fake.

Membership Payments includes the following tables:
* Months Active - This indicates the months in which a given member is counted as active. If payment was received on the final day of the month, they are still counted as active for that month, not the next.
* Stripe Payments - This includes a list of all payments received. It also indicates whether or not they were refunded and how many months were received, etc.
* Active Member List - This indicates whether a member is currently active or expired, and when their membership will/did expire.
* Individual Tenure - This tracks the months in which a member is considered active and their cumulative sum of months of membership.
* Retention by Month - This tracks retention rates from month to month and how many members leave each month.
* Retention by Cohort - This tracks retention for each starting cohort month. For example, there were 27 members in the July 2026 Cohort at its outset, but only 24 remained in August 2026.
* Various Stats - This lists a variety of statistics measuring success, relevant for sharing with investors and others, such as MRR, predicted LTV, etc.
* Tenure Stats - This lists the counts of tenure for each month. For example, there were 13 members who were in their first month of membership as of 2/26, while there were 21 members who were in their second month of membership at the same time.
* Cohort Retention Stats - This also tracks cohort retention by starting cohort month, but it tracks the percentage of the cohort that was still active for a given month.

Luma Events includes the following tables:
* Luma Events List - This contains a list of ~150 fake events between October 2025 and October 2026.
* Luma Event Registrations - This contains a list of client emails and the events they have signed up for. If a member was considered active when a given event occurred, they received an invite.
* Signup Data - This details how many events and which ones each member has attended.
* Event Stats - This lists how many members signed up for each event, and the percentage of active members who were in attendance.

Ramp Payments includes the following tables:
* Users - Contains the email, first name, and last name of each member.
* Cards - Contains the names and card issuing date for each member.
* Transactions - This details each transaction that a member has made at one of the fake partner venues and the amount they spent.
* User Spending by Month - This details how much each member spent during a given month of their membership. This starts from the time of their membership payment and ends exactly one month later.
