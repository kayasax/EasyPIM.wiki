### Description:
Configure PIM policy (rules) of `$rolename`  

### Samples:
🔷   Limit the maximum activation duration to 8h for role "testrole"
```pwsh
 PS> Set-PIMEntraRolePolicy -tenantID $tenantID -rolename testrole -ActivationDuration "PT8H"
```
🔷 Require activation approval and set John as an approver
```pwsh
        PS> Set-PIMEntraRolePolicy -TenantID $tenantID -SubscriptionId $subscriptionID -rolename "contributor" -Approvers @(@{"Id"="00b34bb3-8a6b-45ce-a7bb-c7f7fb400507";"Name"="John";"Type"="user"}) -ApprovalRequired $true
```

### Parameters:
|Parameter|description|
|---|---|
|`$TenantID`| Entra ID TenantID|
|`$SubscriptionId`| Subscription ID|
|`$Scope`| If you want to manage the role at other scope than subscription |
|`$exportFilename`| Path to csv file|   