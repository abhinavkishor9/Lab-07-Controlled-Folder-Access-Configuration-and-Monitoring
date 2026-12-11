# Lab 07 – Microsoft Defender Controlled Folder Access (CFA)
## Overview

This lab examines Microsoft Defender Controlled Folder Access (CFA), a ransomware protection feature designed to help protect important folders from unauthorized changes by untrusted applications.

The investigation focuses on reviewing CFA configuration, identifying configured protected folders and allowed applications, and examining Windows Defender Operational events for CFA-related activity.

All activities were read-only. No Defender settings, exclusions, protection controls, or system configurations were changed.

## Environment

| Component | Details |
|---|---|
| Hostname | DESKTOP-9MMM37V |
| Username | Dell |
| Operating System | Windows 11 |
| PowerShell | 7.7.0 |
| Security Component | Microsoft Defender Antivirus |
| Collection Date | 11 December 2026 |
| Lab Path | `C:\EPP-EDR-Labs\Lab07` |

## Investigation Objectives

- Understand the purpose of Controlled Folder Access.
- Inspect the current CFA configuration using `Get-MpPreference`.
- Interpret the `EnableControlledFolderAccess` setting.
- Identify additional protected folders and explicitly allowed applications.
- Review Defender Operational events associated with CFA.
- Distinguish between configuration state and evidence of actual enforcement.
- Document findings without making unsupported security conclusions.

## Key Findings

### 1. Microsoft Defender operating mode

The Defender status query returned:

| Property | Observed Value |
|---|---|
| AMServiceEnabled | True |
| AMRunningMode | SxS Passive Mode |
| AntivirusEnabled | True |
| RealTimeProtectionEnabled | False |
| BehaviorMonitorEnabled | False |
| IoavProtectionEnabled | False |
| NISEnabled | False |
| IsTamperProtected | True |
| AntivirusSignatureVersion | 1.465.23.0 |
| AntivirusSignatureLastUpdated | 10-12-2026 00:25:42 |

Defender reported SxS Passive Mode. Although the service and antivirus status properties returned True, the real-time, behavior-monitoring, IOAV, and network inspection properties shown above returned False.

These values must be interpreted separately. They do not establish that Defender was actively providing real-time protection during this lab.

### 2. Controlled Folder Access configuration

The following value was returned:

```text
EnableControlledFolderAccess : 0
```

The value was interpreted as:

```text
RawValue : 0
CFAMode  : Disabled
```

Therefore, CFA was configured as Disabled at the time of collection.

### 3. Protected folders and allowed applications

The configuration query returned no additional protected folders and no explicitly allowed applications.

This describes the values returned by the Defender preference query. It does not establish that no folders receive protection from other Windows or security controls.

### 4. Defender Operational event log

The Windows Defender Operational log was enabled and contained 3,368 records when queried.

The following CFA-related event IDs were checked:

| Event ID | Purpose of query | Result |
|---|---|---|
| 1123 | CFA block events | No matching events returned |
| 1124 | CFA audit events | No matching events returned |
| 1127 | CFA disk modification block events | No matching events returned |
| 1128 | CFA disk modification audit events | No matching events returned |
| 5007 | Defender configuration changes | Events returned |

Event ID 5007 records configuration changes. The returned examples included changes to `ToastOrSsoTrigger` and Defender configuration hash values.

These records do not independently establish malicious activity or a CFA configuration change. The affected registry values and surrounding system activity would need to be examined before drawing conclusions.

## Tools and Commands

- PowerShell 7.7.0
- `Get-MpComputerStatus`
- `Get-MpPreference`
- `Get-WinEvent`
- `Get-WinEvent -ListLog`
- `Out-File`

## Investigation Conclusion

The collected configuration showed that Controlled Folder Access was disabled, with no additional protected folders or explicitly allowed applications returned by the queried preference properties.

The selected CFA block and audit event queries returned no matching records. Defender configuration-change events (Event ID 5007) were present, but the examples reviewed did not by themselves demonstrate a CFA-related security incident.

The lab demonstrates why analysts must distinguish between a security feature's configuration, its operational state, and evidence that it actually blocked or audited an activity.

No settings were changed and no CFA enforcement test was performed.

## Limitations

- CFA was not enabled or tested in block or audit mode.
- No controlled file modification test was performed.
- No CFA block or audit events were returned by the selected queries.
- Event ID 5007 records were not sufficient to attribute changes to a particular process or user.
- The Defender status showed SxS Passive Mode and several protection properties as False.
- The findings represent a point-in-time configuration review, not a complete endpoint security assessment.
