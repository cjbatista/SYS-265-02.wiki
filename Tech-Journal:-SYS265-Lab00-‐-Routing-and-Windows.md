Welcome to the SYS-265-02 wiki!

Initial Setup
In this lab, I worked on setting up a routed network with Windows Server 2019 and configured networking and Active Directory (AD) services. The environment will serve as the foundation for upcoming labs.

Step 1: Configuring the Firewall (FW01)

configure the FW01 pfSense firewall for routing traffic between a private and public network. It includes configuration details for the pfSense firewall, network interfaces, IP settings, and how to verify connectivity.
## Contents:
- pfSense Configuration (Steps)
- Networking Configuration (Virtual Interfaces)
- Verification (Ping, Web Interface)

FW01 pfSense Configuration Guide
Step 1: Access the pfSense Console
Log in to pfSense Console:

Use a terminal or SSH to access the pfSense console. The default login is:
Username: admin
Password: pfsense
Assign Network Interfaces:

WAN Interface (VMX0/em0): Assign your public IP address to this interface.
The WAN interface will connect to the public network (internet).
LAN Interface (VMX1/em1): Assign the LAN IP address 10.0.5.2/24 to this interface.
The LAN interface will connect to your private network.
Step 2: Set Up the Network Interfaces
Assign the WAN Interface:

During initial pfSense setup, you will be prompted to assign network interfaces.
Choose VMX0/em0 as your WAN interface, and assign your unique public IP to it (as provided on Canvas).
Assign the LAN Interface:

Choose VMX1/em1 as your LAN interface.
Set the LAN IP address to 10.0.5.2 with the subnet mask 255.255.255.0.
Upstream Gateway:

Set your WAN Gateway to 10.0.17.2.
Disable IPv6:

Both WAN and LAN interfaces should have IPv6 disabled.
Go to Interfaces > WAN and Interfaces > LAN, and ensure IPv6 is set to "None".
Save and Reboot:

Save all interface settings and reboot the pfSense router if prompted.
Step 3: Configure pfSense Using the Web Interface
Access the pfSense Web Interface:

On your Windows 10 machine (wks01), open a browser and go to https://10.0.5.2 (the LAN IP of pfSense).
Log in using the default credentials:
Username: admin
Password: pfsense
Complete the Setup Wizard:

Follow the pfSense setup wizard:
Set the hostname to fw01-yourfirstname.
Set the domain to yourfirstname.local.
For DNS servers, use 8.8.8.8 or any other public DNS server.
Leave the NTP server as default.
Uncheck "Block RFC1918 private networks".
Change the admin password for pfSense to something secure.
Save the Settings:

Click Next to complete the setup wizard.
Apply changes and reboot if necessary.
Step 4: Set Firewall Rules

Step 5: Test Connectivity
Ping Google to Test WAN Connectivity:

On pfSense, go to the Shell (Option 8) in the pfSense console and run:

ping google.com
This will verify that pfSense has internet connectivity via the WAN interface.
Verify LAN Connectivity:

From your Windows 10 machine (wks01), open a browser and navigate to https://10.0.5.2.
Ensure you can access the pfSense web interface. This confirms that the LAN network is properly configured and accessible.

WKS-01 Configuration Guide

Step 1: Set Up Windows 10 (WKS-01) Initial Configuration
First Boot:
When the system boots for the first time, you’ll be prompted to configure various settings.
Connect Now to Save Time Later: Select No to skip automatic setup features.
User Setup:
When prompted to create a user account, you will use champuser as the username (this is the default deployer account for this lab). This will be the administrative account for setup purposes.
Privacy Settings:
When prompted to adjust privacy settings, disable or turn off everything that can be disabled. This ensures that minimal data is being shared with Microsoft and enhances privacy.
Step 2: Create a Local Named Administrator Account
Open the Control Panel:

Navigate to User Accounts:

In the Control Panel, go to User Accounts > Manage another account > Add a new user in PC settings.
Create the New User:

Click on Add someone else to this PC.
Choose I don’t have this person’s sign-in information, then Add a user without a Microsoft account.
Enter the username as yourname (this should be your full name or whatever name you want for the local admin).
Set a password for the account (ensure it’s something secure and you can remember).
Click Next to complete the setup.
Grant Administrator Privileges:

After the account is created, click on Change account type.
Select Administrator and click OK.
Step 3: Assign Network Settings (Static IP and DNS)
Open Network Connections:

Right-click on the Network icon in the taskbar and select Open Network & Internet settings.
Click on Change adapter settings.
Configure the Ethernet Adapter:

Right-click on your network connection (usually Ethernet) and select Properties.
Highlight Internet Protocol Version 4 (TCP/IPv4) and click Properties.
Set Static IP Address:

Choose Use the following IP address:
IP Address: 10.0.5.100
Subnet Mask: 255.255.255.0
Default Gateway: 10.0.5.2 (this is the LAN IP address of FW01).
Choose Use the following DNS server addresses:
Preferred DNS server: 10.0.5.2 (again, the LAN IP of FW01).
Alternate DNS server: 8.8.8.8 (Google's DNS, in case FW01 is unavailable).
Save Settings: Click OK to apply the network settings.

Step 4: Set Hostname for WKS-01
Open System Properties:

Right-click on This PC and select Properties.
Click on Advanced system settings on the left side.
Change the Hostname:

In the System Properties window, click the Computer Name tab.
Click Change... to rename the computer.
Set the Computer Name to wks01-yourname (replace yourname with your first name).
Click OK and Restart the machine when prompted.
Step 5: Test Network Connectivity
Ping the LAN Gateway (FW01):

Open Command Prompt by typing cmd in the Start menu.
Type the following command to test the LAN connectivity:

ping 10.0.5.2
You should receive successful replies if the connection between WKS-01 and FW01 is working.
Ping Google:

Next, test external internet connectivity by pinging Google:

ping google.com
If everything is set up correctly, you should receive a reply, confirming that your system can access the internet via FW01.


AD01 Configuration Guide
Step 1: Change the Administrator Password
Access Server Core:
When logged into AD01, you'll be presented with a command-line interface (CLI) since this is a Server Core installation.
Change the Administrator Password:
At the prompt, use the following command to change the administrator password:

Enter and confirm your new password. Make sure to record it in a secure location for future use.
Step 2: Configure Network Settings using sconfig
Launch sconfig:

Type sconfig at the command prompt to open the Server Configuration menu.
Configure IP Address, Netmask, Gateway, and DNS:

Follow these steps in sconfig:
Select option 1 (Network Settings) to configure your IP address.
Set the IP Address to 10.0.5.5.
Set the Subnet Mask to 255.255.255.0.
Set the Default Gateway to 10.0.5.2 (this is the LAN IP of FW01).
Set the Preferred DNS to 10.0.5.2 (this is the LAN IP of FW01 as well).
Set the Computer Name:

In the sconfig menu, select option 2 to change the computer name.
Set the Computer Name to ad01-yourname (replace yourname with your first name).
Confirm the change and restart the server if prompted.
Step 3: Perform Manual Windows Update (if necessary)
Update the System:
In the sconfig menu, select option 6 to check for and install any pending Windows updates.
Follow the prompts to apply any available updates. You may need to reboot the server after updates are applied.
Step 4: Install Active Directory (AD) on Server Core Using PowerShell
Open PowerShell:

On the Server Core system, you will need to use PowerShell to install Active Directory. Start PowerShell by typing powershell at the command prompt and press Enter.
Install the Active Directory Domain Services (AD DS) Role:

Run the following command to install the AD DS role:
powershell

Install-WindowsFeature AD-Domain-Services
Create a New Forest and Domain:

After the role is installed, create a new forest and domain with the following command (replace yourfirstname with your actual first name):
powershell

Install-ADDSForest -DomainName yourfirstname.local -DomainNetbiosName yourfirstname -InstallDNS
You will be prompted for the Directory Services Restore Mode (DSRM) password. Enter and confirm a strong password.
The installation process will take a few minutes and may prompt for a reboot. Allow the server to restart automatically.
Step 5: Verify Active Directory Installation
Login as Domain Administrator:
After the server has rebooted, login using the Domain Admin account (e.g., yourname\Administrator with the password you set during the AD installation).
Verify Domain Membership:
You should now be logged into the yourfirstname.local domain and not the local administrator account.
You can verify this by checking the system's domain membership using the command:
powershell

echo $env:USERDOMAIN
The result should be your domain name, yourfirstname.local, confirming the server is now a Domain Controller.

Network Configuration:

IP Address: 10.0.5.5
Subnet Mask: 255.255.255.0
Gateway: 10.0.5.2
DNS: 10.0.5.2
Hostname: ad01-yourname
Password Change:

Changed the administrator password and recorded it for future reference.
Windows Update:

Performed manual updates to ensure the server is up-to-date.


Step 1: Initial Setup of MGMT01
1.1 Configure Network Settings
Log in to MGMT01 using the local Administrator account.

Set the Static IP Address:

Open the Server Manager.
Navigate to Local Server and under Ethernet, click on the IPv4 address.
Set the IP Address to 10.0.5.10 (within the same subnet as your LAN network).
Set the Subnet Mask to 255.255.255.0.
Set the Gateway to 10.0.5.2 (the IP of FW01).
Set DNS:

In the DNS Settings under Ethernet, set the Preferred DNS to 10.0.5.2 (the IP of FW01).
Set Hostname:

Right-click the Start Menu and select System.
Under Computer Name, Domain, and Workgroup Settings, click Change settings.
Click the Change... button and set the Computer Name to mgmt01-yourname (replace yourname with your first name).
Restart: After making these changes, reboot MGMT01 to apply the new network and hostname settings.

1.2 Join MGMT01 to Your Domain
Domain Join:

After the reboot, log in as the local Administrator.
Open System Properties > Change Settings > Change.
Set Member of to Domain and enter the domain name (yourfirstname.local).
Enter the domain credentials when prompted.
Click OK and reboot MGMT01 when prompted.
Login: After rebooting, log in using the domain account (e.g., yourname\Administrator).

Step 2: Using Server Manager to Add AD01 as Managed Server
Add AD01 to Server Manager:
On MGMT01, open Server Manager.
Click on Manage in the top-right corner, then choose Add Servers.
In the Active Directory section, search for ad01-yourname (replace yourname with your first name).
Select AD01 and click OK.
AD01 should now appear in the Server Manager list of managed servers.
Step 3: Creating Domain Users
3.1 Create Domain Users in Active Directory
Open Active Directory Users and Computers:

From Server Manager, go to Tools > Active Directory Users and Computers.
Create first.lastname (Domain User):

In the Users folder, right-click and select New > User.
Enter the First Name and Last Name fields.
Set the User Logon Name to first.lastname.
Click Next and set a password, uncheck the User must change password at next logon box, and select Password never expires.
Click Finish.
Create first.lastname-adm (Domain Admin User):

In the Users folder, right-click and select New > User.
Enter the First Name and Last Name fields.
Set the User Logon Name to first.lastname-adm.
Click Next, set a password, and uncheck User must change password at next logon, then select Password never expires.
Click Finish.
Add first.lastname-adm to Domain Admins Group:

In Active Directory Users and Computers, locate the Domain Admins group under the Users folder.
Right-click on Domain Admins and select Properties.
Click the Members tab, then click Add.
Search for first.lastname-adm, select it, and click OK.
Step 4: Setting Up DNS
4.1 Create a Reverse Lookup Zone for 10.0.5 Network
Open DNS Manager:

On MGMT01, go to Server Manager > Tools > DNS.
Create a Reverse Lookup Zone:

In the DNS Manager window, right-click on Reverse Lookup Zones and select New Zone.
Choose Primary Zone, click Next, and select IPv4 Reverse Lookup Zone.
Enter the Network ID as 10.0.5 (for the 10.0.5.x network) and click Next.
Complete the wizard and click Finish.
4.2 Create an A Record and PTR Record for fw01-yourname
Create A Record for fw01-yourname:

In the DNS Manager, under Forward Lookup Zones, select your domain (yourfirstname.local).
Right-click and select New Host (A or AAAA).
Set the Name to fw01-yourname (replace yourname with your first name).
Set the IP Address to 10.0.5.2 (the IP of FW01).
Click Add Host and OK.
Create PTR Record for fw01-yourname:

In DNS Manager, right-click the 10.0.5.x reverse lookup zone and select New Pointer (PTR).
For the Host IP Address, enter 10.0.5.2.
For the Pointer Name, enter fw01-yourname.
Click OK.
4.3 Manually Add PTR Records for AD01 and MGMT01
Add PTR for ad01-yourname:

In DNS Manager, under the Reverse Lookup Zones > 10.0.5.
Right-click and select New Pointer (PTR).
Enter the IP address of AD01 (10.0.5.5).
Enter the PTR Name as ad01-yourname.
Click OK.
Add PTR for mgmt01-yourname:

In DNS Manager, right-click and select New Pointer (PTR).
Enter the IP address of MGMT01 (10.0.5.10).
Enter the PTR Name as mgmt01-yourname.
Click OK.
Step 5: Log Out and Log In as Domain Admin
Log Out of MGMT01:

From MGMT01, log out of the current session.
Log In as Domain Admin:

Log in using your first.lastname-adm account.
Verify that you are logging in to the domain (yourfirstname.local) by checking the domain in the login screen.
Step 6: Join WKS01 to the Domain
Log in to WKS01:

On WKS01, log in with a local account.
Join WKS01 to the Domain:

Go to System Properties > Change Settings > Change.
Select Domain and enter the domain name yourfirstname.local.
Enter the domain credentials when prompted (use the first.lastname-adm account).
Restart WKS01.
Log In to WKS01 with Domain Account:

After rebooting, log in to WKS01 using your first.lastname domain user account.

Recap of Key Configuration Steps for MGMT01
Network Configuration:

IP: 10.0.5.10, Subnet Mask: 255.255.255.0, Gateway: 10.0.5.2, DNS: 10.0.5.2.
Hostname: mgmt01-yourname.
Domain Join:

Successfully joined MGMT01 to the domain (yourfirstname.local).
Active Directory Management:

Created domain users: first.lastname and first.lastname-adm.
Added first.lastname-adm to the Domain Admins group.
DNS Configuration:

Created reverse lookup zone for 10.0.5.
Created A and PTR records for fw01, ad01, and mgmt01.
Log In as Domain Admin:

Logged in with the first.lastname-adm domain account.
WKS01 Domain Join:

Joined WKS01 to the domain as first.lastname.

Mistakes:
Unable to Join Domain: When joining MGMT01 to the domain, it's possible to get an error if the machine can't find the Domain Controller (AD01). This could happen if DNS isn’t configured properly or if the network configuration isn’t set correctly.
Solution:
Ensure DNS is configured correctly (set to 10.0.5.2, the IP address of FW01).
Ensure AD01 is accessible and working as the Domain Controller.
Verify MGMT01 can ping AD01 (ping 10.0.5.5).
and make sure that prefers DNS is 10.0.5.5
10.0.5.2 is the GW

LOGIN DOMAIN -ADM
needs to be created when setting up ad01 for the first time under users and computers

Joining WKS01 to the Domain
no need to do into servermanager and do it it will happen once WKS joins
AD01 Not Added to Server Manager: If you can't manage AD01 from MGMT01 you can look it up in the dnslookup zone