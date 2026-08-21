# Investigation Notes 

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

