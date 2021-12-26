## 1. Normally an Real interrupt will make a guest exit from non-root;
guest exit -> handle_exit_irqoff -> vmx_handle_exit_irqoff -> handle_external_interrupt_irqoff -> **specific IRQ routine** -> May schedule ->return to guest exit code -> re-enter guest;

**specific IRQ routine** may finish one io request for guest, If such case, qemu io thread will be waked up, then through qemu/kvm code, host will inject irq to guest

## 2.Inject interrupt to a guest

```
//通常guest 处于root模式，由host完成中断注入
static void vmx_inject_irq(struct kvm_vcpu *vcpu)
{
	...
	//VM-entry interruption-information field
	//Bit Position(s) Content
	//7:0 Vector of interrupt or exception
	//10:8 Interruption type:
	//0: External interrupt
	//1: Reserved
	//2: Non-maskable interrupt (NMI)
	//3: Hardware exception (e.g,. #PF)
	//4: Software interrupt (INT n)
	//5: Privileged software exception (INT1)
	//6: Software exception (INT3 or INTO)
	//7: Other event
	//11 Deliver error code (0 = do not deliver; 1 = deliver)
	//30:12 Reserved
	//31 Valid
	vmcs_write32(VM_ENTRY_INTR_INFO_FIELD, intr);
	...
}
```
## 3.Interrupt in non-root;
a) Evaluation of Pending Virtual Interrupts:
VM entry; TPR virtualization; EOI virtualization;
self-IPI virtualization; and posted-interrupt processing.

b) 
```
IF “interrupt-window exiting” is 0 AND
RVI[7:4] > VPPR[7:4] (see Section 29.1.1 for definition of VPPR)
THEN recognize a pending virtual interrupt;
ELSE
do not recognize a pending virtual interrupt;
FI;
```
c) Interrupt is delivered at an instruction boundary when the
following conditions all hold: (1) RFLAGS.IF = 1; (2) there is no blocking by STI; (3) there is no blocking by MOV
SS or by POP SS; and (4) the “interrupt-window exiting” VM-execution control is 0.

d) GUEST interrupt IRQ routine