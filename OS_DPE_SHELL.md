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
ipmo .\os_dpe_shell.psm1
```
a profile.ps1 is located in the modules directory. 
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
if you do  not use the profile.ps1, you have to specify default values with every command.

first things to get started with is done using the provider authentication. this means we need the token of an administrator with admin scope on the avamar project. the command use for this is Get_OStoken

example:
```Powershell
Admintoken = Get-OSToken -OS_USERNAME admin -OS_Password Password123! -scope project -OS_PROJECT_NAME avamar
```
the token is stored in the token member of the variable, and also metadata as expiration time, scoped project etc
![image](https://cloud.githubusercontent.com/assets/8255007/18750417/4cb17f8e-80db-11e6-9c1c-609e03421f91.png)

we now can address each admin scope command with the -token $Admintoken.token
also, login with a procejt admin, we will need taht for scoping on our projects
```Powershell
$Project_Admintoken = Get-OSToken -OS_USERNAME Prod_admin -OS_Password Password123! -scope project -OS_PROJECT_NAME clubse_Production
```
to prove the token works, we now run 
```Powershell
Get-OSprojects -token $Project_Admintoken.Token | ft
```
![image](https://cloud.githubusercontent.com/assets/8255007/18750842/1bdc603e-80dd-11e6-8bc0-eb11d08766ee.png)
 
as the first step, we register the Protection Provider with our avamar server
the Command used is Register-DPEProtectionProvider  

```Powershell
Register-DPEprotectionProviders -token $Admintoken.Token
```

![image](https://cloud.githubusercontent.com/assets/8255007/18750274/c0e9d4e2-80da-11e6-9667-295bf6a4129d.png)

you can view your registerd providers at any time with
```Powershell
Get-DPEprotectionProviders -token $Admintoken.Token
```
![image](https://cloud.githubusercontent.com/assets/8255007/18750898/5014e61e-80dd-11e6-8fcf-fef9ae3fc548.png)

now we have to Register Projects to be used with Openstack DPE

use  the command Get-OSprojects with Project Admin Scope to get you Project ID´s / Names
and add the desired project to the potection provider 
**this must be done using a provider admin**
```Powershell
Get-OSprojects -token $Project_Admintoken.Token | where name -match Prod
Get-DPEprotectionProviders -token $Admintoken.Token | Add-DPEprojects -token $Admintoken.Token -OS_Project_ID f20cbca22e824deab6eb309e5fb419ce -OS_Project_Name clubse_Production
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
