### Description:
List eligible assignement defined for $rolename

### Samples:
:large_blue_diamond: List eligible assignement for role "testrole" and user name "loic"
```pwsh
    PS> Get-PIMEntraRoleEligibleAssignment -tenantID $tid -rolename "testrole" -principalName "loic"
```

### Parameters:
|Parameter|description|
|---|---|
|`$TenantID`| Entra ID TenantID|
|`$rolename`| Subscription ID|
|`$PrincipalID`| Filter results by principal id|
|`$PrincipalName`| Filter results by principal name|
|`[switch]$summary`| get the most usefull info only|

