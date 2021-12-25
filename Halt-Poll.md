## 1. 原理
```
vcpu_run {
	for (;;) {
		if (kvm_vcpu_running(vcpu)) {
			r = vcpu_enter_guest(vcpu); 
			//For halt poll case, exit from non-root with reason EXIT_REASON_HLT, r=1;
		} else {
			r = vcpu_block(kvm, vcpu);
		}
}

int kvm_emulate_halt(struct kvm_vcpu *vcpu)
{
	int ret = kvm_skip_emulated_instruction(vcpu);
	/* This should return TRUE and vcpu->arch.mp_state = KVM_MP_STATE_HALTED; */
	return kvm_vcpu_halt(vcpu) && ret;
}
```

Then vcpu_run goes into another loop,kvm_vcpu_running evalute false, and call vcpu_block(); 

```
static inline int vcpu_block(struct kvm *kvm, struct kvm_vcpu *vcpu)
{
	if (TRUE in halt case) {
		kvm_vcpu_block(vcpu) {
		Busy poll if in POLL TIME INTEVERAL and the Only Runnable TASK, If false, schedule;
		If There is a valid interrupt and cpu state change, this is halt poll hit;
		}
                /* if No wakeup event occurs, then return and go to another vcpu-run loop and get into this block function again */
		if (!kvm_check_request(KVM_REQ_UNHALT, vcpu))
			return 1;
	}

        /* We have an UNHALT request(wakeup), change the mp_state, then return to vcpu_run loop and kvm_vcpu_running evaluate TRUE*/
	kvm_apic_accept_events(vcpu);
	switch(vcpu->arch.mp_state) {
	case KVM_MP_STATE_HALTED:
		vcpu->arch.pv.pv_unhalted = false;
		vcpu->arch.mp_state =
			KVM_MP_STATE_RUNNABLE;
		/* fall through */
	case KVM_MP_STATE_RUNNABLE:
		vcpu->arch.apf.halted = false;
		break;
	case KVM_MP_STATE_INIT_RECEIVED:
		break;
	default:
		return -EINTR;
	}
	return 1;
}
```
## 2. halt poll time shrink