Here's the list of steps we went through to deploy Cuttlefish.

## 1. Azure Subscription

If starting completely from scratch, create an Azure account, and get a subscription with a resource group and server.

## 2. SQL Database

Create an Azure SQL Database resource. As long as it doesn't have a completely open network access, any other network settings will work. The important part is to retrieve the database connection string from the app, which you'll use to make sure the deployed app can connect to the database.

## 3. App Service

Create an App Service resource. Because the backend is written in .NET, deploying through Azure makes it easy to configure App Service to publish from code with the .NET 6 runtime stack. In the configuration settings, supply the database connection string with the name `default`.

## 4. Deployment

If you follow the way we deploy Cuttlefish with a GitHub Action, there's extra steps to make sure it deploys correctly. From the overview tab of the web app, download the publish profile and add it as a repository secret. The default name for this secret is `AZUREWEBAPPPUBLISHPROFILE`. Once that's configured, the Azure Web App Deploy GitHub Action should work smoothly. Ours is configured to deploy on every push to the main branch.