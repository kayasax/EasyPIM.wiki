As I continued to experiment with EasyPIM in Azure Automation runbook ([check here](https://github.com/kayasax/EasyPIM/wiki/%5BPOC%5D-Assigning-PIM-Azure-role-assignement-via-Access-Package)), I found myself facing a common challenge:  

**Dynamic groups are not supported by PIM**.  

But, being the tech enthusiast that I am, I couldn't let this limitation stop me.  
So, I set out on a mission to find a workaround, and guess what? I did it! 🎉

_Imagine this: a runbook that automatically adds and removes PIM assignments for members of a dynamic group. Sounds like magic, right? Well, it's not magic—it's just a bit of clever automation. 🧙‍♂️✨_

### Here's how it works:

**The Config File** 📄: The solution revolves around a configuration file (a JSON hosted in Azure Key Vault) that describes the roles we want to assign to a group ID. This file is the heart of our operation.

**Managed Identity** 🔐: The runbook uses its managed identity to securely read the config file. This ensures that our secrets are safe and sound.

**Verification and Assignment** ✅: For each group, the runbook verifies if a PIM assignment is correctly assigned to each member. If not, it takes care of it. And if a user leaves the group, the runbook will remove the assignment previously created for them.


### Setting it up
* Like for the Access Package Extension ([check here](https://github.com/kayasax/EasyPIM/wiki/%5BPOC%5D-Assigning-PIM-Azure-role-assignement-via-Access-Package)), we will need An Automation account with an assigned System Managed Identity and to configure the PowerShell environement so it includes EasyPIM.

* We then provide the authorization for the Manage Identity to access the Key Vault where we will store the configuration file, for instance by granting the "Key vault Secret Users" role  
![image](https://github.com/user-attachments/assets/3b269e78-fdb3-4c1e-b6bc-7dbd05756e4e)
 
* Our config file is a simple Json describing the roles we want to assign to which GroupID.
Note that you can assign several roles at once! 😎  
Sample config.json:  
```json
{
    "groups": [
        {
            "id": "da7fc9e4-e8f7-4c44-aaac-b287ef91aea4",
            "rolename": "contributor",
            "type": "eligible",
            "scope": "subscription"
        },
        {
            "id": "d8544173-83e1-4cee-b97d-df301cd9efea",
            "rolename": "testrole,reader",
            "type": "eligible",
            "scope": "subscription"
        },
        {
            "id": "bd33a067-fd1d-4ca6-8286-ea7d0e44d5f6",
            "rolename": "testrole",
            "type": "eligible",
            "scope": "subscription"
        }
        
    ]
}
```
If we need to update the config we can use these simple commands:  
```
$secretvalue= Get-Content .\config.json -Raw | ConvertTo-SecureString -AsPlainText -Force
Set-AzKeyVaultSecret -VaultName "KVPIM" -Name "Config" -SecretValue $secretvalue
```

### Challenges and Key Points Learned

First, let's dive into the nitty-gritty of how PIM works behind the scenes. When an admin assigns a role in PIM, a schedule request is created. When the start time of this request arrives, a schedule instance is created, which finally makes the role available to the user. My challenge was to identify the requests created by the runbook so we could modify them as the membership changes. With limited fields available, I got creative and used the justification field for tagging purposes. The assignments created will have a justification like "PIMRunbookForGroup__". Ideally, we should also add a scope, but for the demo, it works at the subscription level only. Another tricky part was detecting if the assignment was removed by other means. I had to query all the assignments for each user and check the status of the latest created one. 🕵️‍♂️🔍

This approach not only provides a workaround for the PIM limitation but also ensures that our dynamic groups are always up-to-date with the correct PIM assignments. It's like having a personal assistant who never sleeps and always gets the job done! 🤖💼

So, if you're facing the same PIM limitation, give this solution a try. It's a fun experiment that brings a lot of value to your Azure environment. Plus, who doesn't love a bit of automation magic? ✨🔧

Happy automating! 🚀