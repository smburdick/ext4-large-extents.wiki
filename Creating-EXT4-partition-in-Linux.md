```
# sudo parted /dev/vda
GNU Parted 3.4
Using /dev/vda
Welcome to GNU Parted! Type 'help' to view a list of commands.
(parted) select /dev/vda                                                  
Using /dev/vda
(parted) mklabel gpt                                                      
Warning: Partition(s) on /dev/vda are being used.
Ignore/Cancel? no                                                         
parted: invalid token: no
Ignore/Cancel? Ignore                                                     
Warning: The existing disk label on /dev/vda will be destroyed and all data on this disk will be lost. Do you
want to continue?
Yes/No? yes                                                               
Error: Partition(s) 1 on /dev/vda have been written, but we have been unable to inform the kernel of the change,
probably because it/they are in use.  As a result, the old partition(s) will remain in use.  You should reboot
now before making further changes.
Ignore/Cancel? Ignore                                                     
(parted) print                                                            
Model: Virtio Block Device (virtblk)
Disk /dev/vda: 429GB
Sector size (logical/physical): 512B/512B
Partition Table: gpt
Disk Flags: 

Number  Start  End  Size  File system  Name  Flags

(parted) mkpart primary ext4 1MB 1855MB                                   
(parted) print                                                            
Model: Virtio Block Device (virtblk)
Disk /dev/vda: 429GB
Sector size (logical/physical): 512B/512B
Partition Table: gpt
Disk Flags: 

Number  Start   End     Size    File system  Name     Flags
 1      1049kB  1855MB  1854MB  ext4         primary

(parted) quit                                                             
Information: You may need to update /etc/fstab.
```