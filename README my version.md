# Lab-07-Controlled-Folder-Access-Configuration-and-Monitoring
## Overview
### 1. What Is Controlled Folder Access?

Controlled Folder Access (CFA) is a ransomware protection feature in Microsoft Defender that helps protect important folders from unauthorized changes made by untrusted applications.

Ransomware commonly attempts to modify, encrypt, or delete files. CFA is designed to restrict applications from making changes to protected folders unless those applications are trusted or explicitly allowed.

It is part of Windows security's broader approach to reducing the impact of malicious or unwanted application behavior.

### 2. How CFA Works

At a high level, CFA monitors attempts by applications to modify files in protected locations.

Depending on its configuration:

- In **Block mode**, CFA can block unauthorized attempts to modify protected files.
- In **Audit mode**, CFA records relevant activity without enforcing the same blocking behavior.
- Additional modes can focus on disk modification behavior.

The exact behavior depends on the configured mode and Windows version.

CFA is not a replacement for antivirus, endpoint detection and response, backups, or incident response. It is one preventive control within a layered security strategy.

### 3. CFA Configuration Values

The `EnableControlledFolderAccess` preference can be inspected with:

```powershell
(Get-MpPreference).EnableControlledFolderAccess
```

The values reviewed in this lab were interpreted as follows:

| Value | Mode |
|---:|---|
| 0 | Disabled |
| 1 | Enabled – Block Mode |
| 2 | Audit Mode |
| 3 | Block Disk Modification Only |
| 4 | Audit Disk Modification Only |

Preserve the raw value when collecting evidence. An analyst should not discard the original value after translating it into a descriptive label.

### 4. Protected Folders

CFA protects selected folders from unauthorized application modifications.

Additional configured folders can be inspected through:

```powershell
(Get-MpPreference).ControlledFolderAccessProtectedFolders
```

An empty result means no additional folder entries were returned by this property. It should not be treated as proof that no other Windows protection applies.

### 5. Allowed Applications

Some legitimate applications need to modify files in protected folders.

CFA supports an allowed-application configuration that can permit selected applications to make those changes.

Inspect the configured entries with:

```powershell
(Get-MpPreference).ControlledFolderAccessAllowedApplications
```

Allow-list entries should be reviewed carefully. An overly broad or unnecessary allow-list can reduce the effectiveness of the control.

### 6. CFA-Related Event IDs

The Windows Defender Operational log can provide useful evidence about CFA activity.

| Event ID | Meaning |
|---|---|
| 1123 | CFA blocked an application from modifying a protected file |
| 1124 | CFA audit-mode activity |
| 1127 | CFA blocked disk modification activity |
| 1128 | CFA audit-mode disk modification activity |
| 5007 | Microsoft Defender configuration change |

Event records should be interpreted in context. An event's presence does not automatically establish an incident, and the absence of an event does not prove that a security control is effective.

### 7. Event ID 5007 and Configuration Review

Event ID 5007 records changes to Microsoft Defender configuration data.

An analyst should review:

- The event timestamp.
- The registry path or setting involved.
- The old and new values.
- The process and user associated with the change, where supporting telemetry is available.
- Related system updates, maintenance, or security-product activity.

A configuration-change event is an investigation lead, not a verdict that malware changed Defender settings.

### 8. CFA and Other Endpoint Controls

CFA is one layer of endpoint protection.

| Security Control | Main Purpose |
|---|---|
| Antivirus | Detects and helps prevent malware execution |
| Behavior monitoring | Monitors suspicious application behavior |
| Controlled Folder Access | Restricts unauthorized changes to protected folders |
| EDR | Collects endpoint telemetry and supports investigation and response |
| Backups | Help restore data after loss or ransomware impact |

These controls serve different purposes and should not be treated as interchangeable.

### 9. Practical SOC Investigation Approach

When investigating a possible CFA-related event:

1. Confirm the current CFA configuration.
2. Identify the protected folder involved.
3. Identify the application that attempted the file operation.
4. Review the CFA event details and timestamp.
5. Correlate the application with process creation and other endpoint telemetry.
6. Determine whether the application is expected and authorized.
7. Assess the affected files and the scope of activity.
8. Document what is confirmed, what is plausible, and what remains unknown.

### 10. Key Learning

A security setting tells an analyst how a control is configured. An event record may show that an action was observed or blocked. Neither should be confused with proof that the endpoint is fully protected.

In this lab, CFA was configured as Disabled and no matching CFA block or audit events were returned. This is a configuration and event-review finding, not a successful CFA enforcement demonstration.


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

## Lab Objectives

### Primary Objective

Examine Microsoft Defender Controlled Folder Access configuration and its available event telemetry to understand how this ransomware protection feature is configured and how an analyst can validate its activity.

### Learning Objectives

By completing this lab, the learner should be able to:

1. **Understand CFA fundamentals**
   - Explain why Controlled Folder Access exists.
   - Describe how it can help protect important files from unauthorized application modifications.
   - Distinguish CFA from antivirus and EDR capabilities.

2. **Inspect configuration**
   - Use `Get-MpPreference` to retrieve CFA-related settings.
   - Identify the `EnableControlledFolderAccess` value.
   - Preserve and interpret the raw configuration value.

3. **Review protected folders and allowed applications**
   - Inspect additional protected-folder entries.
   - Identify explicitly allowed applications.
   - Explain why unnecessary application allow-list entries can weaken protection.

4. **Examine Defender telemetry**
   - Identify the Windows Defender Operational event log.
   - Query CFA-related event IDs.
   - Review Defender configuration-change events.

5. **Apply evidence-based analysis**
   - Separate configuration state from enforcement evidence.
   - Interpret an empty event query accurately.
   - Avoid treating every Defender configuration change as malicious.
   - Identify where additional process and user correlation would be needed.

6. **Maintain safe investigation practices**
   - Use read-only commands for configuration review.
   - Preserve evidence without changing endpoint protection settings.
   - Document limitations and avoid unsupported conclusions.

### Expected Learning Outcome

The learner should be able to perform a basic CFA configuration review, identify relevant Defender event IDs, and explain what the collected evidence does and does not establish.

## Lab Scenario

### Scenario: Reviewing Ransomware Protection on a Windows Endpoint

A SOC analyst is asked to review the ransomware protection configuration of a Windows workstation. The organization wants to understand whether Microsoft Defender Controlled Folder Access is configured and whether the endpoint's available security logs contain evidence of CFA activity.

The analyst must perform an initial configuration and telemetry review without changing the workstation's security settings.

### Investigation Tasks

The analyst is expected to:

- Collect basic endpoint and PowerShell information.
- Review Microsoft Defender's reported operating mode and protection status.
- Inspect the Controlled Folder Access configuration.
- Identify any additional protected folders and explicitly allowed applications.
- Check the Windows Defender Operational log.
- Search for CFA block, audit, and disk modification events.
- Review recent Defender configuration-change events.

### Findings from the Lab

The configuration query returned an `EnableControlledFolderAccess` value of `0`, which was interpreted as Disabled.

No additional protected folders or explicitly allowed applications were returned by the queried preference properties. The Defender Operational log was enabled and contained 3,368 records at the time of collection.

The selected queries for CFA block and audit activity did not return matching records. Multiple Event ID 5007 records were present, including changes involving Defender UX configuration and configuration hash values.

### Analyst's Assessment

The available evidence establishes that CFA was configured as Disabled at the time of collection. It does not establish why the setting was disabled or whether another security product or control provided equivalent protection.

The absence of matching CFA events does not demonstrate successful blocking or auditing. No controlled file modification test was conducted, so enforcement was not validated.

The Event ID 5007 records require contextual review. They should not be classified as malicious based solely on the event ID or the warning text in the event message.

### Expected Deliverable

The analyst should produce a short investigation record containing:

- The observed CFA configuration.
- The protected-folder and allowed-application query results.
- The CFA-related event query results.
- Relevant Defender configuration-change observations.
- A conclusion that separates confirmed facts from assumptions.
- The limitations of the investigation and any recommended follow-up.

The investigation must remain read-only. No Defender settings, exclusions, or application permissions should be changed as part of this scenario.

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

