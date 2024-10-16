# Conceptual Diagram (28/8/2567) (need to be Update!!)

![conceptual Diagram (1)](https://github.com/user-attachments/assets/874fbce1-461c-405b-a4c6-ef44445840b3)

This document explains the conceptual diagram of our system, which provides a high-level overview of the main entities and their relationships.

## Overview

The diagram represents a fundraising platform with three main areas: User Management, Fundraising, and Administration. It shows how different user types interact with the fundraising process and how it's managed.

## Main Components

### User Management
- **CompanyUser**: Represents businesses or organizations that create fundraising campaigns.
- **InvestorUser**: Represents individuals or entities that make investments in fundraising campaigns.
- **Admin**: Represents system administrators who manage and oversee the platform.

### Fundraising
- **FundraisingBlog**: Represents individual fundraising campaigns or projects.
- **Investment**: Represents the financial contributions made by investors to specific fundraising campaigns.

### Administration
- **ApprovalHistory**: Represents the record of administrative actions taken on fundraising campaigns, likely for compliance and quality control.

## Relationships

1. **CompanyUser -- Create --> FundraisingBlog**
   - CompanyUsers have the ability to create new fundraising campaigns.
   - This is a one-to-many relationship, as one company can create multiple fundraising blogs.

2. **InvestorUser -- make --> Investment**
   - InvestorUsers can make investments in fundraising campaigns.
   - This is a one-to-many relationship, as one investor can make multiple investments.

3. **Investment << Association >> FundraisingBlog**
   - Investments are associated with specific FundraisingBlogs.
   - This represents the link between an investor's contribution and a particular fundraising campaign.

4. **Admin -- manage --> ApprovalHistory**
   - Admins are responsible for managing the approval process of fundraising campaigns.
   - This relationship indicates that admins create and oversee approval records.

5. **ApprovalHistory << Association >> FundraisingBlog**
   - ApprovalHistory is associated with FundraisingBlogs.
   - This represents the approval status and history for each fundraising campaign.

## Key Insights

1. **Separation of Concerns**: The diagram clearly separates user management, fundraising activities, and administrative functions.

2. **User Roles**: There are distinct user types (CompanyUser, InvestorUser, Admin) with specific responsibilities in the system.

3. **Fundraising Process**: The diagram illustrates the lifecycle of a fundraising campaign, from creation by a CompanyUser to investment by InvestorUsers and approval management by Admins.

4. **Transparency and Oversight**: The inclusion of ApprovalHistory suggests a focus on maintaining transparency and proper oversight of fundraising activities.

## Potential Use Cases

1. A company creates a new fundraising campaign through a FundraisingBlog.
2. Investors browse available FundraisingBlogs and make Investments in projects they're interested in.
3. Admins review FundraisingBlogs and record their decisions in the ApprovalHistory.
4. Users can track the progress of fundraising campaigns, including current investments and approval status.

## Considerations for Implementation

- Implement robust authentication and authorization mechanisms to enforce the different user roles.
- Ensure proper data validation and integrity checks, especially for financial transactions (Investments).
- Consider implementing a notification system to keep users informed about campaign status, investments, and approvals.
- Design a user-friendly interface for each user type that reflects their specific actions and responsibilities as shown in the diagram.

## Future Enhancements

1. Add a reporting or analytics component to provide insights on fundraising performance.
2. Implement a messaging system to facilitate communication between CompanyUsers and InvestorUsers.
3. Consider adding a rating or feedback system for completed fundraising campaigns.

This conceptual diagram provides a solid foundation for understanding the core components and relationships in our fundraising platform. It serves as a valuable reference for both technical and non-technical stakeholders in discussions about system design, feature development, and business processes.