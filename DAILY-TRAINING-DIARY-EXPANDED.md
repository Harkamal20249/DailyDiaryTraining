# Daily Industrial Training Diary – Cybersecurity

**Student Name:** Harkamalpreet Kaur  
**Branch:** Computer Science and Engineering (CSE)  
**Branch Roll Number:** 2415097  
**University Roll Number:** 243497  
**Training Organisation:** Sensation Software Solutions, Mohali  
**Training Domain:** Cybersecurity  
**Training Duration:** Four weeks

## Introduction

This diary presents a day-wise draft of the topics shared for the four-week cybersecurity industrial training. The 22 entries are a suggested arrangement of those topics, not a verified attendance or teaching schedule. Fill in the actual date for each entry from your notebook or attendance record, and edit any activity that does not match what you personally studied or performed.

Each entry contains topics covered, key concepts or commands, a suggested practical activity, and a learning summary. Add only genuine screenshots and actual outputs. Do not claim a scan, vulnerability finding, password test or other practical result unless you have evidence and authorisation.

## Training Objectives

- Become familiar with the Kali Linux environment and common Linux commands.
- Understand basic Linux users, groups, permissions and logs.
- Learn networking fundamentals, including IP addressing and the OSI model.
- Understand the purpose of controlled cybersecurity lab environments.
- Become familiar with the purpose of selected scanning, packet-analysis and web-testing tools.
- Develop safe and responsible habits for cybersecurity practice.

## Daily Entries

### Day 01 – Kali Linux Introduction and Terminal Familiarisation

**Date:** __________________

**Topics covered**
Introduction to Kali Linux and its use as a Linux distribution commonly used in cybersecurity education and testing. Became familiar with the desktop environment, terminal window, command prompt and the idea of executing commands through a shell.

**Key commands / concepts**
- `whoami` – displays the current username.
- `pwd` – displays the present working directory.
- `ls` – lists files and directories in the current location.

**Suggested practical activity / notes**
Open the terminal and run the three commands above. Observe the username, directory path and listed items. Record the actual output only if required by your training format.

**Learning outcome**
Basic command-line navigation is an important starting skill because many cybersecurity tools are operated from a terminal.

**Screenshot evidence**
Add a genuine image, if available, to `screenshots/Day-01/` and use the correct relative path below. Remove this placeholder if you do not have a screenshot.

![Day 01 training evidence](../screenshots/Day-01/evidence.png)

---

### Day 02 – Linux Directory Navigation

**Date:** __________________

**Topics covered**
Studied how Linux organises files and directories in a hierarchical file system. Practised moving between directories and creating a separate practice location for file operations.

**Key commands / concepts**
- `mkdir practice` – creates a directory named practice.
- `cd practice` – moves into that directory.
- `pwd` – confirms the current location.
- `ls` – lists the directory contents.

**Suggested practical activity / notes**
Create and enter a practice directory. Confirm the path before creating or deleting files. Avoid running file-removal commands on important system locations.

**Learning outcome**
Understood how to navigate the Linux file system and why it is useful to keep practice work in a dedicated directory.

**Screenshot evidence**
Add a genuine image, if available, to `screenshots/Day-02/` and use the correct relative path below. Remove this placeholder if you do not have a screenshot.

![Day 02 training evidence](../screenshots/Day-02/evidence.png)

---

### Day 03 – Linux File Creation and Viewing

**Date:** __________________

**Topics covered**
Studied common commands for creating, displaying and managing text files. Discussed the difference between creating an empty file and writing text into a file.

**Key commands / concepts**
- `touch notes.txt` – creates an empty file if it does not exist.
- `echo "Training notes" > notes.txt` – writes text and replaces existing file content.
- `echo "More notes" >> notes.txt` – appends text to the file.
- `cat notes.txt` – displays file content.

**Suggested practical activity / notes**
Use a practice file to test file creation, writing, appending and viewing. Remember that `>` overwrites while `>>` appends.

**Learning outcome**
Learned basic file handling and the importance of understanding redirection before using it on existing files.

**Screenshot evidence**
Add a genuine image, if available, to `screenshots/Day-03/` and use the correct relative path below. Remove this placeholder if you do not have a screenshot.

![Day 03 training evidence](../screenshots/Day-03/evidence.png)

---

### Day 04 – Linux Help and Manual Commands

**Date:** __________________

**Topics covered**
Learned that Linux provides built-in help and manual pages for many commands. These resources help users understand syntax, options and command behaviour.

**Key commands / concepts**
- `ls --help` – displays brief help for ls.
- `man ls` – opens the manual page for ls.
- `whatis ls` – displays a short description when the manual database is available.

**Suggested practical activity / notes**
Open the help information for a command and identify its purpose and at least one available option.

**Learning outcome**
Understood how to consult local documentation instead of relying only on memorised commands.

**Screenshot evidence**
Add a genuine image, if available, to `screenshots/Day-04/` and use the correct relative path below. Remove this placeholder if you do not have a screenshot.

![Day 04 training evidence](../screenshots/Day-04/evidence.png)

---

### Day 05 – APT Package Management

**Date:** __________________

**Topics covered**
Studied APT, the package-management system used by Debian-based distributions such as Kali Linux. Learned the difference between refreshing package information and installing or upgrading software.

**Key commands / concepts**
- `sudo apt update` – refreshes package lists.
- `sudo apt upgrade` – upgrades installed packages where updates are available.
- `apt search <package-name>` – searches package names and descriptions.
- `sudo apt install <package-name>` – installs a package.
- `sudo apt remove <package-name>` – removes a package.
- `sudo apt autoremove` – removes packages no longer required as dependencies.

**Suggested practical activity / notes**
Review package information before installing or removing software. Run administrative package commands only when appropriate and with permission.

**Learning outcome**
Understood the role of package management in maintaining a Linux system and installing required tools.

**Screenshot evidence**
Add a genuine image, if available, to `screenshots/Day-05/` and use the correct relative path below. Remove this placeholder if you do not have a screenshot.

![Day 05 training evidence](../screenshots/Day-05/evidence.png)

---

### Day 06 – Linux Users and Groups

**Date:** __________________

**Topics covered**
Studied the Linux user and group model. Users represent accounts, while groups allow permissions to be managed for sets of users.

**Key commands / concepts**
- `whoami` – displays the current username.
- `id` – displays user ID, primary group ID and supplementary groups.
- `groups` – lists the groups associated with the current user.

**Suggested practical activity / notes**
Run the commands and compare the information they display. Do not change accounts or group membership unless instructed by an administrator.

**Learning outcome**
Learned how to inspect account identity and group membership, which are relevant to access control.

**Screenshot evidence**
Add a genuine image, if available, to `screenshots/Day-06/` and use the correct relative path below. Remove this placeholder if you do not have a screenshot.

![Day 06 training evidence](../screenshots/Day-06/evidence.png)

---

### Day 07 – Linux File Permissions

**Date:** __________________

**Topics covered**
Studied the three basic permission types: read, write and execute. Learned that permissions can be considered for the file owner, group and other users.

**Key commands / concepts**
- `ls -l` – displays a detailed listing including permissions.
- `chmod 600 example.txt` – gives read/write permission to the owner only.
- `chmod 644 example.txt` – gives read/write to the owner and read permission to group and others.
- `chmod u+x script.sh` – adds execute permission for the owner.

**Suggested practical activity / notes**
Use a sample file in the practice directory. View its permissions before and after a permission change. Do not alter permissions on system files.

**Learning outcome**
Understood how Linux permissions help control who can read, modify or execute files.

**Screenshot evidence**
Add a genuine image, if available, to `screenshots/Day-07/` and use the correct relative path below. Remove this placeholder if you do not have a screenshot.

![Day 07 training evidence](../screenshots/Day-07/evidence.png)

---

### Day 08 – File Ownership, Metadata and umask

**Date:** __________________

**Topics covered**
Reviewed file ownership and metadata. Discussed how ownership and permission settings work together to control access, and how a default permission mask affects newly created files.

**Key commands / concepts**
- `stat example.txt` – displays file metadata.
- `umask` – displays or sets the process file-creation mask.
- `chown` – command used to change file ownership when authorised.

**Suggested practical activity / notes**
Inspect metadata for a practice file. Treat ownership-changing commands as administrative operations and do not use them on files outside the lab.

**Learning outcome**
Learned to inspect file metadata and gained an introductory understanding of ownership and default permission settings.

**Screenshot evidence**
Add a genuine image, if available, to `screenshots/Day-08/` and use the correct relative path below. Remove this placeholder if you do not have a screenshot.

![Day 08 training evidence](../screenshots/Day-08/evidence.png)

---

### Day 09 – Linux Logs and Authentication Records

**Date:** __________________

**Topics covered**
Studied the purpose of system logs in troubleshooting, monitoring and security review. Introduced the `/var/log` directory and authentication-related log information.

**Key commands / concepts**
- `ls /var/log` – lists available log files.
- `cat <log-file>` – displays file contents where access is permitted.
- `tail <log-file>` – displays the last lines of a file.

**Suggested practical activity / notes**
Identify log filenames present on the lab system. The exact files and permissions can differ between Linux versions and configurations.

**Learning outcome**
Understood that logs provide a record of system activity and can help administrators investigate events.

**Screenshot evidence**
Add a genuine image, if available, to `screenshots/Day-09/` and use the correct relative path below. Remove this placeholder if you do not have a screenshot.

![Day 09 training evidence](../screenshots/Day-09/evidence.png)

---

### Day 10 – Live Log Monitoring and SSH Introduction

**Date:** __________________

**Topics covered**
Reviewed ways to monitor log activity and studied SSH as a protocol and tool for encrypted remote command-line access.

**Key commands / concepts**
- `tail -f <log-file>` – follows new lines added to a log.
- `journalctl` – displays systemd journal entries.
- `journalctl -f` – follows new journal entries.
- `journalctl -u ssh` – filters journal entries for the SSH service, where available.

**Suggested practical activity / notes**
Use only logs that you are allowed to access. Discuss SSH connection requirements, including a reachable host, an account and valid authorised credentials.

**Learning outcome**
Learned the basic purpose of live log monitoring and the role of SSH in remote administration.

**Screenshot evidence**
Add a genuine image, if available, to `screenshots/Day-10/` and use the correct relative path below. Remove this placeholder if you do not have a screenshot.

![Day 10 training evidence](../screenshots/Day-10/evidence.png)

---

### Day 11 – IPv4 and IPv6 Addressing

**Date:** __________________

**Topics covered**
Studied the role of IP addresses in identifying network interfaces and enabling communication between devices. Introduced IPv4 and IPv6 and discussed their address formats.

**Key commands / concepts**
- IPv4 uses 32-bit addresses, commonly written in dotted-decimal notation.
- IPv6 uses 128-bit addresses and is written in hexadecimal groups separated by colons.
- An IP address is a logical network-layer address; a MAC address is associated with a network interface at the link layer.

**Suggested practical activity / notes**
Review examples of IPv4 and IPv6 notation from training material. Do not publish private network details or credentials in public screenshots.

**Learning outcome**
Understood the basic purpose and format differences between IPv4 and IPv6.

**Screenshot evidence**
Add a genuine image, if available, to `screenshots/Day-11/` and use the correct relative path below. Remove this placeholder if you do not have a screenshot.

![Day 11 training evidence](../screenshots/Day-11/evidence.png)

---

### Day 12 – Traditional IPv4 Classes and MAC Address

**Date:** __________________

**Topics covered**
Reviewed the historical classful IPv4 model: Class A, B, C, D and E. Discussed the general intended use of the classes and the role of MAC addresses in local network delivery.

**Key commands / concepts**
- Class A, B and C were historically used for different network sizes.
- Class D is associated with multicast.
- Class E was reserved for experimental purposes.
- Modern IP network allocation generally uses CIDR rather than relying on classful addressing.

**Suggested practical activity / notes**
Make a small revision table of the five traditional classes using your class notes. Distinguish the historical class model from modern CIDR-based addressing.

**Learning outcome**
Learned the traditional IPv4 class categories and understood that MAC and IP addresses serve different purposes.

**Screenshot evidence**
Add a genuine image, if available, to `screenshots/Day-12/` and use the correct relative path below. Remove this placeholder if you do not have a screenshot.

![Day 12 training evidence](../screenshots/Day-12/evidence.png)

---

### Day 13 – OSI Reference Model

**Date:** __________________

**Topics covered**
Studied the OSI model as a seven-layer framework for understanding network communication and troubleshooting.

**Key commands / concepts**
- Layer 1 – Physical: transmission of bits over a medium.
- Layer 2 – Data Link: frames and local-link delivery.
- Layer 3 – Network: logical addressing and routing.
- Layer 4 – Transport: end-to-end transport, such as TCP and UDP.
- Layer 5 – Session: management of communication sessions.
- Layer 6 – Presentation: data representation and transformation.
- Layer 7 – Application: network services used by applications.

**Suggested practical activity / notes**
Prepare the seven layers in order and associate each with its main responsibility. Use the terminology taught by your trainer or course notes.

**Learning outcome**
Developed a layered view of network communication and a framework for discussing network problems.

**Screenshot evidence**
Add a genuine image, if available, to `screenshots/Day-13/` and use the correct relative path below. Remove this placeholder if you do not have a screenshot.

![Day 13 training evidence](../screenshots/Day-13/evidence.png)

---

### Day 14 – Metasploitable 2 and Lab Safety

**Date:** __________________

**Topics covered**
Studied Metasploitable 2 as an intentionally vulnerable virtual machine designed for cybersecurity training. Discussed why vulnerable systems should be used only in controlled, isolated lab environments.

**Key commands / concepts**
- Metasploitable 2 is a deliberately vulnerable practice target.
- A virtual machine runs as a guest system inside virtualisation software.
- Lab isolation helps prevent accidental exposure to other networks.

**Suggested practical activity / notes**
Review the lab topology and confirm the target is an approved training machine. Do not connect an intentionally vulnerable VM to a public or untrusted network.

**Learning outcome**
Understood the purpose of a deliberately vulnerable lab machine and the importance of safe lab isolation.

**Screenshot evidence**
Add a genuine image, if available, to `screenshots/Day-14/` and use the correct relative path below. Remove this placeholder if you do not have a screenshot.

![Day 14 training evidence](../screenshots/Day-14/evidence.png)

---

### Day 15 – TryHackMe and OpenVPN

**Date:** __________________

**Topics covered**
Studied TryHackMe as a guided cybersecurity learning platform and OpenVPN as software used to establish VPN connections to designated learning environments.

**Key commands / concepts**
- A VPN creates an encrypted tunnel between endpoints.
- A platform-provided VPN profile may be required to reach a lab network.
- VPN profiles and authentication details are sensitive.

**Suggested practical activity / notes**
Follow only the connection instructions provided for the training environment. Never upload `.ovpn` profiles, private keys, passwords or tokens to GitHub.

**Learning outcome**
Learned how guided labs and VPN connectivity can support controlled cybersecurity practice.

**Screenshot evidence**
Add a genuine image, if available, to `screenshots/Day-15/` and use the correct relative path below. Remove this placeholder if you do not have a screenshot.

![Day 15 training evidence](../screenshots/Day-15/evidence.png)

---

### Day 16 – RustScan Introduction

**Date:** __________________

**Topics covered**
Introduced RustScan, a network port-scanning tool. Reviewed its project page on GitHub and discussed its role in identifying ports that may be accepting connections on an authorised target.

**Key commands / concepts**
- RustScan is used for fast port discovery.
- Port discovery identifies reachable services for further authorised assessment.
- A scan must be limited to an explicitly approved target and scope.

**Suggested practical activity / notes**
Document the installation or setup steps you actually followed. Do not add fabricated scan output or claim that a particular port was found unless you have evidence.

**Learning outcome**
Understood the general purpose of RustScan and how port discovery fits into a network assessment workflow.

**Screenshot evidence**
Add a genuine image, if available, to `screenshots/Day-16/` and use the correct relative path below. Remove this placeholder if you do not have a screenshot.

![Day 16 training evidence](../screenshots/Day-16/evidence.png)

---

### Day 17 – Archive Handling and SSH Review

**Date:** __________________

**Topics covered**
Reviewed common archive formats used to distribute software and files, and revisited secure remote login using SSH.

**Key commands / concepts**
- TAR is commonly used to package files and directories.
- ZIP is a compressed archive format.
- SSH provides encrypted remote terminal access.

**Suggested practical activity / notes**
Identify the archive format before extracting it and review the destination directory. Use only authorised SSH accounts and hosts.

**Learning outcome**
Learned basic archive-handling concepts and reinforced the purpose of SSH.

**Screenshot evidence**
Add a genuine image, if available, to `screenshots/Day-17/` and use the correct relative path below. Remove this placeholder if you do not have a screenshot.

![Day 17 training evidence](../screenshots/Day-17/evidence.png)

---

### Day 18 – VSFTPD and FTP Service

**Date:** __________________

**Topics covered**
Introduced VSFTPD, short for Very Secure FTP Daemon, and studied its role as an FTP server program. Discussed file-transfer services and the security importance of service configuration.

**Key commands / concepts**
- FTP is a protocol for transferring files.
- VSFTPD is an FTP server implementation.
- Traditional FTP does not encrypt credentials and data by default; secure alternatives or protected configurations should be considered.

**Suggested practical activity / notes**
Review the difference between a client and a server and discuss why exposed services should be configured and monitored carefully.

**Learning outcome**
Understood the purpose of VSFTPD and why file-transfer services need security controls.

**Screenshot evidence**
Add a genuine image, if available, to `screenshots/Day-18/` and use the correct relative path below. Remove this placeholder if you do not have a screenshot.

![Day 18 training evidence](../screenshots/Day-18/evidence.png)

---

### Day 19 – Nmap and Telnet

**Date:** __________________

**Topics covered**
Studied Nmap as a network discovery and port-scanning tool and Telnet as a remote terminal protocol. Compared the security properties of Telnet and SSH.

**Key commands / concepts**
- Nmap can help identify hosts, open ports and service information within an approved scope.
- Telnet provides remote terminal communication but does not provide the same encryption protections as SSH.
- Scanning systems without permission is not acceptable.

**Suggested practical activity / notes**
Use Nmap only against a lab target explicitly approved by the trainer. Record the actual command and result only if you performed the scan. Do not expose public IPs or sensitive host details in screenshots.

**Learning outcome**
Learned the introductory purpose of Nmap and the security limitations of Telnet.

**Screenshot evidence**
Add a genuine image, if available, to `screenshots/Day-19/` and use the correct relative path below. Remove this placeholder if you do not have a screenshot.

![Day 19 training evidence](../screenshots/Day-19/evidence.png)

---

### Day 20 – Wireless Networking and Wi-Fi Security

**Date:** __________________

**Topics covered**
Reviewed wireless networking concepts, wireless interface terminology and the importance of protecting Wi-Fi networks. Discussed that Linux interface names vary; `wlan0` is one possible name but is not universal.

**Key commands / concepts**
- Wireless adapters provide connectivity to Wi-Fi networks.
- Wi-Fi security settings help protect network access and traffic.
- Wireless testing requires explicit permission from the network owner.

**Suggested practical activity / notes**
Record only the interface details and security concepts actually demonstrated in the authorised lab. Do not attempt to obtain or publish another person's Wi-Fi password.

**Learning outcome**
Developed introductory awareness of wireless interfaces and Wi-Fi security assessment boundaries.

**Screenshot evidence**
Add a genuine image, if available, to `screenshots/Day-20/` and use the correct relative path below. Remove this placeholder if you do not have a screenshot.

![Day 20 training evidence](../screenshots/Day-20/evidence.png)

---

### Day 21 – Wireshark Packet Capture and Inspection

**Date:** __________________

**Topics covered**
Studied Wireshark in greater depth as a network protocol analyser. Reviewed the ideas of packets, packet capture, packet lists and packet details.

**Key commands / concepts**
- A packet capture records network traffic visible to the capture interface.
- The packet list provides a summary of captured frames or packets.
- Selecting a packet allows inspection of protocol layers and fields.
- Captures may contain sensitive information and must be handled carefully.

**Suggested practical activity / notes**
Use a permitted lab capture or sample capture file. Avoid collecting or sharing other people's private traffic, credentials or personal information.

**Learning outcome**
Learned how packet analysis can help explain network communication and support troubleshooting and security monitoring.

**Screenshot evidence**
Add a genuine image, if available, to `screenshots/Day-21/` and use the correct relative path below. Remove this placeholder if you do not have a screenshot.

![Day 21 training evidence](../screenshots/Day-21/evidence.png)

---

### Day 22 – Burp Suite and Web Traffic Inspection

**Date:** __________________

**Topics covered**
Introduced Burp Suite as a platform used in web application security testing. Studied the basic idea of an intercepting proxy and the relationship between HTTP requests and responses.

**Key commands / concepts**
- A proxy can sit between a browser and a web application to inspect traffic.
- HTTP requests include methods, paths, headers and sometimes a body.
- HTTP responses include a status code, headers and content.
- Testing must be performed only on applications where permission has been granted.

**Suggested practical activity / notes**
Use a training application or authorised lab. Do not intercept traffic from other users or submit real credentials to an untrusted target.

**Learning outcome**
Understood the introductory role of Burp Suite in observing web requests and responses.

**Screenshot evidence**
Add a genuine image, if available, to `screenshots/Day-22/` and use the correct relative path below. Remove this placeholder if you do not have a screenshot.

![Day 22 training evidence](../screenshots/Day-22/evidence.png)

---

### Day 23 – Revision and Overall Training Review

**Date:** __________________

**Topics covered**
Reviewed the main areas covered during the four-week training: Linux fundamentals, users and permissions, logs, networking, virtual lab environments, port-scanning concepts, remote access, packet analysis and web traffic inspection.

**Key commands / concepts**
- Linux: terminal commands, files, permissions, ownership and logs.
- Networking: IPv4, IPv6, MAC addresses and OSI layers.
- Lab and assessment tools: Metasploitable 2, TryHackMe, OpenVPN, RustScan and Nmap.
- Services and analysis: SSH, VSFTPD, Telnet, Wireshark and Burp Suite.

**Suggested practical activity / notes**
Use this entry to add genuine trainer feedback, questions you resolved and areas you want to practise further. Do not claim a certification, vulnerability discovery or completed penetration test unless it actually occurred.

**Learning outcome**
Consolidated the topics studied and identified the importance of continuous practice, documentation and responsible security testing.

**Screenshot evidence**
Add a genuine image, if available, to `screenshots/Day-23/` and use the correct relative path below. Remove this placeholder if you do not have a screenshot.

![Day 23 training evidence](../screenshots/Day-23/evidence.png)

---

## Overall Learning Outcomes

By the end of the training period, the topics covered provided an introduction to Linux administration, networking fundamentals and selected cybersecurity tools. The diary records learning about terminal commands, file permissions, logs, IP addressing, the OSI model, virtual lab environments, port scanning, remote access, packet analysis and web traffic inspection.

## Final Reflection

The four-week training provided an opportunity to connect classroom concepts with cybersecurity tools and laboratory workflows. The topics helped build familiarity with Linux, networking and the purpose of common security utilities. An important lesson throughout cybersecurity practice is to work only within an authorised scope, protect credentials and sensitive data, and document actual observations accurately.

## Before Publishing on GitHub

- Replace every blank date with the correct date from your records.
- Check that the day-wise order matches your actual training as closely as possible.
- Remove or rewrite any topic or practical activity that you did not cover.
- Add genuine screenshots only; do not fabricate terminal output or scan results.
- Make sure screenshot paths match your repository structure. If this file is stored in the repository root rather than inside a `Daily-Diary` folder, remove `../` from the image paths.
- Never upload VPN profiles, passwords, private keys, access tokens, private traffic captures or confidential company information.
- Use scanning and testing tools only on systems for which you have explicit permission.

## Tools and Topics Index

Kali Linux · Linux terminal · APT · Linux users and groups · file permissions · system logs · SSH · IPv4 · IPv6 · MAC address · OSI model · Metasploitable 2 · TryHackMe · OpenVPN · RustScan · TAR and ZIP · VSFTPD · Nmap · Telnet · wireless networking · Wireshark · Burp Suite
