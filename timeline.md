# Timeline — Lab 57 Suspicious Port Activity Investigation

## Timeline Purpose

This timeline records the sequence of network baseline collection, controlled listener creation, localhost connection, telemetry investigation, and post-test cleanup.

Actual timestamps from the system should be inserted when finalizing the investigation.

---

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

---

# Phase 1 — Network Baseline

## T+00 — Investigation Started

The Suspicious Port Activity Investigation was initiated.

The objective was to identify active ports and correlate them with their owning processes.

## T+05 — TCP Connections Enumerated

The system's current TCP connections were reviewed.

The investigation collected:

- Local address
- Local port
- Remote address
- Remote port
- State
- Owning PID

## T+10 — Listening Ports Identified

Listening TCP ports were enumerated.

The results were treated as baseline information.

No port was considered suspicious solely because it was listening.

---

# Phase 2 — Controlled Listener

## T+15 — Local Listener Created

A controlled TCP listener was created on:

```text
127.0.0.1:5050
```

The loopback interface was intentionally used to keep the lab isolated.

## T+20 — Listener Verified

Windows TCP state information confirmed:

```text
127.0.0.1:5050
```

was listening.

The owning PID was identified.

## T+25 — Process Identified

The owning PID was mapped to its process using:

```powershell
Get-Process -Id <PID> |
Select-Object Id, ProcessName, Path
```

This produced the relationship:

```text
127.0.0.1:5050
      ↓
Owning PID
      ↓
Process
```

---

# Phase 3 — Local Connection

## T+30 — Local Client Connected

A controlled client connection was made to:

```text
127.0.0.1:5050
```

## T+35 — Connection Verified

Windows TCP connection information was used to confirm the localhost connection.

The connection state and owning process were reviewed.

---

# Phase 4 — Event Investigation

## T+40 — Sysmon Event ID 3 Reviewed

Sysmon Event ID 3 was examined.

A large number of normal network events were present.

One observed example involved:

```text
C:\Users\abhin\AppData\Local\Microsoft\OneDrive\OneDrive.exe
```

This demonstrated that Sysmon network telemetry was functioning.

## T+45 — Controlled 5050 Search Performed

The Sysmon Event ID 3 telemetry was searched for the controlled localhost activity.

No direct Event ID 3 representation of the `127.0.0.1:5050` connection was identified.

## T+50 — Security Event ID 4688 Reviewed

Windows Security Event ID 4688 was available and reviewed for process-creation evidence.

## T+55 — PowerShell Event ID 4104 Reviewed

PowerShell Event ID 4104 was available.

However, the expected listener script content was not found.

The same relevant information was not identified through Event Viewer.

---

# Phase 5 — Evidence Correlation

## T+60 — Direct Network State Compared With Sysmon

The investigation compared:

```text
Get-NetTCPConnection
```

with:

```text
Sysmon Event ID 3
```

The Windows TCP state confirmed the listener and localhost connection.

Sysmon Event ID 3 did not directly expose the same controlled activity in the reviewed results.

## T+65 — Process Evidence Reviewed

The listener's owning process was correlated with Security Event ID 4688 where possible.

## T+70 — PowerShell Telemetry Reviewed

The available 4104 telemetry was checked for the listener activity.

The expected script content remained unavailable.

This was documented as a telemetry limitation.

---

# Phase 6 — Cleanup

## T+75 — Listener Stopped

The controlled listener was stopped.

## T+80 — Client Closed

The controlled TCP client was closed.

## T+85 — Port 5050 Verified Closed

Windows TCP state was checked again.

No listening service remained on:

```text
127.0.0.1:5050
```

---

# Final Evidence Summary

| Evidence Source | Observation |
|---|---|
| `Get-NetTCPConnection` | Controlled listener confirmed |
| Process Information | Owning process identified |
| Sysmon Event ID 3 | Available, normal network activity observed |
| Sysmon Event ID 3 | Controlled localhost connection not directly observed |
| Security Event ID 4688 | Available |
| PowerShell Event ID 4104 | Available |
| PowerShell Event ID 4104 | Relevant listener script not identified |
| Event Viewer | Relevant listener script not identified |

---

# Final Assessment

The investigation confirmed the existence of a controlled local TCP listener on `127.0.0.1:5050` and established its owning process using native Windows networking and process information.

Sysmon Event ID 3 was operational, but the controlled loopback activity was not directly represented in the Sysmon network telemetry reviewed. PowerShell Event ID 4104 was also available but did not expose the expected listener script content.

The final assessment therefore distinguishes between:

```text
Confirmed System State
        ↓
127.0.0.1:5050 was listening
        ↓
Owning process identified
```

and:

```text
Telemetry Coverage
        ↓
Specific Sysmon Event ID 3 representation unavailable
        ↓
Specific 4104 script content unavailable
```

This is an important DFIR lesson: **missing telemetry does not automatically mean missing activity**.

---

# Investigation Conclusion

The timeline demonstrates that network investigations should combine direct operating-system state with event telemetry.

The controlled listener was successfully verified even though the corresponding localhost activity was not directly visible in the reviewed Sysmon Event ID 3 events and the relevant PowerShell script content was not present in Event ID 4104.

The correct conclusion is therefore not that the activity did not occur, but that the activity was **confirmed through direct system state while specific telemetry sources did not provide equivalent visibility**.
