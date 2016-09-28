Welcome to the os_dpe_shell wiki!
##about
os_dpe_shell is a powershell extension for the avamar openstack dpe rest api.

## conventions
commands to keystone/openstack api start with OS
commands to avamar dpe api start with DPE
##hint
you can use the -verbose to the the json requests issued to Openstack / Avamar API

it is expected to have openstack, dpe-proxy-service, dpe-proxy-image and api-image deployed .
to get started:
load the os_dpe_module via powershell
```Powershell
ipmo .\os_dpe_shell.psd1
```
![image](https://cloud.githubusercontent.com/assets/8255007/18897049/0f461164-8527-11e6-9b41-d9fa42520e5f.png)

a profile.ps1 that hosst the openstack config data is located in the modules directory. 
##example
```
$Global:OS_USERNAME = "admin"
$Global:OS_PASSWORD = "Password123!"
$Global:OS_KEYSTONE_IP = "192.168.2.203"
$Global:OS_KEYSTONE_PORT = 5000
$GLobal:MC_USERNAME = "MCUser"
$Global:MC_Password = "Password123_"
$Global:AVAMAR_IP = "192.168.2.31"
$Global:DPE_API_IP = "172.16.3.13"
$Global:OS_DOMAIN = "default"
$Global:OS_Zone_ID = "nova"
$Global:OS_API_VER = "v3"
```
adjust the values to your need and run
```
.\profile.ps1
```
![image](https://cloud.githubusercontent.com/assets/8255007/18897088/576301dc-8527-11e6-92ac-1f0cc540ba30.png)


if you do  not use the profile.ps1, you have to specify default values with every command.
login tokens for required commands will be created from the profile.ps1. if you do not have access to the ressources, you will receive a 403 message


to prove the token works, we now run 
```Powershell
Get-OSprojects
```
![image](https://cloud.githubusercontent.com/assets/8255007/18897118/954325ea-8527-11e6-832c-192c0527e7d8.png)

as the first step, we register the Protection Provider with our avamar server
the Command used is Register-DPEProtectionProvider  

```Powershell
Register-DPEprotectionProviders
```

![image](https://cloud.githubusercontent.com/assets/8255007/18750274/c0e9d4e2-80da-11e6-9667-295bf6a4129d.png)

you can view your registerd providers at any time with
```Powershell
Get-DPEprotectionProviders 
```
![image](https://cloud.githubusercontent.com/assets/8255007/18897145/cd4f1eee-8527-11e6-914c-3425fd8108d8.png)

now we have to Register Projects to be used with Openstack DPE

use  the command Get-OSprojects with Project Admin Scope to get you Project ID´s / Names
and add the desired project to the potection provider 
**this must be done using a provider admin**
```Powershell
Get-OSprojects | where name -match Prod
Get-DPEprotectionProviders  | Add-DPEprojects -OS_Project_ID f20cbca22e824deab6eb309e5fb419ce -OS_Project_Name clubse_Production
```
![image](https://cloud.githubusercontent.com/assets/8255007/18751442/5ccabc24-80df-11e6-8494-8fd6ef2876fe.png)

the "admin project", domain and project should now pe propagated to avamar:
![image](https://cloud.githubusercontent.com/assets/8255007/18751637/fb4effd6-80df-11e6-89c4-138f3eb9dd68.png)  

now we can start to add instances (nova servers) to the dpe !
this is done as the project admin, not as provider admin !
you can use Get-OSservers to get the sinstances for a Projects:

```Powershell
Get-OSservers -token $Project_Admintoken.Token -OS_PROJECT_ID f20cbca22e824deab6eb309e5fb419ce
```
![image](https://cloud.githubusercontent.com/assets/8255007/18752960/40a0ae46-80e4-11e6-8ba2-46b19bc553eb.png)

to add an instance, use 

```Powershell
Add-DPEinstances -token $Project_Admintoken.Token -OS_Project_ID f20cbca22e824deab6eb309e5fb419ce -OS_Instance_ID 11049e15-47ed-4518-a076-05fcd90b769e -OS_Instance_Name cirros_test_for_avamar-1
```

![image](https://cloud.githubusercontent.com/assets/8255007/18753133/bcbbc934-80e4-11e6-964a-c36d809fd316.png)
![image](https://cloud.githubusercontent.com/assets/8255007/18753161/cf7a32b8-80e4-11e6-8d8d-21690f59a8f6.png)


##Start an Ad-Hoc Backup
```Powershell
Start-DPEbackups -token $Project_Admintoken.Token -OS_Instance_ID ce35cad6-3f2a-4fde-a5db-cbf502e4eb2f
```
![image](https://cloud.githubusercontent.com/assets/8255007/18754699/e1aea2b6-80e9-11e6-9681-e96c4283dd0b.png)

##Backup Verify Backup Runs
![image](https://cloud.githubusercontent.com/assets/8255007/18754637/a72c40a8-80e9-11e6-878f-86bf852db053.png)
