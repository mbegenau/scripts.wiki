### Resizing the root partition of a virtual machine

Given the partitions are within an LVM, we take advantage of that by simply creating a new partition / physical volume and adding it to the volume group

1. Resize the virtual hard disk

   ```bash
   # if not VDI format, convert to that at first 
   #  -> you need free space of at least once, for a more safer
   #     approach twice the size of the image
   VBoxManage clonehd input.vmdk intermediate.vdi --format vdi
   # Now resize
   VBoxManage modifyhd intermediate.vdi --resize $SIZE_IN_MIB
   # Convert back to original format, if needed
   VBoxManage clonehd intermediate.vdi output.vmdk --format vmdk
   ```

2. Boot the virtual machine from an ISO
3. Resize the partition

   ```bash
   # Create a new partition
   gnome-disks
   # Have an overview
   lsblk
   # Make the new partition a physical volume
   pvcreate /dev/sdXY
   # Add the new physical volume to the volume group
   vgextend $GROUP_NAME /dev/sdXY
   # Let the partition use that new space
   lvextend -l +100%FREE /dev/$GROUP_NAME-$VOLUME_NAME
   # Run check2fs
   fsck -f /dev/$GROUP_NAME-$VOLUME_NAME
   # Now resize the file system
   resize2fs /dev/$GROUP_NAME-$VOLUME_NAME
   ```
