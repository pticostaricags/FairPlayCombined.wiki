Before reading this page, it is recommended you first read the official [.NET Aspire Deployment Documentation](https://learn.microsoft.com/en-us/dotnet/aspire/deployment/overview)

## Deployment Steps

* Make sure to install Azure Developer CLI by, you can do it by running the following in a command prompt:

`winget install microsoft.azd`

* Make sure to configure your secrets.json with all the require secrets and enabling only the projects you want deployed.

* In the same command prompt navigate to the project directory containing the file "GenerateAspireManifest.bat". This file is to create a deployment manifest if desired, for now, just ignore it.
* Run azd init, it will ask you a name, this is the name that will be used your your new Azure Resource Group, make sure to use one that does not exist yet.
* Run azd up, the process will request your subscription, the region and the database connectionstring, fill the values.
* One the process finished it will give you your .NET Aspire Dashboard Url, if it loads correctly, your deployment is successful.

## Configuring Custom Domains
Real World production applications often have custom domains, you can configure it through the Azure Portal.
Follow the Azure documentation to configure them: 

[Custom domain names and bring your own certificates in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/custom-domains-certificates)


Note: If you use Custom Domains, and re-deploy your app, the deployment process will delete the custom domains. 
See the following GitHub items:
* [Which is the correct way to do subsequent deployments?](https://github.com/dotnet/aspire/discussions/4433)
* [Custom domain name for Container app](https://github.com/dotnet/aspire/issues/1498)
* [[ACA] Persist current custom domain](https://github.com/Azure/azure-dev/pull/3955)

According to the threads, for now, you should be able to persist your custom domains using the following command before re-deploying your app.

`azd config set alpha.aca.persistDomains on`