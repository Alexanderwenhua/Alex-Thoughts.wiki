1. 
vcpu_run {
	for (;;) {
		if (kvm_vcpu_running(vcpu)) {
			r = vcpu_enter_guest(vcpu);    exit from non-root with reason EXIT_REASON_HLT;
		} else {
			r = vcpu_block(kvm, vcpu);
		}
}

int kvm_emulate_halt(struct kvm_vcpu *vcpu)
{
	int ret = kvm_skip_emulated_instruction(vcpu);
	/*
	 * TODO: we might be squashing a GUESTDBG_SINGLESTEP-triggered
	 * KVM_EXIT_DEBUG here.
	 */
	return kvm_vcpu_halt(vcpu) && ret;
}
This should return TRUE and vcpu->arch.mp_state = KVM_MP_STATE_HALTED;

Then vcpu_run goes into another loop and call vcpu_block();