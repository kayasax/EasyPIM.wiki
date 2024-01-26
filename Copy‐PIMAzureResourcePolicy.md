### Description:
Copy the rules from role $copyFrom to $rolename at the specified subscription/scope 

### Samples:
🔷 Export configuration of all roles at a subscription scope to c:\temp\pim.csv
```pwsh
Backup-PIMAzureResourcePolicy -TenantID <tenantID> -SubscriptionId <subscriptionID> -exportFilename c:\temp\RG.csv
```
🔷 Export configuration of all roles at a Management Group scope to c:\temp\MG.csv
```pwsh
$scope = "providers/Microsoft.Management/managementGroups/MG_All_Subscriptions"
Get-PIMAzureResourcePolicy -tenantID $tenantID -scope $scope -exportFilename c:\temp\MG.csv
```

### Parameters:
|Parameter|description|
|---|---|
|`$TenantID`| Entra ID TenantID|
|`$SubscriptionId`| Subscription ID|
|`$SubscriptionId`| If you want to manage the role at other scope than subscription |
|`$exportFilename`| Path to csv file|   
