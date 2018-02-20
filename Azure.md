Azure Setup
-----------

Azure Portal -> Open Bash

# Setup Azure Resource Group

```
az group create --name ctnTestResourceGroup --location "West Europe"
```

# DB

```
az cosmosdb create --name ctntestdb --resource-group ctnTestResourceGroup --kind MongoDB
az cosmosdb list-key --name ctntestdb --resource-group ctnTestResourceGroup
```

# Deploy to Azure
```
az webapp deployment user set --user-name <username> --password <password>
az appservice plan create --name ctnTestServicePlan --resource-group ctnTestResourceGroup --sku FREE
az webapp create --resource-group ctnTestResourceGroup --plan ctnTestServicePlan --name ctntesttool --runtime "NODE|8.1" --deployment-local-git
```

--> Local git is configured with url of 'https://KingZofQueenZ@ctntesttool.scm.azurewebsites.net/ctntesttool.git'

# Configure ENV Variables
```
az webapp config appsettings set --name ctntesttool--resource-group ctnTestResourceGroup --settings CONNECTIONSTRING="..."
az webapp config appsettings set --name ctntesttool--resource-group ctnTestResourceGroup --settings SECRET="..."
```
# Push to Azure (Local Computer)
```
git remote add azure https://KingZofQueenZ@ctntesttool.scm.azurewebsites.net/ctntesttool.git
git subtree push --prefix registration-app azure master
```
# Logs
```
az webapp log tail --name ctntesttool --resource-group ctnTestResourceGroup
```
# Connection String
```
mongodb://ctntestdb:<key>@ctntestdb.documents.azure.com:10255/?ssl=true&replicaSet=globaldb // Achtung Sonderzeichen müssen escaped werden!
```

# Enable Aggregation
```
az cosmosdb update -n ctntestdb -g ctnTestResourceGroup --capabilities EnableAggregationPipeline
```