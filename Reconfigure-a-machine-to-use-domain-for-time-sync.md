Q. How can I reconfigure a machines time configuration to sync from the domain hierarchy?

A. Normally the PDC FSMO at the forest root domain will synchronize from an external time server.<br>
All other domain controllers and domain members should synchronize from the domain hierarchy.<br>
To configure this on every machine (except the forest root PDC FSMO):

Open an elevated command prompt<br>
Run commands:
```batch
w32tm /config /syncfromflags:DOMHIER /update
w32tm /resync /nowait
net stop w32time
net start w32time
```
If this does not work try again but this time for the resync command add **/rediscover**.</br>

You can check the time source and state using:
```batch
w32tm /query /source
w32tm /monitor
```
[source](https://www.itprotoday.com/windows-server/reconfigure-machine-use-domain-time-sync)