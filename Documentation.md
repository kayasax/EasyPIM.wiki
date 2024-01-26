# Get-PIMAzureResourcePolicy
### Description:

### Samples:

🔷 Get configuration of the role "Webmaster" at a subscription scope
```pwsh
Get-PIMAzureResourcePolicy -TenantID <tenantID> -SubscriptionId <subscriptionID> -rolename "webmaster"
```
🔷 Get Contributor and owner role config at a Resource Group scope
```pwsh
$scope = "subscriptions/eedcaa84-3756-4da9-bf87-40068c3dd2a2/resourceGroups/RG-FR-ADDS"
Get-PIMAzureResourcePolicy -tenantID $tenantID -scope $scope -rolename "owner","contributor"
```

### Parameters