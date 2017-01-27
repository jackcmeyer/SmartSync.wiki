# Tables
Below is a collection of tables that will be used for this project. Not all of the tables listed will be identical to this, and we may have to add additional tables to complete this project. For example, I put the amazon email and password in there, but I don't know if Amazon even has an API for tracking shipments or anything.
 
## Users
This table will keep track of the users in the system. Each user will have their own preferences, and settings. A user may be a member of multiple households. Users will have the ability to create a household, of which they will become an admin. Users cannot add themselves to a household unless one of the current household admins sends them an invitation. There will be other columns in addition to the ones below, but due to space constrictions, I could not list them all. (e.g. AmazonPassword)
Some columns that may be needed but aren't listed include:
* SpotifyUsername
* SpotifyPassword

| UserID | Username       | FirstName | LastName   | Phone        | Email                | AmazonEmail          |
|--------|----------------|-----------|------------|--------------|----------------------|----------------------|
| 1      | csteamengine   | Charlie   | Steenhagen | 515-555-5555 | csteen1005@gmail.com | csteen1005@gmail.com |
| 2      | krashleviathan | Nathan    | Karasch    | 515-555-5554 | nkarasch@iastate.edu | nkarasch@iastate.edu |
| 3      | bubblefly      | Bubba     | Fly        | 515-555-5553 | bubblefly@gmail.com  | bubblefly@gmail.com  |

## Households
This table will contain data for an entire household, and settings specific to that household. A household may contain multiple users, and multiple admins. 

| HouseholdID | Address              | City  | State | Zip   |
|-------------|----------------------|-------|-------|-------|
| 1           | 1400 Square Street   | Ames  | IA    | 50010 |
| 2           | 113 East 6th Street  | Ames  | IA    | 50010 |
| 3           | 422 Stonehaven Drive | Ames  | IA    | 50010 |

## HouseholdUsers
This is a lookup table for which users are in which household. With this setup, a user can be in multiple households, and households can contain multiple users.

Below is an example of what the table should look like.

| HouseholdUserID | HouseholdID | UserID | IsAdmin |
|-----------------|-------------|--------|---------|
| 1               | 20          | 85     | 1       |
| 2               | 20          | 86     | 0       |
| 3               | 19          | 85     | 1       |

## 