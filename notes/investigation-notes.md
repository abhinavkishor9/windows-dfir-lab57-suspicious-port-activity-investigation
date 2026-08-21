# Investigation Notes — Lab 57 Suspicious Port Activity Investigation

## Investigation Overview

This investigation examined a controlled local TCP listener to understand how suspicious port activity can be identified and correlated on Windows. The test listener was bound to `127.0.0.1:5050`, ensuring that the activity remained local to the workstation.

The investigation relied on direct Windows TCP connection information, Sysmon Event ID 3, Windows Security Event ID 4688, PowerShell Event ID 4104, and process information.

---

# Initial Network Baseline

The investigation began with:

```powershell
Get-NetTCPConnection |
Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort, State, OwningProcess
```

Listening ports were separately enumerated using:

```powershell
Get-NetTCPConnection -State Listen |
Sort-Object LocalPort |
Select-Object LocalAddress, LocalPort, OwningProcess
```

This established which ports were already active before the controlled listener was introduced.

---

# Process-to-Port Mapping

For listening ports, the owning PID was identified.

The PID was then mapped to the process using:

```powershell
Get-Process -Id <PID> |
Select-Object Id, ProcessName, Path
```

This demonstrated the core DFIR relationship:

```text
Port
 ↓
PID
 ↓
Process
 ↓
Executable
```

---

# Controlled Listener

A local TCP listener was created on:

```text
127.0.0.1:5050
```

The listener was intentionally bound to loopback rather than an external interface.

This ensured that the lab did not expose a test service to the local network.

---

# Listener Verification

The listener was verified using:

```powershell
Get-NetTCPConnection -State Listen |
Where-Object {
    $_.LocalPort -eq 5050
} |
Select-Object LocalAddress, LocalPort, State, OwningProcess
```

This provided direct evidence that port 5050 was listening.

The owning PID was then mapped to its process.

---

# Local Connection

A controlled local client connection was made to:

```text
127.0.0.1:5050
```

The connection was verified using:

```powershell
Get-NetTCPConnection |
Where-Object {
    $_.LocalPort -eq 5050 -or $_.RemotePort -eq 5050
} |
Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort, State, OwningProcess
```

This provided direct evidence of the localhost connection.

---

# Sysmon Event ID 3

Sysmon Event ID 3 was reviewed through PowerShell and Event Viewer.

The system contained a large number of Event ID 3 records.

Normal activity included network communication from applications such as:

```text
C:\Users\abhin\AppData\Local\Microsoft\OneDrive\OneDrive.exe
```

This confirmed that Sysmon Event ID 3 telemetry was active.

However, the controlled localhost activity involving port 5050 was not directly observed in the Sysmon Event ID 3 results reviewed.

---

# Security Event ID 4688

Windows Security Event ID 4688 was available for process-creation investigation.

The event was reviewed as supporting evidence for the process associated with the controlled listener.

Important fields included:

- Process Name
- Creator Process
- Process ID
- Command Line
- Account
- Timestamp

The event was considered together with direct process and network information.

---

# PowerShell Event ID 4104

PowerShell Event ID 4104 was confirmed to be available on the endpoint.

However, the expected script content associated with the listener activity was not found in the reviewed events.

The same relevant script information was also not identified through Event Viewer.

This was documented as a telemetry gap.

The absence of the expected 4104 entry was not interpreted as proof that the listener was not created.

---

# Why Direct TCP Evidence Was Important

The investigation produced a useful distinction.

Direct Windows networking information showed:

```text
127.0.0.1:5050
```

was listening.

The owning PID and process could also be identified.

However, the same activity did not appear directly in the reviewed Sysmon Event ID 3 data.

This demonstrates:

```text
Underlying System Activity
        ≠
Guaranteed Presence in Every Telemetry Source
```

---

# Loopback Analysis

The controlled listener used:

```text
127.0.0.1
```

This is the loopback address.

The traffic therefore stayed on the local machine.

This helped keep the lab isolated.

A listener bound to:

```text
0.0.0.0
```

would represent a broader exposure because it listens on all IPv4 interfaces.

---

# Process Investigation

The process owning port 5050 was identified through:

```powershell
Get-Process -Id <PID> |
Select-Object Id, ProcessName, Path
```

The process information was considered alongside:

- Port
- Binding address
- Command line
- User
- Process creation time
- Network activity

This prevented the investigation from relying only on the port number.

---

# Normal Sysmon Network Activity

The Event ID 3 log contained normal application traffic.

One observed example involved:

```text
OneDrive.exe
```

This was treated as baseline network behavior.

The investigation did not classify the existence of Event ID 3 as suspicious.

---

# Evidence Correlation

The evidence model was:

```text
Listening Port
      ↓
Owning PID
      ↓
Process
      ↓
Process Creation
      ↓
Network Telemetry
      ↓
Timeline
      ↓
Context
```

For the controlled activity:

```text
127.0.0.1:5050
      ↓
Owning Process
      ↓
Local TCP Connection
      ↓
Sysmon Event ID 3 Review
      ↓
Security Event ID 4688 Review
      ↓
PowerShell Event ID 4104 Review
      ↓
Telemetry Limitation
```

---

# Investigation Questions

## Was port 5050 actually listening?

Yes. Direct Windows TCP state information confirmed the listener.

## Was the activity externally exposed?

No. The listener was bound to `127.0.0.1`.

## Was Sysmon Event ID 3 functioning?

Yes. The log contained substantial normal network activity.

## Did Sysmon Event ID 3 show the controlled 5050 activity?

No. The specific localhost activity was not directly visible in the Event ID 3 results reviewed.

## Was Security Event ID 4688 available?

Yes.

## Was PowerShell Event ID 4104 available?

Yes, but the relevant listener script content was not identified.

---

# Key Findings

1. The endpoint contained numerous normal network events.
2. Sysmon Event ID 3 was operational.
3. A controlled listener was successfully created on `127.0.0.1:5050`.
4. The listener was directly verified using Windows TCP connection state.
5. The listener's owning process could be identified.
6. A localhost connection was directly verified.
7. The controlled localhost activity was not directly represented in the reviewed Sysmon Event ID 3 results.
8. Security Event ID 4688 was available.
9. PowerShell Event ID 4104 was available, but the relevant script content was not found.
10. The telemetry differences were documented as investigation limitations.

---

# Analyst Assessment

The controlled test successfully demonstrated that a port can be active even when the expected network event is not visible in a particular telemetry source.

This is important for real SOC investigations.

An analyst should not conclude:

```text
No Event ID 3
    =
No network activity
```

Instead, the analyst should cross-check:

- `Get-NetTCPConnection`
- Process information
- Event logs
- EDR
- Firewall logs
- Network telemetry

---

# Final Investigation Conclusion

The investigation successfully established a controlled local network listener and demonstrated how to map a port to its owning process.

Sysmon Event ID 3 was active on the system, but the specific localhost connection was not visible in the reviewed Event ID 3 telemetry. PowerShell Event ID 4104 was also available, but the expected listener script content was not identified.

The investigation therefore demonstrated the importance of using multiple evidence sources and treating missing telemetry as a limitation rather than proof that the underlying activity did not happen.
