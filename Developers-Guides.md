## Pre-Requisites
Before starting make sure to install the "EF Core Power Tools". 

https://marketplace.visualstudio.com/items?itemName=ErikEJ.EFCorePowerTools

## How to Add a New Table
* Go to the "FairPlayCombinedDb" project.
* Create a new table under the correct schema folder hierarchy. Use "dbo" for tables used by multiple applications.
* Make sure the script has the correct scheme.
* Make sure the table as a primary key column in the format "TableName{Id}
* Make sure the table has a primary key constraint with the name format "PK_{TableName}".
* Make sure to create unique indexes when required.
* Make sure to create the Foreign Keys when required

After the you have created the table go to the project "FairPlayCombined.DataAccess" 
* Right click on the project "FairPlayCombined.DataAccess"
* Select "EF Core Power Tools"

 
## How to Create a New Page