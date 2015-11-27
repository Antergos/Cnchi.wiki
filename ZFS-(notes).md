Device Initialization
=====================

### GPT

* Clean partition table
`zap-all device`

* Clear all magic strings (mdadm, lvm, partition table, ...)
`dd if=/dev/zero of=device bs=512 count=2048`

* Create fresh GPT
`sgdisk clear device`

* Inform the kernel of the partition change
`partprobe device`

### MBR

* Clear partition table
`dd if=/dev/zero of=device bs=512 count=2048`

* Create fresh MBR
`parted mktable device msdos`

--------------------------------------------------


## Create partitions

### GPT

#### Not UEFI

* Create BIOS boot partition (EF02) 2MB
* Create BOOT partition (8300) 512MB ext4

#### UEFI

##### GRUB

* Create EFI partition (EF00) 200MB fat32
* Create BOOT partition (8300) 512MB ext4

##### systemd-boot (aka gummiboot), rEFInd

* Create a unique EFI/BOOT partition (EF00) 512MB fat32 

### MBR

TODO

## Create ZFS (real stuff starts here!)

