# Week 2 Lab Notes – Windows & Ubuntu Server VM Setup

## What I did
I installed two virtual machines in VirtualBox: a Windows Server 2025 VM and an Ubuntu Server 24.04.4 VM. I used Windows Server 2025 instead of 2019/2022 since that's what was available on Microsoft's eval site now, and Ubuntu 24.04.4 instead of 22.04 since that's the current LTS version listed. Both are still recent LTS/eval releases so I figured it was fine.

## Windows Server VM
- Name: Windows_Server
- OS: Windows Server 2025 Standard Evaluation (Desktop Experience)
- RAM: 4096 MB
- CPU: 2 cores
- Disk: 50 GB (VDI, dynamically allocated)
- Network: default NAT adapter
- Login: Administrator / P@ssw0rd123
- Snapshot taken: "Clean Install – Windows Server"

Steps I followed:
1. Created new VM in VirtualBox, attached the Windows Server ISO
2. Went through the Windows Setup wizard manually (language, edition select, disk selection)
3. Let it install and reboot
4. Set the Administrator password on first boot
5. Logged in and confirmed Server Manager loaded
6. Took a snapshot of the clean install

## Ubuntu Server VM
- Name: Ubuntu_Server
- OS: Ubuntu Server 24.04.4 LTS
- RAM: 2048 MB
- CPU: 2 cores
- Disk: 30 GB (VDI, dynamically allocated)
- Hostname: ubuntu-server
- Login: admin / P@ssw0rd123
- Snapshot taken: "Clean Install – Ubuntu Server"

Steps I followed:
1. Created new VM in VirtualBox, attached the Ubuntu Server ISO
2. Used VirtualBox's unattended installation feature and set the username/password there
3. Let the installer run (it uses the curtin installer, showed a lot of log text scrolling but it was working)
4. Logged in at the text login prompt
5. Installed OpenSSH manually since the unattended installer didn't have that option:
   - `sudo apt update`
   - `sudo apt install openssh-server -y`
   - `sudo systemctl enable --now ssh`
6. Verified SSH was active and running with `sudo systemctl status ssh`
7. Took a snapshot of the clean install

## Issues I ran into
- Had trouble authenticating with my GitHub since it doesn't accept my GitHub password anymore for git operations, so I had to generate a Personal Access Token instead and use that as the password when pushing.
- First Ubuntu login attempt failed with "Login incorrect", I retyped the password more carefully and it worked the second time.
- Battery was low while downloading the ISOs so I had to plug in partway through.
- VirtualBox's unattended installation wizard for Ubuntu did not expose a direct option to install OpenSSH during setup, so it was installed manually after first login using apt.

## Summary
Both required virtual machines — Windows_Server and Ubuntu_Server — were successfully created, installed, and configured according to the specifications in the lab guide, with the noted substitution of newer available OS versions (Windows Server 2025 and Ubuntu 24.04.4 LTS in place of 2019/2022 and 22.04). Both VMs were verified to be operational: Windows Server was confirmed via a successful Server Manager login, and Ubuntu Server was confirmed via console login and a running OpenSSH service, which will support remote administration in upcoming labs. Clean-install snapshots were taken for both VMs to allow safe rollback in future exercises. All lab documentation and screenshots were committed and pushed to the class GitHub repository.
