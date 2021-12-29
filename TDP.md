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
### non-root ept

似乎是懒惰模式，只有客户机访问的页未分配时，才建立；
触发EPT VM-exit (EXIT_REASON_EPT_VIOLATION)，RET_PF_INVALID: the spte is invalid, let the real page fault path update it
```
handle_ept_violation -> kvm_mmu_page_fault -> kvm_mmu_do_page_fault
->kvm_tdp_page_fault{
	If(非根spte) {
		分配物理页面 try_async_pf,__gfn_to_pfn_memslot,得到pfn；
		建立spte，__direct_map->mmu_set_spte 
	}
}
```
建立页表后handle_ept_violation 返回RET_PF_FIXED；
vcpu_run 重新进入guest

## 内存管理
```
static MemoryRegion *system_memory;
static MemoryRegion *system_io;

struct AddressSpace {
    /* private: */
    struct rcu_head rcu;
    char *name;
    MemoryRegion *root; ---指向system_memory 或者system_io,树状内存区域管理，主要用于qemu层

    /* Accessed via RCU.  */
    struct FlatView *current_map;  --> 平坦内存管理，主要用和内核沟通

    int ioeventfd_nb;
    struct MemoryRegionIoeventfd *ioeventfds;
    QTAILQ_HEAD(, MemoryListener) listeners;
    QTAILQ_ENTRY(AddressSpace) address_spaces_link;
};

AddressSpace address_space_io;
AddressSpace address_space_memory;

struct MemoryRegion{
    Int128 size;
    hwaddr addr;
    const MemoryRegionOps *ops;
    QTAILQ_HEAD(, MemoryRegion) subregions
};

kvm_vm_ioctl(s, KVM_SET_USER_MEMORY_REGION, &mem)(qemu) -->  kvm_set_memory_region(kernel);

```