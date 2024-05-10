Welcome to the vboxhelper wiki!
# basic commands
`VBoxManage startvm rhel8.9 --type headless`

# resize virtualbox partition on vdi
1. increase size of virtual disk
`$ VBoxManage modifymedium ~/image.vdi --resize 30000 # new size in MB`
2. mount vdi
`# rmmod nbd  # to be sure there is no old module/setting/image`
`# modprobe nbd max_part=16   `
`# qemu-nbd -c /dev/nbd0 /image/location/image.vdi `
3. enlarge partition with gparted
`parted /dev/nbd0`
then inside parted `print` to see partition and then sth similar to `resizepart PARTID ENDPOSGB`
where PARTID is number of partition as return by print and ENDPOS is end of partition counted from begining of disk e.g. 99GB
at the end type 'quit' and it is node unless you have Logic Volume Manager (LVM)
4. if you have LVM you need to (inside virtualbox machine):
-) resize physical volume for LVM e.g. `pvresize /dev/sda2`
-) resize/enlarge logical volume e.g. `lvextend -l +100%FREE /dev/mapper/rhel-root`
-) enlarge filesystem for XFS: `xfs_growfs /dev/mapper/rhel-root` for EXT3/4 `resize2fs /dev/mapper/rhel-root`