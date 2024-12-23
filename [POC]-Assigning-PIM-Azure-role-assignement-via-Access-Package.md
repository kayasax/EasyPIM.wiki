NTLDR: Access package extension (logic app) can call a runbook (using it's managed identity), and the runbook can create PIM assignement for the targeted user and for the roles specified during the assignment.

Setup:  
1- Create an Automation account, and assign it a System Managed Identity
![image](https://github.com/user-attachments/assets/6cf883dc-2567-46d2-9e5f-a7be06be4fbf)  

2- Assign the owner role on the selected subscription
![image](https://github.com/user-attachments/assets/fc0e3715-91b1-4c3f-8e0f-012b1dba7f19)

3- Create a runtime environement and add the EasyPIM module from the galery  
![image](https://github.com/user-attachments/assets/83fec3fb-7891-4632-8e20-2ce3e8b68472)

4- Create a runbook, select the previously created environement and add following code
```PowerShell
[CmdletBinding()]
param (
    [Parameter()]
    $requestorId,
    [Parameter()]
    $requestorName,
    [Parameter()]
    $targetId,
    [Parameter()]
    $targetName,
    [Parameter()]
    $answers,
    [Parameter()]
    $AccessPackageId,
    [Parameter()]
    $AccessPackageName
)
try {
    "Logging in to Azure..."
    Connect-AzAccount -Identity
    write-verbose get-azcontext 

    "Import module EasyPIM..."
    import-module easyPIM

    $scope = $($answers[0].value)
    $rolename = $($answers[1].value)

    $rolename.split(',') | ForEach-Object {
        $role = $_
        " $requestorname ($requestorId is creating new assignment for $targetName ($targetId) in 442734fd-2546-4a3b-b4c7-f351bd5ff93a with role $role"
        if ($null -ne $role) {
        
            New-PimAzureResourceEligibleAssignment `
                -tenantID "9b08d26c-2c4e-45c8-9313-b700c2ee6e3d"`
                -subscriptionID "442734fd-2546-4a3b-b4c7-f351bd5ff93a"`
                -principalId "$targetId"`
                -roleName "$role"`
                -justification "Created by EasyPIM from Access Package $AccessPackageName ($AccessPackageId)"`
                -Verbose
        }
    } 
    "Done"
}
catch {
    Write-Error -Message $_.Exception
    throw $_.Exception
}
```

5- Create an Access Package extension  
Go to Access package/ Catalog select the catalog and click Add an extension  
![image](https://github.com/user-attachments/assets/b1c0d0d2-48ea-4c19-8ab2-2e17640b6b99)

6- This will create a Logic App. Add an action : Azure Automation/ Create job and fill parameters as bellow:
![image](https://github.com/user-attachments/assets/6b3e7312-31ab-4fa2-a3cf-cd0fef1324c1)


6- Create an access package, add a dummy resource like a group  
![image](https://github.com/user-attachments/assets/54d52547-9d6e-49df-9087-17b31c2307b2)

7- Configure the policy  
    a- Add these 2 questions:  
![image](https://github.com/user-attachments/assets/9df407a6-cb5e-4291-91a1-4dfdbfc5011f)

    b- Add the previously created extension:  
![image](https://github.com/user-attachments/assets/13297351-9815-4875-8ad5-e785e5a51075)


