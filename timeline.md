
# Lab 07 – Investigation Timeline

## Lab Details

| Property | Value |
|---|---|
| Lab | Lab 07 – Controlled Folder Access Configuration and Monitoring |
| Date | 11 December 2026 |
| Hostname | DESKTOP-9MMM37V |
| User | Dell |
| PowerShell Version | 7.7.0 |
| Workspace | `C:\EPP-EDR-Labs\Lab07` |

## Activity Timeline

| Sequence | Time / Stage | Activity | Result |
|---:|---|---|---|
| 1 | 06:40 | Created the Lab07 directory structure | `evidence`, `logs`, `analysis`, and `reports` directories created |
| 2 | 06:41:36 | Collected system information | Hostname, username, PowerShell version, and collection time recorded |
| 3 | Initial assessment | Queried Defender protection status | SxS Passive Mode reported; several individual protection properties returned False |
| 4 | Configuration review | Queried CFA preferences | `EnableControlledFolderAccess` returned 0 |
| 5 | Configuration interpretation | Interpreted the raw CFA value | CFA identified as Disabled |
| 6 | Folder review | Inspected additional protected folders | No additional folders returned |
| 7 | Application review | Inspected allowed applications | No explicitly allowed applications returned |
| 8 | Event log review | Checked Defender Operational log status | Log enabled; 3,368 records reported |
| 9 | CFA event review | Queried Event IDs 1123, 1124, 1127, and 1128 | No matching events returned |
| 10 | Configuration event review | Queried Event ID 5007 | Multiple Defender configuration-change records returned |

## Important Observations

- CFA was configured as Disabled at the time of collection.
- No additional protected folders or explicitly allowed applications were returned.
- No CFA block or audit events were returned by the selected queries.
- Event ID 5007 records were present, including changes involving Defender UX configuration and configuration hash values.
- No controlled file modification or CFA enforcement test was performed.

## Timeline Interpretation

The timeline records the sequence of investigation activities, not a sequence of security incidents.

The Event ID 5007 timestamps belong to Defender configuration-change records found in the existing event log. They should not be interpreted as events caused by the lab commands.

The available evidence does not establish that CFA blocked or audited a file modification during this investigation.
