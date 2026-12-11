# Investigation Timeline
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

