<br>

This page shows how to partition and format a storage device (HDD/SSD/etc.).

### TABLE OF CONTENTS
- [Purpose/Motivation](#purposemotivation)
- [0) Identifying Your Device and Its Partitions](#0-identifying-your-device-and-its-partitions)
- [1) Partitioning](#1-partitioning)
- [2) Formatting](#2-formatting)

# Purpose/Motivation

There are 2 reasons for partitioning/formatting a storage device:
1) To initialize and begin using a newly bought storage device
2) To reuse an old drive
   - NOTE: Partitioning/formatting does not wipe data, it merely restructures a drive which makes the old data inaccessible without special software
   - Overwrite the data for proper data security

# Identifying Your Device and Its Partitions

`lsblk -o type,name,label,fstype,size,mountpoint,uuid`

# 1) Partitioning

Partitioning allows you to split storage on a device into multiple independent regions.
Even if you don't want to split storage into multiple regions, you will still have to partition the drive into a single partition.

<code>sudo cfdisk <b><i><ins>device</ins></i></b></code> where <b><i><ins>device</ins></i></b> is path to one of the devices in `/dev/`

# 2) Formatting

Formatting is setting up how data will be written/read to and from a partition.

### Universal Compatibility

This will format the drive so that it is readable/writable in Linux, MacOS, and Windows.

<pre>
sudo mkfs.exfat -n <b><i><ins>label</ins></i></b> <b><i><ins>partition</ins></i></b>

sudo parted <b><i><ins>device</ins></i></b>
    set 1 msftdata on
    q
</pre>


