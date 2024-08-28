# Use Case Diagram

![497D8A4A-D0F0-47A8-BDBA-4C871E8CF910_1_105_c](https://github.com/user-attachments/assets/b6e66f77-1148-4e46-a763-3187a6fe8628)

## Use Case Brief

* **Register Account** Allows a user to create a personal account on the platform. 
* **Register Company Account** Allows an entrepreneur to register a company account to create and manage fundraising blogs.
* **Login** Authenticates users to access their respective dashboards.
* **Browse Startup Blogs** Enables investors to view available startup blogs for potential investment.
* **Invest in Startup** Allows an investor to invest in a selected startup.
* **Track Investments** Enables investors to monitor their current investments.
* **View Investment History** Allows investors to review their past investments.
* **Create Fundraising Blog** Allows an entrepreneur to create a blog detailing their startup and fundraising needs.
* **Edit Blog** Enables an entrepreneur to modify an existing blog.
* **Submit Blog for Approval** Submits a blog for admin approval before it is published on the platform.
* **Monitor Blog Approval Status** Allows an entrepreneur to track the approval status of their blog.
* **View Funding Progress** Enables entrepreneurs to monitor the progress of their fundraising.
* **Review Submitted Blogs** Allows the admin to review blogs submitted by entrepreneurs.
* **Approve/Reject Blogs** Admin can approve or reject submitted blogs.
* **Request Blog Modifications** Enables the admin to request changes to a blog before approval.
* **Manage Users** Admin can manage users on the platform, including entrepreneurs and investors.

## Casual Use Case 

### Main Success Scenario

1. The investor selects a startup blog they are interested in from the list of available startups.
2. The system displays detailed information about the selected startup, including the current funding status.
3. The investor decides to invest and clicks the "Invest" button.
4. The system prompts the investor to enter the amount they wish to invest.
5. The investor enters the investment amount and confirms the transaction.
6. The system processes the transaction, deducting the investment amount from the investor's account.
7. The system updates the startup's funding progress to reflect the new investment.
8. The investor receives a confirmation message and can track their investment in the "Track Investments" section.

## Fully Dressed Use Case

### Stakeholders and Interests
* **Investor:** Wants to invest in promising startups and track their investment.
* **Entrepreneur:** Wants to secure funding for their startup.
* **Admin:** Ensures the investment process is secure and that startups meet the platform's criteria.

### Preconditions

* The investor is logged into their account.
* The investor has sufficient funds in their account.
* The investor has selected a startup blog to invest in.

### Postconditions

* The investment amount is deducted from the investor's account.
* The startup's funding progress is updated.
* The investment is recorded in the investor's investment history.

### Main Scenario

1. The investor logs into the platform.
2. The investor navigates to the "Browse Startup Blogs" section.
3. The investor selects a startup blog they are interested in.
4. The system displays detailed information about the selected startup.
5. The investor clicks on the "Invest" button.
6. The system prompts the investor to enter the investment amount.
7. The investor enters the amount and confirms the investment.
8. The system processes the investment transaction, deducting the specified amount from the investor’s account.
9. The system updates the startup's funding progress.
10. The system records the investment in the investor's investment history.
11. The system sends a confirmation notification to the investor.

### Extensions

* **Insufficient Funds:**
  * If the investor’s account does not have sufficient funds, the system displays an error message.
  * The transaction is canceled, and the investor is prompted to add funds to their account.
* **Startup Fully Funded:**
  * If the startup has already reached its funding goal, the system displays a notification that no further investments can be made.
  * The investor is redirected to the "Browse Startup Blogs" section to select another startup.

### Special Requirements

* The system must ensure that investment transactions are secure.
* The platform should provide real-time updates on funding progress.

### Frequency of Occurrence
* Regularly, depending on investor interest.

### Open Issues
* Consideration of investment refund policies in case of startup failure.
* Implementation of automated notifications for critical investment milestones.