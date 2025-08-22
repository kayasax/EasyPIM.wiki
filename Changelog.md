V1.9.4  
Orchestrator Group policy PATCH stability
   - Filter out null rule entries before PATCH to avoid Graph schema errors (rules: [ null ]).
   - Re-filter during per‑rule isolation; isolation triggers only after a global PATCH failure.
   - Policy summary now increments Failed on apply errors (no false "Applied" on error paths).

V1.9.3  
Fix: Orchestrator Entra policy payload corrections  
Enhancement: automatically remove MFA when authentication context is specified 

V1.9.2  
Fix: Copy-PIMEntraRolePolicy now support multiple role names  
Fix: Show-PIMReport handles empty data  
Enhancement: rolenames are no more case-sensitive

V1.9.1  
Fix: Authentication context is now correctly implemented in copy / export / import functions for Entra roles
 
V1.9  
New: Invoke-EasyPIMOrchestrator now let you define your policies from the configuration file. The full spectrum is now coverted from protected accounts, policies and assignments.

V1.8.4.3  
Fix #107: Add missing ActiveAssignment requirements processing to import functions

V1.8.4  
Fix scope validation for Azure get-pimAzure*assignment

V1.8.3  
Add Graph pagination to receive all results (previously it was only the first 50)

V1.8  
Releasing the Invoke-EasyPIMOrchestrator "your PIM assignments as code"

V1.7.7  
Add the Copy-PIMEntraRoleEligibleAssignment commandlet

V1.7.6  
Fix error "code": "RequestCannotBeCancelled", when trying to remove an already provisioned Azure assignement 
                 
V1.7.5  
Fix mandatory parameter for PIMGroup cmdlets

V1.7.4  
Add cmdlet to copy Azure eligible assignment from one user to another Copy-PIMAzureResourceEligibleAssignment 

V1.7.3  
Fix set-approval with no approvers provided

V1.7.2  
Fix ARM calls with Management group as scope

V1.7.1  
Adding cmdlets to manage Group approvals

V1.7  
Adding cmdlets to manage Entra and Azure approvals

V1.6.7  
Fix issue with PowerShell 5 and Get-PIMEntraRolePolicy
Using Invoke-AZRestMethod for ARM calls 

V1.6.6  
Fix issue with PowerShell 5 and Get-PIMGroupPolicy

V1.6.5  
Fix issue with removal of eligible azure resource assignement with a future StartDateTime

V1.6.4  
Fix issue #54 where authentication context claim cannot be retrieved

V1.6.3  
Add support for authentication context and active assignment requirement

V1.6.2  
Improve error handling when trying to configure an inexistant role name

V1.6.1  
Add missing graph scopes for Show-PIMReport cmdlet

V1.6  
Add Show-PIMReport cmdlet to provide visual infomation about PIM activities based on the audit logs

V1.5.8  
Add a new version checker

V1.5.7  
Fix exception cannot be catched

V1.5.6  
Fix missing Graph permissions for groups

V1.5.5  
Fix issue with PowerShell 5 get-PIMGroupPolicy was failing

V1.5.4  
- approvers type is no more case sensitive
- due to a bug with role*Schedules API, we will use role*ScheduleInstances instead. The downside is that we wont be able to see assignments with a future start date.

V1.5.1 & 1.5.2 & 1.5.3  
Minor fixes

V1.5  
Added support for PIM Groups (policy + assignment)

V1.4 
New cmdlets for managing Entra Role assignments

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