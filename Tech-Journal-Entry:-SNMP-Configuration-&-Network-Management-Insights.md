Lab Overview
This lab involved configuring SNMP (Simple Network Management Protocol) on three systems: fw01 (pfSense firewall), web01 (Linux web server), and ad01 (Windows Active Directory server). A monitoring server, nmon01, was set up to query SNMP data from these systems. Below is a detailed breakdown of the steps taken, challenges faced, and lessons learned.

1. Configuring SNMP on pfSense (fw01)
Objective: Enable SNMP Daemon, bind to LAN interface, set community string, and test connectivity.
Steps Taken:
Access pfSense Web Interface:
Navigated to Services > SNMP in the pfSense GUI.
Enabled the SNMP Daemon by checking Enable SNMP Daemon.
Configure SNMP Settings:
System Contact: Added my name (e.g., John Doe).
Community String: Set to SYS265 (used for authentication).
Bind Interfaces: Selected LAN (IP: 10.0.5.1) to restrict SNMP to the internal network.
Left other settings (e.g., SNMPv3) as default.
Restart SNMP Service:
From the pfSense CLI, restarted the service:
/etc/rc/services_control.php snmpd restart
Verification:
From nmon01, ran snmpwalk to test connectivity:
snmpwalk -v 2c -c SYS265 fw01.yourdomain.local system
Confirmed output included system details (e.g., uptime, OS).
Challenges & Fixes:
SNMP Not Responding: Initially, the service was bound to the WAN interface. Fixed by explicitly selecting LAN.
DNS Resolution: Added fw01 to DNS to resolve hostname queries from nmon01.
2. Configuring SNMP on Linux (web01)
Objective: Install SNMPD, customize configuration, open firewall, and test.
Steps Taken:
Install SNMPD:
Connected via SSH from mgmt01 and installed snmpd:
sudo apt update && sudo apt install snmpd
Backup & Edit Configuration:
Backed up the default config:
sudo cp /etc/snmp/snmpd.conf /etc/snmp/snmpd.conf.bak
Created a minimal snmpd.conf with only these lines:
rocommunity SYS265
agentAddress udp:161
Restart Service & Open Firewall:
Restarted SNMPD and enabled it on boot:
sudo systemctl restart snmpd && sudo systemctl enable snmpd
sudo firewall-cmd --permanent --add-port=161/udp && sudo firewall-cmd --reload
Test from nmon01:
Ran a query to verify SNMP data:
snmpwalk -v 2c -c SYS265 web01.yourdomain.local system
Output included system info (e.g., hostname, processes).

Challenges & Fixes:

Permission Denied: The default snmpd.conf included restrictive settings. Solved by creating a clean config.

Firewall Blocking Traffic: Forgot to reload firewall rules after adding the port. Fixed with firewall-cmd --reload.

3. Configuring SNMP on Windows (ad01)
Objective: Install SNMP Service, configure community string, adjust firewall, and test.

Steps Taken:
Install SNMP Service via Server Manager:
Logged into mgmt01 (Windows) and opened Server Manager.
Navigated to Manage > Add Roles and Features.
I selected SNMP Service under Features and completed the installation.
Configure SNMP Security:
Opened Services > SNMP Service > Security tab.
Added community string SYS265 with READ ONLY permissions.
Restricted access to nmon01’s IP (10.0.5.11).
Adjust Firewall via PowerShell:
Enabled Remote Event Log Management to allow remote queries:
Invoke-Command -ComputerName ad01 -ScriptBlock {
  Enable-NetFirewallRule -DisplayGroup "Remote Event Log Management"
}
Restart SNMP Service:
Restarted the SNMP service on ad01 via PowerShell:
Restart-Service SNMP
Test from nmon01:
Ran a full SNMP query (resulted in ~11k lines of output):
snmpwalk -v 2c -c SYS265 ad01.yourdomain.local
4. Setting Up nmon01 (Monitoring Server)
Objective: Install SNMP tools, test queries, and capture traffic.
Steps Taken:
Install SNMP Client Tools:
Installed snmp utilities on nmon01 
sudo yum install snmp
Capture SNMP Traffic (Deliverable 4):
On web01, ran tcpdump to capture SNMP packets:
sudo tcpdump -i eth0 -A -c 10 port 161
On nmon01, ran an SNMP query to trigger traffic.
Observed the community string SYS265 in cleartext within the tcpdump output.
SNMP Security Risks:
Vulnerability: SNMPv2c transmits community strings in cleartext (confirmed via tcpdump).
Mitigation: Use SNMPv3 with encryption or restrict SNMP to trusted subnets.
OS-Specific Nuances:
Linux: Simplified configs work best; firewall rules must be explicitly opened.
Windows: GUI tools (Server Manager) and PowerShell are essential for service management.
pfSense: Binding SNMP to specific interfaces is critical for security.

