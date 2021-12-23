1、MCA Recovery简述以及收益
1.1 什么是MCA Recovey：
1.2 可能收益（待更新）
2、MCA Recovery原理
2.1 Reliability, Availability, and Serviceability
2.2 ECC内存
2.3 内存故障：
2.3.1 错误的分类：
2.3.2 内存故障的来源：
2.4 MCA Recovery的一些处理流程：
2.5 MCA recovery包含如下5个特性：
2.6 MCA故障处理的流程：
2.6.1 Do_machine_check:
2.6.2 Memory_failure
2.6.3 Normal_page_process
2.6.4 memory_failure_hugetlb
3、运维策略（待更新）
4、Test Related:
4.1 C73 or C82 with the following kernel config: (default is open 无需查看)
4.2 BIOS config：
4.3 Test tool
4.4 Test process
5. 会议遗留：
1、MCA Recovery简述以及收益
1.1 什么是MCA Recovey：
MCA Recovery是Intel Advance CPU的一个RAS 特性（purley），是Machine Check Recovery的简称；这个特性需要硬件、BIOS、Kernel、运维相配合，目的是降低内存故障带来的系统影响。
MCA Recovery又简称内存隔离技术，其主要工作方式和步骤如下：
1. 系统CPU检测到内存出现了故障，触发系统处理流程；
2. 系统判断故障是否可恢复，如果不可恢复，系统宕机；
3. 系统可恢复，系统将故障内存也踢出系统的内存管理系统，同时进行标记；
4. 进行其他可能的操作，比如kill相关进程；
5. 通过系统log或者BMC sel log触发虚机迁移策略，以及后续的运维。
1.2 可能收益（待更新）
对于服务器来讲，不具备此Feature的机器在内存发生故障、产生Uncorrectable Error（后用UE指代）时候，都会导致一个必然的结果，服务器宕机；随着服务器内存的逐渐增大，由于内存UE导致的宕机情况大概占了云数据中心硬件宕机50%的情况。
在此feature使能的情况下，根据内存的区域区分为两种case：一种是内核代码区域，另一种非内核代码区域，当内存UE发生在内核代码区域时，系统会宕机，当内存UE发生在非内核代码区域时，系统不会宕机，最大的可能是kill相关进程。目前尚无内核内存与非内核内存的比例真是数据，我们假定内核与非内核内存的比例为
1:4
，
内核与非内核内存UE发生的概率相同
，那么我们会降低内存宕机可能性的
80%
。
MCA Recovery Enable
No
Enabled
系统行为及收益
100%宕机
小概率宕机，大概率不宕机，不宕机机器
2021/12/21 RAS-MCA Recovery - KVM - 金山云知识管理
https://wiki.op.ksyun.com/display/vm/RAS-MCA+Recovery 2/10
2、MCA Recovery原理
2.1 Reliability, Availability, and Serviceability
1.Reliability 可靠性，正确运行计算，不出错误结果；
2.Availability 机器运行的连续性，长时间运行不宕机；
3.Serviceability 运维特性，出现了问题快速恢复的能力
正常情况下，一台server在软件不出问题的情况下，理想情况是永远的运行下去，但是硬件上由于设计的原因，老化的原因，环境的原因，硬件会出现问题，导致server不能继续正确运行，或者系统软件或者其他软件能处理这些错误，或者需要宕机，更换硬件，修好会服务才能继续运行。对于这些错误系统需要感知并记录这些错误的信息，通过对错误信息的分析提供下一步的处理策略。如果系统不能感知硬件出现的问题，那么这种错误会被消费，可能导致错误的结果，也可能导致系统不明原因的崩溃或者异常。这种情况对于数据中心的服务器来讲不可接受。
Intel在其CPU内部设计了MCA架构模块，来记录不同硬件的产生的错误，并在硬件层面对该硬件错误的级别进行定义，然后通过中断请求OS，BMC，BIOS来进行处理；
MCA记录故障信息的部分由多组bank寄存器沟通，每个bank记录某一部件相关的硬件错误信息。
在云数据中心宕机的统计中，其中内存故障占了很大的比例，主要是因为目前的内存容量越来越来，频率越来越高，芯片密度越来越高，内存出错的可能性随着这些因素以及时间的因素逐渐加大。
2.2 ECC内存
2.3 内存故障：
2.3.1 错误的分类：
2021/12/21 RAS-MCA Recovery - KVM - 金山云知识管理
https://wiki.op.ksyun.com/display/vm/RAS-MCA+Recovery 3/10
2.3.2 内存故障的来源：
2.4 MCA Recovery的一些处理流程：
2021/12/21 RAS-MCA Recovery - KVM - 金山云知识管理
https://wiki.op.ksyun.com/display/vm/RAS-MCA+Recovery 4/10
2.5 MCA recovery包含如下5个特性：
1 R_SYS02 MCA Recovery – Execution Path Advanced 执行路径
这种错误是由内核或者业务代码访问触发的UCE，此种错误，对于位于内核段的错误，硬件通告级别为panic，系统会宕机，对于处于非内核段的数据，
系统会选择访问UCE对应物理页的进程（可能是多个）kill，然后对相关页进行unmap，标记为poision
2 R_SYS02 MCA Recovery – Non-execution Path Advanced 非执行路径
此特性针对两种情况，一种是patrol scrub发现的UCE，另一种是LLC Explicit Write Back transaction触发的UCE，此两种情况的故障对于包含
MCA Recovery特性的系统来讲为SRAO类型错误；
3 R_SYS03 MCA 2.0 Recovery (as per EMCA Gen2 architecture) Advanced ---执行路径
EMCA Gen2 is a capability that allows firmware to intercept errors triggered via Machine
Check Architecture (corrected and uncorrected errors) enabling a Firmware First Model (FFM) of error handling andpossible recovery.
BIOS协助处理的故障恢复，FFM模式；
4 R_CPU10 Complex Instruction Recovery Improvements (New in Purley Platform)
2021/12/21 RAS-MCA Recovery - KVM - 金山云知识管理
https://wiki.op.ksyun.com/display/vm/RAS-MCA+Recovery 5/10
2.6 MCA故障处理的流程：
1.
系统访问内存对应的地址(SRAR)
，ECC校验失败，触发内存错误，进入MCE中断；
2.在中断函数中，根据MCA MSR确定需要采取的操作；如果需要panic；
3.对于不需要的panic的情况，对相关内存对应的page进行隔离，都需要打上poision标记，有两种情况：
a) 此page正在被使用，那么需要进行相关处理，使得page相关的资源全部释放，比如ummap，kill等，由MCA保留一个refcount，page既不在Buddy系统里，也不再各种LRU链表里，内核失去了对该page的track；
b) 此page没有被使用，那么会将page返回buddy系统，在系统继续运行，可能会将此page分配，在将page从buddy链表提出后，会对页面进行check，如果看到poision，则会重新申请页面，内核在这个时候也失去了对此page的track；
CPU feature，了解即可，软件无法干预；
5 R_SYS11 Local Machine Check (LMCE) based Recovery (New in Purley Platform)
通常情况吓，发生UE的情况，MCA架构会广播MCE中断到所有core，所有的core进入do_machine_check,然后各CPU按照MCE进入顺序依次进行故障扫描，
由选出的monarch来处理，其他core等待并同步，这个特性打开后，发生UE后，MCA架构会将中断触发给受影响的单个core，由单个core完成处理；
2.6.1 Do_machine_check:
2021/12/21 RAS-MCA Recovery - KVM - 金山云知识管理
https://wiki.op.ksyun.com/display/vm/RAS-MCA+Recovery 6/10
2.6.2 Memory_failure
2.6.3 Normal_page_process
2021/12/21 RAS-MCA Recovery - KVM - 金山云知识管理
https://wiki.op.ksyun.com/display/vm/RAS-MCA+Recovery 7/10
2021/12/21 RAS-MCA Recovery - KVM - 金山云知识管理
https://wiki.op.ksyun.com/display/vm/RAS-MCA+Recovery 8/10
2.6.4 memory_failure_hugetlb
2021/12/21 RAS-MCA Recovery - KVM - 金山云知识管理
https://wiki.op.ksyun.com/display/vm/RAS-MCA+Recovery 9/10
3、运维策略（待更新）
1.
运维工具需要检测BMC SEL log和kernel 系统日志、mcelog日志，并根据不同的情况，进行区分处理
2.
宕机的case，需要在系统重启后，自动收集如下日志：1、BMC SEL LOG 2、VM Core 、vmcore-dmesg.txt、3、Message、mcelog 4、宕机的时间 上述日志合并录入bugzilla；运维根据宕机的情况，通知客户，启用备用机等等；
3.
对于不宕机的case：系统需要监控系统日志，收集1、BMC SEL LOG 2、Message、mcelog，并分析系统日志里的恢复情况，无论是否有kill的情况，都需要触发在线迁移的流程，将业务虚机转至无故障的机器上；
4.
ODM介入，故障机器检修；
4、Test Related:
4.1 C73 or C82 with the following kernel config: (default is open 无需查看)
CONFIG_X86_MCE=y
CONFIG_DEBUG_FS=y
CONFIG_X86_MCE_INTEL=y
CONFIG_ACPI_APEI=y
CONFIG_ACPI_APEI_GHES=y
CONFIG_ACPI_APEI_MEMORY_FAILURE=y
CONFIG_ACPI_APEI_EINJ=m or CONFIG_ACPI_APEI_EINJ=y
4.2 BIOS config：
— System Errors: enable
— System Poison: enable
—
S/W Error Injection Support (Test need)
4.3 Test tool
git://git.kernel.org/pub/scm/utils/cpu/mce/mce-inject.git
git://git.kernel.org/pub/scm/utils/cpu/mce/mce-test.git
make & make install
4.4 Test process
cd mce-test/work
touch function & vi function
APEI-INJ cases
/function/apei-inj/runtest
.sh
SRAR-DCU cases
/function/core_recovery/runtest_dcu
.sh
SRAR-IFU cases
/function/core_recovery/runtest_ifu
.sh
#HWpoison
2021/12/21 RAS-MCA Recovery - KVM - 金山云知识管理
https://wiki.op.ksyun.com/display/vm/RAS-MCA+Recovery 10/10
save & exit
cd ../mce-test
./runmcetest
5. 会议遗留：
PCC (processor context corrupt)：（Intel目前未反馈CPU设置此标记的逻辑）
Indicates (when set) that the state of the processor might have been corrupted by the error condition detected and thatreliable restarting of the processor may not be possible. When clear, this flag indicates that the error did not affect the processor’s state, and software may be able to restart.
HWPOISON-SOFT cases
/function/hwpoison/run_soft
.sh
HWPOISON-HARD cases
/function/hwpoison/run_hard
.sh
HWPOISON-HUGEPAGE cases
/function/hwpoison/run_hugepage
.sh
HWPOISON-HUGEPAGE-OVERCOMMIT cases
/function/hwpoison/run_hugepage_overcommit
.sh
HWPOISON-THP cases
/function/hwpoison/run_thp
.sh
无标签