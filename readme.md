# Atroposia RAT
Advanced Remote Access Trojan — a multifunctional architecture equipped with unique capabilities.

![](https://i.imgur.com/LUmtsJH.gif)
![](https://i.imgur.com/2Zc7glo.gif)
![](https://i.imgur.com/UqaSuyI.gif)
...
A more detailed description of the functions:
 
#### Core & Security — maximum protection and stealth
Languages: C++/Rust.
Encrypted Communication: All data exchanged between the client and server is securely encrypted for maximum confidentiality.
Unique Stubs: Each generated client is unique.
Native Stubs: Standalone executables with no external dependencies, capable of running on a clean Windows system.
Mutex Protection: Prevents multiple instances of the client from running on the same machine.
UAC Bypass: Automatic privilege escalation to gain Administrator rights by bypassing User Account Control.
Persistence: Ensures the client remains active on the target system through various auto-start methods.
Anti‑vm - anti‑virtualization mechanisms.
 
#### Client Management & Control — centralized administration
Centralized Client Management: Intuitive console for managing all connected clients with details like IP, OS, Hostname, Country, and User Privileges.
Mass Connectivity: Support for an unlimited number of simultaneous client connections.
Client Control: Remotely shut down, restart, or disconnect specific clients.
Mass Execute: Execute commands or launch files on multiple selected clients simultaneously.
 
#### Remote Surveillance & Control — complete system oversight
Remote Desktop: Real-time desktop viewing with adaptive screen capture and adjustable quality for a fluid experience.
HRDP Connect (Hidden RDP): Establishes a stealth remote desktop session that is undetectable by the user.
HVNC (Hidden VNC): Hidden VNC functionality integrated with support for multiple browsers (Chrome, Firefox, Brave..), email clients (eM Client, Thunderbird, Foxmail..), plus system tools (PowerShell, Run..) and other applications.
File Manager: Full file system exploration with capabilities to upload, download, delete, copy, and execute files.
Process Manager: View, terminate, suspend, or resume running processes with detailed information.
System Control: Remotely shut down, restart, or put the client computer to sleep.
 
#### Data Extraction & Theft — targeted information gathering
Stealer Module: Targeted extraction of sensitive data including saved passwords, cryptocurrency wallets, and messenger.
Grabber Module: Search for and collect specific file types (by extension) with automatic ZIP archiving for exfiltration.
Clipboard Manager: Monitor and manage the contents of the client's clipboard in real-time.
Execute File: Stealthy execution of files and injection into running processes.
Recovery Chromium/Gecko - Recovery of saved credentials,Chromium‑based browsers (Chrome, Edge, Brave, Opera..) and Gecko‑based browsers (Firefox, Thunderbird, SeaMonkey, Waterfox..).
 
#### Network & Security Tools — advanced network control
PacketFlight: Monitor and manage TCP/UDP connections, identifying associated processes.
DNS Hijack: Redirect DNS queries to controlled servers for credential phishing or content substitution.
Vulnerability Scanner: Conduct a local audit of the client system to identify security vulnerabilities and generate reports.
 
#### Server & Customization — flexible infrastructure
C2 Console: Centralized interface for executing commands and managing the infrastructure.
Server Settings: Easy management of server ports, start/stop functionality, and connection logs.
Audit & Logs: Comprehensive logging of all actions, errors, and reports for analysis.
Modular Architecture: Capability to run specific functions (like Grabber or Stealer) as separate, standalone executables.
MPR (Compression): Advanced payload compression to reduce size and minimize detection signatures.
UI Themes: Customizable console interface with a selection of visual themes.
Notification - Notification system now displays real‑time alerts about events, fully configurable via the “Events” setting.

### Video Overview
https://www.youtube.com/watch?v=4r7nQFQ4dns

## Contacts:
https://atroposia.com

https://t.me/Melatonin_Support
