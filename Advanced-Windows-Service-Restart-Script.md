### Preamble

The purpose if this script is to handle any and all Windows service starts/restarts.  I built it to work as either a manual or trigger action in Zabbix, but it can be run from a PowerShell command prompt.

The short service name is passed externally to the script as a variable.
eg: **./restartservice.ps1 spooler** to restart the Print Spooler service.

The script has different logic based on the service state.  It handles _Running_, _Stopped_, _Paused_, _Start Pending_, and _Stop Pending_.

For _Running_, _Start Pending_ and _Stop Pending_ it will find the PID and use taskkill to end the process.

### Script
```
##### Advanced Windows Service Restart Script
##### Written by Brandon E.M. Savage
##### Version 1.0
##### 2025-11-06
param(
[string]$service
)

# Use Get-Service to find the service Status

$query = get-service -Name "$service"

# Stopped service:  Restart the service

if ($query.Status -eq 'Stopped') {
Restart-Service -Name "$service"
Write-Output "Starting Stopped Service $service"
}

# Running service:  Find the PID, kill the process, re-start the service

if ($query.Status -eq 'Running') {
$id = Get-CimInstance -Class Win32_Service -Filter "Name LIKE '$service'" |
Select-Object -ExpandProperty ProcessId

$process = Get-Process -Id $id

Start-Process taskkill.exe -Args "-f -PID $id"

Restart-Service -Name "$service"

Write-Output "Killed PID $id and restarted $service"
}

# Paused service:  Resume the service

if ($query.Status -eq 'Paused') {
Resume-Service -Name "$service"
Write-Output "Resuming Paused Service $service"
}

# Start Pending service:  Find the PID, kill the process, restart the service

if ($query.Status -eq 'Start Pending') {
$id = Get-CimInstance -Class Win32_Service -Filter "Name LIKE '$service'" |
Select-Object -ExpandProperty ProcessId

$process = Get-Process -Id $id

Start-Process taskkill.exe -Args "-f -PID $id"

Restart-Service -Name "$service"

Write-Output "Killed PID $id and restarted $service"
}

# Stop Pending service:  Find the PID, kill the process, restart the service

if ($query.Status -eq 'Stop Pending') {
$id = Get-CimInstance -Class Win32_Service -Filter "Name LIKE '$service'" |
Select-Object -ExpandProperty ProcessId

$process = Get-Process -Id $id

Start-Process taskkill.exe -Args "-f -PID $id"

Restart-Service -Name "$service"

Write-Output "Killed PID $id and restarted $service"
}
```
### TODO

I think Start Pending may need another pass to make sure that's the best way to handle that service status.
