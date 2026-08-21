# Troubleshooting Notes — Lab 57 Suspicious Port Activity Investigation

## 1. Port 5050 Was Not Visible in Sysmon Event ID 3

### Problem

A controlled TCP listener was created on:

```text
127.0.0.1:5050
```

However, the corresponding activity was not found in the Sysmon Event ID 3 results.

### Investigation

Sysmon Event ID 3 was confirmed to be functioning because the log contained many network events.

For example, normal OneDrive activity was visible.

### Explanation

The test traffic was loopback traffic.

The exact visibility of localhost connections depends on the active Sysmon configuration and how network telemetry is collected.

### Resolution

The listener was verified directly through Windows TCP state:

```powershell
Get-NetTCPConnection -State Listen |
Where-Object {
    $_.LocalPort -eq 5050
} |
Select-Object LocalAddress, LocalPort, State, OwningProcess
```

The connection was also verified using:

```powershell
Get-NetTCPConnection |
Where-Object {
    $_.LocalPort -eq 5050 -or $_.RemotePort -eq 5050
} |
Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort, State, OwningProcess
```

### DFIR Lesson

A missing Sysmon network event does not prove that a network state or connection did not exist.

---

## 2. PowerShell Event ID 4104 Was Available but Did Not Show the Listener Script

### Problem

PowerShell Event ID 4104 was present, but the expected script content associated with the TCP listener was not found.

### Possible Causes

- Script Block Logging behavior.
- The PowerShell commands were entered interactively.
- Event filtering.
- Event timing.
- Logging configuration.
- Script content not represented as expected.

### Resolution

The investigation relied on direct network-state evidence and process information.

### DFIR Lesson

The availability of Event ID 4104 does not guarantee that every PowerShell action will be represented in a directly searchable form.

---

## 3. Event Viewer Did Not Show the Expected PowerShell Script

### Observation

The expected listener script content was not found in Event Viewer either.

### Interpretation

This confirmed that the issue was not simply a PowerShell command-line search problem.

The relevant script evidence was genuinely unavailable in the reviewed Event Viewer data.

### Resolution

The activity was documented as a telemetry limitation.

---

## 4. Security Event ID 4688 Was Available

### Observation

Security Event ID 4688 was available.

### Use

It provided process-creation telemetry that could be correlated with the controlled listener.

### Limitation

The event does not directly state:

```text
Port 5050 was opened
```

Instead, it establishes that a process was created.

The process must then be correlated with direct socket information.

---

## 5. Sysmon Event ID 3 Was Active

### Observation

The Sysmon Event ID 3 log contained approximately 1,750 events in the reviewed Event Viewer view.

### Interpretation

This demonstrated that network connection telemetry was functioning.

The example observed event involved:

```text
C:\Users\abhin\AppData\Local\Microsoft\OneDrive\OneDrive.exe
```

This provided useful baseline information.

### DFIR Lesson

A functioning telemetry source does not necessarily capture every class of network activity.

---

## 6. Loopback Was Used Intentionally

### Observation

The test listener used:

```text
127.0.0.1
```

### Reason

The loopback interface keeps the activity local to the machine.

This avoided exposing the test listener to other hosts.

### DFIR Lesson

Safe network simulations should remain isolated whenever possible.

---

## 7. Port Number Alone Was Not Treated as Suspicious

### Problem

An unusual port can appear suspicious.

### Correct Approach

The investigation considered:

- Port
- Binding address
- PID
- Process name
- Executable path
- User
- Command line
- Network connection
- Timestamp

### DFIR Principle

```text
Port Number
≠
Malware
```

Context is required.

---

## 8. `0.0.0.0` vs `127.0.0.1`

### Observation

The controlled listener was bound to:

```text
127.0.0.1:5050
```

### Significance

Only the local machine could directly access the service.

A service bound to:

```text
0.0.0.0:5050
```

would listen on all IPv4 interfaces and could potentially be reachable remotely.

### DFIR Lesson

Binding address is an important part of port analysis.

---

## 9. Direct TCP Evidence Was More Useful Than Expected

### Observation

Even though the specific Sysmon Event ID 3 connection was not visible, Windows TCP information directly confirmed the listener.

### Resolution

The investigation used:

```powershell
Get-NetTCPConnection
```

to establish:

- Listening state
- Port
- Address
- PID
- Connection state

### DFIR Lesson

Native operating-system state can complement event-based telemetry.

---

## 10. Do Not Manufacture a Sysmon Event

### Problem

The controlled 5050 connection did not appear in Sysmon Event ID 3.

### Incorrect Approach

Changing the Sysmon configuration simply to force the expected event to appear.

### Correct Approach

Document:

> Controlled localhost activity was confirmed through Windows TCP state, but was not directly observed in the reviewed Sysmon Event ID 3 telemetry.

### DFIR Lesson

Missing evidence should be documented, not manufactured.

---

## 11. Stop the Test Listener After Investigation

After evidence collection:

```powershell
$Listener.Stop()
```

Then close the client:

```powershell
$Client.Close()
```

Verify the listener is gone:

```powershell
Get-NetTCPConnection -State Listen |
Where-Object {
    $_.LocalPort -eq 5050
}
```

No result should remain.

---

# Troubleshooting Summary

| Observation | Resolution |
|---|---|
| Sysmon Event ID 3 available | Used for network baseline |
| OneDrive network events visible | Treated as normal baseline activity |
| Port 5050 not visible in Sysmon 3 | Verified directly with `Get-NetTCPConnection` |
| Listener script not visible in 4104 | Documented telemetry limitation |
| Event Viewer lacked listener script | Used direct socket/process evidence |
| Security 4688 available | Used as supporting process evidence |
| Listener bound to localhost | Kept lab isolated |
| Port number alone insufficient | Correlated process and network context |
| Controlled test completed | Listener stopped and port verified closed |

---

# Final Troubleshooting Lesson

The most important troubleshooting lesson from Lab 57 is that **telemetry coverage is not the same as system state**.

The Windows networking stack confirmed the controlled listener and its owning process, while Sysmon Event ID 3 did not directly expose the corresponding localhost activity.

Similarly, PowerShell Event ID 4104 existed on the system but did not contain the expected listener script.

Therefore:

```text
Direct System State
+
Available Telemetry
+
Process Correlation
+
Timeline
```

provides a stronger investigation than relying on any single event source.
