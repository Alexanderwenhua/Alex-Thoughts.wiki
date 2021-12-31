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
RVI[7:4] > VPPR[7:4]
THEN recognize a pending virtual interrupt;
ELSE
do not recognize a pending virtual interrupt;
FI;
```
c) Interrupt is delivered at an instruction boundary when the
following conditions all hold: (1) RFLAGS.IF = 1; (2) there is no blocking by STI; (3) there is no blocking by MOV
SS or by POP SS; and (4) the “interrupt-window exiting” VM-execution control is 0.

d) GUEST interrupt IRQ routine

## APIC vitrualization
传统情况下，apic由x86 kvm模块模拟，也即lapic_in_kernel, lapic.c

Intel 实现了硬件加速的apic virtualization内容：
```
VMCS {
Virtual-APIC address
APIC-access address
Posted-interrupt notification vector
Posted-interrupt descriptor address
}
```
a) 
APIC-access page --- xAPIC  --- memory mapped area IA32_APIC_BASE MSR;
guest access APIC-access page will cause vm-exit, host will emulate this action;

b) virtual-APIC page  使能时，一些特定的APIC访问，并不会引起vm-exit， 硬件会将访问重定向于virtual-APIC page；
*  Virtualizing Reads from the APIC-Access Page
*  Virtualizing Writes to the APIC-Access Page
   1. write content to virtual-APIC page
   2. APIC-Write Emulation
      { TPR virtualization
        EOI virtualization
        self-IPI virtualization
        some other；
      }
   3. APIC-Write VM Exits if APIC-write emulation is not enough to complete the function；

c) POSTED-INTERRUPT PROCESSING
| Bit Position(s)  | Name | Description |
| ---------------- | ------------------ | ------------------ |
| 255:0 | Posted-interrupt requests | One bit for each interrupt vector. There is a posted-interrupt request for a vector if the corresponding bit is 1 |
| 256 | Outstanding notification | If this bit is set, there is a notification outstanding for one or more posted interrupts in bits 255:0 |
| 511:257 | Reserved for software and other agents | These bits may be used by software and by other agents in the system |
```
/* Posted-Interrupt Descriptor */
struct pi_desc {
	u32 pir[8];     /* Posted interrupt requested */
	union {
		struct {
				/* bit 256 - Outstanding Notification */
			u16	on	: 1,
				/* bit 257 - Suppress Notification */
				sn	: 1,
				/* bit 271:258 - Reserved */
				rsvd_1	: 14;
				/* bit 279:272 - Notification Vector */
			u8	nv;
				/* bit 287:280 - Reserved */
			u8	rsvd_2;
				/* bit 319:288 - Notification Destination */
			u32	ndst;
		};
		u64 control;
	};
	u32 rsvd[6];
} __aligned(64);
```

发送Post interrupt to one vcpu：
1. 获得to_vmx(vcpu)->pi_desc 地址，也即是上述描述符地址；
2. 更新描述符中对应向量的bit和Outstanding notification bit；
3. 发送ipi到vcpu所在的物理cpu；
4. Guest不退出，直接处理IPI 中断
