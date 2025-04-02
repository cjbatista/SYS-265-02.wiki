Here's a comprehensive breakdown of what should be included in your Tech Journal for Deliverable 4:
Creating an OU via PowerShell
powershellCopy# To create a new Organizational Unit in Active Directory
New-ADOrganizationalUnit -Name "Software Deploy" -Path "DC=charles,DC=local" -ProtectedFromAccidentalDeletion $false

# Parameter breakdown:
# -Name: Specifies the name of the new OU
# -Path: Specifies the path to the parent container (domain root in this case)
# -ProtectedFromAccidentalDeletion: When set to $false, allows the OU to be deleted without additional steps
The command creates a new OU directly under the domain root. The ProtectedFromAccidentalDeletion parameter is important - by default, OUs are protected and can't be easily deleted.
Deleting an OU via PowerShell (and any issues)
powershellCopy# First step: Disable protection if it's enabled
Set-ADOrganizationalUnit -Identity "OU=test OU,DC=charles,DC=local" -ProtectedFromAccidentalDeletion $false

# Second step: Delete the OU
Remove-ADOrganizationalUnit -Identity "OU=test OU,DC=charles,DC=local" -Recursive -Confirm:$false
Common issues when deleting OUs:

Protection Status: By default, OUs are protected from accidental deletion. You must first disable this protection.
Path Formatting: Distinguished names are sensitive to formatting:

No spaces after commas in the path (even though Get-ADDomain may show spaces)
Exact case sensitivity for the OU name


Child Objects: If the OU contains objects, you must use the -Recursive parameter or delete all child objects first

Moving Items to a new OU (via PowerShell)
powershellCopy# Move a computer to an OU
Get-ADComputer "WKS01-CHARLES" | Move-ADObject -TargetPath "OU=Software Deploy,DC=charles,DC=local"

# Move a user to an OU
Get-ADUser "charles.batista" | Move-ADObject -TargetPath "OU=Software Deploy,DC=charles,DC=local"
The PowerShell pipeline makes this process efficient. The Get-ADComputer and Get-ADUser cmdlets retrieve the objects, which are then piped to Move-ADObject. This approach allows for easy batch operations if you need to move multiple objects with filtering criteria.
Searching the Event Log using PowerShell
powershellCopy# Basic event search - most recent system events
Get-EventLog -LogName System -Newest 10

# Modern method using Get-WinEvent
Get-WinEvent -FilterHashtable @{
    LogName = 'Application'
    ProviderName = 'MsiInstaller'
    Level = 4  # Information
} -MaxEvents 20 | Format-List TimeCreated, Id, Message

# Searching for specific text in event messages
Get-WinEvent -FilterHashtable @{
    LogName = 'Application'
} -MaxEvents 100 | Where-Object { $_.Message -like "*PuTTY*" } | Format-List
Key points about event log searching:

Get-WinEvent vs. Get-EventLog: Get-WinEvent is the more modern, powerful cmdlet
FilterHashtable: Allows efficient pre-filtering before retrieving events
Where-Object: Used for more complex filtering like searching event message content
Performance considerations: Always try to filter at the source using FilterHashtable parameters before using Where-Object for client-side filtering

For software deployment monitoring, searching for MsiInstaller events is particularly useful, as it records all Windows Installer activities including those initiated by Group Policy.