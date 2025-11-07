### Preamble

Service alerts are a pain, most of the time you just restart the service and it clears.  Simple enough, but it takes time and effort that could be put to use listening to [Blamethrower](https://linktr.ee/blamethrower)!

In this tutorial I'll show you how to handle most service alerts silently and without intervention.

We will be working in the _Template Module Windows services by Zabbix agent active_ template.

### Define Macros

We will need two macros defined in our template.  The {$SERVICE.DELAY} macro determines how long we'll wait before giving up.  The {$SERVICE.NAME} macro passes the low level discovery service name to a user macro.
```
Macro                 Value
{$SERVICE.DELAY}      10m
{$SERVICE.NAME}       {#SERVICE.NAME}
```
### Update Item Prototype
Click on Item Prototypes and select State of service "{#SERVICE.NAME}" ({SERVICE.DISPLAYNAME}) and add the following:
```
* Tags tab
Name:  Service Name - Value: {#SERVICE.NAME}
```
Both Item prototypes should already have the Application Services tag

### Configure Trigger Prototypes
We'll set up two triggers here, with the goal of you never seeing either of them.  The P5 will fire right away and trigger your actions, and the P2 will only fire if the service is still down after {$SERVICE.DELAY}
```
1:
   Severity: P2
   Name: {HOST.NAME} - "{#SERVICE.NAME}" ({#SERVICE.DISPLAYNAME}) is not running (startup type {#SERVICE.STARTUPNAME})
   Expression:  min(/Template Module Windows services by Zabbix agent active/service.info["{#SERVICE.NAME}",state],{$SERVICE.DELAY}) <> 0 and last(/Template Module Windows services by Zabbix agent active/service.info["{#SERVICE.NAME}",startup]) < 2

2:
   Severity: P5
   Name:  Internal - No Action Required - {HOST.NAME} - "{#SERVICE.NAME}" is being restarted by Zabbix
   Expression:  last(/Template Module Windows services by Zabbix agent active/service.info["{#SERVICE.NAME}",state]) <> 0 and last(/Template Module Windows services by Zabbix agent active/service.info["{#SERVICE.NAME}",startup]) < 2
```
### Configure scripts

I will show you two methods, a very simple one, and a more advanced one that requires a file download on the host.

**Method One**

Click Create script on the script page and enter the following:
```
Name:  Windows - Automatic Service Restart
Scope:  Action operation
Type:  Script
Execute on:  Zabbix agent
Commands"  sc start "{EVENT.TAGS.ServiceName}"
```
Click Add/Update to save

**Method Two** 

Download [this script](https://github.com/LordDoctorSavage/zabbix/blob/main/restartservice.ps1) and place it in a folder that is accessible to all of your hosts.  I host this in a globally readable folder on my Zabbix server:  https://[zabbix servier fqdn]/dl/restartservice.ps1

Click Create script on the Scripts page and enter the following:
```
Name:  Windows - Automatic Service Restart - Advanced
Scope:  Action Operation
Type:  Script
Execute on:  Zabbix agent
Commands:  cd [path to Zabbix agent folder] && if not exist Scripts\ mkdir Scripts && if not exist servicerestart.ps1 curl -LO https://[path to]/restartservice.ps1 && powershell.exe -NoProfile -ExecutionPolicy Bypass -file "[path to zabbix agent folder]\Scripts\servicerestart.ps1" -service {EVENT.TAGS.ServiceName}
```
If you have created both scripts, you can mix and match in the Trigger action.  

### Configure action

From the Trigger actions screen, click Create action and enter the following:
```
* Action tab
Name:  Windows - Automatic Service Restart
Type of calculation:  and
Conditions

1:
   Label: A
   Name:  Trigger severity equals P5
2:
   Label: B
   Name:  Tag name equals "Service Name"

Enabled: [X]

* Operations tab
Default operation step duration 2m
Operations:
1:
   Steps: 2
   Details:  Run script "Windows - Automatic Service Restart"
   Start in:  00:02:00
   Duration 300s
2:
   Steps: 3
   Details:  Run script "Windows - Automatic Service Restart - Advanced"
   Starts in:  00:07:00
   Duration:  300s
```
Click Add/Update to save

### Postamble
If you would rather avoid using the advanced script, have the action try the basic script both times.  This change dropped the number of service alerts we get dramatically, and it keeps our clients hosts running everything it should be!

I'm not going to cover it here, but this works very well if you have your service discovery limited only to Services that you/your clients deem system critical.  You might never see a service alert again!

### TODO

Formatting pass, add screenshots, world domination...