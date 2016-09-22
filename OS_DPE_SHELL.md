Welcome to the os_dpe_shell wiki!
##about
os_dpe_shell is a powershell extension for the avamar openstack dpe rest api.

## conventions
commands to keystone/openstack api start with OS
commands to avamar dpe api start with DPE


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

we now can address each command with the -token $Admintoken.token

to prove the token works, we now run 
```Powershell
Get-OSprojects -token $Admintoken.Token | ft
```
![image](https://cloud.githubusercontent.com/assets/8255007/18750119/246ca054-80da-11e6-8af1-fbe6895299da.png)  

as the first step, we register the Protection Provider with our avamar server
the Command used is Register-DPEProtectionProvider  

```Powershell
Register-DPEprotectionProviders -token $Admintoken.Token
```

![image](https://cloud.githubusercontent.com/assets/8255007/18750274/c0e9d4e2-80da-11e6-9667-295bf6a4129d.png)