### Description:
Get PIM setting of `$rolename`

### Samples:
🔷 show curent config for the roles global administrator and global reader
```pwsh
 PS> Get-PIMEntraRolePolicy -tenantID $tenantID -rolename "Global Administrator","Global Reader"
```

### Parameters:
|Parameter|description|
|---|---|
|`$TenantID`| Entra ID TenantID|
|`$rolename`| Name of the Entra role (case sensitive) |
 