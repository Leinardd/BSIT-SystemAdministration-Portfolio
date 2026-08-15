# Week 03 — System Administration and Maintenance

## Project Overview

Installation, configuration, and verification of an Ubuntu Server 26.04 LTS virtual machine and a Windows Server 2022 Evaluation virtual machine using Oracle VirtualBox. This activity also includes a comparison between BIOS and UEFI firmware and an overview of the Linux boot process.

## Learning Objectives

* Install and configure a Linux server from scratch.
* Verify server health using standard Linux commands.
* Compare BIOS and UEFI firmware and their boot sequences.
* Compare Windows Server, Ubuntu Server, and Rocky Linux.
* Gain practical experience in virtual machine configuration and server administration.

## Virtual Machine Specifications

| VM                    | OS                                      |     RAM | Disk        | Network |
| --------------------- | --------------------------------------- | ------: | ----------- | ------- |
| Ubuntu-Server-Week03  | Ubuntu 26.04 LTS                        | 4096 MB | 40 GB (LVM) | NAT     |
| Windows-Server-Week03 | Windows Server 2022 Standard Evaluation | 4096 MB | 50 GB       | NAT     |

## Installation Summary

Ubuntu Server 26.04 LTS was installed using Oracle VirtualBox. The guided installation option to use the entire virtual disk with LVM was selected. OpenSSH Server was enabled during the installation to allow remote server administration. No additional packages were installed.

Windows Server 2022 Standard Evaluation was installed using Oracle VirtualBox. The Desktop Experience option was selected to provide a graphical user interface. The installation was completed using the standard Windows Server setup wizard, and a strong Administrator password was configured.

## Configuration Summary

* **Hostname:** `server`
* **IPv4 Address:** `10.0.2.15`
* **Network Interface:** `enp0s3`
* **Network Mode:** NAT
* **IP Configuration:** DHCP
* **SSH:** OpenSSH Server
* **SSH Authentication:** Password authentication enabled

## Verification Results

The Ubuntu Server installation and configuration were verified using standard Linux commands.

| Command                | Result                            |
| ---------------------- | --------------------------------- |
| `hostname`             | `server`                          |
| `ip addr`              | `enp0s3` — `10.0.2.15/24`         |
| `ping -c 4 google.com` | 0% packet loss, average 11.274 ms |
| `sudo apt update`      | 53 packages upgradable            |
| `systemctl status ssh` | Active (running)                  |

These verification results confirmed that the server was properly installed, connected to the network, updated successfully, and running the SSH service.

## BIOS vs UEFI Highlights

BIOS and UEFI are firmware interfaces responsible for initializing computer hardware and starting the operating system.

| Feature            | BIOS                     | UEFI                       |
| ------------------ | ------------------------ | -------------------------- |
| Firmware Type      | Traditional firmware     | Modern firmware            |
| Partition Support  | Mainly MBR               | GPT                        |
| Large Disk Support | Limited by MBR           | Supports large disks       |
| Secure Boot        | Not supported            | Supported                  |
| Boot Process       | Traditional boot process | More advanced boot process |
| Modern Hardware    | Mostly replaced          | Standard on modern systems |

UEFI has replaced traditional BIOS on most modern computers because it provides better support for modern hardware, GPT partitioning, larger storage devices, and security features such as Secure Boot.

## Embedded Boot Process Flowchart

The Linux boot process follows these general steps:


Power On
    ↓
BIOS/UEFI Initialization
    ↓
Boot Device Detection
    ↓
GRUB Bootloader
    ↓
Linux Kernel
    ↓
init/systemd
    ↓
Services Start
    ↓
Login Prompt
```

### Boot Process Flowchart Image

![Linux Boot Process Flowchart](diagrams/BootProcessFlowchart.png)

## Challenges Encountered

One of the challenges encountered during this activity was configuring the virtual machine settings correctly before starting the installation. The RAM, disk capacity, and network adapter had to be configured properly to ensure that the operating systems would install and run correctly.

Another challenge was understanding the network configuration of Ubuntu Server. Since the virtual machine used NAT, the server received its IP address through DHCP. Verifying the assigned IP address using `ip addr` and testing internet connectivity using the `ping` command helped confirm that the network was working correctly.

Understanding the differences between BIOS and UEFI was also challenging because both perform similar basic functions but use different technologies and provide different features. Studying the boot sequence helped clarify how firmware, GRUB, the Linux kernel, and system services work together during startup.

## Reflection 

This Week 03 activity helped me develop a better understanding of system administration and server maintenance. Installing Ubuntu Server 26.04 LTS and Windows Server 2022 in Oracle VirtualBox gave me practical experience in setting up different server operating systems. I learned that configuring a server requires careful planning because the amount of RAM, disk space, and network settings can affect the performance and functionality of the virtual machine.

The Ubuntu Server installation was especially useful because it introduced me to managing a server primarily through the command line. I learned how to use commands such as `hostname`, `ip addr`, `ping`, `sudo apt update`, and `systemctl status ssh` to verify the condition of the server. These commands showed me that server administration involves more than simply installing an operating system. Administrators must regularly check network connectivity, system services, software updates, and other important system information.

I also gained a better understanding of the differences between Linux and Windows Server. Ubuntu Server relies heavily on command-line administration, which can be challenging at first but provides a powerful and efficient way to manage a server. Windows Server provides a graphical interface through Desktop Experience, which can make certain administrative tasks easier to perform. Despite their differences, both operating systems require proper configuration, security, updates, and maintenance.

One of the challenging parts of the activity was configuring the virtual machine and making sure that the network connection worked correctly. I also found the BIOS and UEFI comparison useful because it helped me understand what happens when a computer starts. Learning about the boot sequence from BIOS or UEFI initialization to GRUB, the Linux kernel, systemd, and the login prompt gave me a clearer understanding of how an operating system starts.

Overall, this activity improved my confidence in virtualization and server administration. I learned that troubleshooting and verification are important parts of maintaining a reliable server. If I were to perform this activity again, I would prepare the virtual machine settings beforehand and document every configuration step more carefully. This would make the installation process more organized and easier to troubleshoot.

## References

* [Ubuntu Documentation](https://docs.ubuntu.com)
* [Microsoft Windows Server Documentation](https://learn.microsoft.com/windows-server)
* [Rocky Linux Documentation](https://docs.rockylinux.org)
