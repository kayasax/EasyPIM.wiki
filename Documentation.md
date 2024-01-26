# Get-PIMAzureResourcePolicy

### Description:
Return the rules of the rolename at the specified subscription/scope

### Samples:
🔷 Get configuration of the role "Webmaster" at a subscription scope
```pwsh
Get-PIMAzureResourcePolicy -TenantID <tenantID> -SubscriptionId <subscriptionID> -rolename "webmaster"
```
🔷 Get Contributor and Owner role config at a Resource Group scope
```pwsh
$scope = "subscriptions/eedcaa84-3756-4da9-bf87-40068c3dd2a2/resourceGroups/RG-FR-ADDS"
Get-PIMAzureResourcePolicy -tenantID $tenantID -scope $scope -rolename "owner","contributor"
```

### Parameters:
|Parameter|description|
|---|---|
|`$TenantID`| Entra ID TenantID|
|`$SubscriptionId`| Subscription ID|
|`$SubscriptionId`| If you want to manage the role at other scope than subscription |
|`$rolename`| name of the roles to update/export ex `-rolename "webmaster","contributor"`|   

### Screenshot
![image](https://github.com/kayasax/EasyPIM/assets/1241767/0361e84a-d25d-4939-b996-9efd6ca43c74)
