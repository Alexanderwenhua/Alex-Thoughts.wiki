```
struct eventfd_ctx {
	struct kref kref;
	wait_queue_head_t wqh;
	__u64 count;
	unsigned int flags;
};
```
内核通过eventfd_signal将guest读写请求传递给qemu io进程；

## guest virtio 驱动

guest写磁盘，最终会调用virtio-blk驱动，驱动将所有描述符准备好后（copy到指定共享内存？），会调用如下函数
```
Guest use virtio blk driver raise one rd/wr request,  the guest call 
bool vp_notify(struct virtqueue *vq)
{
	/* we write the queue's selector into the notification register to
	 * signal the other end */
	iowrite16(vq->index, (void __iomem *)vq->priv); ---This will be a specific address.
	return true;
}
```

## KVM 部分 

guest vm-exit with EXIT_REASON_IO_INSTRUCTION 或者 EXIT_REASON_EPT_MISCONFIG；

[EXIT_REASON_EPT_MISCONFIG]           = handle_ept_misconfig

```
handle_ept_misconfig->kvm_io_bus_write->__kvm_io_bus_write{
   Form the address from guest, find the related dev in KVM_FAST_MMIO_BUS
   kvm_iodevice_write
}
kvm_iodevice_write{
ioeventfd_ops->ioeventfd_write->eventfd_signal --- qemu IO thread;
}

```