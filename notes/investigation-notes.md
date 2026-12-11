
# Lab 07 – Investigation Notes

## Investigation Summary

This investigation reviewed Microsoft Defender Controlled Folder Access (CFA) configuration and searched the Windows Defender Operational event log for evidence of CFA block, audit, and disk modification activity.

The objective was to understand whether CFA was configured, what folders and applications were listed in its preferences, and whether the available event records showed CFA enforcement activity.

The investigation was conducted using read-only PowerShell commands.

## 1. System Identification

The lab workspace was created at:

```text
C:\EPP-EDR-Labs\Lab07
```

The environment details collected were:

| Property | Value |
|---|---|
| Hostname | DESKTOP-9MMM37V |
| Username | Dell |
| PowerShell Version | 7.7.0 |
| Collection Time | 2026-12-11 06:41:36 |

The evidence directory was used to store system and Defender configuration information.

## 2. Defender Protection Status

Command used:

```powershell
Get-MpComputerStatus |
    Select-Object `
        AMServiceEnabled,
        AMRunningMode,
        AntivirusEnabled,
        RealTimeProtectionEnabled,
        BehaviorMonitorEnabled,
        IoavProtectionEnabled,
        NISEnabled,
        IsTamperProtected,
        AntivirusSignatureVersion,
        AntivirusSignatureLastUpdated |
    Format-List
```

### Observations

- Defender reported `AMRunningMode` as `SxS Passive Mode`.
- `AMServiceEnabled` and `AntivirusEnabled` returned True.
- Real-time protection, behavior monitoring, IOAV protection, and NIS returned False.
- Tamper protection returned True.
- The reported antivirus signature version was `1.465.23.0`.

### Interpretation

A running service or an enabled antivirus status property should not be treated as proof that real-time protection is actively operating.

The reported passive mode and individual protection properties provide important context when assessing the endpoint's actual protection state.

## 3. Controlled Folder Access Configuration

Command used:

```powershell
$Preference = Get-MpPreference

$Preference |
    Select-Object `
        EnableControlledFolderAccess,
        ControlledFolderAccessProtectedFolders,
        ControlledFolderAccessAllowedApplications |
    Format-List
```

Observed values:

```text
EnableControlledFolderAccess              : 0
ControlledFolderAccessProtectedFolders    :
ControlledFolderAccessAllowedApplications :
```

The raw CFA value was interpreted separately:

```powershell
$CFAValue = (Get-MpPreference).EnableControlledFolderAccess

$CFAMode = switch ([int]$CFAValue) {
    0 { "Disabled" }
    1 { "Enabled - Block Mode" }
    2 { "Audit Mode" }
    3 { "Block Disk Modification Only" }
    4 { "Audit Disk Modification Only" }
    default { "Unknown or unrecognized value" }
}
```

Observed result:

```text
RawValue : 0
CFAMode  : Disabled
```

### Interpretation

CFA was configured as Disabled at the time of collection.

This is a configuration finding. It does not establish why the setting was disabled, who configured it, or whether another security product provided equivalent protection.

## 4. Protected Folders

The `ControlledFolderAccessProtectedFolders` property was inspected.

The query returned no additional protected folders.

This means no additional folder entries were returned by the queried preference property. It should not be interpreted as proof that Windows has no protected locations or that other security controls are absent.

## 5. Allowed Applications

The `ControlledFolderAccessAllowedApplications` property was inspected.

No explicitly allowed applications were returned.

An allowed-application entry is relevant because CFA can permit selected applications to modify protected folders. However, this lab did not add, remove, or test any application allow-list entry.

## 6. Defender Operational Log

The event log status was checked using:

```powershell
Get-WinEvent -ListLog "Microsoft-Windows-Windows Defender/Operational" |
    Select-Object LogName, IsEnabled, RecordCount
```

Observed result:

```text
LogName:
Microsoft-Windows-Windows Defender/Operational

IsEnabled:
True

RecordCount:
3368
```

The log was enabled and contained 3,368 records at the time of collection.

### CFA event queries

The following event IDs were queried:

| Event ID | Investigation purpose |
|---|---|
| 1123 | CFA block activity |
| 1124 | CFA audit activity |
| 1127 | CFA disk modification block activity |
| 1128 | CFA disk modification audit activity |

No matching events were returned for these queries.

This is not evidence that CFA successfully blocked or audited activity. CFA was configured as Disabled, and no controlled enforcement test was performed.

## 7. Defender Configuration Changes – Event ID 5007

The following query was used:

```powershell
$ConfigEvents = Get-WinEvent -FilterHashtable @{
    LogName = "Microsoft-Windows-Windows Defender/Operational"
    Id      = 5007
} -MaxEvents 50 -ErrorAction Stop

$ConfigEvents |
    Select-Object TimeCreated, Id, Message |
    Format-List
```

Multiple Event ID 5007 records were returned.

Examples included changes involving:

- `HKLM\SOFTWARE\Microsoft\Windows Defender\UX Configuration\ToastOrSsoTrigger`
- `HKLM\SOFTWARE\Microsoft\Windows Defender\CoreService\WdConfigHash`

### Interpretation

Event ID 5007 indicates that Microsoft Defender configuration data changed.

It is a useful investigation starting point, but it does not automatically indicate malicious tampering. The event message alone does not identify the responsible process or establish whether the change was authorized.

A deeper investigation would correlate the timestamp with process creation, user activity, system updates, Defender operational records, and other available telemetry.

## 8. Evidence-Based Assessment

| Finding | Assessment |
|---|---|
| CFA preference value was 0 | Confirmed configuration state: Disabled |
| No additional protected folders returned | Confirmed query result |
| No explicitly allowed applications returned | Confirmed query result |
| CFA block/audit event queries returned no records | Confirmed query result |
| Defender Event ID 5007 records were present | Confirmed |
| Event ID 5007 proves malicious tampering | Not established |
| CFA blocked a file modification | Not established |
| CFA audit mode recorded an activity | Not established |

## 9. Investigation Conclusion

The endpoint's CFA configuration was Disabled at the time of collection. No additional protected folders or explicitly allowed applications were returned by the preference queries.

The selected CFA event queries returned no matching records. Defender configuration-change events were present, but the records reviewed did not independently demonstrate malicious activity or a CFA enforcement event.

The most important lesson is to separate configuration evidence from enforcement evidence. A configured security feature, an event log record, and a successfully blocked action are three different things and require different evidence.

No Defender settings were modified, and no enforcement test was conducted.
