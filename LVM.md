# rescan:
echo "- - -" > /sys/class/scsi_host/host0/scan
echo "- - -" > /sys/class/scsi_host/host1/scan 
echo "- - -" > /sys/class/scsi_host/host2/scan
# assume new drive now shows up as /dev/sdb
fdisk /dev/sdb # shorthand here
  n (new) 
 p 
 1
 default
 default
 t 
 8e (lvm)
  w 
pvcreate /dev/sdb1
vgcreate vg_workspace/dev/sdb1
vgchange -ay vg_workspace
lvcreate -l 100%VG vg_workspace
mke2fs -T ext4 /dev/vg_workspace/lvol0
echo "/dev/vg_workspace/lvol0 /workspace ext4 defaults 1 2" >> /etc/fstab
mkdir /workspace
mount /workspace 



extending lvm
via http://www.rootusers.com/how-to-increase-the-size-of-a-linux-lvm-by-expanding-the-virtual-machine-disk/
increased disk size on vmware
might be able to get away w/ 
	echo "- - -" > /sys/class/scsi_host/host0/scan
fdisk /dev/sdb (change as needed)
create new partition, using defaults
	N
	P 
	1
	default
	default 
	T 
	8e
	w
pvcreate /dev/sdb1
vgextend vg_jenkins /dev/sdb1
lvextend /dev/vg_jenkins/lvol0 /dev/sdb1

resize2fs /dev/vg_jenkins/lvol0