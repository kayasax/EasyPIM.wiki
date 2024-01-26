### Description:
Configure the rules of rolename at the specified subscription/scope.

### Samples:  
:large_blue_diamond: Require justification, ticketing and MFA when activating the role "Webmaster"  **Warning options are case sensitive**  
 ```pwsh
 Set-PIMAzureResourcePolicy -ActivationRequirement "Justification","Ticketing","MultiFactorAuthentication" -TenantID <tenantID> -SubscriptionId <subscriptionID> -rolename "webmaster"
 ```


:large_blue_diamond: Require approval and set approvers for roles webmaster and contributor  
```pwsh
Set-PIMAzureResourcePolicy -Approvers  @(@{"Id"="00b34bb3-8a6b-45ce-a7bb-c7f7fb400507";"Name"="John";"Type"="user"}) -ApprovalRequired $true -TenantID <tenantID> -SubscriptionId <subscriptionID> -rolename "webmaster","contributor"
```

:large_blue_diamond: Set maximum activation duration to 12h at a resource group level
```pwsh
$scope =  "subscriptions/eedcaa84-3756-4da9-bf87-40068c3dd2a2/resourceGroups/RG-FR-ADDS"
Set-PIMAzureResourcePolicy -TenantID <tenantID> -Scope <subscriptionID> -rolename "webmaster" -ActivationDuration "PT12H"
```
:large_blue_diamond: Set critical email only and add notification recipient when the eligible role "webmaster" is activated
```pwsh
Set-PIMAzureResourcePolicy  -Notification_Activation_Alert @{"isDefaultRecipientEnabled"="true"; "notificationLevel"="Critical";"Recipients" = @("alert1@domain.com","alert3@domain.com")} -TenantID <tenantID> -subscriptionID "eedcaa84-3756-4da9-bf87-40068c3dd2a2" -rolename webmaster 
```

### Parameters:
|Parameter|description|
|---|---|
|`$TenantID`| Entra ID TenantID|
|`$SubscriptionId`| Subscription ID|
|`$SubscriptionId`| If you want to manage the role at other scope than subscription |
|`$exportFilename`| Path to csv file|   
