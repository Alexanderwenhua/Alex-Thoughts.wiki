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

## qemu部分
qemu io线程被唤醒后，会查看是被那个event fd唤醒的，不同的FD绑着不同的设备或者队列？
qemu会将真实的io操作下发真实的设备，然后等待操作完成，操作完成后；
操作完成后，qemu会注入中断给guest；

1. It seem from IO thread aio_poll function？; the Io thread is wakeup by kernel ioeventfd_write,
2. Then aio_poll will dispatch the related event using aio_dispatch_handlers()
3. From the epoll_wait's return with epoll_event array, the AioHandler *node is got;  node->pfd.revents is set
3. node->io_write(node->opaque); is called;  node->opaque is set to a specific EventNotifier in initialization.
4. virtio_queue_host_notifier_aio_read{
   1. get the related VirtQueue form EventNotifier;
   2. vq->handle_aio_output is called
   }
5. virtio_blk_handle_output,  pop requests from blk related virt-queue, process it
6. virtio_blk_handle_request  --> submit the io request to real device
7. virtio_blk_submit_multireq->blk_aio_pwritev
8. When the IO is finished,   virtio_blk_rw_complete is called；{
    if (s->dataplane_started && !s->dataplane_disabled) {
        virtio_blk_data_plane_notify(s->dataplane, req->vq);
    } else {
        virtio_notify(vdev, req->vq);
    }
}

## KVM部分
```
virtio_blk_data_plane_notify->notify_guest_bh->virtio_notify_irqfd(s->vdev, vq); 
event_notifier_set->write(e->wfd, &value, sizeof(value)) -->eventfd_write

then In kernel

irqfd_wakeup ->kvm_arch_set_irq_inatomic->kvm_set_msi_irq, then->

irqfd_inject -> kvm_set_msi,

中断进入kvm 中断虚拟化的代码，然后在下一个中断窗口注入guest

