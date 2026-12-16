# Chapter 2: Design Overview of FreeBSD 学习计划

基于《The Design and Implementation of the FreeBSD Operating System》第二版，运行环境为 FreeBSD 15.2 虚拟机。

## 本章通关标准

学完本章后，不靠翻书，独立完成两件事：

1. 画出 FreeBSD 内核核心子系统的分层与交互图（涵盖系统调用/陷入、进程与线程、虚拟内存、VFS/描述符、设备驱动与中断）。
2. 用文字或流程图完整走通一条逻辑路径：用户态程序提交计算任务 → 陷入内核 → 通过设备抽象触发硬件操作 → 主动阻塞让出 CPU → 设备完成后被唤醒并重新获得 CPU 返回用户态（本章仅要求建立全局心智模型，不要求修改内核）。

## 阅读优先级划分

* **必读（约 70% 精力）**：§2.1、§2.2、§2.3、§2.4、§2.6、§2.7、§2.8（进程、内存、I/O 描述符与设备驱动四根支柱）。
* **选读（约 20% 精力）**：§2.5（Security：`ucred`、Capsicum、Jail）、§2.12（Socket IPC 与 `mbuf`）、§2.15（启动与 `SYSINIT` 机制）。
* **未来按需读（约 10% 精力）**：§2.9–§2.11（FFS、ZFS、NFS）、§2.13–§2.14（网络层与传输层协议）。

## 逐节拆解与 FreeBSD 15 差异（§2.1–§2.15）

### §2.1–§2.2 FreeBSD Facilities & Kernel Organization（必读）

* **核心问题与权衡**：明确用户态与内核态职责边界，理解宏内核以共享地址空间换取低开销，并以严格接口与锁纪律维持模块化。
* **相对 xv6 的复杂度跃迁**：从粗粒度自旋锁与单核关中断跃迁到 SMPng 可抢占内核，包含大量独立调度的内核线程（kthread）和中断线程（ithread）。
* **源码与文档**：FreeBSD Developers' Handbook §1.4 (`/usr/src` layout)、Architecture Handbook Ch.2 (Locking Notes) & Ch.8 (SMPng)。
* **FreeBSD 15 差异**：在 mutex/rwlock/sx lock 之外，读多写少的高并发路径广泛引入了 `epoch(9)` 与 SMR 无锁/延迟回收机制。

### §2.3 Kernel Services（必读）

* **核心问题与权衡**：系统调用、陷阱、中断、时钟、定时器与追踪等内核公共设施；将高频短小的中断 filter 与可阻塞的 ithread/callout 解耦。
* **源码入口**：`sys/kern/init_sysent.c`、`sys/kern/kern_clock.c`、`sys/kern/kern_et.c`。
* **FreeBSD 15 差异**：默认采用 tickless 无滴答事件定时器（`kern_clocksource.c`）；DTrace 新增了指令级追踪 `dtrace_kinst(4)` 等 provider。

### §2.4 Process Management（必读）

* **核心问题与权衡**：将资源所有权（`struct proc`）与执行调度实体（`struct thread`）解耦，引入每核运行队列、sleepqueue 与优先级继承（turnstile）。
* **源码入口**：`sys/sys/proc.h`、`sys/kern/kern_exec.c`。

### §2.5 Security（选读）

* **核心问题与权衡**：`ucred` 进程凭证、细粒度特权模型、Capsicum 能力沙盒（将权限绑定在 fd 上）与 Jail 轻量级虚拟化。
* **源码与文档**：`sys/sys/capsicum.h`、`man capsicum(4)`、Architecture Handbook Ch.4 (The Jail Subsystem)。
* **FreeBSD 15 差异**：Capsicum 已深度集成进基础系统工具，且 64 位可执行文件默认开启 ASLR。

### §2.6 Memory Management（必读）

* **核心问题与权衡**：沿袭自 Mach 的分层 VM（`vm_map` → `vm_object` → `vm_page` + 机器相关层 `pmap`）以及内核 `UMA` slab 分配器。硬件页表只是 `vm_map`/`vm_object` 的缓存而非唯一真相来源。
* **源码与文档**：`sys/vm/vm_map.h`、`sys/vm/vm_mmap.c`、Architecture Handbook Ch.7 (Virtual Memory System)。

### §2.7 I/O System Overview（必读）

* **核心问题与权衡**：通过 `struct file` 与 `fileops` 统一文件、管道、Socket、设备与事件队列；`kqueue`/`kevent` 将注册与等待解耦，消除 `select`/`poll` 的 $O(N)$ 拷贝与扫描开销。
* **源码与文档**：`sys/kern/kern_descrip.c`、`sys/kern/kern_event.c`、`man kqueue(2)`。

### §2.8 Devices（必读）

* **核心问题与权衡**：Newbus 父子总线树（probe → attach → detach）与 `cdev`/`devfs` 字符设备抽象，将 MMIO、DMA 与中断统一纳入内核资源管理。
* **源码入口**：`sys/kern/kern_conf.c`、`sys/kern/bus_if.m`、`sys/kern/device_if.m`。
* **FreeBSD 15 差异**：现代 GPU/Wi-Fi 驱动多通过 LinuxKPI 兼容层（如 `drm-kmod`）桥接，但总线枚举与字符设备模型仍遵循 Newbus。

### §2.9–§2.11 Filesystems & §2.13–§2.14 Networking（未来按需读）

* FFS（Soft Updates）、OpenZFS（FreeBSD 13 起取代原 illumos ZFS）、NFS 均挂在 VFS (`vnode`) 抽象之下；网络层与传输层协议栈留待后续按需查阅。

### §2.12 Interprocess Communication（选读）

* Socket 抽象（统一本地 Unix Domain Socket 与网络通信）及 `mbuf` 缓冲链，注意与共享内存的拷贝成本对比。

### §2.15 System Startup and Shutdown（选读）

* BIOS/UEFI → `loader` → `mi_startup()` → `init`。重点理解 `SYSINIT` 链接器段（linker set）如何实现模块化启动排序。
* **源码与文档**：`sys/kern/init_main.c`、Architecture Handbook Ch.5 (The SYSINIT Framework)。

## 配套探索实验（Mini-Labs，FreeBSD 15.2 虚拟机）

三个实验按顺序推进，全部在用户态与原生内核观测工具下完成，不需要重编内核。建议在仓库里新建 `labs/ch02/` 目录，把每个 Lab 的代码和观测笔记提交进去。

### Lab 2.1：验证按需分页与 Capsicum 能力收敛（对应 §2.4–§2.7）

**你要解决的问题：**
在 xv6 里，进程地址空间和文件表非常简单；而在 FreeBSD 里，一个进程由 `proc`、`thread`、`vm_map`/`vm_object`、`filedesc` 和 `ucred` 拼装而成。本实验要通过一个分阶段暂停的程序，亲手验证三件事：
1. 申请大块匿名虚拟内存后，物理页帧（`vm_page`）究竟是什么时候才真正分配的；
2. 匿名内存、文件映射、管道、`kqueue` 在内核的观测视图里分别长什么样；
3. 进入 Capsicum 沙盒后，为什么“按路径打开新文件”会失败，而“操作已持有的 fd”依然成功。

**交付物：** `labs/ch02/lab2_1/proc_anatomy.c` + `labs/ch02/lab2_1/report.md`。

**脚手架（补全 `TODO 1` ~ `TODO 5`）：**

```c
#include <errno.h>
#include <fcntl.h>
#include <pthread.h>
#include <pthread_np.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/capsicum.h>
#include <sys/event.h>
#include <sys/mman.h>
#include <unistd.h>

#define ANON_SIZE (16 * 1024 * 1024) /* 16 MiB */
#define TOUCH_SIZE (4 * 1024 * 1024) /* 4 MiB */

static void *idle_worker(void *arg) {
    (void)arg;
    printf("[worker] lwpid=%d sleeping\n", pthread_getthreadid_np());
    for (;;) sleep(60);
    return NULL;
}

static void wait_stage(const char *name) {
    printf("\n=== %s (pid=%d) ===\nPress Enter to continue...", name, getpid());
    fflush(stdout);
    getchar();
}

int main(void) {
    /* TODO 1: 用 mmap(..., PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_ANON, -1, 0)
     * 映射 ANON_SIZE 大小的匿名内存到 char *anon */

    /* TODO 2: 打开 /etc/hosts (O_RDONLY)，并用 mmap(..., PROT_READ, MAP_PRIVATE, fd, 0)
     * 映射到内存 */

    /* TODO 3: 创建一个 pipe(pfd) 和一个 kqueue() 描述符，并启动 idle_worker 线程 */

    wait_stage("STAGE 1: Before touching anon pages");

    /* TODO 4: 以 4096 字节为步长，向 anon 的前 TOUCH_SIZE 区域每页写入 1 字节 */

    wait_stage("STAGE 2: After touching 4 MiB of anon pages");

    /* TODO 5: 调用 cap_enter() 进入 Capsicum 模式；
     * 1) 尝试 open("/etc/hosts", O_RDONLY)，打印返回值和 strerror(errno)；
     * 2) 尝试向已有的 pfd[1] 写入 "ok\n"，打印写入字节数。 */

    wait_stage("STAGE 3: Inside Capsicum capability mode");
    return 0;
}
```

**编译与执行步骤：**
1. 编译：`cc -Wall -Wextra -O2 -pthread proc_anatomy.c -o proc_anatomy`。
2. 在终端 1 运行 `./proc_anatomy`，停在 `STAGE 1`。
3. 在终端 2 分别运行：
   * `procstat -v <pid>`（查看 `vm_map` 映射表，记录 `anon` 16 MiB 区间和 `/etc/hosts` 映射的 `TYPE`、`RES`、`PRT`）
   * `procstat -f <pid>`（找出 `pipe`、`kqueue`、`vnode` 各自对应的 fd 类型）
   * `procstat -t <pid>`（核对主线程与 `idle_worker` 线程的 `TID`、`PRI` 和 `WCHAN`）
4. 在终端 1 按回车进入 `STAGE 2`，在终端 2 再次运行 `procstat -v <pid>`，记录 `anon` 区间 `RES` 的精确增量。
5. 按回车进入 `STAGE 3`，在终端 2 运行 `procstat -s <pid>` 和 `procstat -C <pid>`，对照程序输出记录 Capsicum 效果。

**验收标准（写入 `report.md`）：**
* 给出 `STAGE 1` 与 `STAGE 2` 中 `anon` 映射行的对比，并算出新增的物理页数是否与 `4 MiB / 4 KiB = 1024` 吻合。
* 解释 `procstat -v` 里 `TYPE=df` 与 `TYPE=vn` 分别对应 §2.6 里的哪两类 `vm_object`。
* 解释为什么这里刻意用 `mmap(MAP_ANON)` 而不是 `malloc(4096)`（提示：思考用户态分配器 jemalloc 的 arena 缓存机制）。
* 用 `STAGE 3` 的实测 `errno`（应为 `ECAPMODE`）和 `pipe` 写入结果，一句话总结 Capsicum 的“权限跟着 fd 走”是什么意思。

---

### Lab 2.2：用 DTrace 抓取“陷入 → 阻塞 → 唤醒 → 重获 CPU”完整闭环（对应 §2.3, §2.4, §2.7）

**你要解决的问题：**
本章最终要求你能独立讲清一次“阻塞与唤醒”的完整内核路径。这个实验让你不再靠背书，而是用 DTrace 在运行的 FreeBSD 内核里直接把这条路径的时间线和真实函数调用栈抓出来。

**交付物：** `labs/ch02/lab2_2/kevent_pingpong.c`、`labs/ch02/lab2_2/trace_wakeup.d`、`labs/ch02/lab2_2/timeline.md`。

**脚手架 1（`kevent_pingpong.c`，补全 `TODO 1` ~ `TODO 3`）：**

```c
#include <pthread.h>
#include <pthread_np.h>
#include <stdio.h>
#include <stdlib.h>
#include <sys/event.h>
#include <unistd.h>

static int kq;

static void *worker_fn(void *arg) {
    (void)arg;
    printf("[worker]  tid=%d\n", pthread_getthreadid_np());
    fflush(stdout);

    for (int i = 0; i < 5; i++) {
        struct kevent ev;
        /* TODO 1: 调用 kevent(kq, NULL, 0, &ev, 1, NULL) 阻塞等待事件 */
    }
    return NULL;
}

int main(void) {
    printf("[trigger] pid=%d tid=%d\n", getpid(), pthread_getthreadid_np());
    fflush(stdout);

    /* TODO 2: 创建 kq = kqueue()，注册一个 EVFILT_USER 事件（ident=1, EV_ADD | EV_CLEAR） */

    pthread_t th;
    pthread_create(&th, NULL, worker_fn, NULL);

    for (int i = 0; i < 5; i++) {
        usleep(200000); /* 200ms */
        /* TODO 3: 通过 kevent() 发送 NOTE_TRIGGER 触发 ident=1 的 EVFILT_USER 事件 */
    }

    pthread_join(th, NULL);
    return 0;
}
```

**脚手架 2（`trace_wakeup.d`，先查可用探针再补全 `TODO`）：**

```d
#!/usr/sbin/dtrace -s

#pragma D option quiet

BEGIN {
    t0 = timestamp;
    printf("%-12s %-8s %-18s %s\n", "REL_US", "TID", "EVENT", "DETAIL");
}

/* TODO A: 挂载 syscall::kevent:entry 和 syscall::kevent:return，仅过滤 pid == $target */

/* TODO B: 挂载 sched:::off-cpu（过滤 pid == $target），打印时间戳、tid，并用 stack(8) 打印前 8 层内核栈 */

/* TODO C: 挂载 sched:::wakeup（过滤 args[1]->pr_pid == $target），打印触发者 tid 和被唤醒目标 args[0]->td_tid */

/* TODO D: 挂载 sched:::on-cpu（过滤 pid == $target），打印时间戳与 tid */
```

**执行与排错步骤：**
1. 确认 DTrace 环境：`sudo kldload dtraceall`（已加载会提示 exist）；运行 `sudo dtrace -l -P sched` 和 `sudo dtrace -l -P syscall -m kevent` 核对探针名称和参数签名。
2. 编译 C 程序：`cc -Wall -Wextra -O2 -pthread kevent_pingpong.c -o kevent_pingpong`。
3. 运行抓取：`sudo dtrace -s trace_wakeup.d -c ./kevent_pingpong > trace.log`。

**验收标准（写入 `timeline.md`）：**
* 从 `trace.log` 中截取任意 1 个完整唤醒周期的原始输出，按时间顺序标出 5 个阶段：① `kevent:entry` → ② Worker `off-cpu` → ③ Trigger `wakeup(target=worker_tid)` → ④ Worker `on-cpu` → ⑤ `kevent:return`。
* 标出 `off-cpu` 对应的内核调用栈里最关键的 3 个函数（重点看 `kern_kevent` → `kqueue_scan` → `msleep`/`sleepq_wait` → `mi_switch` 这一链路，记录你实际抓到的函数名）。
* 算出本次周期里 `on-cpu` 与 `wakeup` 的时间差（微秒），并说明为什么在 QEMU 虚拟机中这个单次数值只能作定性观测、不能作为真实硬件的微秒级结论。

---

### Lab 2.3：逆向当前虚拟机的 Newbus 设备树与 `SYSINIT` 启动链（对应 §2.2, §2.8, §2.15）

**你要解决的问题：**
在 YSYX 里，外设的 MMIO 地址和中断号通常是你在硬件代码和驱动里静态写死的；而在成熟操作系统里，内核必须面对成百上千种不同的主板和 PCIe 拓扑。本实验要求你把当前这台 FreeBSD 15.2 虚拟机的真实总线拓扑、设备资源分配方式以及驱动初始化顺序摸清楚。

**交付物：** `labs/ch02/lab2_3/vm_hw_map.md`。

**分步执行任务：**
1. **抓取总线与 PCI 信息**：在虚拟机里运行 `devinfo -rv > devinfo.txt`、`pciconf -lv > pci.txt`、`kldstat -v > kld.txt`、`dmesg > dmesg.txt`。
2. **定位一个真实虚拟 PCI 设备**：在 `devinfo.txt` 中从 `nexus0` 开始往下找，选中一个真实的虚拟 PCI 设备（推荐 `virtio_pci0` 及其挂在下面的 `vtnet0` 或 `vtblk0`，也可以选 `em0`）。
3. **追踪它的硬件资源与驱动入口**：
   * 从 `devinfo -rv` 里摘录该设备拿到的精确资源（`I/O ports`、`I/O memory` 地址段、`Interrupt request lines`）。
   * 在 `/usr/src/sys/dev/`（或在线 `cgit.freebsd.org/src/tree/sys/dev/`）里找到该驱动的源文件，定位它的 `DRIVER_MODULE(` 声明、`*_probe()` 和 `*_attach()` 函数，并找出一行调用 `bus_alloc_resource_any()`（或 `bus_alloc_resource()`）的代码路径。
4. **核对启动初始化顺序**：对照 `dmesg.txt` 前 60 行与 `sys/sys/kernel.h` 中的 `enum sysinit_sub_id`，查出 `SI_SUB_VM`、`SI_SUB_CREATE_INIT`、`SI_SUB_DRIVERS`、`SI_SUB_CONFIGURE` 四个阶段的先后顺序，并解释为什么设备枚举必须排在 VM 初始化之后。

**验收标准（写入 `vm_hw_map.md`）：**
* 画出从 `nexus0` 到所选子设备（例如 `nexus0 -> acpi0 -> pcib0 -> pci0 -> virtio_pci0 -> vtnet0`）的真实层级树，并在节点旁标出实测的 MMIO 区间与 IRQ 号。
* 附上所选驱动的文件路径、`probe`/`attach` 函数名以及资源申请函数调用点。
* 用不超过 5 句话对比 YSYX 静态 MMIO 编程与 FreeBSD Newbus 动态资源管理的区别，说明 Newbus 解决了哪两个核心工程问题。

## 异构系统思考题

做完上面三个 Lab 后，围绕下面四个问题写一页简短的书面笔记（`labs/ch02/thinking.md`），不急着下结论，留作后续读 Ch.3–Ch.8 的对照锚点：

1. **描述符抽象的适配边界**：面对每秒数万次微任务提交的 AI 加速器，字符设备 + `ioctl`/`mmap`/`kqueue` 在控制面和数据面分别哪里顺手、哪里会成为瓶颈？
2. **两套内存系统的张力**：独立高带宽显存（HBM）应纳入 `vm_object` 统一分页管理，还是交由驱动/Runtime 自行管理？多进程抢占显存时各有什么代价？
3. **软件隔离与硬件配合**：多租户共享加速卡时，为何仅靠 `ucred`、Capsicum 和 Jail 无法防止算力抢占与显存侧信道？需要硬件（如 IOMMU/SR-IOV）提供哪些支持？
4. **Kernel Bypass 与 OS 的不可替代性**：当现代 AI Runtime 通过用户态环形队列在数据面绕开内核后，操作系统还剩下哪些不可替代的核心职责？
