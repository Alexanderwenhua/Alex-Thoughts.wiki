# 🧩 Understanding PCIe Port Hierarchy and EDPC Workflow — and Its Limits


---

## 1. The PCIe Port Hierarchy in a Nutshell
A modern x86 server’s PCIe topology is a **tree of ports and buses**:
<pre>
Root Complex
 ├── Root Port (Bus 00)
 │     ├── Downstream Port (Bus 01)
 │     │     └── Endpoint (NVMe, NIC, GPU)
 │     └── Upstream Port of Switch
 │           ├── Downstream Port #1 → Endpoint A
 │           ├── Downstream Port #2 → Endpoint B
 │           └── ...
 └── ...
</pre>


Each **port** owns a **port bus** — a virtual bridge that enumerates devices downstream:

- **Upstream Port** → forwards traffic toward the Root Complex.  
- **Downstream Port** → forwards traffic toward endpoints and manages its subordinate bus.  

The *bus hierarchy* is reflected directly in Linux under `/sys/bus/pci/devices` — every port corresponds to a `struct pci_bus`, and downstream devices hang under it.

> 💡 Every *Downstream Port* is effectively a small “bus controller” with its own AER/DPC/Hot-plug logic.

---

## 2. DPC: Downstream Port Containment (Base Mechanism)

**DPC** is PCI Express’s hardware-level “circuit breaker.”  
When a **Fatal Uncorrectable** error occurs below a port:

1. The port’s **AER logic** logs the event (Uncorrectable Error Status).  
2. **DPC logic** immediately **disables the link**, stopping further TLPs.  
3. The port raises a **DPC MSI/MSI-X interrupt** to software.  
4. Linux’s DPC driver handles it and launches recovery.

DPC isolates the failing device *in hardware*, so bad TLPs can’t poison the fabric.

---

## 3. EDPC: Enhanced Downstream Port Containment

### 3.1 What EDPC Adds

**EDPC** extends DPC (PCIe r5.0+) to integrate:

- **Containment logic (DPC)**  
- **Hot-Plug controller (pciehp)**  
- **AER coordination**

So the OS sees a **single, coherent event** rather than three competing interrupts.

With EDPC:
- Presence Detect and Link State changes during containment are automatically suppressed.  
- The Hot-Plug service doesn’t misinterpret DPC’s link-down as a physical removal.  
- When recovery succeeds, the device re-enumerates seamlessly.

---

### 3.2 EDPC Workflow

1. **Error occurs:**  
   Endpoint issues `ERR_FATAL`; Downstream Port receives it.

2. **EDPC containment:**  
   Hardware disables the link, sets *DPC Triggered*, logs the reason.

3. **EDPC interrupt:**  
   OS gets one MSI — handled by the **DPC service driver**.

4. **Recovery phase (software):**  
   `pcie_do_recovery()` runs in workqueue context:
   - Calls driver `.error_detected(pci_channel_io_frozen)`  
   - Retrains link (`.slot_reset()`)  
   - Resumes drivers (`.resume()`)

5. **Completion:**  
   - If link retrains successfully → same device resumes.  
   - If not → pciehp is notified → clean removal.

EDPC merges DPC + AER + Hot-plug into one unified containment and recovery pipeline.

---

## 4. Cooperation of Services in Linux

| Service | Role | Interrupt | Kernel Driver |
|----------|------|-----------|----------------|
| **AER** | Detects & logs errors | `ERR_FATAL` | `drivers/pci/pcie/aer.c` |
| **DPC** | Hardware containment & recovery trigger | `DPC` MSI | `drivers/pci/pcie/dpc.c` |
| **pciehp** | Hot-plug / presence detect | `HP` MSI | `drivers/pci/hotplug/pciehp*` |

When **EDPC** is present, only the DPC MSI fires.  
`pciehp` defers to DPC via:

```c
if (pciehp_is_dpc_in_progress(slot))
    return IRQ_HANDLED;
```

## 5. What Happens to Endpoints and Drivers
During containment:
The link is down → endpoints unreachable.
PCI core marks the bus pci_channel_io_frozen.
All device drivers under that port receive:

```c
.error_detected(dev, pci_channel_io_frozen)
```
  and must stop I/O immediately.

During recovery:
* .slot_reset() reinitializes hardware after link retrain.
* .resume() restarts normal operation.
If recovery fails → drivers are unbound and devices disappear.

## 6. The Harsh Reality — EDPC’s Limits
Even with EDPC, there are failure cases no software can survive.

⚠️ 1. In-Flight I/O Window
There’s always a microsecond-scale gap between the error and containment.
A CPU or DMA transaction may still be active; if it targets a now-dead BAR, the Root Complex returns 0xFFFFFFFF or triggers a machine check.

⚠️ 2. Unchecked MMIO Reads
Most drivers do not validate every readl() value.
A single 0xFFFFFFFF can cause:

```c
count = 0xffffffff;          // overrun
ptr = base + 0xffffffff;     // invalid pointer
```
→ kernel panic before DPC recovery even runs.

⚠️ 3. Driver Non-Compliance
Legacy drivers without pci_error_handlers callbacks will keep touching MMIO → guaranteed crash.

⚠️ 4. Firmware/ACPI Routing Bugs
If BIOS misroutes the DPC MSI or marks errors as fatal non-recoverable, Linux never sees the interrupt.

⚠️ 5. DMA Corruption Window
In-flight DMA may complete incorrectly before isolation; the IOMMU can’t always protect memory in time.

## 7. How Enterprise Platforms Mitigate This
| Mechanism | Description |
|------------|-------------|
| **EDPC + Firmware-first AER (ACPI HEST/APEI)** | Firmware handles containment before the OS, preventing Machine Check Exceptions (MCEs). |
| **IOMMU Isolation** | Blocks rogue DMA transactions after a link failure, preventing memory corruption. |
| **MCE Demotion** | Demotes Unsupported Request (UR) or Completer Abort (CA) completions from fatal to non-fatal severity. |
| **Certified AER-aware Drivers** | Requires all data-center drivers to implement full PCIe error-handling callbacks (`pci_error_handlers`). |

These don’t make errors disappear — they make them survivable.

## 8. Key Takeaways
Every Downstream Port owns its own port bus and error-handling logic.
DPC isolates hardware faults; EDPC merges containment, AER, and Hot-plug into one unified path.

Linux recovery sequence:
```c
DPC IRQ → freeze bus → driver .error_detected()
         → link retrain → driver .slot_reset()/.resume()
```
Limit: if CPU or DMA is mid-access when the link drops, bad data or machine checks can crash the kernel before recovery starts.

## 9. Closing Thought
EDPC is the best cooperation PCIe has ever offered between hardware and software for RAS —
but it isn’t magic.
It protects the fabric, not your in-flight instruction.
True reliability still depends on:
Drivers that respect pci_channel_offline().
Firmware that routes DPC/AER/MSI correctly.
Hardware that isolates faults early.

In short:
EDPC saves the system, not necessarily the driver.