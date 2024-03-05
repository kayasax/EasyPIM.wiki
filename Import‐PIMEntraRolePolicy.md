### Description:
Import Entra Role settings from a csv file

### Samples:
🔷 Import settings from file c:\temp\myrole.csv
```pwsh
  PS> Import-PIMEntraRolePolicy -tenantID $tenantID -path "c:\temp\myrole.csv"
```

### Parameters:
|Parameter|description|
|---|---|
|`$TenantID`| Entra ID TenantID|
|`$Path`| Path to csv file|   