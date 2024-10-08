### Description:
Approve a request to activate Entra role

### Samples:
🔷 Approve all pending requests
```pwsh
Get-PIMEntraRolePendingApproval -tenantID $env:TenantID |Approve-PIMEntraRolePendingApproval -justification "OK buddy"
```
🔷 Approve one request
```pwsh
Approve-PIMEntraRolePendingApproval -justification "ok" -approvalID 8e33a930-03f2-4087-8494-b11fd4ca38df
```

### Parameters:
|Parameter|description|
|---|---|
|`$TenantID`| Entra ID TenantID|
|`$justification`| the justification|
|`$approvalID`| Approval ID |
