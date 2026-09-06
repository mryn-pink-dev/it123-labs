# Week 4 Lab Notes - File Systems and Storage Management

Names: Maryan D. Lusantas & Yasmin Fermin
Course, Year & Section: BSIT - 4A

**What I did**
Set up disk partitions and file system permissions on both Windows Server and Ubuntu Server, tested access with faculty and student accounts from Week 3, and completed the Part 4 exercise with a second disk on both systems.

*Part 1 - Windows Server*
Added a new 20GB virtual hard disk to the Windows_Server VM via VirtualBox Settings > Storage (had to fully power off the VM first, not just save state, since the SATA controller was maxed out on ports while it was running)
Opened Disk Management, created a New Simple Volume
Drive Letter: E: (FacultyData)
File System: NTFS
Size: 5 GB
Created folder E:\FacultyDocs
Permissions: FacultyGroup - Modify, StudentGroup - Read & Execute
Issue encountered

Same inherited "Users" group permission issue from Week 3 appeared again - student3 could initially create files in E:\FacultyDocs even with only Read & Execute granted. Fixed by disabling inheritance on the folder's Advanced Security Settings, converting to explicit permissions, and removing the Users entry.

*Part 2 - Ubuntu Server*

Commands used:

lsblk (detected new disk as /dev/sdb, 5GB)
sudo fdisk /dev/sdb (created partition 1, wrote changes with w)
sudo mkfs.ext4 /dev/sdb1
sudo mkdir /mnt/data
sudo mount /dev/sdb1 /mnt/data
df -h /mnt/data (confirmed mount, 4.9G available)
sudo chown root:facultygrp /mnt/data
sudo chmod 770 /mnt/data

*Part 3 - Verification & Troubleshooting*
Windows
faculty1: could create files in E:\FacultyDocs - allowed (correct)
student3: blocked by "Destination Folder Access Denied" when trying to create a file - denied (correct, after fixing the inherited Users-group issue)
Ubuntu
faculty2: touch /mnt/data/test.txt succeeded - allowed (correct)
student4: touch /mnt/data/test2.txt returned "Permission denied" - denied (correct)

*Part 4 - Student Exercise (10GB disk)*
Windows Server - Drive F: (FAT32)
Created a 10GB FAT32 partition, drive letter F: (PROJECTDATA)
Created folders F:\SharedFaculty and F:\SharedStudents

Finding: FAT32 does not support NTFS-style Security permissions - right-clicking either folder's Properties shows no Security tab at all, only General, Sharing, Previous Versions, and Customize.

Workaround: Used share-level permissions instead (Sharing > Advanced Sharing > Permissions), since that's the only access control FAT32 supports on Windows. This restricts access over the network share rather than at the local file-system level.

SharedFaculty share permission: FacultyGroup - Full Control, Change, Read
SharedStudents share permission: StudentGroup - Read only
Ubuntu Server - /projectdata (ext4, two-group ACLs)
New 10GB disk detected as /dev/sdc
sudo fdisk /dev/sdc (created partition, wrote changes)
sudo mkfs.ext4 /dev/sdc1
sudo mkdir /projectdata
sudo mount /dev/sdc1 /projectdata

Note: Regular Linux permissions only allow one owner and one group, so ACLs (setfacl) were used to give facultygrp and studentgrp different rights on the same directory:

Base ownership/permissions: root:facultygrp, chmod 770
sudo setfacl -m g:facultygrp:rwx /projectdata
sudo setfacl -m g:studentgrp:rx /projectdata
Verified with getfacl /projectdata (showed group:facultygrp:rwx and group:studentgrp:r-x)
Verification
faculty2 (facultygrp): touch /projectdata/test.txt succeeded - allowed (correct)
student4 (studentgrp): touch /projectdata/test2.txt denied, but cat /projectdata/test.txt succeeded - write denied, read allowed (correct)

**Reflection**

The trickiest part wasn't the commands themselves, it was the little setup steps around them. On the Windows side, I got stuck for a while adding a second virtual disk because the SATA controller's port count was maxed out, and I didn't realize the VM had to be fully powered off (not just "saved") before VirtualBox would let me change it. Then, after setting up permissions correctly, my student3 test account could still create files in the faculty folder even though the group permissions looked right - it turned out the drive's default inherited permissions (from the Users group) were overriding what I set, so I had to disable inheritance and remove that entry before the restriction actually applied. On Ubuntu, the file system commands themselves (fdisk, mkfs.ext4, mount, chmod) were more straightforward once I understood what each fdisk prompt was actually asking for.

These skills map directly onto real sysadmin work: setting up shared drives for departments, making sure one group can edit files while another can only view them, and mounting new storage without breaking existing data. The permission troubleshooting was probably the most "real world" part of the whole lab - in an actual job, checking effective permissions and understanding inheritance is exactly what you'd do when access isn't behaving the way the settings suggest it should.

**Summary**

Both Windows Server and Ubuntu Server now have working partitions with faculty/student access control tested and confirmed. Two extra findings came out of the Part 4 exercise: FAT32 doesn't support NTFS-style security permissions, so share-level permissions had to be used instead; and standard Linux permissions only support one group per file, so ACLs (setfacl) were needed to give facultygrp and studentgrp different access levels on the same /projectdata directory. Both issues were identified, explained, and worked around successfully.