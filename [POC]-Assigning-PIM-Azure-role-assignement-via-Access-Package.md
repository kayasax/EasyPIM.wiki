NTLDR: Access package extension (logic app) can call a runbook (using it's managed identity), and the runbook can create PIM assignement for the targeted user and for the roles specified during the assignment.

Setup:  
1- Create an Automation account, and assign it a System Managed Identity
![image](https://github.com/user-attachments/assets/6cf883dc-2567-46d2-9e5f-a7be06be4fbf)  

2- Assign the owner role on the selected subscription
![image](https://github.com/user-attachments/assets/fc0e3715-91b1-4c3f-8e0f-012b1dba7f19)

3- Create a Create an Access Package extension  
Go to Access package/ Catalog select the catalog and click Add an extension  
![image](https://github.com/user-attachments/assets/b1c0d0d2-48ea-4c19-8ab2-2e17640b6b99)


