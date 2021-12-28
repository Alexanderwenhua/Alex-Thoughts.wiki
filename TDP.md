## 1.vMMU

One vMMU per vCPU, responsible for presenting a standard x86 mmu to the guest, while translating guest physical addresses to host physical addresses;

Guest generated events:

• writes to control registers (especially cr3)

• invlpg/invlpga instruction execution

• access to missing or protected translations

Host generated events:

• changes in the gpa->hpa translation (either through gpa->hva changes or through hva->hpa changes)

• memory pressure (the shrinker)


```
// starting point
struct kvm_mmu_pages {
	struct mmu_page_and_offset {
		struct kvm_mmu_page *sp;
		unsigned int idx;
	} page[KVM_PAGE_ARRAY_NR];
	unsigned int nr;
};

kvm_mmu_page{
//epte 管理结构
//spt --真正的ept页表 页; a whole page，512 table，page->private will point back
//gfn -- base page frame for linear translation
//role  --- ？
}
```

## 2.EPT 建立
### root ept：
```
vcpu_enter_guest -> kvm_mmu_reload {
    if（root_hpa已经初始化）
         退出；
   else
         kvm_mmu_load（）{
                     //分配根etp table(kvm_mmu_page)；
		mmu_alloc_direct_roots->get_tdp_mmu_vcpu_root -->kvm_mmu_page
		//初始化根etp table各个table entry；
		kvm_mmu_sync_roots(vcpu);
		//写vmcs EPT_POINTER
		vmcs_write64(EPT_POINTER, eptp);
		//写guest CR3
		vmcs_writel(GUEST_CR3, guest_cr3);
	}
}
```