## extended lvm partition 
```bash
pvresize /dev/sda3
vgdisplay
lvextend -L +220G /dev/rhel_rhel-template/home
resize2fs /dev/mapper/rhel_rhel--template-home
# OR
xfs_growfs /dev/mapper/rhel_rhel--template-home
```