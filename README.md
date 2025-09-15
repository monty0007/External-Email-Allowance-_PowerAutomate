## 📘 Azure Automation – External Email Allowance

This automation account (ExternalEmailAllowanceRequest) is used to create new Mail Contacts in Exchange Online, add them to a distribution list, and notify the requester by email.

🔹 Components

Automation Account: ExternalEmailAllowanceRequest

Runbook: Create-M365Contact

Hybrid Worker Group: Exo-Worker

Execution Mode: Hybrid Runbook Worker (runs on our VM instead of Azure sandbox)

🔹 Why Hybrid Worker?

Azure Automation sandboxes don’t support all Exchange Online cmdlets (e.g., New-MailContact).
To work around this, we registered a VM as a Hybrid Worker (Exo-Worker).
This lets the runbook run with full PowerShell + Exchange module support.

🔹 Pre-requisites

Certificate-based Authentication

A certificate is created and uploaded to Azure AD App Registration.

The same certificate is installed on the Hybrid Worker VM.

Exchange Online Module

The Hybrid Worker VM must have the latest ExchangeOnlineManagement module.

Permissions

The Azure AD App must have Exchange.ManageAsApp permissions.

Admin consent must be granted.

🔹 Runbook Parameters
Parameter	Description
ContactName	Internal name of the contact
DisplayName	Friendly display name
ExternalEmail	External SMTP email address
🔹 Example Runbook Script (simplified)
param(
    [string]$ContactName,
    [string]$DisplayName,
    [string]$ExternalEmail
)

$AppId = "APPID"
$TenantId = "TenantId"
$CertThumbprint = "CertThumbprint"

Connect-ExchangeOnline -AppId $AppId -Organization $TenantId -CertificateThumbprint $CertThumbprint

# Create new Mail Contact
New-MailContact -Name $ContactName -DisplayName $DisplayName -ExternalEmailAddress $ExternalEmail

# Add to DL (hardcoded)
Add-DistributionGroupMember -Identity "AuthorizedPublicDomainRecipients" -Member $ContactName

# Notify requester
Send-MailMessage -To "user@foetron.com" -From "automation@foetron.com" -Subject "New Mail Contact Added" -Body "Contact $DisplayName <$ExternalEmail> has been added."

🔹 How to Run

Go to Automation Account → Runbooks → Create-M365Contact → Start.

Select Hybrid Worker Group → Exo-Worker.

Enter the parameters:

ContactName: johndoe
DisplayName: John Doe
ExternalEmail: john.doe@example.com


Run the job.

🔹 Troubleshooting

Error: Hybrid worker group not found → Ensure VM is registered as Exo-Worker.

Error: No certificate found → Verify certificate is installed in Cert:\CurrentUser\My.

Error: Module not found → Install ExchangeOnlineManagement on the Hybrid VM.
