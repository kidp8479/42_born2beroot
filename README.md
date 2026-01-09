*This project has been created as part of the 42 curriculum by pafroidu.*

![Born2beRoot Cover](cover-born2beroot-bonus.png)

## Description

Born2beRoot is an introduction to the world of system administration and virtualization. This project challenges us to set up our first server by configuring a virtual machine according to strict security and system administration rules.

Unlike coding projects, Born2beRoot focuses on practical system administration skills. We'll install and configure either Debian or Rocky Linux from scratch, implement security policies, set up services, and learn how a modern server operates. This hands-on experience covers essential concepts that every software engineer should understand about the systems their code runs on.

Key learning objectives:
- **Virtualization**: Understanding VMs and hypervisors (VirtualBox/UTM)
- **Operating Systems**: Choosing between Debian and Rocky Linux, understanding their differences
- **Security**: Implementing password policies, sudo configuration, and firewall rules
- **System Administration**: User management, SSH configuration, service monitoring
- **Partitioning**: Setting up LVM with encrypted partitions
- **Automation**: Creating monitoring scripts with bash

## Instructions

### Prerequisites

- **VirtualBox** (or UTM for Mac M1/M2) installed on our machine
- **ISO image** of Debian (stable) or Rocky Linux (latest stable version)
- At least 8GB disk space for the virtual machine
- Sufficient RAM (at least 1GB recommended for the VM)

### Operating System Choice

We must choose one:
- **Debian** (latest stable) - Recommended for beginners in system administration
- **Rocky Linux** (latest stable) - More complex setup but valuable RHEL experience

**Debian vs Rocky:**
- Debian uses APT (apt/apt-get), Rocky uses DNF/YUM
- Debian uses AppArmor, Rocky uses SELinux
- Debian uses UFW firewall, Rocky uses firewalld

### Mandatory Configuration

#### 1. Partitioning

Set up **at least 2 encrypted partitions** using LVM:

```
Example structure:
sda
├─sda1          /boot
├─sda2          1K (partition type)
└─sda5          LVM encrypted
  ├─root        /
  ├─swap        [SWAP]
  └─home        /home
```

#### 2. System Configuration

- **No graphical interface**: Server must run without X.org or equivalent
- **SSH service**: Running on port 4242 (not default 22)
- **SSH root login**: Must be disabled for security
- **Firewall**: UFW (Debian) or firewalld (Rocky), only port 4242 open
- **Hostname**: our login ending with 42 (ex: `pafroidu42`)
- **SELinux** (Rocky) or **AppArmor** (Debian): Must be active at startup

#### 3. User Management

- Create user with our login as username
- User must belong to groups: `user42` and `sudo`
- Be able to create new users and assign them to groups during defense

#### 4. Password Policy

Implement a strong password policy:

- **Password expiration**: Every 30 days
- **Minimum days** before password change: 2 days
- **Warning**: 7 days before password expires
- **Password requirements**:
  - Minimum 10 characters
  - Must contain uppercase letter, lowercase letter, and number
  - Maximum 3 consecutive identical characters
  - Must not contain username
  - Must have at least 7 new characters (not in previous password) - doesn't apply to root
  - Root password must comply with this policy

Configuration files:
- `/etc/login.defs` - Password aging
- `/etc/pam.d/common-password` or `/etc/security/pwquality.conf` - Password quality

#### 5. Sudo Configuration

Strict sudo rules to implement:

- **Authentication attempts**: Limited to 3 attempts if wrong password
- **Custom error message**: Display custom message on wrong sudo password
- **Log all sudo actions**: Archive inputs and outputs in `/var/log/sudo/`
- **TTY mode**: Must be enabled
- **Restricted paths**: Limit paths usable by sudo

Example `/etc/sudoers` configuration:
```
Defaults        passwd_tries=3
Defaults        badpass_message="Wrong password. Try again!"
Defaults        logfile="/var/log/sudo/sudo.log"
Defaults        log_input, log_output
Defaults        iolog_dir="/var/log/sudo"
Defaults        requiretty
Defaults        secure_path="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/snap/bin"
```

#### 6. Monitoring Script

Create `monitoring.sh` that displays system information every 10 minutes at startup on all terminals using `wall`:

Information to display:
- Operating system architecture and kernel version
- Number of physical processors
- Number of virtual processors
- Current available RAM and utilization rate
- Current available storage and utilization rate
- Current CPU utilization rate
- Date and time of last reboot
- Whether LVM is active
- Number of active TCP connections
- Number of users logged in
- IPv4 address and MAC address
- Number of commands executed with sudo

Use **cron** to schedule script execution every 10 minutes:
```bash
*/10 * * * * /path/to/monitoring.sh
```

### Bonus Configuration

#### Advanced Partitioning

More complex partition structure following the bonus requirements in the subject.

#### WordPress Website

Set up a functional WordPress site with:
- **lighttpd** web server (NGINX/Apache2 excluded)
- **MariaDB** database
- **PHP** for WordPress

#### Additional Service

Set up one additional useful service of our choice (justify the choice during defense). Examples: FTP server, DNS server, fail2ban, etc.

### Submission

Submit only `signature.txt` at the root of the git repository containing the SHA1 signature of the VM's virtual disk.

**Get signature:**

- **Linux**: `sha1sum your_vm.vdi`
- **MacOS**: `shasum your_vm.vdi`
- **Mac M1**: `shasum your_vm.utm/Images/disk-0.qcow2`
- **Windows**: `certUtil -hashfile your_vm.vdi sha1`

Example signature: `6e657c4619944be17df3c31faa030c25e43e40af`

**Important**: Do NOT commit your VM to the repository, only the signature file.

## Resources

### Virtualization

- [VirtualBox Documentation](https://www.virtualbox.org/manual/) - Official VirtualBox manual
- [UTM Documentation](https://docs.getutm.app/) - For Mac M1/M2 users
- [What is Virtualization?](https://www.redhat.com/en/topics/virtualization/what-is-virtualization) - Understanding VMs

### Linux Installation & Configuration

- [Debian Installation Guide](https://www.debian.org/releases/stable/installmanual) - Official Debian docs
- [Rocky Linux Documentation](https://docs.rockylinux.org/) - Official Rocky docs
- [LVM HOWTO](https://tldp.org/HOWTO/LVM-HOWTO/) - Logical Volume Manager guide
- [LUKS Disk Encryption](https://wiki.archlinux.org/title/Dm-crypt/Encrypting_an_entire_system) - Understanding disk encryption

### System Administration

- [Debian Administrator's Handbook](https://debian-handbook.info/) - Comprehensive Debian guide
- [Linux System Administrator's Guide](https://tldp.org/LDP/sag/html/) - General Linux sysadmin
- [SSH Server Configuration](https://www.ssh.com/academy/ssh/sshd_config) - Understanding SSH config

### Security

- [AppArmor Documentation](https://gitlab.com/apparmor/apparmor/-/wikis/Documentation) - For Debian
- [SELinux User's and Administrator's Guide](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html/using_selinux/) - For Rocky
- [UFW Firewall Guide](https://help.ubuntu.com/community/UFW) - Ubuntu firewall (works on Debian)
- [firewalld Documentation](https://firewalld.org/documentation/) - For Rocky

### Password Policies

- [PAM (Pluggable Authentication Modules)](https://linux.die.net/man/5/pam.d) - Password configuration
- [pwquality](https://linux.die.net/man/5/pwquality.conf) - Password quality checking

### Sudo Configuration

- [sudo man page](https://www.sudo.ws/man/1.8.27/sudoers.man.html) - Official sudo documentation
- [sudoers file format](https://www.sudo.ws/man/1.8.27/sudoers.man.html) - Configuration reference

### Monitoring & Scripting

- [Bash Scripting Guide](https://tldp.org/LDP/abs/html/) - Advanced Bash scripting
- [cron and crontab](https://man7.org/linux/man-pages/man5/crontab.5.html) - Job scheduling
- [wall command](https://linux.die.net/man/1/wall) - Broadcast messages

### Useful Commands

```bash
# System information
uname -a                    # Kernel version
lscpu                       # CPU information
free -h                     # RAM usage
df -h                       # Disk usage
ss -tulpn                   # Network connections

# User management
adduser <username>          # Create user
usermod -aG <group> <user>  # Add user to group
groups <username>           # Show user groups
chage -l <username>         # Check password policy

# Service management
systemctl status <service>  # Check service status
systemctl enable <service>  # Enable at boot
systemctl start <service>   # Start service

# Firewall (UFW)
ufw status                  # Check firewall status
ufw allow 4242              # Open port
ufw enable                  # Enable firewall

# Firewall (firewalld)
firewall-cmd --list-all     # Show configuration
firewall-cmd --add-port=4242/tcp --permanent
firewall-cmd --reload

# LVM
lsblk                       # List block devices
lvdisplay                   # Show logical volumes
vgdisplay                   # Show volume groups

# AppArmor (Debian)
aa-status                   # Check AppArmor status

# SELinux (Rocky)
sestatus                    # Check SELinux status
getenforce                  # Current mode
```

## Notes

**Defense Preparation:**

We must be able to explain and demonstrate:
- Difference between **aptitude** and **apt** (Debian), or **dnf** and **yum** (Rocky)
- What is **SELinux** or **AppArmor** and why it's important
- How **LVM** works and its advantages
- How to **create a new user** and assign to groups
- How **password policies** are enforced
- How **sudo** works and why it's used
- How **UFW/firewalld** works
- How **SSH** works and why root login is disabled
- How the **monitoring script** works
- How to **change hostname** during defense
- How to **modify partition** (bonus)

**Common Issues:**

- **VM signature changes**: Use snapshots or duplicate VM before evaluations
- **SELinux blocking services**: May need to configure policies or set to permissive during setup
- **SSH connection refused**: Check firewall rules and SSH service status
- **Forgotten passwords**: Keep a rescue plan (boot in recovery mode)
- **Cron not running**: Ensure cron service is enabled and running

**Testing Checklist:**

- [ ] VM boots without issues
- [ ] No graphical interface
- [ ] Can connect via SSH on port 4242
- [ ] Cannot connect as root via SSH
- [ ] Firewall active and properly configured
- [ ] User exists and belongs to correct groups
- [ ] Password policy enforced (try changing password)
- [ ] Sudo configuration works (logging, error messages, restrictions)
- [ ] Monitoring script displays correct info every 10 minutes
- [ ] Can create new user and modify groups
- [ ] Can change hostname

**This is a school project.** Since this is a VM configuration project, there is no code repository. The evaluation was done by demonstrating the configured virtual machine. Only the VM disk signature was submitted to the school's Git repository after successful validation.

![Born2beRoot Cover](born2berootm.png)
