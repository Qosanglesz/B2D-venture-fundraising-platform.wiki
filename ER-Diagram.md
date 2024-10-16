# ER Diagram Design (17/10/2567)

This document explains the Entity-Relationship (ER) diagram of our database schema. The schema consists of three main entities: FundraisingCampaign, User, and Statement.

![image](https://github.com/user-attachments/assets/eeb3d339-b567-4982-8710-40f986b872f7)

## Relationships

- **User** can create multiple **Statements** (One-to-Many).
- **FundraisingCampaign** can have multiple **Statements** (One-to-Many).
- **User** can participate in multiple **FundraisingCampaign**, and **FundraisingCampaign** can have multiple **User** participating (Many-to-Many). 

## Entities and Their Attributes

### FundraisingCampaign

| Attribute | Type | Description |
|-----------|------|-------------|
| campaignId | String (PK) | Unique identifier for each campaign |
| campaignName | String | The name of the campaign |
| status | Boolean | The current status of the campaign |
| picturesFiles | UploadThingPictureFile[] | An array of picture files associated with the campaign |
| companyName | String | The name of the company running the campaign |
| website | String | The company's website URL |
| email | String | The company's contact email address |
| linkedInProfile | String | The company's LinkedIn profile URL |
| companyStage | String | The current stage of the company (e.g., startup, growth) |
| industry | String | The industry the company operates in |
| sector | String | The specific sector within the industry |
| amountRaised | Integer | The amount of funds raised in the campaign |
| targetAmount | Integer | The fundraising goal for the campaign |
| teamSize | Integer | The number of employees in the company |
| headquartersLocation | String | The location of the company's headquarters |
| productAvailable | Boolean | Indicates if the company's product is available |
| location | String | The location of the company |
| incorparationDate | String | The date when the company was incorporated |
| investors | String[] | An array of investor information |
| companyNumber | String | The company's registration number |
| companyVision | String | A description of the company's vision or mission |
| endInDate | String | The end date of the campaign |

### User

| Attribute | Type | Description |
|-----------|------|-------------|
| userId | String (PK) | Unique identifier for each user |
| username | String | The user's chosen username |
| email | String | The user's email address |
| emailVerified | Boolean | Indicates if the user's email has been verified |
| familyName | String | The user's family name |
| givenName | String | The user's given name |
| nickname | String | The user's nickname |
| pictureUrl | String | URL to the user's profile picture |
| createdAt | DateTime | The date and time when the user account was created |
| updatedAt | DateTime | The date and time when the user account was last updated |
| lastLogin | DateTime | The date and time of the user's last login |
| lastIP | String | The IP address of the user's last login |
| loginsCount | Integer | The number of times the user has logged in |

### Statement

| Attribute | Type | Description |
|-----------|------|-------------|
| statementId | String (PK) | Unique identifier for each statement |
| userId | String (FK) | Foreign key linking to the User table |
| campaignId | String (FK) | Foreign key linking to the FundraisingCampaign table |
| campaignName | String | The name of the campaign associated with this statement |
| amount | Integer | The amount invested or pledged in this statement |
| sessionId | String | A session identifier for this statement |
| date | DateTime | The date and time when the statement was created |
| successAt | DateTime | The date and time when the statement was successfully processed |
| status | Boolean | The current status of the statement |

## Notes

1. The FundraisingCampaign entity combines attributes that might typically be split between a Company and a Campaign entity. This design choice may offer simplicity but could lead to data redundancy if a company runs multiple campaigns.

2. The User entity includes detailed information about user activity and authentication, which is useful for tracking user engagement and security purposes.

3. The Statement entity serves as a junction between Users and FundraisingCampaigns, representing individual investments or pledges. This allows for a many-to-many relationship between users and campaigns.

4. Some data types (like UploadThingPictureFile[]) suggest that this schema might be designed for a specific application or framework.

5. The use of String types for some fields that might typically be dates (like incorparationDate and endInDate in FundraisingCampaign) could indicate flexibility in date formats or the need for string manipulation before storage or retrieval.
