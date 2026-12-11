
# Lab 07 – Troubleshooting Notes

## 1. PowerShell Defender Cmdlets

The lab used Defender PowerShell cmdlets such as:

```powershell
Get-MpComputerStatus
Get-MpPreference
```

These commands returned the required configuration and status properties.

If a cmdlet is unavailable or returns an error:

- Confirm that the session is running on Windows.
- Check whether the Defender PowerShell module is available.
- Review the exact error message.
- Use an appropriately elevated PowerShell session if access restrictions prevent the query.
- Do not change Defender settings merely to make a read-only query work.

## 2. Understanding the CFA Raw Value

The `EnableControlledFolderAccess` property returned:

```text
0
```

The lab interpreted this as Disabled.

The raw numeric value should be preserved in evidence alongside its interpreted meaning. This makes it possible to review the original output if an interpretation needs to be checked later.

## 3. Empty Protected Folder and Allowed Application Results

The following properties returned no entries:

```text
ControlledFolderAccessProtectedFolders
ControlledFolderAccessAllowedApplications
```

An empty result means that no additional entries were returned by those preference properties.

It does not prove that every folder on the system is unprotected or that no other security control applies.

## 4. No CFA Events Found

The following event queries returned no matching records:

- Event ID 1123
- Event ID 1124
- Event ID 1127
- Event ID 1128

The absence of matching events can have several explanations:

- CFA may not have been enabled.
- No activity matching the event criteria may have occurred.
- The relevant events may not be present in the retained log history.
- The event query may not cover the period in which an activity occurred.

For this lab, CFA was configured as Disabled. No controlled file modification test was performed.

Therefore, the correct finding is:

`No matching CFA events were returned by the selected queries.`

Do not report that CFA successfully blocked or audited activity.

## 5. Event ID 5007 Appears Frequently

The Defender Operational log contained multiple Event ID 5007 records.

Examples involved:

```text
HKLM\SOFTWARE\Microsoft\Windows Defender\UX Configuration\ToastOrSsoTrigger
HKLM\SOFTWARE\Microsoft\Windows Defender\CoreService\WdConfigHash
```

These records indicate Defender configuration changes, but they do not independently prove malicious tampering.

For further investigation:

1. Record the exact event timestamp.
2. Preserve the old and new values.
3. Identify the affected registry path.
4. Correlate the timestamp with process creation and other available logs.
5. Check for related user activity or system maintenance.
6. Determine whether the change was expected and authorized.

Do not classify a configuration change as malicious based only on Event ID 5007.

## 6. Defender Passive Mode

The status query returned:

```text
AMRunningMode : SxS Passive Mode
```

It also returned False for several individual protection properties.

Do not assume that `AntivirusEnabled = True` means real-time protection is actively operating. Review the full status output and the endpoint's security-product configuration before drawing conclusions.

## 7. Empty Event Query Output

A query may return no records or display an error stating that no events were found.

These are not equivalent to a successful enforcement test.

For this lab, the CFA event queries did not return matching records. The finding should be documented as a query result rather than proof of protection effectiveness.

## 8. Evidence File Verification

Before documenting an evidence file as collected, verify that it exists:

```powershell
Get-ChildItem "C:\EPP-EDR-Labs\Lab07\evidence" -File |
    Select-Object Name, Length, LastWriteTime
```

To inspect an individual file:

```powershell
Get-Content "C:\EPP-EDR-Labs\Lab07\evidence\cfa-configuration.txt"
```

A file with a name suggesting a particular investigation step should not be treated as proof that the step succeeded. Check its contents and file size.

## 9. Safe Lab Practice

This lab was intentionally read-only.

Do not enable or disable CFA, change Defender preferences, add exclusions, or modify allowed applications on a daily-use endpoint just to generate sample events.

If an enforcement demonstration is required in a future lab, use a dedicated disposable test environment and a controlled test plan.
