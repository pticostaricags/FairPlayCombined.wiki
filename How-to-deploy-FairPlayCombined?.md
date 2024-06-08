Before reading this page, it is recommended you first read the official [.NET Aspire Deployment Documentation](https://learn.microsoft.com/en-us/dotnet/aspire/deployment/overview)

## Deployment Steps

* Make sure to install Azure Developer CLI by, you can do it by running the following in a command prompt:

`winget install microsoft.azd`

* Make sure to configure your secrets.json with all the require secrets and enabling only the projects you want deployed.

* In the same command prompt navigate to the project directory containing the file "GenerateAspireManifest.bat". This file is to create a deployment manifest if desired, for now, just ignore it.
* Run azd init, it will ask you a name, this is the name that will be used your your new Azure Resource Group, make sure to use one that does not exist yet.
* Run azd up, the process will request your subscription, the region and the database connectionstring, fill the values.
* One the process finished it will give you your .NET Aspire Dashboard Url, if it loads correctly, your deployment is successful.


NOTE: If you try to navigate to the apps using the url shown in your .NET Aspire Dashboard, you will not be able to load the apps yet, there is pending configuration.

* Navigate to each of the container apps in the Ingress menu, there, set the app to allow traffic from anywhere.

See more here: [Configure Ingress for your app in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/ingress-how-to?pivots=azure-portal#enable-ingress)

Note: We are working on doing this automatically.