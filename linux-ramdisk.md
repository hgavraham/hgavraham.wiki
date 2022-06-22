### linux ramdisk 
```bash
mount -t tmpfs -o size=10G myramdisk /tmp/ramdisk
```

### mount on boot
```bash
echo "tmpfs         /ramdisk            tmpfs   nodev,nosuid,noexec,nodiratime,size=102400M    0 0" >> /etc/fstab     
```