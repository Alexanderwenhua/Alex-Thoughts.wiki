## 1. 原理 Host HaltPoll
功耗换性能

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
## 2. haltpoll time interval adjust

```
	if (!kvm_arch_no_poll(vcpu)) {
		if (!vcpu_valid_wakeup(vcpu)) {
			shrink_halt_poll_ns(vcpu);
		} else if (vcpu->kvm->max_halt_poll_ns) {  // this is a valid wakeup,
			//block_ns: the time this successful poll lasts;
			//vcpu->halt_poll_ns: current interval setting;
			//No need to change interval;
			if (block_ns <= vcpu->halt_poll_ns)  
				;
			/* we had a long block, shrink polling */
			else if (vcpu->halt_poll_ns &&
					block_ns > vcpu->kvm->max_halt_poll_ns)
				shrink_halt_poll_ns(vcpu);
			/* we had a short halt and our poll time is too small */
			else if (vcpu->halt_poll_ns < vcpu->kvm->max_halt_poll_ns &&
					block_ns < vcpu->kvm->max_halt_poll_ns)
				grow_halt_poll_ns(vcpu);
		} 
	}
```

## 3.Guest halt poll

一个电源idle策略，cpuidle-haltpoll;
默认情况下，guest都是关闭通常的idle策略，比如acpi cstate， intel cstate；而其采用默认的策略，也就是non，这个策略就是执行halt进行休眠，然后会触发上述haltpoll的
场景

```

static void do_idle(void)
{
		if (cpu_idle_force_poll || tick_check_broadcast_expired()) {
			tick_nohz_idle_restart_tick();
			//nohlt parameter， no halt instruction will be executed
			cpu_idle_poll();
		} else {
			//cpuidle-haltpoll 会走到这里
			cpuidle_idle_call(){
				if (idle_should_enter_s2idle() || dev->rh_cpuidle_dev.forced_idle_latency_limit_ns) {
				//进入深度睡眠模式，云场景虚机似乎不会走到这里
				tick_nohz_idle_stop_tick();
				call_cpuidle(drv, dev, next_state);
				}  else {
				//通常的idle模式，cpuidle-haltpoll 会走到这里
				// 首次poll，next_state将会是0，如果在poll的时间间隔内未发生事件，next_state将会是1
				next_state = cpuidle_select(drv, dev, &stop_tick);
				entered_state = call_cpuidle(drv, dev, next_state) {
					//如果next_state 是0 
					cpuidle_enter_state - enter the state and update stats；
					target_state->enter(dev, drv, index);
					state->enter = poll_idle;
					//如果next_state 是1
					default_enter_idle->执行halt执行，vm-exit；
					}
				}
			}
		}
}
static int __cpuidle poll_idle(struct cpuidle_device *dev, struct cpuidle_driver *drv, int index)
{
	if (!current_set_polling_and_test()) {
		limit = cpuidle_poll_time(drv, dev);
		while (!need_resched()) {
			cpu_relax();
			if (loop_count++ < POLL_IDLE_RELAX_COUNT)
				continue;

			loop_count = 0;
			if (local_clock() - time_start > limit) {
				//haltpoll等待的时间内，预期的事件未发生，函数将返回，并进行下一次idle循环；
				//dev->poll_time_limit = true 将会是下一次idle poll的next_state状态未1，执行halt
				dev->poll_time_limit = true;
				break;
			}
		}
	}
	current_clr_polling();

	return index;
}
```

guest haltpoll会关闭host halt poll
```
arch_haltpoll_enable {
	如果host支持MSR_KVM_POLL_CONTROL；
	wrmsrl(MSR_KVM_POLL_CONTROL, 0);  //vm-exit；
}
```
**root mode KVM**
```
kvm_set_msr_common{
vcpu->arch.msr_kvm_poll_control = data;
}

bool kvm_arch_no_poll(struct kvm_vcpu *vcpu)
{
	return (vcpu->arch.msr_kvm_poll_control & 1) == 0;
}
```