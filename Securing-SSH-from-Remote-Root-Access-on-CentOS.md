Steps to Disable Remote Root SSH Access:

**Access the Server:** I started by connecting to the CentOS server using a non-root user account that had sufficient privileges.

**Edit the SSH Configuration:** Next, I accessed the SSH configuration file located at /etc/ssh/sshd_config. This file controls the settings for SSH, including whether or not the root user can log in remotely.

**Update the PermitRootLogin Setting:** Inside the configuration file, I located the line that controls root login, which was initially set to allow root access. I modified this line to disable root login by setting PermitRootLogin to "no." This change effectively blocks any SSH login attempts by the root user.

**Restart the SSH Service:** After making the changes to the configuration file, I saved my edits and restarted the SSH service. This step was necessary to apply the new configuration settings.

**Testing the Configuration:** To confirm that the configuration was working as expected, I attempted to log in as the root user via SSH using PuTTY and PowerShell. As intended, the login was denied, confirming that remote root access had been successfully disabled.

**Verify Logs:** Lastly, I checked the system logs to ensure that root login attempts were being logged and denied. The logs confirmed that any attempts to log in as root were blocked, further validating that the system was secure.

By disabling root access over SSH and verifying it through testing and log checks, I significantly improved the security posture of the CentOS server. Preventing root access over SSH is a critical step in securing a system against unauthorized access.