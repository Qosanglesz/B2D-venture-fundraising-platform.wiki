# ER Diagram Design (19/9/2567)

This document explains the Entity-Relationship (ER) diagram of our database schema. The schema consists of six main entities: Company, Campaign, Admin, User and Investment Statement.

![image](https://github.com/user-attachments/assets/635ca8f3-6ad2-4b82-94b1-7637243af7b9)


## Relationships

1. A **Company** can create a **Campaign** (One-to-One). 
2. A **User** can create multiple **Investment Statement** (One-to-Many).
3. A **Campaign** can receive multiple **Investment Statement** (One-to-Many).
4. Multiple **User** can invest in multiple **Campaign** (Many-to-Many).

## Entities and Their Attributes

### Company

* InvesterId (PK, int): Unique identifier for each company.
* companyName (string): The name of the company.
* founderName (string): The name of the company's founder.
* website (string): The company's website URL.
* email (string): The company's contact email address.
* linkInProfile (string): The company's LinkedIn profile URL.
* phoneNumber (string): The company's contact phone number.
* companyLocation (string): The location of the company.
* companyVision (string): A description of the company's vision or mission.
* incorporationDate (DateTime): The date when the company was incorporated.
* endInDate (DateTime): Possibly the end date of incorporation or fiscal year.
* companyStage (string): The current stage of the company (e.g., startup, growth).
* industry (string): The industry the company operates in.
* sector (string): The specific sector within the industry.
* teamSize (number): The number of employees in the company.
* headquarters (string): The location of the company's headquarters.
* productAvailability (boolean): Indicates if the company's product is available.

### Admin

* adminId (PK, int): Unique identifier for each admin.
* adminName (string): The name of the admin.
* password (string): The admin's password (should be encrypted in practice).

### User

* userId (PK, int): Unique identifier for each user.
* email (string): The user's email address.
* password (string): The user's password (should be encrypted in practice).
* Investment (List[Campaign]): A list of campaigns the user has invested in.
* username (string): The user's chosen username.

### Campaign Table:

* campaignId (PK, int): Unique identifier for each campaign.
* companyId (FK, int): Foreign key linking to the Company table.
* fundRaised (int): The amount of funds raised in the campaign.
* description (string): A description of the campaign.
* logo (Picture): The campaign's logo image.
* photo (Picture): A photo associated with the campaign.
* startDate (DateTime): The start date of the campaign.
* endDate (DateTime): The end date of the campaign.
* targetAmount (int): The fundraising goal for the campaign.
* investors (int): The number of investors in the campaign.

### Investment Statement

* investmentId (PK, int): Unique identifier for each investment.
* userId (FK, int): Foreign key linking to the User table.
* campaignId (FK, int): Foreign key linking to the Campaign table.
* amountRaised (int): The amount invested by the user in this campaign.
* date (DateTime): The date of the investment.
