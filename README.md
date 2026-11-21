<img width="1200" height="675" alt="image" src="https://github.com/user-attachments/assets/3d3ee568-f841-49b5-a004-028eba360f55" />

# 🐧 Linux Fundamentals

## Welcome to my Linux Repo! 
- Here I have documented all that I have learnt in Linux. Learning this as part of DevOps fundamentals

# Linux Operating System
Linux is based on the UNIX operating system, a multi-user and multitasking platform developed in the 1970s at AT&T Bell Labs that became the foundation for many modern operating systems. Linux is free and open-source, encouraging global collaboration and innovation while providing strong security, flexibility, and reliable performance across different devices and industries.

Provides strong security and stability, making it suitable for servers and development environments.
Allows users to freely use, modify, and distribute the operating system.
Supports customization for different user requirements and industry applications.
Backed by a large global community and a wide range of software tools.

## Distributions in Linux
A Linux distribution (distro) is a complete operating system built around the Linux kernel along with system tools, libraries, and applications. Different distributions are designed for various purposes such as desktops, servers, cybersecurity, and development.

- Ubuntu is a beginner-friendly Linux distribution used for desktops, servers, and cloud computing.
- Debian is a stable and reliable Linux distribution widely used for servers.
- Kali Linux is a security-focused Linux distribution used for ethical hacking and penetration testing.
- MX Linux is a lightweight Linux distribution suitable for older hardware.
- Manjaro is a user-friendly Arch-based Linux distribution with rolling updates.
- Linux Mint is a simple and beginner-friendly Linux distribution for Windows users.
- Solus is a modern Linux distribution focused on desktop performance and simplicity.
- Fedora is a developer-focused Linux distribution with the latest technologies.
- openSUSE is a powerful Linux distribution used for development and enterprise environments.
- Deepin is a visually attractive Linux distribution with an easy-to-use interface.

## Architecture
Linux architecture is the layered structure of the Linux operating system that defines how components like the kernel, shell, system libraries, and hardware interact to manage resources and run programs efficiently. It consists of the following components:

<img width="423" height="400" alt="image" src="https://github.com/user-attachments/assets/aa8cbf00-b27b-4670-8efe-630be41445b3" />

- Kernel: Core component of Linux that manages hardware resources, processes, and system operations.
- System Libraries: System libraries provide functions that help applications interact with the Linux kernel.
- Shell: It is the command-line interface that interprets and executes user commands.
- Hardware Layer: Hardware layer includes physical components like CPU, RAM, storage, and input/output devices.
- System Utilities: System utilities are built-in tools used for system management, configuration, and maintenance.

## Linux File System

The Linux File System is a structured method of storing and organizing data on a Linux machine. It arranges files in a hierarchical directory format starting from the root directory (/).

All files and directories in Linux originate from a single root directory (/).
It follows a hierarchical tree structure, making navigation simple and logical.
Different directories like /home, /etc, /bin and /var serve specific system purposes.
Linux supports multiple file system types like ext4, XFS, Btrfs, each offering different features.

Let us understand each component in detail

## Kernel
Kernel is the core component of the Linux operating system that sits between the hardware and user space, managing system resources and ensuring smooth communication between software and hardware. It controls how processes are executed, scheduled, and isolated to maintain system stability and security.

The kernel is responsible for:

- Memory management – Allocates and manages system memory efficiently
- Process management – Schedules processes and controls execution using queues
- Resource allocation – Distributes CPU, memory, and I/O resources among processes
- Device management – Controls hardware devices through device drivers
- Application interaction – Acts as a bridge between applications and hardware
- Security – Enforces access control and system-level security mechanisms

## Main Subsystems of kernel
<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/63227208-c330-47f3-ac21-97dcc0dd66f7" />


- Process scheduler: Responsible for fairly distributing the processing time among all the concurrently running process
- Memory management unit: This kernel sub unit is responsible for proper distribution of memory resources among the concurrently running process
- Virtual file system: This subsystem provides interface to access stored data across different file system and different physical media
- Networking Subsystem: Responsible for handling all network communication, including data transmission, routing, and network protocols
- Inter-Process Communication (IPC) Unit: Enables communication and synchronization between multiple running processes within the system.

## Shell
The shell is a software interface to the kernel. It takes commands from the user and interprets them. The shell transmits these commands to the kernel, which then performs the requested operations. Users can just enter the command and using the kernel's function that specific task is performed accordingly.

Different types of shell - 
Each shell offers unique features and user experiences for interacting with Unix/Linux systems, from basic scripting to advanced customization.

**Bourne Shell (sh)**
One of the earliest Unix shells, providing basic command execution and simple scripting capabilities
Reliable and lightweight, still widely used for system scripts and compatibility purposes

**Bash (Bourne Again Shell)**
An enhanced version of the Bourne Shell with features like command history, tab completion, and scripting improvements
The default shell on most Linux distributions and widely used due to being free and flexible

## Basic Linux Commands

<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/07f3e37f-5873-426f-9b48-335e2f3a0d35" />


## File Operations Commands
<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/724d2bca-efd9-4786-814c-1e0e3b56d9e8" />

## Directory Operations Commands
<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/9be6a833-ed76-41ad-8ba5-2a42128eef66" />


## File Permission and Ownership Commands in Linux
<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/da46156a-0b31-4d3a-a05f-365eb2456528" />



To check who can read/write in a file or cd/read/write into a directory we make use of the **stat command**.

Eg: **stat Folder1/file.txt --- for file**

Eg: **stat Folder1 --- for folder/directory**
## User Management Commands in Linux
<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/97fe84ce-d9de-4645-8275-b4c18efbf9f7" />

## Group Management Commands
<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/a059878c-a580-4545-8c0b-285c35a57e3d" />

## Process Management Commands in Linux
<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/bb15130e-c5f2-46a9-8009-b50ddb38a714" />


## Networking Commands
<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/b27cc07f-cc92-47bf-bf0d-1d98cb88e889" />


## Logging and Monitoring Commands
| Column 1 | Column 2 | Column 3 |
| --- | --- | --- |
| `journalctl` | `last` | `history` |
| `sar` | `script` | `scriptreplay` |

## Linux File System Structure
The Linux file system architecture is organized into three important layers, each responsible for different functionalities. These layers work together to provide smooth file access, storage and management.

![alt text](/images/image-1.png)


**1. Logical File System**
- Ensures applications interact with files in a simple and consistent way, without worrying about storage details.
- Acts as the interface between user applications and the file system.
- Handles key operations like open, read, write and close.
- Provides security checks, such as permissions and file access control.

**2. Virtual File System (VFS)**
- Makes file operations uniform and compatible, regardless of the underlying file system format.
- Provides a common interface for different file systems (ext4, XFS, FAT32, NTFS, etc.).
- Allows Linux to use multiple file system types at the same time.
- Acts as an abstraction layer, hiding the internal complexities of each file system.

**3. Physical File System**
- Ensures reliable storage, error handling and low-level data management.
- Directly interacts with the hardware and disk storage.
- Manages data blocks, nodes and physical memory allocation.
- Responsible for writing data to the disk and retrieving it efficiently.

## Characteristics of a File System
A file system defines the structure, rules and methods for how data is organized, stored, accessed and managed on a storage device.

- Space Management: Manages block allocation, free-space tracking and fragmentation control to optimize storage efficiency.
- Filename: Enforces naming rules including character sets, length limits and case sensitivity for file identification.
- Directory: Implements hierarchical indexing structures to organize and locate files efficiently.
- Metadata: Stores file attributes such as ownership, permissions, timestamps, size and file type information.
- Utilities: Provides system-level operations for file creation, deletion, backup, recovery and access management.
- Design: Defines architectural limits and mechanisms that determine file system scalability, reliability and performance.

## Linux File Hierarchy Structure
<img width="708" height="623" alt="image" src="https://github.com/user-attachments/assets/1e260875-426c-4100-a070-56914e5dedcd" />


**/ (Root)**

At the top of every Linux file system is the root directory represented by a forward slash /. It’s the base point, and no directory exists above it.

If you look at the file system graphically, you’ll see all other directories branching from this root directory
Only the root user has permission to modify contents inside this directory.
Regular users cannot make changes here. For example, if you attempt to create a file in / as a non-root user, you’ll encounter a "Permission Denied" error

**/bin**

The /bin directory contains essential commands and binaries needed by all users, including cp, ls, ssh, and kill. These commands are universally available across user types.
Contains binary executables
Common linux commands you need to use in single-user modes are located under this directory
Commands used by all the users of the system are located here e.g. ps, ls, ping, grep, cp 

**/boot**

This directory stores all files required for booting the system. It includes the GRUB bootloader configuration and essential kernel files that are loaded during startup. 
Kernel initrd, vmlinux, grub files are located under /boot
Example: initrd.img-2.6.32-24-generic, vmlinuz-2.6.32-24-generic

**/dev**

Device files in Linux are stored in the /dev directory. These are special files that act as interfaces between hardware and software. Device files are of two types: block devices (e.g., hard drives) and character devices (e.g., microphones and speakers). Examples include /dev/sda1 for disk partitions.
These include terminal devices, USB, or any device attached to the system
Example: /dev/tty1, /dev/usbmon0

**/etc**

Short for "Editable Text Configuration," /etc contains configuration files for system applications, users, services, and tools or it contains the Host-specific system-wide configuration files. For example, user details like UID and local addresses are defined here.
This also contains startup and shutdown shell scripts used to start/stop individual programs
Example: /etc/resolv.conf, /etc/logrotate.conf

**/home**

Every non-root user has a personal directory inside /home. For example, if your username is anshu, your personal directory would be /home/anshu. Each user can create, delete, or modify files only in their own home directory and access of another user's home depends on security configuration.
Home directories for all users to store their personal files, containing saved files, personal settings, etc
Example: /home/kishlay, /home/kv


**/lib**

Applications require shared libraries to run, which are stored in /lib. These include dynamic libraries needed during runtime. For example, Apache server libraries are available here.
Library filenames are either ld* or lib*.so.*
Example: ld-2.11.1.so, libncurses.so.5.7

**/media**

Devices like USBs, CDs, and pen drives are mounted under /media. For example, when a CD-ROM is inserted (appeared in FHS-2.3), its details will appear here.
Temporary mount directory for removable devices
Examples: /media/cdrom for CD-ROM; /media/floppy for floppy drives; /media/cdrecorder for CD writer

**/mnt**

When external drives are connected, they are temporarily mounted in /mnt. This is where their contents become accessible to the system.
Temporary mount directory where sysadmins can mount filesystems

**/sbin**

This directory holds administrative binaries like iptables, firewall management tools, fsck, init, route etc. These binaries are primarily for system administrators and typically require root privileges to execute.
Just like /bin, /sbin also contains binary executables
The linux commands located under this directory are used typically by system administrators, for system maintenance purposes
Example: iptables, reboot, fdisk, ifconfig, swapon

**/srv**

Site-specific data served by this system, such as data and scripts for web servers, data offered by FTP servers, and repositories for version control systems.
srv stands for service
Contains server specific services related data
Example: /srv/cvs contains CVS related data

**/usr**

Secondary hierarchy for read-only user data; contains the majority of (multi-)user utilities and applications. 
Contains binaries, libraries, documentation, and source-code for second level programs
/usr/bin contains binary files for user programs. If you can’t find a user binary under /bin, look under /usr/bin. For example: at, awk, cc, less, scp
/usr/sbin contains binary files for system administrators. If you can’t find a system binary under /sbin, look under /usr/sbin. For example: atd, cron, sshd, useradd, userdel
/usr/lib contains libraries for /usr/bin and /usr/sbin
/usr/local contains user programs that you install from source. For example, when you install apache from source, it goes under /usr/local/apache2
/usr/src holds the Linux kernel sources, header-files and documentation.

 **/proc**
 
The /proc directory provides detailed information about system processes. Each process is assigned a unique ID and represented as a directory inside /proc. For example, /proc/meminfo gives real-time data about memory usage including total, free, buffer, and cache statistics.
Contains information about system processes
This is a pseudo filesystem that contains information about running processes. For example: /proc/{pid} directory contains information about the process with that particular pid
This is a virtual filesystem with text information about system resources. For example: /proc/uptime
