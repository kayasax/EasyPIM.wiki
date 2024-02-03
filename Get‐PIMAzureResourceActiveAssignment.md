### Description:
List active assignement defined at the provided scope or bellow

### Samples:
:large_blue_diamond: List active assignement at the subscription scope. 
```pwsh
Get-PIMAzureResourceActiveAssignment -tenantID $tid -subscriptionID -subscription $subscription
.\EXPORTS\roles.csv
```

### Parameters:
|Parameter|description|
|---|---|
|`$TenantID`| Entra ID TenantID|
|`$SubscriptionId`| Subscription ID|
|`$SubscriptionId`| If you want to manage the role at other scope than subscription|
|`$rolename`| Name of the role|
|`$summary`| get the most usefull info only|
|`$atBellowScope`| list assignement defined at lower scope only|   



    