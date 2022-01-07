## 1.call stack
```
read->syscall->ksys_read(unsigned int fd, char __user *buf, size_t count)
```
## 2. fd --- file struct
```
{
task_struct{
      ->files ->fdtable *fdt
    }
}

/*
 * Open file table structure
 */
struct files_struct {
	struct fdtable __rcu *fdt;
	struct fdtable fdtab;
	struct file __rcu * fd_array[NR_OPEN_DEFAULT];
};

struct fdtable {
	unsigned int max_fds;
	struct file __rcu **fd;      /* current fd array */
	unsigned long *close_on_exec;
	unsigned long *open_fds;
	unsigned long *full_fds_bits;
	struct rcu_head rcu;
};
```
## 3. vfs: vfs_read->__vfs_read
```
__vfs_read  --- > f_op->read_iter-->new_sync_read

struct iovec
{
	void __user *iov_base;	/* BSD uses caddr_t (1003.1g requires void *) */
	__kernel_size_t iov_len; /* Must be size_t (1003.1g) */
};
iov_iter 最初主要用于描述一次IO流程中用户空间的处理进度，以*iov保存用户空间的内存地址，iov_offset和count记录当前处理进度，这两个参数会随IO的进行会不断变化

struct kiocb {
	struct file		*ki_filp;
	loff_t			ki_pos;
	void (*ki_complete)(struct kiocb *iocb, long ret, long ret2);
};
kiocb 中主要保存了一个file结构，以及记录读写偏移，相当于描述了一次IO中文件侧的处理进度

new_sync_read(struct file *filp, char __user *buf, size_t len, loff_t *ppos)
{
    file->f_op->read_iter(kio, iter);
}
```
## 4. File system specific to generic page cache:
```
const struct file_operations ext4_file_operations = {
	.llseek		= ext4_llseek,
	.read_iter	= ext4_file_read_iter,
	.write_iter	= ext4_file_write_iter,
	...
}

static ssize_t ext4_file_read_iter(struct kiocb *iocb, struct iov_iter *to)
{
	return generic_file_read_iter(iocb, to) ---> generic_file_buffered_read() (page cache)
}
```

## 5. File system specific to General Block IO:
```
generic_file_buffered_read
{
     	struct file *filp = iocb->ki_filp;
	struct address_space *mapping = filp->f_mapping;
	struct inode *inode = mapping->host;
First:
        find_get_page --- page cache radix tree
        { 1. Find page,
          2. No page, allocate one
        }
Second:
        page_cache_async_readahead();
        wait page up to date;
        copy_page_to_iter
        return;
}

page_cache_async_readahead(); will go into file system specific detail;
{
    ondemand_readahead{
        __do_page_cache_readahead(){
                 read_pages--->   mapping->a_ops->readpages{
		//for ext4;
		ext4_readpage --> ext4_mpage_readpages{
			Submit_bio -> generic_make_request
			}
		}
        );
}
```

## 6. Block IO layer
```
//Make bio into a request, and add to the request_queue, also into the elavator
generic_make_request{
	struct request_queue *q = bio->bi_disk->queue;
	blk_qc_t ret = BLK_QC_T_NONE;
	//q->make_request_fn if not null， driver has asked to by pass general elavator process and it will be per device driver specific;
	if (!q->make_request_fn)
		return blk_mq_make_request(q, bio);
	ret = q->make_request_fn(q, bio);
	blk_queue_exit(q);
	return ret;
}

blk_mq_make_request(q, bio){
Plug：
     Bio to request；
     Add to task->plug; //蓄流
}

Schdule{
	sched_submit_work(tsk); --->  unplug， 泄流
	do {
		preempt_disable();
		__schedule(false);
		sched_preempt_enable_no_resched();
	} while (need_resched());
	sched_update_worker(tsk);
}

unplug--->blk_mq_sched_insert_requests{
     Insert request to elavator list;
     //run queue
     blk_mq_run_hw_queue{
         __blk_mq_run_hw_queue--> run or schedule to run hwqueue{
              pop entry from elavator list;
              //add to hw buffer list;
              request_queue->blk_mq_ops;
         }
     }
}
```

## 7. software request queue maaping to nvme hw queue;

struct blk_mq_ctx代表每个CPU独有的软件队列
```
struct blk_mq_ctx {
	struct {
		spinlock_t		lock;
		struct list_head	rq_lists[HCTX_MAX_TYPES];
	} ____cacheline_aligned_in_smp;
	unsigned int		cpu;
	unsigned short		index_hw[HCTX_MAX_TYPES];
	struct request_queue	*queue;
} ____cacheline_aligned_in_smp;
```
struct blk_mq_hw_ctx代表硬件队列
```
/**
 * struct blk_mq_hw_ctx - State for a hardware queue facing the hardware block device
 */
struct blk_mq_hw_ctx {
	struct {
		spinlock_t		lock;
		struct list_head	dispatch;
		unsigned long		state;		/* BLK_MQ_S_* flags */
	} ____cacheline_aligned_in_smp;

	struct delayed_work	run_work;
	cpumask_var_t		cpumask;
	int			next_cpu;
	int			next_cpu_batch;

	unsigned long		flags;		/* BLK_MQ_F_* flags */

	void			*sched_data;
	struct request_queue	*queue;
	struct blk_flush_queue	*fq;

	void			*driver_data;

	struct sbitmap		ctx_map;

	struct blk_mq_ctx	*dispatch_from;
	unsigned int		dispatch_busy;

	unsigned short		type;
	unsigned short		nr_ctx;
	struct blk_mq_ctx	**ctxs;

	spinlock_t		dispatch_wait_lock;
	wait_queue_entry_t	dispatch_wait;
	atomic_t		wait_index;

	struct blk_mq_tags	*tags;
	struct blk_mq_tags	*sched_tags;

	unsigned long		queued;
	unsigned long		run;
#define BLK_MQ_MAX_DISPATCH_ORDER	7
	unsigned long		dispatched[BLK_MQ_MAX_DISPATCH_ORDER];

	unsigned int		numa_node;
	unsigned int		queue_num;

	atomic_t		nr_active;
	RH_KABI_DEPRECATE(unsigned int,	nr_expired)

	struct hlist_node	cpuhp_dead;
	struct kobject		kobj;

	unsigned long		poll_considered;
	unsigned long		poll_invoked;
	unsigned long		poll_success;

#ifdef CONFIG_BLK_DEBUG_FS
	struct dentry		*debugfs_dir;
	struct dentry		*sched_debugfs_dir;
#endif

	RH_KABI_USE(1, 2, struct list_head hctx_list)

	/** @cpuhp_online: List to store request if CPU is going to die */
	RH_KABI_USE(3, 4, struct hlist_node	cpuhp_online)

	RH_KABI_RESERVE(5)

	RH_KABI_RESERVE(6)
	RH_KABI_RESERVE(7)
	RH_KABI_RESERVE(8)

	/* Must be the last member - see also blk_mq_hw_ctx_size(). */
	struct srcu_struct	srcu[0];
};

struct blk_mq_tag每个硬件队列结构struct blk_mq_hw_ctx对应一个

struct blk_mq_tag主要是管理struct request的分配

struct blk_mq_tag_set包含了块设备的硬件配置信息，比如支持的硬件队列数nr_hw_queues、队列深度queue_depth等，在块设备驱动初始化时多处使用blk_mq_tag_set初始化其他成员
