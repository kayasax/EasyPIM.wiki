### Description:
Approve an Azure Resource Role pending approval
### Samples:
:large_blue_diamond: Approve all pending requests. 
```pwsh
Get-PIMAzureResourcePendingApproval -tenantID $env:TenantID `
   |where-object { $_.principalDisplayname -eq "user1" }`
   |foreach-object { Approve-PIMAzureResourcePendingApproval -approvalID $_.approvalID -justification "Sure, I approve this! 😺" }
```

### Parameters:
|Parameter|description|
|---|---|
|`$approvalID`| Approval ID|
|`$justification`| justification|
