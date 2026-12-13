# Active Directory Group Policy & Access Control

**Author:** Jerome Crawford Jr.  
**Project type:** Simulated IAM training lab  
**Technologies:** Windows Server 2025 Server Core | GroupPolicy | ActiveDirectory | PowerShell

## Project overview

Created an HR-specific GPO, linked it to the HR OU and configured a user-based Control Panel restriction.

[Open the annotated evidence portfolio (PDF)](Evidence-Portfolio.pdf)

## Selected implementation evidence

### 01. Create a custom HR policy

**What I did:** I created HR-Security-Policy using New-GPO.

**Verification / result:** The returned object identifies HR-Security-Policy and the training domain.

![Create a custom HR policy](screenshots/01-create-gpo.png)

*Source: submitted Lab 05 PDF, page 5.*

### 02. Scope the GPO to HR

**What I did:** I linked HR-Security-Policy to OU=HR using New-GPLink.

**Verification / result:** The target is the HR OU and Enabled = True.

![Scope the GPO to HR](screenshots/02-link-hr-ou.png)

*Source: submitted Lab 05 PDF, page 6.*

### 03. Verify Group Policy inheritance

**What I did:** I queried Get-GPInheritance for the HR OU.

**Verification / result:** The custom policy is linked and Default Domain Policy is inherited.

![Verify Group Policy inheritance](screenshots/03-inheritance.png)

*Source: submitted Lab 05 PDF, page 7.*

### 04. Verify the Control Panel restriction

**What I did:** I configured NoControlPanel via Set-GPRegistryValue and independently queried it.

**Verification / result:** Get-GPRegistryValue shows CurrentUser, PolicyState Set, DWord and Value 1.

![Verify the Control Panel restriction](screenshots/04-registry-policy.png)

*Source: submitted Lab 05 PDF, page 9.*

### 05. Verify HR test user

**What I did:** I provisioned a fictional HR account for policy targeting.

**Verification / result:** The report identifies sjohnson in HR with the account disabled.

![Verify HR test user](screenshots/05-test-user.png)

*Source: submitted Lab 05 PDF, page 10.*

### 06. Verify password-policy troubleshooting

**What I did:** I corrected a password-policy rejection and reset the temporary password securely.

**Verification / result:** PasswordLastSet is populated and the account remains disabled.

![Verify password-policy troubleshooting](screenshots/06-password-reset.png)

*Source: submitted Lab 05 PDF, page 11.*

### 07. Generate configuration evidence

**What I did:** I exported an XML report for HR-Security-Policy.

**Verification / result:** The file listing confirms the XML report exists on the server.

![Generate configuration evidence](screenshots/07-xml-report.png)

*Source: submitted Lab 05 PDF, page 12.*

## Scope and validation boundaries

Configuration was verified on the domain controller. No domain-joined workstation was available to test actual policy enforcement.

## Evidence handling

Images are extracted from the submitted lab reports. Some screenshots are cropped or masked for privacy and clarity; no command output or application result was generated or altered. Review all files before making the repository public.
