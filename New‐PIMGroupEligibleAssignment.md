### Description:
Create an eligible assignement for the principal id $principalID and group $groupID

### Samples:
:large_blue_diamond: Create an eligible assignment for the membership role of the group $gID and principal $userID starting now and using a duration of 7 days
```pwsh
    PS> New-PIMGroupeligibleAssignment -tenantID $tenantID -groupID $gID -principalID $userID -type member -duration "P7D"
```

:large_blue_diamond: Create a permanent eligible assignement for the ownership role of the group $gID and principal $userID starting now
```pwsh
   PS> New-PIMGroupeligibleAssignment -tenantID $tenantID -groupID $gID -principalID $userID -type owner -permanent
```

### Parameters:
|Parameter|description|
|---|---|
|`$TenantID`| Entra ID TenantID|
|`$groupID`| group ID|
|`$PrincipalID`| ID of the principal|
|`$type`| member type (owner or member) |
|`$duration`| Assignment duration|
|`$startDateTime`| specify the starting date if not set it will use curent time|
|`[switch]$permanent`| create a permanent without expiration (must be allowed in role settings) |
|`$justification`| optional justification|

