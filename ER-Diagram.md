# ER Diagram Design (28/8/2567)
![image](https://github.com/user-attachments/assets/f2bd28cd-16b1-45b5-a837-b8d3d47758f0)

# Database Schema Documentation

This document explains the Entity-Relationship (ER) diagram of our database schema. The schema consists of six main entities: CompanyUser, FundraisingBlog, Admin, InvestorUser, Investment, and ApprovalHistory.

## Entities and Their Attributes

### CompanyUser
- **companyId** (PK): Unique identifier for each company user
- **companyUserName**: Username for the company user
- **password**: Encrypted password for authentication
- **CompanyName**: Name of the company
- **email**: Contact email for the company user
- **Location**: Physical location of the company
- **bankAccountNumber**: Company's bank account for receiving funds

### FundraisingBlog
- **fundraisingBlogId** (PK): Unique identifier for each fundraising blog post
- **companyId** (FK): References the CompanyUser who created the blog
- **blogContent**: The main content of the fundraising blog post
- **fundingGoal**: Target amount to be raised
- **currentFunding**: Current amount raised
- **startDate**: Date when the fundraising campaign started
- **endDate**: Deadline for the fundraising campaign

### Admin
- **adminId** (PK): Unique identifier for each admin user
- **adminName**: Name of the admin user
- **password**: Encrypted password for authentication

### InvestorUser
- **investorId** (PK): Unique identifier for each investor
- **InvestorUserName**: Username for the investor
- **password**: Encrypted password for authentication
- **firstName**: Investor's first name
- **lastName**: Investor's last name
- **email**: Contact email for the investor

### Investment
- **investmentId** (PK): Unique identifier for each investment
- **investorId** (FK): References the InvestorUser who made the investment
- **fundraisingBlogId** (FK): References the FundraisingBlog the investment is made towards
- **amount**: The amount invested
- **date**: Date of the investment

### ApprovalHistory
- **approvalId** (PK): Unique identifier for each approval record
- **adminId** (FK): References the Admin who made the approval decision
- **fundraisingBlogId** (FK): References the FundraisingBlog being approved
- **isApprove**: Boolean indicating whether the blog was approved or not
- **Date**: Date of the approval decision

## Relationships

1. A CompanyUser can create multiple FundraisingBlogs (One-to-Many)
2. An InvestorUser can make multiple Investments (One-to-Many)
3. A FundraisingBlog can receive multiple Investments (One-to-Many)
4. An Admin can make multiple approval decisions in ApprovalHistory (One-to-Many)
5. A FundraisingBlog can have multiple approval records in ApprovalHistory (One-to-Many)

## Key Features

- The system allows company users to create fundraising blog posts with specific goals and durations.
- Investors can make multiple investments across different fundraising campaigns.
- Admins have the ability to approve or reject fundraising blog posts, with a history of these decisions maintained.
- The schema tracks the progress of fundraising efforts, including the current amount raised versus the goal.

## Security Considerations

- Passwords are stored for CompanyUsers, InvestorUsers, and Admins. Ensure these are properly encrypted in the actual database implementation.
- The Admin role has significant power in approving fundraising blogs, so proper access controls should be implemented.

## Potential Improvements

1. Consider adding a status field to FundraisingBlog to easily track if a campaign is active, completed, or cancelled.
2. You might want to add a separate table for tracking individual donations/investments to provide more detailed financial reporting.
3. Consider adding more user profile information for both CompanyUsers and InvestorUsers to enhance user experience and provide more context for fundraising activities.