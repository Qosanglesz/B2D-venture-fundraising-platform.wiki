# Conceptual Diagram (17/10/2567)

![image](https://github.com/user-attachments/assets/ac76eb63-77e9-416f-afad-07359d111613)

## Overview

This conceptual diagram represents the high-level structure of a fundraising platform's database, focusing on the Many-to-Many relationship between Users and FundraisingCampaigns, mediated by Statements.

## Detailed Conceptual Diagram

This diagram illustrates that:
- A FundraisingCampaign can have many Statements
- A User can have many Statements
- A Statement always belongs to one FundraisingCampaign and one User
- The Many-to-Many relationship between FundraisingCampaign and User is realized through the Statement entity

## Key Concepts

1. **Many-to-Many Relationship**: Users can participate in multiple FundraisingCampaigns, and FundraisingCampaigns can have multiple participating Users.

2. **Associative Entity**: The Statement entity acts as a junction table, enabling the Many-to-Many relationship between User and FundraisingCampaign.

3. **Flexible Participation Tracking**: Each Statement represents a specific User's participation in a particular FundraisingCampaign, allowing for detailed tracking of investments.

4. **Data Integrity**: The structure ensures referential integrity between Users, FundraisingCampaigns, and their associated Statements.

5. **Scalability**: This model supports growth in both Users and FundraisingCampaigns, efficiently managing relationships between them.

## Entity Descriptions

### FundraisingCampaign
Represents a fundraising initiative, combining both campaign and company information.

### User
Represents individuals interacting with the platform, such as investors or campaign creators.

### Statement
Acts as a bridge between Users and FundraisingCampaigns, representing individual investments or pledges.

This conceptual model provides a foundation for understanding the core entities and their complex relationships within the fundraising platform's database structure.
