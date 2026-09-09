**Name:** Maryan D. Lusantas & Yasmin Fermin
**Course & Sec:** BSIT 4A

# Week 5 - System Initialization and Service Management

**Part 1 - Boot Process**

`systemctl get-default` - Shows what target (boot mode) the system uses. Mine showed `graphical.target` instead of `multi-user.target`, which just means my VM has a desktop environment installed.

`systemctl list-units --type=target` - Lists all the boot targets currently loaded and active on the system, like `multi-user.target`, `network.target`, `sysinit.target`, etc.

`sudo systemctl isolate rescue.target` - Switches the system into rescue/maintenance mode. Most services stop and you get a minimal shell for troubleshooting.

`systemctl isolate multi-user.target` - Switches back to normal multi-user mode (CLI, no GUI) after being in rescue mode.

**Part 2 - Service Management**

`systemctl list-units --type=service --state=running` - Lists every service that's currently active/running on the system.

`systemctl status ssh` - Shows detailed status for one specific service (ssh in this case) - whether it's active, enabled, its process ID, and recent log lines.

`sudo systemctl stop ssh` - Stops the ssh service immediately. Status changes to `inactive (dead)`.

`sudo systemctl start ssh` - Starts the ssh service. Status changes back to `active (running)`.

`sudo systemctl restart ssh` - Stops and starts the service in one command - useful after changing a config file.

`sudo systemctl enable ssh` - Sets the service to start automatically on boot (creates a symlink in the systemd target's `.wants` folder).

`sudo systemctl disable ssh` - Removes the service from auto-start at boot. It won't run unless started manually.

`systemctl is-enabled ssh` - Quick check that just prints `enabled` or `disabled`, without all the other status details.

**Part 3 - Troubleshooting**

`sudo systemctl stop ssh` (used to simulate a failure) - Manually stopped ssh so I could practice diagnosing a "down" service.

`systemctl status ssh` - Confirmed the service was `inactive (dead)` after stopping it.

`journalctl -u ssh --since "5 minutes ago"` - Pulls the recent system logs for just the ssh service. Showed the exact timestamps for when it stopped and the "Deactivated successfully" message, this is how you'd diagnose why a service went down in a real scenario.

`sudo systemctl start ssh` - Fixed it by starting the service again.

**Part 5 - Student Exercise (apache2 + vsftpd)**

`sudo apt update` - Refreshed the package lists before installing anything new.

`sudo apt install apache2 vsftpd -y` - Installed both the Apache web server and the FTP service in one command.

`systemctl is-enabled apache2` - Checked apache2's boot status, it was already `enabled` by default right after install.

`systemctl is-enabled vsftpd` - Checked vsftpd's boot status, it was also `enabled` by default, so I had to disable it manually.

`sudo systemctl disable vsftpd` - Disabled vsftpd from auto-starting at boot, since it should only run when I start it manually.

`sudo reboot` - Rebooted the VM to verify the settings actually persist after a restart.

**Verification after reboot:**
```
systemctl is-enabled apache2   → enabled
systemctl is-enabled vsftpd    → disabled
```

This matches what the exercise asked for apache2 always available at boot, vsftpd only available when I choose to start it.

**Part 4 - Windows Server (Optional)**

Skipped since it's optional and there's no graded report for this week. The equivalent GUI steps would've been using `services.msc` to start/stop the Print Spooler service and changing its startup type in Properties.

**Reflection**

This lab helped me actually understand what systemd is doing behind the scenes when a Linux server boots up. Before this, "enabling" a service was just something I did without really knowing what it meant, now I get that it's really just creating symlinks that tell systemd what to start automatically. The troubleshooting part with `journalctl` was probably the most useful, since that's the actual skill I'd use if a real service went down.
