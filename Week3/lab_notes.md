# Week 3 Lab - User and Group Management in Windows & Linux

**Names: Maryan D. Lusantas and Yasmin Fermin**
**Course & Section: BSIT4A**

**What I did**
I created and tested user accounts, groups, and file/folder permissions on both my Windows Server and Ubuntu Server VMs from Week 2, following the lab's Part 1-4 structure.

**Part 1 - Windows Server**
Created user student1 (password User@123) via Computer Management > Local Users and Groups
Added a description ("Test account for Week 3 Lab") and enabled "must change password at next logon"
Created a group LabUsers and added student1 as a member
Created C:\LabData and set LabUsers to Read & Execute only (no Write)
Part 2 - Ubuntu Server

**Commands that I used:**
sudo adduser student2 (password User@123)
sudo usermod -c "Test account for Week 3 Lab" student2
sudo groupadd labusers
sudo usermod -aG labusers student2
sudo mkdir /labdata
sudo chown root:labusers /labdata
sudo chmod 770 /labdata

**Part 3 - Verification & Troubleshooting**
*Windows*
Logged in as student1, had to change password on first login (worked as expected)
Could open C:\LabData (read access worked)
BUG: was able to create a file inside LabData even though only Read & Execute was granted
Found the cause: the built-in "Users" group still had access inherited from C:, and student1 is automatically part of Users
Fixed by going to Advanced Security Settings > Disable inheritance > Convert to explicit permissions > removed the Users entries
Retested and got Access Denied correctly after the fix

*Ubuntu*
Logged in as student2, could read and write to /labdata (correct since chmod 770 gives group full access)
Tightened permissions to 750 (removed group write)
Retested and got "Permission denied" correctly when trying to write
Used ls -ld and id student2 to confirm the permission change and group membership

**Part 4 - Faculty/Student Exercise**
*Windows*
Created faculty1 and student3, plus groups FacultyGroup and StudentGroup
C:\FacultyData -> FacultyGroup given Modify rights
C:\StudentData -> StudentGroup given Read only
Same inherited-Users-group bug happened again on both folders, fixed the same way

**Test results:**
faculty1 can open/write FacultyData - allowed (correct)
faculty1 cannot open StudentData - denied (correct)
student3 can open StudentData - allowed (correct)
student3 cannot write to StudentData - denied (correct)
student3 initially could open FacultyData (bug), denied after the fix (correct)

*Ubuntu*
*Commands that I used:*
sudo adduser faculty2 / sudo adduser student4
sudo groupadd facultygrp / sudo groupadd studentgrp
sudo usermod -aG facultygrp faculty2 / sudo usermod -aG studentgrp student4
sudo mkdir /facultydata /studentdata
sudo chown root:facultygrp /facultydata && sudo chmod 770 /facultydata
sudo chown root:studentgrp /studentdata && sudo chmod 750 /studentdata

**Test results:**
faculty2 can write to /facultydata - allowed (correct)
faculty2 cannot access /studentdata - denied (correct)
student4 can read /studentdata - allowed (correct)
student4 cannot write to /studentdata - denied (correct)
student4 cannot access /facultydata - denied (correct)

**Main issue I ran into**
The biggest issue was the inherited "Users" group permission on Windows overriding my more restrictive custom group permissions. This happened on all three folders (LabData, FacultyData, StudentData) since every local Windows account automatically belongs to the built-in Users group. I had to disable inheritance and manually remove the Users entry each time before the restrictions actually worked.

**Summary**
Both Windows Server and Ubuntu Server now have working user/group-based access control set up, with faculty and student roles properly separated on both systems. The main lesson was that default/inherited permissions can silently override custom group restrictions on Windows, so it's important to check Advanced Security Settings, not just the basic Security tab.