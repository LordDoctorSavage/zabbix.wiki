Zabbix version:  7.0.27 - ITFlow version:  26.05.1

### Create an API Key in ITFlow
Administration > API Keys > New API key<br>
**Details tab**:  Give the key a name (eg. Zabbix Tickets), select clients, set expiration date.<br>
**Keys tab**:  Save your key and decryption password in a safe place, check the "I have made a copy of the keys" box, and click "Create"<br>

### Create a global macro in Zabbix
Administration > Macros > Add<br>
Set value to Secret Text (Consider using a vault for added security, additional setup required and not covered here)<br>
Set the name to {$ITFLOW_API_KEY}, paste the ITFlow API in the value field, give the macro a description to save yourself some future frustration.<br>
Click "Add/Update"<br>

### Create a host tag for each client
Data Collection > Hosts<br>
For _each client_ do the following:<br>
Select Host group for the client<br>
Use the "Select All" check box at the top of the hosts list<br>
Click Mass Add/Update at the bottom of the list<br>
From the Mass Add/Update window, select the Tags tab<br>
Check the Tags checkbox, select Add.<br>
Name:  Client_ID   Value:  The ITFlow Client ID associated with this client<br>
Click Add/Update<br>

### Create a Media type for ticket creation
Alerts > Media types<br>
From the **Media type** tab:<br>
Name:  ITFlow - Create Ticket<br>
Type:  Webhook<br>
Perameters:
| Name    | Value |
| -------- | ------- |
| api_key  | {$ITFLOW_API_KEY}    |
| client_id | {EVENT.TAGS.Client_ID}|
|ticket_details| {ALERT.MESSAGE}|
|ticket_subject| {ALERT.SUBJECT}|
|URL| https://[link to your ITFlow instance]/api/v1/tickets/create.php|
|zabbix_severity|{EVENT.NSEVERITY}|

Script:  [https://github.com/LordDoctorSavage/zabbix/blob/main/zabbix-create-ticket-itflow.js](https://github.com/LordDoctorSavage/zabbix/blob/main/zabbix-create-ticket-itflow.js)

Check "Process tags"<br>

_**Optional - Create event menu entry**_<br>
Check the Include event menu entry checkbox<br>
Menu entry name:  ITFlow Ticket<br>
Menu entry URL:  https://[link to your ITFlow instance]/agent/ticket.php?ticket_id={EVENT.TAGS.itflow_ticket_number}<br><br>
On the **Message templates** tab:<br>
Click Add<br>
Message type:  Problem<br>
Subject:  Zabbix alert - {HOST.NAME} - {EVENT.NAME}<br>
Message:
```
Host: <b>{HOST.NAME}</b><br>
Problem started at <b>{EVENT.TIME}</b> on <b>{EVENT.DATE}</b><br>
Problem name: <b>{EVENT.NAME}</b><br>
Severity: <b>{EVENT.SEVERITY}</b><br>
Operational data: <b>{EVENT.OPDATA}</b><br>
Original problem ID: <b>{EVENT.ID}</b><br>
<b>{TRIGGER.URL}</b><br>
```
Click Add/Update<br>
Click Add/Update in the Media type box to finish Media type creation

### Create a Media type for ticket resolution

Name:  ITFLow - Resolve Ticket<br>
Type:  Webhook<br>
Parameters:
| Name    | Value |
| -------- | ------- |
|api_key|{$ITFLOW_API_KEY}|
|client_id|{EVENT.TAGS.Client_ID}|
|resolveURL|(https://[your ITFlow URL]/api/v1/tickets/resolve.php)|
|ticket_id|{EVENT.TAGS.itflow_ticket_number}|

Script:  [https://github.com/LordDoctorSavage/zabbix/blob/main/zabbix-resolve-ticket-itflow.js](https://github.com/LordDoctorSavage/zabbix/blob/main/zabbix-resolve-ticket-itflow.js)

Check the Process tags checkbox (unsure if this is required for ticket resolution, but it's a checkbox, go nuts!)<br>

Click Add/Update<br>

### Create ITFlow API User
Users > User roles<br>
Create user role<br>
Name:  API User Role<br>
User type:  User<br><br>
If I'm being perfectly honest, I have no idea what permissions are required here, and will have to do some additional research.  I have given this role the following permissions and it works, but it may be more access than is strictly necessary.  Ideally, you would give the user only the access required to create those tickets, so use your judgment.  I will update the document when I have more information.<br>Unless mentioned, the checkbox should be unchecked.<br><br>
Access to UI elements:
Check Monitoring:  Problems, Hosts<br>
Access to modules:  Host availability, Problems, Problems by severity<br>
Access to actions:  Add problem comments, Change severity, Acknowledge problems, Suppress problems, Close problems, Execute scripts, Change problem ranking<br>
Click Add/Update<br><br>
Users > Users<br>
Create user<br>
**User tab**<br>
Username:  itflow-api<br>
Name:  ITFlow<br>
Last name:  Tickets<br>
Groups:  API User Group<br>
Password:  Not required, set to whatever.<br>
Everything else can be left as default.<br>
**Media tab**<br>
Click Add<br>  
Type:  ITFlow - Create Ticket<br>
Send to:  ITFlow [nb.  this field is required by Zabbix, but it is not by the Webhook Media type, so this must be set, but can be literally anything you want]<br>
When active/Use if severity: I would recommend leaving these as default, as we can adjust these settings in the Trigger action we will create in the next step<br>
Click Add<br>
Type:  ITflow - Resolve ticket<br>
Remaining settings as above.<br>
Click Add/Update<br>
Then click Add/Update on the User tab to create/Add/Update the user.

### Create Trigger action
Alerts > Actions > Trigger actions<br>
Click Create action<br>
nb.  The Trigger action is where you will customize your ticket creation with conditions.  I will assume that you want to create tickets for severity types 2 through 5 (P4, P3, P2, P1 in my setup) in one alert, but you can set multiple actions to handle different severities, or different times of day, or filter by tags etc etc etc.  There is a great deal of flexibility for when to fire an action.<br><br>
**Action tab**<br>
Add Operations:
Name:  Create ITFlow Ticket<br>
Conditions:  Add Trigger severity is greater than or equal to P4<br>
**Operations tab**<br>
Operations:  Add Operation:  Send message<br>
Send to users:  itflow-api (ITFlow Tickets)<br>
Send to media type:  ITFlow - Create Ticket<br>
Click Add/Update<br>
Add Recorvery operations<br>
Operation:  Send message<br>
Send to users:  itflow-api (ITFlow Tickets)<br>
Send to media type:  ITFlow - Resolve Ticket
Click Add/Update<br>.

### Final thoughts
Assuming I can get the scripts uploaded and linked, this should walk you through Zabbix ticket creation in ITFlow.