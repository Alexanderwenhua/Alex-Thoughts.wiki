## 1.vMMU
慢速路径，协助建立硬件ept快速路径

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
[qemu 内存](http://xudaxian.fun/2020/09/03/QEMU%E5%86%85%E5%AD%98%E7%A9%BA%E9%97%B4%E8%99%9A%E6%8B%9F%E5%8C%96%E5%8F%8A%E5%86%85%E5%AD%98%E7%AE%A1%E7%90%86/)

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

struct MemoryRegion {
    /* All fields are private - violators will be prosecuted */
    const MemoryRegionOps *ops;      // 回调函数集合
    void *opaque;
    MemoryRegion *parent;            // 父 MemoryRegion 指针
    Int128 size;                     // 该区域内存的大小
    target_phys_addr_t addr;         // 在 Address Space 中的地址，即 HVA
    void (*destructor)(MemoryRegion *mr);
    ram_addr_t ram_addr;             // MemoryRegion 的起始地址，即 GPA
    bool subpage;
    bool terminates;
    bool readable;
    bool ram;                        // 是否表示 RAM（有不同类型的MemoryRegion）
    bool readonly; /* For RAM regions */
    bool enabled;                    // 是否已经通知 KVM 使用这段内存
    bool rom_device;
    bool warning_printed; /* For reservations */
    MemoryRegion *alias;             // 是否为 MemoryRegion alias（某个MemoryRegion的别名，指向某个实体MemoryRegion）
    target_phys_addr_t alias_offset; // 若为 alias，在原实体 MemoryRegion 中的 offset
    unsigned priority;
    bool may_overlap;
    QTAILQ_HEAD(subregions, MemoryRegion) subregions; // 子区域链表头
    QTAILQ_ENTRY(MemoryRegion) subregions_link;       // 子区域链表节点
    QTAILQ_HEAD(coalesced_ranges, CoalescedMemoryRange) coalesced;
    const char *name;       // MemoryRegion 的名字，调试时使用
    uint8_t dirty_log_mask; // 表示哪一种 dirty map 被使用，共分三种
    unsigned ioeventfd_nb;
    MemoryRegionIoeventfd *ioeventfds;
};

kvm_vm_ioctl(s, KVM_SET_USER_MEMORY_REGION, &mem)(qemu) -->  kvm_set_memory_region(kernel);


per-VM -> kvm -> kvm_memslots {  //starting point
	u64 generation;
	/* The mapping table from slot id to the index in memslots[]. */
	short id_to_index[KVM_MEM_SLOTS_NUM];
	atomic_t lru_slot;
	int used_slots;
	struct kvm_memory_slot memslots[]; max512
};

struct kvm_memory_slot {
	gfn_t base_gfn;    --- guest Frame Number
	unsigned long npages;  --- size；
	unsigned long *dirty_bitmap;
	struct kvm_arch_memory_slot arch;
	unsigned long userspace_addr;  --- host virtual address
	u32 flags;
	short id; //槽位号，最大511
	u16 as_id; //address space id， qemu主要有两个，一个mem，一个io
};

```
内存非预分配;
qemu mmap,不分配实际内存
kernel 会走之前的handle_ept_violation，然后kvm_tdp_page_fault ->__gfn_to_pfn_memslot->hva_to_pfn->hva_to_pfn_fast(fail)->hva_to_pfn_slow
找到对应的slot，分配内存，建立映射表；

内存预分配:
qemu mmap,然后似乎会将内存置0，触发page falt，分配内存，其余流程和上述相同
kernel 会走之前的handle_ept_violation，然后kvm_tdp_page_fault ->__gfn_to_pfn_memslot-->hva_to_pfn->hva_to_pfn_fast,返回
