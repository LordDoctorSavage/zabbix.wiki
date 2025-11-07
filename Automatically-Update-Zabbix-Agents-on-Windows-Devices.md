### Preamble

In this tutorial I will demonstrate how to get Zabbix to automatically update agents.  This procedure compares the agent version to the server version and fires an alert, optionally based on Windows version

Environment:
Zabbix server version is 7.0.18\  
The agent versions range from 7.0.5 to 7.0.17.\  
All agents are operating in active mode.
Server and Agents are all configured with Timeout=30

### Configuring Items

By default, Zabbix collects the Zabbix Agent Version as a string.  We will need to to math, so a string is out.  The first thing we will do is create Dependant Items for the Major and Minor versions.  We are ignoring the Standard/LTS versioning as we only use the LTS branch.\
For the first four items, we will be using the template:  _Template Module Zabbix agent active_

**Zabbix Agent Major Version**

Create a new item and configure as follows:
```
* Item Tab:
Name:  Zabbix Agent Major Version
Type:  Dependant Item
Key:  agent.major.version
Type of information:  Numeric (unsigned)
Master Item:  Template Module Zabbix agent active:  Zabbix Agent Version

* Tags Tab:
Name:  Application - Value: Monitoring agent

* Preprocessing Tab:
1:
   Name:  Regular Expression
   Parameter 1:  ^(d+)
   Parameter 2:  \1

2:
   Name:  Discard unchanged with heartbeat
   Parameter:  1d

Type of information:  Numeric (unsigned)
```
Hit "Update" to save.

**Zabbix Agent Minor Version**

Reopen the item that you just created and choose "Clone".  Make the following changes to the cloned item:
```
* Item Tab:
Name:  Zabbix Agent Minor Version
Key:  agent.minor.version

* Preprocessing Tab:
1:
   Parameter 1:  (d+)$
```
Hit "Update" to save.

You should now start to see both the major and minor versions of the Zabbix agent populating in the Latest Data section.

The Zabbix server stores its version information internally, but we need to pass it to our hosts.  To do that, we must configure one master item and two dependant items.  Still using the _Template Module Zabbix agent active_ template.

**Zabbix Server Version**

Create a new item and configure as follows:
```
* Item tab
Name:  Zabbix Server Version
Type:  Zabbix internal
Key:  zabbix[version]
Type of information:  Text
Update Interval:  1h

* Tags tab
Name:  Application - Value:  Zabbix server

* Preprocessing tab
1:
   Name:  Discard unchanged with heartbeat
   Parameter:  1d

Type of information:  Text
```
Hit Update to save

**Zabbix Server Major Version**

Create another new item and configure as follows:
```
* Item tab
Name:  Zabbix Server Major Version
Type:  Dependant Item
Key:  server.major.version
Type of information:  Numeric (unsigned)
Master Item:  Template Module Zabbix agent active:  Zabbix Server Version

* Tags tab
Name:  Application - Value:  Zabbix server

*Preprocessing tab
1:
   Name:  Regular Expression
   Parameter 1:  ^(d+)
   Parameter 2:  \1

2:
   Name:  Discard unchanged with heartbeat
   Parameter:  1d

Type of information:  Numeric (unsigned)
```
Hit Update to save.

**Zabbix Server Minor Version**

Open the item you just created **Zabbix Server Version: Zabbix Server Major Version** and click Clone
```
* Item Tab:
Name:  Zabbix Server Minor Version
Key:  server.minor.version

* Preprocessing Tab:
1:
   Parameter 1:  (d+)$
```

You have now configured all of the items that you need to alert on incorrect Zabbix agent versions.  

**OPTIONAL:  Filtering by Windows Version**

I will cover this in another article and link here later.  I have two versions of the Zabbix Action operation script(s) and two trigger actions defined, one of which is universal, but cumbersome, one of which only works on Windows Server 2019+ (or any device with curl installed)

### Configuring Triggers

The next step in the process is to generate alerting.\
If you need to filter by Windows version, these triggers need to go on a Template that is linked to both the _Template Module Zabbix agent active_ template, and the _Template Module Windows generic by Zabbix agent active_ template.  I have my own custom templates at this layer, but a good default template is _Template OS Windows by agent active_.\
If you do not need to filter by Windows version, you can use the _Template Module Zabbix agent active_ template.

**Zabbix Major Version Out Of Date Trigger**

From the selected template, create a new Trigger with the following configuration:
```
* Trigger tab
Name:  {HOST.NAME} - Zabbix Agent Major Version Out Of Date - {ITEM.VALUE3}
Operational Data:  {ITEM.VERSION3}
Severity:  High
Expression:  (last(/[Template name]/agent.major.version < last(/[Template name]/server.major.version)) and last(/[Template name]/agent.version) <> ""
Allow manual close:  [X]
```
Hit Add/Update to save

**Zabbix Minor Version Out Of Date Trigger**

From the selected template, create a new Trigger with the following configuration:
```
* Trigger tab
Name:  {HOST.NAME} - Zabbix Agent Minor Version Out Of Date - {ITEM.VALUE3}
Operational data:  {ITEM.VALUE3}
Severity:  Information
Expression:  (last(/[Template name]/agent.minor.version < last(/[Template name]/server.minor.version)) and last(/[Template name]/agent.version) <> ""
Allow manual close: [X]

* Dependencies tab
Name:  [Template name]:  {HOST.NAME} - Zabbix Agent Major Verions Out Of Date - {ITEM.VALUE3}
```
You have now configured the triggers to fire when there is a mismatch between the Agent version and the Server version. A major version mismatch will trigger a High severity alert, a minor version mismatch will trigger an Information severity alert.  If both versions are out of date, only the High severity alert will fire.

### Automation - Scripts

Now is the fun part, automation!  We will use Action operation scripts and Trigger actions to make this work.\
This will require a Zabbix install script (available [here](https://github.com/LordDoctorSavage/zabbix/blob/main/zabbixinstall.ps1)) configured with your server settings, and uploaded somewhere reachable by every agent you need to update.\
I have my scripts stored in a download folder on our Zabbix server (https://[zabbix server fqdn]/dl), which is globally readable.

**Script Option 1 - Windows Server 2019/Windows 10 1803 or higher**

From the Scripts page, click Create script
```
Name:  Zabbix Agent Automatic Update - 2019+
Scope:  Action operation
Type:  Script
Execute on:  Zabbix agent
Commands:  cd %SYSTEMROOT%\Temp && del zabbixupdate.ps1 && curl -LO https://[zabbix server fqdn]/dl/zabbixupdate.ps1  && powershell -NoProfile -NonInteractive -ExecutionPolicy Bypass Start-Process powershell ".\zabbixupdate.ps1" -Windowstyle Hidden
```
Click Add/Update to save.

**Script Option 2 - Any Windows device that supports TLS1.2**

This option requires two scripts which will be linked together in a Trigger action.
Create each script with the Create script button

_Script One_
```
Name:  Zabbix Agent Automatic Update - 2016 and earlier - Step 1
Scope:  Action operation
Type:  Script
Execute on: Zabbix agent
Commands:  cd %SYSTEMROOT%\temp && del zabbixupdate.ps1 && powershell.exe -NonInteractive -NoProfile -ExecutionPolicy Bypass [Net.ServicePointManager]::SecurityProtocol ='Net.SecurityProtocolType]::Tls12 ; Invoke-Webrequest https://[zabbix server fqdn]/dl/zabbixupdate.ps1 -Outfile ".\zabbixupdate.ps1"
```
Click Add/Update to save

_Script Two_
```
Name:  Zabbix Agent Automatic Update - 2016 and earlier - Step 2
Scope:  Action operation
Type:  Script
Execute on: Zabbix agent
cd %SYSTEMROOT%\Temp && powershell -NoProfile -NonInteractive -ExecutionPolicy Bypass Start-Process powershell ".\zabbixupdate.ps1" -Windowstyle Hidden
```
Click Add/Update to save

### Automaton - Actions

We have written our scripts, now we need to tell Zabbix when to use them!

**Action Option 1 - Windows Server 2019/Windows 10 1803 or higher**

From the Trigger actions window click Create action
```
* Action tab
Name:  Zabbix Automatic Update - 2019+
Type of calculation:  Or
Conditions:
   Label: A
   Name:  Trigger equals [Template name]:  [Template name] - Zabbix Agent Major Version Out Of Date - *UNKNOWN*
   Label: B
   Name:  Trigger equals [Template name]:  [Template name] - Zabbix Agent Minor Version Out Of Date - *UNKNOWN*
 Enabled:  [X]

* Operations Tab
Default operation stop duration 60s
Operations:
   Steps:  1
   Details:  Run script "Zabbix Agent Automatic Update - 2019" on current host
   Start in:  Immediately
   Duration:  Default
```
Click Add/Update to save.

**Action Option 2 - Any version of Windows that supports TLS1.2**

From the Trigger actions window click Create action
```
* Action tab:
Name:  Zabbix Automatic Update - 2016 and earlier
Type of calculation:  Or
   Label: A
   Name:  Trigger equals [Trigger name]:  [Trigger name] - Zabbix Agent Major Version Out Of Date - *UNKNOWN*
   Label: B
   Name:  Trigger equals [Trigger name]:  [Trigger name] - Zabbix Agent Minor Version Out Of Date - *UNKNOWN*

* Operations tab:
Default operation step duration:  60s
Operations:
   Steps: 1
   Details:  Run script "Zabbix Agent Automatic Update - 2016 and earlier - Step 1" on current host
   Start in:  Immediately
   Duration: Default

   Steps:  2
   Details:  Run script "Zabbix Agent Automatic Update - 2016 and earlier - Step 2" on current host
   Start in 00:01:00
   Duration: Default
```
Click Add/Update to save.

### Postamble

I have had very good success with this method, though it may not work for all Windows host configurations, and sometimes computers are just assholes and don't do what they should.\
I would advise that before any major version update that you disable the Triggers and actions, and re-enable them when you are satisfied that your server is working correctly.\
This document is the result of hours and hours of research, testing, and trial and error.  It works for me, and I hope it helps you.  I'm always open to feedback if this has helped you, or if you are stuck somewhere.

### TODO
I'll eventually add some screenshots to this doc to help more visual learners.  I've tried to be as clear as possible with the instructions, but what's clear to me may not be to others.

I think we can probably make the more universal one work with just one script, but I was worried about the timeouts, so I thought I'd split it for now.