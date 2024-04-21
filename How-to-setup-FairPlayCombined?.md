FairPlayCombined has been implemented using .NET Aspire.

## Pre-Requisites
* Install latest version of Visual Studio Preview.
* Install the .NET SDK version that matches the one in the global.json file.

## Setup Visual Studio Solution
* Set the startup project to be "FairPlayCombinedSln.AppHost".
* Setup User Secrets for project "FairPlayCombinedSln.AppHost".
  * You will need to set the values for the following secret keys:
    * GoogleAuthClientId
    * GoogleAuthProjectId
    * GoogleAuthUri
    * GoogleAuthTokenUri
    * GoogleAuthProviderCertUri
    * GoogleAuthClientSecret
    * GoogleAuthRedirectUri
    * FairPlayCombinedDb: 
      * Database connectionstring.
    * AddFairPlayDating: 
      * true/false. Indicates if the AppHost should start the respective project.
    * AddFairPlayDatingTestDataGenerator: 
      * true/false. Indicates if the AppHost should start the respective project.
    * AddFairPlayTube: 
      * true/false. Indicates if the AppHost should start the respective project.
    * AddFairPlayShop: 
      * true/false. Indicates if the AppHost should start the respective project.
    * AddCitiesImporter: 
      * true/false. Indicates if the AppHost should start the respective project.
    * AddFairPlatAdminPortal: 
      * true/false. Indicates if the AppHost should start the respective project.
    * AddFairPlaySocial: 
      * true/false. Indicates if the AppHost should start the respective project.
    * AddFairPlaySocialTestDataGenerator: 
      * true/false. Indicates if the AppHost should start the respective project.
    * AddLocalizationGenerator: 
      * true/false. Indicates if the AppHost should start the respective project.
    * AddFairPlayBudget: 
      * true/false. Indicates if the AppHost should start the respective project.
    * HumansPhotosDirectory