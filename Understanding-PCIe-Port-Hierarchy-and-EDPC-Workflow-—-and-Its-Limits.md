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

