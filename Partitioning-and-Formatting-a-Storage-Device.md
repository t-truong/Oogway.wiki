<br>

This page shows how to partition and format a storage device (HDD/SSD/etc.) for usage.

### TABLE OF CONTENTS
- [Purpose/Motivation](#purposemotivation)
  - [Partitioning](#partitioning)
  - [Formatting](#formatting)
- [Identifying Your Device and Its Partitions](#identifying-your-device-and-its-partitions)
- [For Universally Compatible Device](#for-universally-compatible-device)

# Purpose/Motivation

There are 2 reasons for partitioning/formatting a storage device:
1) To initialize and begin using a newly bought storage device
2) To reuse an old drive
   - NOTE: Partitioning/formatting does not wipe data, it merely restructures a drive which makes the old data inaccessible without special software
   - Overwrite the data for proper data security

### Partitioning

Partitioning allows you to split storage on a device into multiple independent regions.
Even if you don't want to split storage into multiple regions, you will still have to partition the drive into a single partition.

### Formatting

Formatting is setting up the partition's file system that determines how data will be written/read.

# Identifying Your Device and Its Partitions

`lsblk -o type,name,label,fstype,size,mountpoint,uuid`

# For Universally Compatible Device

The process below will partition and format to be compatible with Linux, Mac OS, and Windows.

1) **Partitioning**:
   - <code>sudo cfdisk <b><i><ins>device</ins></i></b></code>
   - <b><i><ins>device</ins></i></b> is path to one of the devices in `/dev/`
   - Set `partition type` to `Microsoft basic data`
2) **Formatting**:
   - <code>sudo mkfs.exfat -n <b><i><ins>label</ins></i></b> <b><i><ins>partition</ins></i></b></code>
   - <b><i><ins>label</ins></i></b> is user given name for the partition
   - <b><i><ins>partition</ins></i></b> is one of the partitions in `/dev/`
3) **Enable Compatibility**:
   - <pre>
     sudo parted <b><i><ins>device</ins></i></b>
         set 1 msftdata on
         q
     </pre>
- **Example**:
<pre>
sudo cfdisk /dev/sda
sudo mkfs -n MyLabel /dev/sda1
sudo parted /dev/sda
    set 1 msftdata on
    q
</pre>