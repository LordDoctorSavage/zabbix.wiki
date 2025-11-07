### Preamble

If you, like me, manage a large Zabbix instance with a huge variance in host types, a one-size-fits-all solution probably won't work.  When I first started out, I'd have entire custom templates to make minor changes...  Then I discovered the power of Zabbix Macros!

While the out of the box macros do help make life easier, customizing them allows for much more flexibility and utility.  

In this tutorial, I will cover _Drive Space_, _CPU Utilization_, and _Memory Utilization_.  We will use macros to easily customize thresholds at the device level.

### Drive Space Macros

For this section, we will be working in the _Template Module Windows filesystems by Zabbix agent active_ template, and borrow it's default macro naming format for our new macros.  Our Macros will therefore all start with {$VFS.FS.\
Customize all values to suitable baselines for your environment, and label them clearly, we use P1-P5 for our severity levels, so the macros are named to reflect that.

**Time Macros**

Time Macros will allow us to quickly and easily make changes to the time threshold at the device level.
```
{$VFS.FS.DELAY.P2}     5m
{$VFS.FS.DELAY.P3}     5m
{$VFS.FS.DELAY.P4}     24h
```
**Utilization Macros**

Utilzation macros allow us to make changes to the drive usage percentage threshold. 
```
{$VFS.FS.PUSED.P2}     99
{$VFS.FS.PUSED.P3}     95
{$VFS.FS.PUSED.P4}     90
```
**Free Space Macros**

Free Space macros allow us to make changes to the free space threshold.
```
{$VFS.FS.FREE.P2}      5GB
{$VFS.FS.FREE.P3}      10GB
{$VFS.FS.FREE.P4}      20GB
```

### Drive Space Macros In Action

Now that we have defined our macros and decided on values that represent a good baseline, we can create triggers that take advantage of them.  I have 3 sets of macros, and have three triggers related to them.

We will be working in the Discovery section of the _Template Module Windows filesystems by Zabbix agent active_ template.\
We will need 4 Item Prototypes as follows:  (Any field not mentioned can be configured to your taste)
```
Name                         Key                                  Type 
{#FSNAME}: Free Space        vfs.fs.size[{#FSNAME},free]          Zabbix agent (active)
{#FSNAME}: Space utilization vfs.fs.size[{#FSNAME},pused]         Zabbix agent (active)
{#FSNAME}: Total space       vfs.fs.size[{#FSNAME},total]         Zabbix agent (active)
{#FSNAME}: Used space        vfs.fs.size[{#FSNAME},used]          Zabbix agent (active)
```

We will then need 3 Trigger prototypes as follows:
```
1:
   Severity:  P2
   Name:  {HOST.NAME} - {#FSNAME}:  Disk space is critically low (usage > {$VFS.FS.PUSED.P2}% for {$VFS.FS.DELAY.P2} - {ITEM.VALUE2} Free
   Operational Data:  Space used:  {ITEM.LASTVALUE2} of {ITEM.LASTVALUE3} - ({ITEM.LASTVALUE1}%)
   Expression:  min(/[Template name]/vfs.fs.size[{#FSNAME},pused,{$VFS.FS.DELAY.P2}]>{$VFS.FS.PUSED.P2} and last(/[Template name]/vfs.fs.size[{#FSNAME},free] < {$VFS.FS.FREE.P2} and last(/[Template name]/vfs.fs.size[{#FSNAME},total] > 0

2:
   Severity:  P3
   Name:  {HOST.NAME} - {#FSNAME}:  Disk space is low (usage > {$VFS.FS.PUSED.P3}% for {$VFS.FS.DELAY.P3} - {ITEM.VALUE2} Free
   Operational Data:  Space used:  {ITEM.LASTVALUE2} of {ITEM.LASTVALUE3} - ({ITEM.LASTVALUE1}%)
   Expression:  min(/[Template name]/vfs.fs.size[{#FSNAME},pused,{$VFS.FS.DELAY.P3}]>{$VFS.FS.PUSED.P3} and last(/[Template name]/vfs.fs.size[{#FSNAME},free] < {$VFS.FS.FREE.P3} and last(/[Template name]/vfs.fs.size[{#FSNAME},total] > 0

   Depends on:  P2 alert above

3:
   Severity:  P4
   Name:  {HOST.NAME} - {#FSNAME}:  Disk space is low (usage > {$VFS.FS.PUSED.P4}% for {$VFS.FS.DELAY.P4} - {ITEM.VALUE2} Free
   Operational Data:  Space used:  {ITEM.LASTVALUE2} of {ITEM.LASTVALUE3} - ({ITEM.LASTVALUE1}%)
   Expression:  min(/[Template name]/vfs.fs.size[{#FSNAME},pused,{$VFS.FS.DELAY.P4}]>{$VFS.FS.PUSED.P4} and last(/[Template name]/vfs.fs.size[{#FSNAME},free] < {$VFS.FS.FREE.P4} and last(/[Template name]/vfs.fs.size[{#FSNAME},total] > 0

   Depends on:  P3 alert above
```
Alerts will trigger when the usage percentage is above the {$VFS.FS.PUSED.Px} threshold for {VFS.FS.DELAY.Px} minutes AND the free space is below the {$VFS.FS.FREE.Px} threshold.
 
### CPU Usage Macros

Coming soon...

### Memory Usage Macros

Coming soon...

### Postamble

These macros allow you to make host level changes with ease, and provide the flexibility to control your host thresholds at a granular level.\

### TODO
Still need to fill out the CPU and Memory ones.  I'll probably add a section on how to modify macros on a host as well.
Also screenshots and formatting.