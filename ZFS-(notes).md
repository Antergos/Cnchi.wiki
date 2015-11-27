Device Initialization
=====================

## GPT

* Clean partition table
`zap-all device`

* Clear all magic strings (mdadm, lvm, partition table, ...)
`dd if=/dev/zero of=device bs=512 count=2048`

* Create fresh GPT
`sgdisk clear device`

* Inform the kernel of the partition change
`partprobe device`

## MBR

* Clear partition table
`dd if=/dev/zero of=device bs=512 count=2048`

* Create fresh MBR
`parted mktable device msdos`

--------------------------------------------------


## Create partitions

### GPT
