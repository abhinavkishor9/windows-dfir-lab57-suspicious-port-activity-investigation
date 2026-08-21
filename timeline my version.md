# Timeline 

# Investigation Timeline

| Order | Source | Activity | Result |
|---:|---|---|---|
| 1 | Windows Network State | TCP baseline collected | Existing connections and listeners identified |
| 2 | Windows Network State | Listening ports enumerated | Existing listening services reviewed |
| 3 | Process Information | Port-to-PID mapping performed | Existing process relationships identified |
| 4 | PowerShell | Controlled listener created | `127.0.0.1:5050` opened |
| 5 | Windows Network State | Port 5050 verified | Listener confirmed |
| 6 | Process Information | Owning PID identified | Listener mapped to process |
| 7 | PowerShell | Controlled localhost connection created | Local connection established |
| 8 | Windows Network State | Connection verified | `127.0.0.1:5050` connection confirmed |
| 9 | Sysmon | Event ID 3 reviewed | Normal network telemetry observed |
| 10 | Sysmon | Port 5050 searched | Controlled localhost activity not directly visible |
| 11 | Event Viewer | Security Event ID 4688 reviewed | Process telemetry available |
| 12 | PowerShell | Event ID 4104 reviewed | Event available, expected script not identified |
| 13 | Event Viewer | PowerShell telemetry reviewed | Relevant listener script not found |
| 14 | DFIR Analysis | Direct state compared with telemetry | Telemetry gap documented |
| 15 | PowerShell | Listener stopped | Controlled service terminated |
| 16 | Windows Network State | Port 5050 checked | Port no longer listening |
| 17 | DFIR Analysis | Final assessment completed | Evidence and limitations documented |

