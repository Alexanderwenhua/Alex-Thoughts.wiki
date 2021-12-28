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