# Cybersecurity Home Lab

## About This Project

I am a cybersecurity student at Utica University working toward a career in digital forensics. I built this personal cybersecurity home lab to develop practical skills in Linux administration, virtualization, network security, digital forensics, and defensive cybersecurity.

## Digital Forensics Investigations

### DF-001 — File Integrity and Tampering Detection

**Completed:** December 29, 2026

Conducted a simulated digital forensics investigation focused on preserving original evidence, verifying file integrity using SHA-256 hashing, detecting file modifications, and documenting forensic findings.

**Skills demonstrated:**
- Digital evidence preservation
- SHA-256 hash verification
- Working copy examination
- File metadata and content analysis
- Forensic report writing

[View Full Investigation, Report, and Screenshots](Investigations/DF-001-File-Integrity/)


## Lab Environment

| Component | Configuration |
|---|---|
| Host Operating System | Windows 11 |
| Hypervisor | VMware Workstation Pro 26H2 |
| Guest Operating System | Kali Purple 2026.4 |
| Processor | Intel Core i5-1145G7 |
| Host RAM | 16 GB |
| Guest RAM | 4 GB |
| Virtual CPUs | 2 |
| Virtual Disk | 60 GB |
| Network Configuration | NAT |
| Desktop Environment | Xfce |

## Implementation

1. Assessed hardware and virtualization compatibility.
2. Installed VMware Workstation Pro.
3. Downloaded Kali Purple from the official website.
4. Verified installation file integrity using SHA-256.
5. Configured virtual hardware and NAT networking.
6. Installed Kali Purple and configured disk partitions.
7. Tested internet connectivity and DNS resolution.
8. Updated software packages and dependencies.
9. Investigated a system service warning and verified system health.
10. Created a clean baseline recovery snapshot.

## Commands Practiced

| Command | Purpose |
|---|---|
| Get-FileHash | Verify file integrity using PowerShell |
| whoami | Identify the current user |
| hostname | Identify the system hostname |
| cat /etc/os-release | Identify operating system information |
| ip -br a | Display network interfaces |
| ip route | Display network routing information |
| ping | Test network connectivity |
| sudo apt update | Refresh package information |
| sudo apt full-upgrade | Upgrade installed software |
| df -h | Check disk usage |
| free -h | Check memory usage |
| sudo dpkg --audit | Check for incomplete package installations |
| sudo apt-get check | Check package dependencies |
| systemctl --failed | Identify failed system services |
| uname -r | Identify the running Linux kernel |

## Troubleshooting

During the system upgrade, a systemd connection warning appeared. I investigated the issue by checking package installations, dependencies, remaining updates, and failed system services.

After rebooting, I confirmed that no failed services were reported and that VMware Tools was installed.

## Project Results

- Successfully installed and updated Kali Purple.
- Verified the official ISO SHA-256 checksum.
- Confirmed internet connectivity and DNS resolution.
- Recorded zero packet loss during connectivity tests.
- Created a clean baseline snapshot for future experiments.

## Skills Developed

- Virtualization
- Linux system administration
- PowerShell
- Cryptographic hashing
- File integrity verification
- Network configuration
- Patch management
- System troubleshooting
- Technical documentation

## Future Projects

- Digital evidence integrity and chain of custody
- File recovery and forensic analysis
- Windows forensic investigations
- Wireshark packet analysis
- Security event and log analysis

## References

- Kali Linux: https://www.kali.org/
- Kali Documentation: https://www.kali.org/docs/
- VMware: https://www.vmware.com/

## Project Status

Home lab setup completed: December 29, 2026.

Additional cybersecurity and digital forensics projects are in progress or planned.
## Lab Verification Screenshots

### 1. SHA-256 Integrity Verification

Verified that the downloaded Kali Purple ISO matched the official SHA-256 checksum.

![SHA-256 Verification](Screenshots/01-SHA256-Verification.png)

### 2. Kali Purple System Verification

Confirmed the successful installation, hostname, and operating system version.

![Kali System Verification](Screenshots/02-Kali-System-Verification.PNG)

### 3. Network Connectivity Test

Verified internet connectivity and DNS resolution with zero packet loss during testing.

![Network Connectivity Test](Screenshots/03-Network-Connectivity-Test.png)

### 4. System Health Verification

Confirmed the running kernel version, VMware Tools installation, and zero failed system services.

![System Health Verification](Screenshots/04-System-Health-Verification.png)

### 5. Baseline Recovery Snapshot

Created a clean recovery snapshot after installing, updating, and testing the virtual machine.

![Baseline Snapshot](Screenshots/05-Baseline-Snapshot.png)
