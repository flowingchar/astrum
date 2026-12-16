# astrum

Dual-track study of FreeBSD OS internals (*The Design and Implementation of the FreeBSD Operating System*, 2nd Ed., on FreeBSD 15.2) and heterogeneous systems resource management.

## Project Overview

**Goal:** Build deep mastery of a production operating system while exploring how OS resource management abstractions interact with heterogeneous compute workloads (e.g., AI inference, async accelerators, runtime schedulers).

### Design Principles & Methodological Guardrails

- **Dual-Track Separation:** Keep OS fundamentals as the primary track and heterogeneous systems exploration as a parallel side track so that core OS learning remains intact even if the research direction pivots.
- **No Premature Kernel Hacks:** Do not presuppose that FreeBSD's ULE scheduler is broken (ULE already uses `sched_interact_score` to prioritize sleep-heavy, short-burst threads) or that modifying `sched_ule.c` is required. User-space baselines (`cpuset`, `rtprio`, runtime thread-model redesign) must be tested first.
- **Clean Device Boundary:** Avoid simulating a GPU via guest-kernel timers (`callout`) for scheduling experiments, since guest CPU contention couples simulated device latency with scheduler latency. Also avoid FreeBSD native GPU/Vulkan driver rabbit holes. Defer deciding on a QEMU custom PCIe virtual accelerator (outside the guest OS boundary) or host-side GPU worker until Chapter 8.
- **Generalizable Workload Variables:** Model heterogeneous workloads by data dependency, frequency of CPU intervention on the critical path, remaining queued work on the device, and concurrent independent requests—treating Prefill/Decode as concrete instances rather than assuming Decode implies queue depth = 1.

## Multi-Chapter Roadmap (2nd Edition Alignment)

| Book Chapter (2nd Ed.) | OS Learning Main Track | Heterogeneous Systems Side Track |
| :--- | :--- | :--- |
| **Ch.2 Design Overview** | Overall kernel architecture, subsystems, abstractions | Map where an async accelerator fits in FreeBSD's existing abstractions |
| **Ch.3 Kernel Services** | Syscalls, traps, interrupts, tickless clocks, DTrace | Observability methodology (`sched`, `syscall`, `fbt` tracing) |
| **Ch.4 Process Management** | `proc`/`thread` split, context switch, sync, ULE | Empirical study of ULE interactivity vs. mixed/multi-stream inference loads |
| **Ch.5 Security** | `ucred`, privilege model, Capsicum, Jail | Access control and multi-tenant isolation for shared accelerators |
| **Ch.6 Memory Management** | `vm_map`, `vm_object`, `vm_page`, `pmap`, UMA | Model weight `mmap`, KV cache memory pressure, host vs. device memory |
| **Ch.7 I/O System** | Descriptors, `fileops`, `kqueue`/`kevent`, local IPC | Async task submission and completion notification interfaces |
| **Ch.8 Devices** | Newbus hierarchy, `cdev`/`devfs`, interrupts, DMA | Decide whether to build a QEMU virtual PCIe accelerator + FreeBSD driver |

## Study Guides

- [Chapter 2: Design Overview of FreeBSD (中文详细学习计划与实验)](docs/ch02-plan.md)

### Chapter 2 Summary

**Exit Criteria:** Independently draw FreeBSD's core kernel architecture and trace the full logical path of a user program submitting a compute task, trapping into the kernel, dispatching to a device, blocking off-CPU, being woken on completion, and regaining the CPU (conceptual trace only; no kernel implementation yet).

**Exploratory Mini-Labs (FreeBSD 15.2 VM, No Kernel Rebuilds):**
1. **Lab 2.1 — Live Process Anatomy (§2.4–§2.7):** Map `malloc`, `mmap`, `pipe`/`kqueue`, and thread state via `procstat -v/-f/-t/-s` and verify demand paging.
2. **Lab 2.2 — End-to-End Block & Wakeup Trace (§2.3, §2.4, §2.7):** Trace `kevent()` + `sched:::off-cpu` / `wakeup` / `on-cpu` with DTrace and `stack()`.
3. **Lab 2.3 — Live Device Tree & Boot Sequence (§2.2, §2.8, §2.15):** Inspect Newbus hierarchy, PCI MMIO/IRQs, and `SYSINIT` ordering via `devinfo -rv`, `pciconf -lv`, `kldstat -v`, and `/usr/src`.
