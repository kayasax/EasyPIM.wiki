V1.3
New cmdlets for managing Entra Role settings:
Backup-PIMEntraRolePolicy, Copy-PIMEntraRolePolicy, Export-PIMEntraRolePolicy, Get-PIMEntraRolePolicy, Import-PIMEntraRolePolicy, Set-PIMEntraRolePolicy

V1.2.3  
Fix: new assignment was failing when using the scope parameter

V1.2.2  
Fix: some value was initialized  
Fix: PS5 compatibility (get-date -asUTC no supported) thanks to [limjianan](https://github.com/limjianan)  
Fix: for disallowing permanent active assignment  

V1.2.1  
minor fix

V1.2.0  
Added cmdlets to manage PIM Azure Resource assignments

V1.1.0  
Added a scope parameter if you want to manage roles at other scope than a subscription

V1.0.1 & V1.0.2  
Minor fixes : disabling logging for compatibility with non Windows OS. 
  
V1.0.0   
first realease in PowerShell Gallery.