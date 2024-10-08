# Use case diagram
![image](https://github.com/user-attachments/assets/e3bfb9ae-dd9a-4c65-884d-bbb82c3de1ab)


# Breif Use cases
Investor:
- Register/Login: Register an account or log into the system.
- View & Search Fundraising campaign: Browse or search for available fundraising opportunities.
- View Company Details: Read details about specific companies.
- Invest in Companies: Select and invest in a company.
- Track Investments: Track the history of investments.
- View Portfolio: View overall investment portfolio.

Admin:
- Access Admin Control Panel: Access the control panel to manage fundraising and users.
- Manage Fundraising Campaign: Create, update, delete, and view fundraising campaigns.
- Manage Users: Oversee and manage user accounts.
- View Fundraising Statements: View detailed statements for each fundraising campaign, including user investments, timestamps, and amounts.
- View Statement Campaign: View statement campaign performance metrics to evaluate effectiveness

Company:
- Contact Admin: Contact the Admin to provide information and initiate a fundraising campaign.

***

### Use Case 1: Register/Login (Investor)

| **Section**            | **Description**                           |
|-------------------------|-------------------------------------------------------------------|
| **Primary Actor**        | Investor                                                          |
| **Goal**                 | Register an account or log into the system.                       |
| **Preconditions**        | - The Investor must have access to the internet. <br> - The system is online and operational. |
| **Main Success Scenario**| 1. The Investor accesses the registration/login page. <br> 2. The Investor provides their credentials (email and password) or chooses to register by providing the necessary details (name, email, password, etc.). <br> 3. If registering, the system validates the information and creates an account. <br> 4. If logging in, the system verifies the credentials. <br> 5. The system logs the Investor into their account. |
| **Postconditions**       | - The Investor is authenticated and gains access to the system. <br> - If a new account is created, the account details are stored in the system. |
| **Alternate Flows**      | - **Invalid Credentials (Login):** The system displays an error message if the credentials provided are incorrect, allowing the Investor to try again. <br> - **Duplicate Email (Registration):** If the email is already registered, the system prompts the user to log in instead or use a different email. |

### Use Case 2: View & Search Fundraising Campaign (Investor)

| **Section**            | **Description**                           |
|-------------------------|-------------------------------------------------------------------|
| **Primary Actor**        | Investor                                                          |
| **Goal**                 | Browse or search for available fundraising opportunities.        |
| **Preconditions**        | - The Investor must be logged into the system.                   |
| **Main Success Scenario**| 1. The Investor navigates to the fundraising campaigns section. <br> 2. The Investor browses through the available campaigns or uses search filters (e.g., industry, amount needed) to find specific campaigns. <br> 3. The Investor selects a campaign to view more details. |
| **Postconditions**       | - The Investor can see a list of fundraising campaigns that match their criteria. |
| **Alternate Flows**      | - **No Campaigns Found:** If no campaigns match the search criteria, the system displays a message indicating no results were found and suggests alternative search options. |

### Use Case 3: View Company Details (Investor)

| **Section**            | **Description**                           |
|-------------------------|-------------------------------------------------------------------|
| **Primary Actor**        | Investor                                                          |
| **Goal**                 | Read details about specific companies.                           |
| **Preconditions**        | - The Investor must be logged into the system. <br> - The Investor must have selected a fundraising campaign. |
| **Main Success Scenario**| 1. The Investor selects a company from a fundraising campaign. <br> 2. The system displays the company's profile, including its business model, financials, leadership team, and other relevant details. <br> 3. The Investor reads through the information provided. |
| **Postconditions**       | - The Investor is informed about the company’s background and financial details. |

### Use Case 4: Invest in Companies (Investor)

| **Section**            | **Description**                           |
|-------------------------|-------------------------------------------------------------------|
| **Primary Actor**        | Investor                                                          |
| **Goal**                 | Select and invest in a company.                                  |
| **Preconditions**        | - The Investor must be logged into the system. <br> - The Investor read company's information. |
| **Main Success Scenario**| 1. The Investor selects the desired fundraising campaign and enters the amount they wish to invest. <br> 2. The system displays the investment details for confirmation. <br> 3. The Investor confirms the investment. <br> 4. The system processes the investment, updating the Investor's account and the fundraising campaign details. |
| **Postconditions**       | - The investment is recorded. <br> - The fundraising campaign’s progress is updated. |
| **Alternate Flows**      | - **Investment Declined:** If the investment cannot be processed for any reason, the system displays an error message and suggests retrying or contacting support. |

### Use Case 5: Track Investments (Investor)

| **Section**            | **Description**                           |
|-------------------------|-------------------------------------------------------------------|
| **Primary Actor**        | Investor                                                          |
| **Goal**                 | Track the history of investments.                                |
| **Preconditions**        | - The Investor must be logged into the system. <br> - The Investor must have made at least one investment. |
| **Main Success Scenario**| 1. The Investor navigates to the investment history section. <br> 2. The system displays a list of all previous investments, including details such as the company name, investment amount, date, and status. <br> 3. The Investor reviews the investment history. |
| **Postconditions**       | - The Investor has a clear record of their past investments. |
| **Alternate Flows**      | - **No Investments Found:** If the Investor has not made any investments, the system displays a message indicating no history is available and suggests starting with an investment. |

### Use Case 6: View Portfolio (Investor)

| **Section**            | **Description**                           |
|-------------------------|-------------------------------------------------------------------|
| **Primary Actor**        | Investor                                                          |
| **Goal**                 | View the overall investment portfolio.                           |
| **Preconditions**        | - The Investor must be logged into the system. <br> - The Investor must have an active investment portfolio. |
| **Main Success Scenario**| 1. The Investor navigates to the portfolio section. <br> 2. The system displays an overview of the Investor’s current investments, including total value and total value for each company. <br> 3. The Investor reviews the portfolio. |
| **Postconditions**       | - The Investor is informed about the current status of their investments. |

### Use Case 7: Access Admin Control Panel (Admin)

| **Section**            | **Description**                           |
|-------------------------|-------------------------------------------------------------------|
| **Primary Actor**        | Admin                                                             |
| **Goal**                 | Access the control panel to manage fundraising and users.        |
| **Preconditions**        | - The Admin must be authenticated with admin privileges.         |
| **Main Success Scenario**| 1. The Admin logs into the system with their credentials. <br> 2. The Admin navigates to the admin control panel. <br> 3. The system grants access to various management functions such as fundraising campaigns and user management. |
| **Postconditions**       | - The Admin is successfully logged into the control panel with access to all admin features. |
| **Alternate Flows**      | - **Unauthorized Access:** If the Admin does not have the necessary privileges, the system denies access and displays an error message. |

### Use Case 8: Manage Fundraising Campaign (Admin)

| **Section**            | **Description**                           |
|-------------------------|-------------------------------------------------------------------|
| **Primary Actor**        | Admin                                                             |
| **Goal**                 | Create, update, delete, and view fundraising campaigns.          |
| **Preconditions**        | - The Admin must be logged into the control panel.               |
| **Main Success Scenario**| 1. The Admin selects the option to create, update, delete, or view a fundraising campaign. <br> 2. For creation or updates, the Admin enters or edits the necessary details (e.g., company information, funding goals, deadlines). <br> 3. The system saves the changes and updates the fundraising campaign list. <br> 4. If deleting, the Admin confirms the deletion, and the system removes the campaign. |
| **Postconditions**       | - The fundraising campaign list is updated according to the Admin's actions. |
| **Alternate Flows**      | - **Deletion Confirmation:** If the Admin attempts to delete a campaign, the system may prompt for confirmation to avoid accidental deletions. |

### Use Case 9: Manage Users (Admin)

| **Section**            | **Description**                           |
|-------------------------|-------------------------------------------------------------------|
| **Primary Actor**        | Admin                                                             |
| **Goal**                 | Oversee and manage user accounts.                                |
| **Preconditions**        | - The Admin must be logged into the control panel.               |
| **Main Success Scenario**| 1. The Admin navigates to the user management section. <br> 2. The Admin views the list of registered users. <br> 3. The Admin can create, update, suspend, or delete user accounts as needed. <br> 4. The system processes the changes and updates the user database. |
| **Postconditions**       | - User accounts are managed according to the Admin's actions.    |

### Use Case 10: View Fundraising Statements (Admin)

| **Section**            | **Description**                           |
|-------------------------|-------------------------------------------------------------------|
| **Primary Actor**        | Admin                                                             |
| **Goal**                 | View detailed statements for each fundraising campaign.          |
| **Preconditions**        | - The Admin must be logged into the control panel.               |
| **Main Success Scenario**| 1. The Admin selects a fundraising campaign to view. <br> 2. The system displays a detailed statement, including user investments, timestamps, and amounts. <br> 3. The Admin reviews the statement. |
| **Postcondition** | The Admin has access to detailed financial information for each fundraising campaign. |
| **Alternat Flows** | No Investments Recorded: If no investments have been made in the campaign, the system indicates that the statement is empty. |
### Use Case 11: View Statement Campaign (Admin)

| Section | Description |
|---------|-------------|
| Primary Actor | Admin |
| Goal | View and analyze the performance of a statement campaign |
| Preconditions | - The Admin is logged into the system. |
| Main Success Scenario | 1. The Admin navigates to the Campaign Management section.<br>2. The system displays a list of all campaigns, including statement campaigns.<br>3. The Admin selects the specific statement campaign they want to view.<br>4. The system retrieves and presents detailed information about the campaign<br> 5. The Admin reviews the campaign performance metrics.<br>6. The system provides options to generate reports or export data for further analysis. |
| Postconditions | - The Admin has accessed and reviewed the statement campaign performance data.<br>- Any generated reports are saved in the system for future reference. |
| Alternate Flows | - No Data Available: If the campaign is too recent and no data is available yet, the system informs the Marketing Manager and suggests checking back later.<br>- Filter and Search: The Marketing Manager can choose to filter the data by specific criteria or search campaigns |



### Use Case 12: Contact Admin (Company)

| **Section**            | **Description**                           |
|-------------------------|-------------------------------------------------------------------|
| **Primary Actor** | Company |
| **Goal** | Contact the Admin to provide information and initiate a fundraising campaign. |
| **Preconditions** | - The Company must have access to the system or an external communication channel (e.g., email). |
| **Main Success Scenario** | 1. The Company accesses the contact form or uses an external method to reach the Admin. <br> 2. The Company provides the necessary details about their fundraising needs. <br> 3. The Admin receives the information and initiates the fundraising process. |
| **Postcondition** | The Admin is informed of the Company’s request and can begin the process of creating a fundraising campaign. |