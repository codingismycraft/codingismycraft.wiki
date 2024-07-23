```
sudo parted /dev/sda
(parted) mklabel jp-backup
(parted) mkpart
(parted) print
```

At this point after running the `print` command you should see an 
output similar to the following:

```
parted) print                                                            
Model: Samsung PSSD T9 (scsi)
Disk /dev/sda: 4001GB
Sector size (logical/physical): 512B/512B
Partition Table: gpt
Disk Flags: 

Number  Start   End     Size    File system  Name         Flags
 1      2097kB  4001GB  4001GB  ext4         jp-backup-1

```

```
sudo mkfs.ext4 /dev/sda1
sudo e2label /dev/sda1 T9
sudo mkdir /run/media/john/T9
sudo mount /dev/sda1 /run/media/john/T9/
sudo chown -Rv john:john /run/media/john/T9/
```