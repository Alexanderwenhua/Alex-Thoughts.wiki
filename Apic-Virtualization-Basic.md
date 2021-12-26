## 1. Normally an Real interrupt will make a guest exit from non-root;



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