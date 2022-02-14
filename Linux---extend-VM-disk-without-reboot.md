### step1
```
fdisk -l
```
### step2
```
echo 1>/sys/class/block/sdd/device/rescan
OR
echo 1>/sys/class/scsi_device/X:X:X:X/device/block/device/rescan
```

### step3
```
fdisk /dev/sdX
```


[Source](https://kerneltalks.com/disk-management/how-to-rescan-disk-in-linux-after-extending-vmware-disk/)