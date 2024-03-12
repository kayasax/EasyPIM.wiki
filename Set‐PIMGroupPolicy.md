### Description:
Configure the PIM member or owner settings for a group

### Samples:
:large_blue_diamond: Define a maximum activation duration of 8H for the owner role of the group $gID 
```pwsh
    Set-PIMGroupPolicy -tenantID $tenantID -groupID $gID -ActivationDuration "PT8H" -type "owner"
```
:large_blue_diamond: Require  approval on activation and set John as an approver, configure some notifications for the member role of the group $gIDs
```pwsh
  PS>  Set-PIMGroupPolicy -tenantID $tenantID -groupID $gID -type member -ActivationDuration "P1D" -ApprovalRequired $true -Approvers @(@{"Id"="25f3deb5-1c8d-4035-942d-b3cbbad98b8e";"Name"="John";"Type"="user"}) -Notification_EligibleAssignment_Alert @{"isDefaultRecipientEnabled"="true"; "notificationLevel"="All";"Recipients" = @("email1@domain.com","email2@domain.com")}
```


### Parameters:
|Parameter|description|
|---|---|
|`$TenantID`| Entra ID Tenant ID |
|`$rolename`| Subscription ID |
|`$PrincipalID`| Principal ID |
|`$PrincipalName`| Principal name |
|`$startDateTime`| start time for the removal (immediate if not specified) |


