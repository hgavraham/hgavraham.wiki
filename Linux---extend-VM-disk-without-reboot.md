### step1
```
fdisk -l
```
### step2
```
echo 1>/sys/class/block/sdX/device/rescan
OR
echo 1>/sys/class/scsi_device/X:X:X:X/device/block/device/rescan
```

### step3
```
fdisk /dev/sdX
# delete the partition you want to extand
Command (m for help): d
Partition number (1-3, default 3): 3

Partition 3 has been deleted.

Command (m for help): n

```



[Source](https://kerneltalks.com/disk-management/how-to-rescan-disk-in-linux-after-extending-vmware-disk/)