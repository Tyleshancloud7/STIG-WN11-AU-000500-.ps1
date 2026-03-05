# Windows 11 STIG Remediation – WN11-AU-000500

## Overview

This project demonstrates how to remediate the **DISA STIG control WN11-AU-000500**, which requires the **Windows Application Event Log size to be configured to at least 32768 KB (32 MB)**.

Security vulnerability scanners such as **Tenable / Nessus** will flag systems as **non-compliant** if the log size is below the required threshold or if the required **Group Policy registry key** is not configured.

This PowerShell script automatically enforces the correct configuration to ensure compliance.

---

# STIG Information

| Field | Value |
|------|------|
| STIG ID | WN11-AU-000500 |
| Requirement | Application Event Log ≥ 32768 KB |
| Category | Audit |
| Severity | Medium |
| Platform | Windows 11 |
| Compliance Framework | DISA STIG |

---

# Why This Matters

Proper event log sizing is critical for maintaining system visibility and supporting incident response.

If event logs are too small:

- Security events may be **overwritten too quickly**
- **Audit evidence may be lost**
- Incident response investigations may lack **forensic data**
- Systems may fail **security compliance scans**

Increasing log size ensures **longer retention of critical security logs**.

---

# Technologies Used

- **PowerShell 5.1**
- **Windows 11**
- **Registry Configuration**
- **DISA STIG Compliance**
- **Tenable / Nessus Vulnerability Scanning**

---

# Registry Configuration

The STIG requires the following registry configuration:

```
HKLM\SOFTWARE\Policies\Microsoft\Windows\EventLog\Application
```

Registry value:

```
MaxSize = 32768
```

---

# Script Functionality

The script performs the following tasks:

1. Checks whether the required registry path exists  
2. Creates the registry path if it does not exist  
3. Sets the `MaxSize` registry value to **32768 KB**  
4. Ensures compliance with **STIG WN11-AU-000500**

---

# Usage

Run the script using **PowerShell as Administrator**.

Example:

```powershell
PS C:\> .\remediation_template(STIG-ID-WN11-AU-000500).ps1
```

---

# Verification

After running the script, verify the configuration using PowerShell.

### Check Event Log Size

```powershell
wevtutil gl Application
```

Expected output:

```
maxSize: 32768
```

or greater.

---

### Check Registry Configuration

```powershell
reg query HKLM\SOFTWARE\Policies\Microsoft\Windows\EventLog\Application
```

Expected output:

```
MaxSize    REG_DWORD    0x8000
```

---

# Tenable / Nessus Validation

After remediation:

1. Run a policy update:

```powershell
gpupdate /force
```

2. Run a new Tenable scan

The vulnerability finding **WN11-AU-000500** should now report:

```
PASSED
```

or

```
COMPLIANT
```

---

# Tested Environment

| Component | Version |
|----------|---------|
| Operating System | Windows 11 Pro |
| PowerShell | 5.1.26100.7705 |
| Test Date | May 3, 2026 |
| Tested By | Tylesha Alexander |

---

# Author

**Tylesha Alexander**

LinkedIn  
https://linkedin.com/in/tyleshaa/

GitHub  
https://github.com/tyleshancloud7

---

# Future Improvements

Future improvements may include:

- Automating remediation for additional **Windows STIG controls**
- Integrating compliance scripts into **security automation pipelines**
- Building a full **Windows STIG remediation toolkit**

---

# License

This project is provided for **educational and cybersecurity learning purposes**.
