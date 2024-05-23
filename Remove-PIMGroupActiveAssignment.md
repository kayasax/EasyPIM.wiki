### Description:
Remove owner or member active assignement defined for a principal $principalID and the group $groupID 

### Samples:
:large_blue_diamond: Remove a member active assignment 
```pwsh
    PS> Remove-PIMGroupActiveAssignment -tenantID $tenantID -groupID $groupID -principalID $PrincipalID -type member
```
:large_blue_diamond: Remove an owner active assignement 
```pwsh
    PS> Remove-PIMGroupActiveAssignment -tenantID $tenantID -groupID $groupID -principalID $PrincipalID -type owner
```


### Parameters:
|Parameter|description|
|---|---|
|`$TenantID`| Entra ID Tenant ID |
|`$groupID`| Group ID |
|`$PrincipalID`| Principal ID |
|`$type`| member or owner |
|`$justification`| optional justification |


