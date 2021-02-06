[blob styczen](https://portal.azure.com/#blade/Microsoft_Azure_Storage/ContainerMenuBlade/overview/storageAccountId/%2Fsubscriptions%2Faa185243-3aa2-4bf8-b414-6d9b0371c417%2Fresourcegroups%2F24012021%2Fproviders%2FMicrosoft.Storage%2FstorageAccounts%2Fjoanna31012021/path/styczen1/etag/%220x8D8C5D91A0BEACF%22/defaultEncryptionScope/%24account-encryption-key/denyEncryptionScopeOverride//defaultId//publicAccessVal/None)



resource id /subscriptions/aa185243-3aa2-4bf8-b414-6d9b0371c417/resourceGroups/24012021/providers/Microsoft.Compute/virtualMachines/styczen

https://portal.azure.com/#@fraup123outlook.onmicrosoft.com/resource/subscriptions/aa185243-3aa2-4bf8-b414-6d9b0371c417/resourceGroups/24012021/providers/Microsoft.Compute/virtualMachines/styczen/overview


**uproszczona wersja portalu azure**
https://resources.azure.com/subscriptions

**obraz VM**
https://management.azure.com/subscriptions/aa185243-3aa2-4bf8-b414-6d9b0371c417/resourceGroups/24012021/providers/Microsoft.Compute/virtualMachines/styczen?api-version=2018-10-01


**RBAC **

1.security principal
2. role definition
3. scope

dostep do uslug:
az account list -o table

przelaczanie subskrypcji 
az account set --subscription aa185243-3aa2-4bf8-b414-6d9b0371c417

Postman
https://web.postman.co/home


What is Azure Resource Manager?

Azure Resource Manager is the deployment and management service for Azure. It provides a management layer that enables you to create, update, and delete resources in your Azure account. You use management features, like access control, locks, and tags, to secure and organize your resources after deployment.

![](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/media/overview/consistent-management-layer.png)





![](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/media/overview/scope-levels.png)



Create a tennant [manual](https://docs.microsoft.com/en-us/azure/active-directory/fundamentals/active-directory-access-create-new-tenant)

**Azure AD architecture**
Azure AD's geographically distributed architecture combines extensive monitoring, automated rerouting, failover, and recovery capabilities, which deliver company-wide availability and performance to customers.


Service architecture design
Scalability
Continuous availability
Datacenters
Service architecture design

The most common way to build an accessible and usable, data-rich system is through independent building blocks or scale units. For the Azure AD data tier, scale units are called partitions.

The data tier has several front-end services that provide read-write capability. The diagram below shows how the components of a single-directory partition are delivered throughout geographically distributed datacenters.

![](https://docs.microsoft.com/en-us/azure/active-directory/fundamentals/media/active-directory-architecture/active-directory-architecture.png)


Primary replica
The primary replica receives all writes for the partition it belongs to. Any write operation is immediately replicated to a secondary replica in a different datacenter before returning success to the caller, thus ensuring geo-redundant durability of writes.

Secondary replicas
All directory reads are serviced from secondary replicas, which are at datacenters that are physically located across different geographies. There are many secondary replicas, as data is replicated asynchronously. Directory reads, such as authentication requests, are serviced from datacenters that are close to customers. The secondary replicas are responsible for read scalability.








