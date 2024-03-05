### Description:
Export the rules of rolename to a csv file  

### Samples:
🔷 Export settings of "Global Reader" and "Directory Writers" roles to file c:\temp\role.csv
```pwsh
 Export-PIMEntraRolePolicy -tenantID $tenantID  -rolename "Global Reader","Directory Writers" -path "c:\temp\role.csv"        
```

### Parameters:
|Parameter|description|
|---|---|
|`$TenantID`| Entra ID TenantID |
|`$rolename`| Name of the role to export |
|`$path`| Path to csv file |   