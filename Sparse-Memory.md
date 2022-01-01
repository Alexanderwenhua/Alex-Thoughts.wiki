```
struct mem_section {
	/*
	 * This is, logically, a pointer to an array of struct
	 * pages.  However, it is stored with some other magic.
	 * (see sparse.c::sparse_init_one_section())
	 *
	 * Additionally during early boot we encode node id of
	 * the location of the section here to guide allocation.
	 * (see sparse.c::memory_present())
	 *
	 * Making it a UL at least makes someone do a cast
	 * before using it wrong.
	 */
	unsigned long section_mem_map;

	struct mem_section_usage *usage;
        ......
};

#define __page_to_pfn(pg)					\
({	const struct page *__pg = (pg);				\
        //page flags里面包含的section index信息，提取出来
	int __sec = page_to_section(__pg);			\
        //通过section index，在mem_section数组找到对应的section，通过（pg - start_page + start pfn）的到pfn
	(unsigned long)(__pg - __section_mem_map_addr(__nr_to_section(__sec)));	\
})

#define __pfn_to_page(pfn)				\
({	unsigned long __pfn = (pfn);			\
        //pfn的高位包含了section的index，通过index，可以从mem_section数组找到section指针；
	struct mem_section *__sec = __pfn_to_section(__pfn);	\
        //section可以找到struct page数组起始地址，通过pfn-start_pfn可以得到对应的page；
	__section_mem_map_addr(__sec) + __pfn;		\
})
```
```
struct page --- unsigned long flags; 64bit flags
/* Page flags: | [SECTION] | [NODE] | ZONE | [LAST_CPUPID] | ... | FLAGS | */

struct page size(max):
8 + 40 + 4 + 4 + 8 + 8 + 8 + 4  = 64 bytes
64/4096 = 1.56%

对于一个512G内存的服务器，struct page 约为：8G;
这段内存在系统初始化阶段分配，不受buddy管理
```
```
One pglist_data per Numa
typedef struct pglist_data {

	struct zone node_zones[MAX_NR_ZONES];

	struct zonelist node_zonelists[MAX_ZONELISTS];

	int nr_zones; /* number of populated zones in this node */

	unsigned long node_start_pfn;
	unsigned long node_present_pages; /* total number of physical pages */
	unsigned long node_spanned_pages; /* total size of physical page
					     range, including holes */
	int node_id;
	wait_queue_head_t kswapd_wait;
	wait_queue_head_t pfmemalloc_wait;
	struct task_struct *kswapd;	/* Protected by
					   mem_hotplug_begin/end() */
	int kswapd_order;
	enum zone_type kswapd_highest_zoneidx;

	int kswapd_failures;		/* Number of 'reclaimed == 0' runs */
        .....
} pg_data_t;

Node 0 have more zone normally,PCH is usually attach to node 0；
{
    Zone DMA: first 16MB/24bit for I/O
    Zone DMA32: 4GB I/O
    Zone Normal: all further memory
}
Node 1, 2, 3 have just one zone usually;
{
    Zone Normal: all further memory
}


struct zone {
	/* zone watermarks, access with *_wmark_pages(zone) macros */
	unsigned long _watermark[NR_WMARK];
	unsigned long watermark_boost;

	unsigned long nr_reserved_highatomic;

	long lowmem_reserve[MAX_NR_ZONES];

	int node;
	struct pglist_data	*zone_pgdat; //point back
        //Per Cpu page hot cache
	struct per_cpu_pages	__percpu *per_cpu_pageset;
	struct per_cpu_zonestat	__percpu *per_cpu_zonestats;

	/* zone_start_pfn == zone_start_paddr >> PAGE_SHIFT */
	unsigned long		zone_start_pfn;

	/*
	 * spanned_pages is the total pages spanned by the zone, including
	 * holes, which is calculated as:
	 * 	spanned_pages = zone_end_pfn - zone_start_pfn;
	 *
	 * present_pages is physical pages existing within the zone, which
	 * is calculated as:
	 *	present_pages = spanned_pages - absent_pages(pages in holes);
	 *
	 * managed_pages is present pages managed by the buddy system, which
	 * is calculated as (reserved_pages includes pages allocated by the
	 * bootmem allocator):
	 *	managed_pages = present_pages - reserved_pages;
	 *
	 * cma pages is present pages that are assigned for CMA use
	 * (MIGRATE_CMA).
	 *
	 */
	atomic_long_t		managed_pages;
	unsigned long		spanned_pages;
	unsigned long		present_pages;

	/* free areas of different sizes */
        /用于buddy系统页分配，MAX_ORDER = 11，也即最大的分配单位为2^11个页/
	struct free_area	free_area[MAX_ORDER];

	/* zone flags, see below */
	unsigned long		flags;

	/* Primarily protects free_area */
	spinlock_t		lock;
        ......
} ____cacheline_internodealigned_in_smp;

```
```
enum migratetype {
	MIGRATE_UNMOVABLE, //kernel内存
	MIGRATE_MOVABLE, //用户内存
	MIGRATE_RECLAIMABLE, //page cache
	MIGRATE_PCPTYPES,	/* the number of types on the pcp lists */
	MIGRATE_HIGHATOMIC = MIGRATE_PCPTYPES,
	MIGRATE_TYPES
};
struct free_area {
	struct list_head	free_list[MIGRATE_TYPES];
	unsigned long		nr_free;
};

/* Fields and list protected by pagesets local_lock in page_alloc.c */
struct per_cpu_pages {
	int count;		/* number of pages in the list */
	int high;		/* high watermark, emptying needed */
	int batch;		/* chunk size for buddy add/remove */
	short free_factor;	/* batch scaling factor during free */
	short expire;		/* When 0, remote pagesets are drained */

	/* Lists of pages, one per migrate type stored on the pcp-lists */
        /* MIGRATE_PCPTYPES * (PAGE_ALLOC_COSTLY_ORDER + 1 + NR_PCP_THP) */
	struct list_head lists[NR_PCP_LISTS];  
};

```

water mark low可以配置，默认是一个非线性的值，非常小