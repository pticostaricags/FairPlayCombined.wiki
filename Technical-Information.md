## Developers Guides
https://github.com/pticostaricags/FairPlayCombined/wiki/Developers-Guides

## Implementation
The main implementation of this platform consists of a .NET Aspire solution where all of the "FairPlay" projects reside.
Additionally, there are multiple Solution Filters.
![image](https://github.com/user-attachments/assets/27f9d1f9-78f2-42a9-bbff-2150c5a7ac24)

## Solutions and Filters
* FairPlayCombinedSln.sln: Main solution consisting of all projects.
* FairPlayCombinedMauiSln.sln: Solution include the MAUI projects.
* FairPlayCombinedNoMauiFilter.slnf: Solution filter excluding the MAUI projects.

## Projects
### FairPlayAdminPortal

The administration web app for the "FairPlay" platforms. Within the portal you have the ability to configure the services use by the "FairPlay" platforms, as well as edit the data-driven localization resources.

### FairPlayBudget

An application to keep track of your monthly budget.

### FairPlayCombined.AspNetCore.Common

A common/shared project holding the reusable .NET Identity Email Senders for all the Web Apps.

### FairPlayCombined.AutomatedTests

This project holds all of the Automated Test in the platform, from Integration Tests up to UI Tests using Playwright and the .NET Aspire Testing Host.

### FairPlayCombined.CitiesImporter

A Background Service meant to insert the Countries related data. This data is meant to be used in lookups where you need to select
* Country
* Provnce/State
* City

### FairPlayCombined.Common

This has all of the types and classes which are used by most if not all of the "FairPlay" projects.

### FairPlayCombined.DataAccess

This has all of the Data Access classes generated using EF Core Power Tools.

### FairPlayCombined.DatabaseManager

This is a Background Service meant to guarantee the database is in a correct state and all of the required initial data exists.
The project is especially important when running the platform using a containerized database.

### FairPlayCombined.DataExportService

This has the code to process the Data Export Queue and send an email notification to the user when the process finished.

### FairPlayCombined.Interfaces

This has the interfaces defined for the main services.
This is especially required to be able to have a Shared UI between the main Web App, and the MAUI App.

### FairPlayCombined.LocalizationGenerator

This has the Background Service in charge of generating the initial Data-Driven Localization Resources.

### FairPlayCombined.MailDev.Hosting

An implementation for a .NET Aspire Component to be able to use MailDev, allowing you to have a local Mail Server.

### FairPlayCombined.Migrations

Shared project for the initial / default EF Core Migrations. It was created to solve SonarCloud warnings about Duplicated Code.

### FairPlayCombined.Models

This has all of the models which are used in the apps.

### FairPlayCombined.Services

This has all of the services which are used in the apps

### FairPlayCombined.Services.AI

Experimental project to validate if it would be a good idea to replace the existent AI services with SemanticKernel.

### FairPlayCombined.Services.Generators

Source Generators for the services project, to automatically created the Boilerplate code.

### FairPlayCombined.Shared

Has the Custom Localization Implementation reusable by the projects using Data-Driven Localization.

### FairPlayCombined.WebApi

This project is meant to create a set of APIs to be able to be utilized by third party systems.

### FairPlayCombinedDb

The SQL Server Database project, containing the structure and initialization scripts.

### FairPlayCombinedSln.AppHost

The main .NET Aspire Host.

### FairPlayCombinedSln.ServiceDefaults

The .NET Aspire Service Defaults

### FairPlayDating

The FairPlayDating Web Application

### FairPlayDating.TestDataGenerator

A Background Service to generated Test Data for the FairPlayDating application.

### FairPlayShop

A Web application to create a custom online store.

### FairPlaySocial

A Social Network Web Application

### FairPlaySocial.ClientServices

This is meant to have the Kiota Generated proxies to be able to use from the MAUI Apps.

### FairPlaySocial.TestDataGenerator

A Background Service to generate Test Data for the FairPlaySocial Application

### FairPlayTube

The Next Generation of Video Sharing Portals. This has the main code for the Web App.

### FairPlayTube.SharedUI

The Shared UI projects for "FairPlayTube", this is meant to be used by both the Web App, and the MAUI App, the main objective is to be able to re-utilize the UI.

### FairPlayTube.VideoIndexing

A Background Service to process the videos queue.