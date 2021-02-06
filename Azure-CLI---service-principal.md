PS C:\Users\paste> az group list -o table
Name                       Location            Status
-------------------------  ------------------  ---------
24012021                   northeurope         Succeeded
NetworkWatcherRG           northeurope         Succeeded
DefaultResourceGroup-DEWC  germanywestcentral  Succeeded


secret: X8Z0.2aD_rUf2Bm_IkZJ6DO_OqaHZypvJc

jedyna interaktywna metoda pozwalajaca na skryptowanie

 C:\Users\paste> az login --service-principal -u c40821ad-ad88-453a-8888-9360d682c3ad -p X8Z0.2aD_rUf2Bm_IkZJ6DO_OqaHZypvJc --tenant d5283515-a3c2-404c-a80d-783c7bd7e9bd

#### Create a Service Principal :
az ad sp create-for-rbac --name joannastyczen --password 11.3O71nl-ksjNdI24rKu41ygL.3G_9XJu

![](https://github.com/jjablonskapasternak/azure/blob/main/appid.png)

https://docs.microsoft.com/en-us/cli/azure/ad/sp?view=azure-cli-latest#az_ad_sp_create_for_rbac