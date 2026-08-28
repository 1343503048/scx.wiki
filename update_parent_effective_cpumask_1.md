```
[    0.000000] Linux version 6.6.0+ (root@localhost.localdomain) (gcc (GCC) 12.3.1 (openEuler 12.3.1-105.oe2403sp3), GNU ld (GNU Binutils) 2.41) #1 SMP Wed Aug 19 01:35:53 CST 2026
[    0.000000] Command line: console=ttyS0 root=/dev/vda2 rw crashkernel=512M systemd.unified_cgroup_hierarchy=1 dynamic_affinity=enable
[    0.000000] BIOS-provided physical RAM map:
[    0.000000] BIOS-e820: [mem 0x0000000000000000-0x000000000009fbff] usable
[    0.000000] BIOS-e820: [mem 0x000000000009fc00-0x000000000009ffff] reserved
[    0.000000] BIOS-e820: [mem 0x00000000000f0000-0x00000000000fffff] reserved
[    0.000000] BIOS-e820: [mem 0x0000000000100000-0x00000000bffdcfff] usable
[    0.000000] BIOS-e820: [mem 0x00000000bffdd000-0x00000000bfffffff] reserved
[    0.000000] BIOS-e820: [mem 0x00000000feffc000-0x00000000feffffff] reserved
[    0.000000] BIOS-e820: [mem 0x00000000fffc0000-0x00000000ffffffff] reserved
[    0.000000] BIOS-e820: [mem 0x0000000100000000-0x000000013fffffff] usable
[    0.000000] NX (Execute Disable) protection: active
[    0.000000] APIC: Static calls initialized
[    0.000000] SMBIOS 2.8 present.
[    0.000000] DMI: QEMU Standard PC (i440FX + PIIX, 1996), BIOS rel-1.16.0-0-gd239552ce722-prebuilt.qemu.org 04/01/2014
[    0.000000] Hypervisor detected: KVM
[    0.000000] kvm-clock: Using msrs 4b564d01 and 4b564d00
[    0.000000] kvm-clock: using sched offset of 30261697671828 cycles
[    0.000001] clocksource: kvm-clock: mask: 0xffffffffffffffff max_cycles: 0x1cd42e4dffb, max_idle_ns: 881590591483 ns
[    0.000003] tsc: Detected 2207.998 MHz processor
[    0.000864] e820: update [mem 0x00000000-0x00000fff] usable ==> reserved
[    0.000867] e820: remove [mem 0x000a0000-0x000fffff] usable
[    0.000870] last_pfn = 0x140000 max_arch_pfn = 0x400000000
[    0.000890] MTRR map: 4 entries (3 fixed + 1 variable; max 19), built from 8 variable MTRRs
[    0.000892] x86/PAT: Configuration [0-7]: WB  WC  UC- UC  WB  WP  UC- WT  
[    0.000918] last_pfn = 0xbffdd max_arch_pfn = 0x400000000
[    0.006814] found SMP MP-table at [mem 0x000f5b80-0x000f5b8f]
[    0.006930] RAMDISK: [mem 0xbb67b000-0xbffcffff]
[    0.006936] ACPI: Early table checksum verification disabled
[    0.006939] ACPI: RSDP 0x00000000000F5980 000014 (v00 BOCHS )
[    0.006943] ACPI: RSDT 0x00000000BFFE1AEE 000034 (v01 BOCHS  BXPC     00000001 BXPC 00000001)
[    0.006948] ACPI: FACP 0x00000000BFFE197A 000074 (v01 BOCHS  BXPC     00000001 BXPC 00000001)
[    0.006955] ACPI: DSDT 0x00000000BFFE0040 00193A (v01 BOCHS  BXPC     00000001 BXPC 00000001)
[    0.006959] ACPI: FACS 0x00000000BFFE0000 000040
[    0.006962] ACPI: APIC 0x00000000BFFE19EE 0000A0 (v01 BOCHS  BXPC     00000001 BXPC 00000001)
[    0.006965] ACPI: HPET 0x00000000BFFE1A8E 000038 (v01 BOCHS  BXPC     00000001 BXPC 00000001)
[    0.006968] ACPI: WAET 0x00000000BFFE1AC6 000028 (v01 BOCHS  BXPC     00000001 BXPC 00000001)
[    0.006970] ACPI: Reserving FACP table memory at [mem 0xbffe197a-0xbffe19ed]
[    0.006971] ACPI: Reserving DSDT table memory at [mem 0xbffe0040-0xbffe1979]
[    0.006972] ACPI: Reserving FACS table memory at [mem 0xbffe0000-0xbffe003f]
[    0.006972] ACPI: Reserving APIC table memory at [mem 0xbffe19ee-0xbffe1a8d]
[    0.006973] ACPI: Reserving HPET table memory at [mem 0xbffe1a8e-0xbffe1ac5]
[    0.006973] ACPI: Reserving WAET table memory at [mem 0xbffe1ac6-0xbffe1aed]
[    0.007447] No NUMA configuration found
[    0.007449] Faking a node at [mem 0x0000000000000000-0x000000013fffffff]
[    0.007452] NODE_DATA(0) allocated [mem 0x13fff3000-0x13fffffff]
[    0.033071] Reserving 512MB of memory at 2480MB for crashkernel (System RAM: 4095MB)
[    0.041074] Zone ranges:
[    0.041076]   DMA      [mem 0x0000000000001000-0x0000000000ffffff]
[    0.041078]   DMA32    [mem 0x0000000001000000-0x00000000ffffffff]
[    0.041079]   Normal   [mem 0x0000000100000000-0x000000013fffffff]
[    0.041080]   Device   empty
[    0.041081] Movable zone start for each node
[    0.041082] Early memory node ranges
[    0.041082]   node   0: [mem 0x0000000000001000-0x000000000009efff]
[    0.041083]   node   0: [mem 0x0000000000100000-0x00000000bffdcfff]
[    0.041084]   node   0: [mem 0x0000000100000000-0x000000013fffffff]
[    0.041085] Initmem setup node 0 [mem 0x0000000000001000-0x000000013fffffff]
[    0.041099] On node 0, zone DMA: 1 pages in unavailable ranges
[    0.060509] On node 0, zone DMA: 97 pages in unavailable ranges
[    2.095803] On node 0, zone Normal: 35 pages in unavailable ranges
[    2.096569] ACPI: PM-Timer IO Port: 0x608
[    2.096584] ACPI: LAPIC_NMI (acpi_id[0xff] dfl dfl lint[0x1])
[    2.096617] IOAPIC[0]: apic_id 0, version 17, address 0xfec00000, GSI 0-23
[    2.096621] ACPI: INT_SRC_OVR (bus 0 bus_irq 0 global_irq 2 dfl dfl)
[    2.096622] ACPI: INT_SRC_OVR (bus 0 bus_irq 5 global_irq 5 high level)
[    2.096623] ACPI: INT_SRC_OVR (bus 0 bus_irq 9 global_irq 9 high level)
[    2.096624] ACPI: INT_SRC_OVR (bus 0 bus_irq 10 global_irq 10 high level)
[    2.096624] ACPI: INT_SRC_OVR (bus 0 bus_irq 11 global_irq 11 high level)
[    2.096628] ACPI: Using ACPI (MADT) for SMP configuration information
[    2.096630] ACPI: HPET id: 0x8086a201 base: 0xfed00000
[    2.096633] TSC deadline timer available
[    2.096635] CPU topo: Max. logical packages:   1
[    2.096636] CPU topo: Max. logical nodes:      1
[    2.096637] CPU topo: Num. nodes per package:  1
[    2.096638] CPU topo: Max. logical dies:       1
[    2.096639] CPU topo: Max. dies per package:   1
[    2.096642] CPU topo: Max. threads per core:   2
[    2.096642] CPU topo: Num. cores per package:     3
[    2.096642] CPU topo: Num. threads per package:   6
[    2.096643] CPU topo: Allowing 6 present CPUs plus 0 hotplug CPUs
[    2.096657] kvm-guest: APIC: eoi() replaced with kvm_guest_apic_eoi_write()
[    2.096668] PM: hibernation: Registered nosave memory: [mem 0x00000000-0x00000fff]
[    2.096670] PM: hibernation: Registered nosave memory: [mem 0x0009f000-0x000fffff]
[    2.096671] PM: hibernation: Registered nosave memory: [mem 0xbffdd000-0xffffffff]
[    2.096672] [mem 0xc0000000-0xfeffbfff] available for PCI devices
[    2.096673] Booting paravirtualized kernel on KVM
[    2.096674] clocksource: refined-jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 1910969940391419 ns
[    2.101797] setup_percpu: NR_CPUS:8192 nr_cpumask_bits:6 nr_cpu_ids:6 nr_node_ids:1
[    2.283476] percpu: Embedded 66 pages/cpu s233472 r8192 d28672 u524288
[    2.283488] pcpu-alloc: s233472 r8192 d28672 u524288 alloc=1*2097152
[    2.283490] pcpu-alloc: [0] 0 1 2 3 [0] 4 5 - - 
[    2.283514] kvm-guest: PV spinlocks disabled, no host support
[    2.283515] Kernel command line: console=ttyS0 root=/dev/vda2 rw crashkernel=512M systemd.unified_cgroup_hierarchy=1 dynamic_affinity=enable
[    2.283588] random: crng init done
[    2.284406] Dentry cache hash table entries: 524288 (order: 10, 4194304 bytes, linear)
[    2.285013] Inode-cache hash table entries: 262144 (order: 9, 2097152 bytes, linear)
[    2.294014] Fallback order for Node 0: 0 
[    2.294019] Built 1 zonelists, mobility grouping on.  Total pages: 1031901
[    2.294021] Policy zone: Normal
[    2.294022] mem auto-init: stack:off, heap alloc:off, heap free:off
[    2.294026] software IO TLB: area num 8.
[    2.352597] Memory: 2610460K/4193772K available (20480K kernel code, 6147K rwdata, 7964K rodata, 4108K init, 6176K bss, 790992K reserved, 0K cma-reserved)
[    2.352708] SLUB: HWalign=64, Order=0-3, MinObjects=0, CPUs=6, Nodes=1
[    2.352721] Kernel/User page tables isolation: enabled
[    2.359889] ftrace: allocating 57917 entries in 228 pages
[    2.359890] ftrace: allocated 228 pages with 4 groups
[    2.359971] rcu: Hierarchical RCU implementation.
[    2.359972] rcu: 	RCU restricting CPUs from NR_CPUS=8192 to nr_cpu_ids=6.
[    2.359973] 	Rude variant of Tasks RCU enabled.
[    2.359974] 	Tracing variant of Tasks RCU enabled.
[    2.359974] rcu: RCU calculated value of scheduler-enlistment delay is 100 jiffies.
[    2.359975] rcu: Adjusting geometry for rcu_fanout_leaf=16, nr_cpu_ids=6
[    2.363030] NR_IRQS: 524544, nr_irqs: 472, preallocated irqs: 16
[    2.363229] rcu: srcu_init: Setting srcu_struct sizes based on contention.
[    2.382198] Console: colour VGA+ 80x25
[    2.382258] printk: console [ttyS0] enabled
[    2.569078] ACPI: Core revision 20230628
[    2.570418] clocksource: hpet: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 19112604467 ns
[    2.572881] APIC: Switch to symmetric I/O mode setup
[    2.574516] x2apic enabled
[    2.575595] APIC: Switched APIC routing to: physical x2apic
[    2.577958] ..TIMER: vector=0x30 apic1=0 pin1=2 apic2=-1 pin2=-1
[    2.579558] clocksource: tsc-early: mask: 0xffffffffffffffff max_cycles: 0x1fd3b6211b4, max_idle_ns: 440795230313 ns
[    2.582232] Calibrating delay loop (skipped) preset value.. 4415.99 BogoMIPS (lpj=2207998)
[    2.583332] Last level iTLB entries: 4KB 0, 2MB 0, 4MB 0
[    2.584230] Last level dTLB entries: 4KB 0, 2MB 0, 4MB 0, 1GB 0
[    2.585233] Spectre V1 : Mitigation: usercopy/swapgs barriers and __user pointer sanitization
[    2.586230] Spectre V2 : Mitigation: Retpolines
[    2.587230] Spectre V2 : Spectre v2 / SpectreRSB: Filling RSB on context switch and VMEXIT
[    2.588230] RETBleed: WARNING: Spectre v2 mitigation leaves CPU vulnerable to RETBleed attacks, data leaks possible!
[    2.589230] RETBleed: Vulnerable
[    2.590230] Speculative Store Bypass: Vulnerable
[    2.591233] MDS: Vulnerable: Clear CPU buffers attempted, no microcode
[    2.592230] MMIO Stale Data: Vulnerable: Clear CPU buffers attempted, no microcode
[    2.593230] SRBDS: Unknown: Dependent on hypervisor status
[    2.594230] GDS: Unknown: Dependent on hypervisor status
[    2.595239] x86/fpu: Supporting XSAVE feature 0x001: 'x87 floating point registers'
[    2.596230] x86/fpu: Supporting XSAVE feature 0x002: 'SSE registers'
[    2.597230] x86/fpu: Supporting XSAVE feature 0x004: 'AVX registers'
[    2.598230] x86/fpu: xstate_offset[2]:  576, xstate_sizes[2]:  256
[    2.599230] x86/fpu: Enabled xstate features 0x7, context size is 832 bytes, using 'compacted' format.
[    2.614865] Freeing SMP alternatives memory: 48K
[    2.615234] pid_max: default: 32768 minimum: 301
[    2.616262] LSM: initializing lsm=lockdown,capability,yama,selinux,bpf,integrity
[    2.617249] Yama: becoming mindful.
[    2.618234] SELinux:  Initializing.
[    2.619250] LSM support for eBPF active
[    2.620259] Mount-cache hash table entries: 8192 (order: 4, 65536 bytes, linear)
[    2.621233] Mountpoint-cache hash table entries: 8192 (order: 4, 65536 bytes, linear)
[    2.623521] smpboot: CPU0: Intel Core Processor (Skylake) (family: 0x6, model: 0x5e, stepping: 0x3)
[    2.624326] RCU Tasks Rude: Setting shift to 3 and lim to 1 rcu_task_cb_adjust=1 rcu_task_cpu_ids=6.
[    2.625246] RCU Tasks Trace: Setting shift to 3 and lim to 1 rcu_task_cb_adjust=1 rcu_task_cpu_ids=6.
[    2.626246] Performance Events: unsupported p6 CPU model 94 no PMU driver, software events only.
[    2.627247] signal: max sigframe size: 1776
[    2.628253] rcu: Hierarchical SRCU implementation.
[    2.629231] rcu: 	Max phase no-delay instances is 400.
[    2.630400] NMI watchdog: Perf NMI watchdog permanently disabled
[    2.631283] smp: Bringing up secondary CPUs ...
[    2.632305] smpboot: x86: Booting SMP configuration:
[    2.633232] .... node  #0, CPUs:      #2 #4 #1 #3 #5
[    2.636405] MDS CPU bug present and SMT on, data leak possible. See https://www.kernel.org/doc/html/latest/admin-guide/hw-vuln/mds.html for more details.
[    2.638231] MMIO Stale Data CPU bug present and SMT on, data leak possible. See https://www.kernel.org/doc/html/latest/admin-guide/hw-vuln/processor_mmio_stale_data.html for more details.
[    2.641541] smp: Brought up 1 node, 6 CPUs
[    2.642231] smpboot: Total of 6 processors activated (26495.97 BogoMIPS)
[    2.648232] node 0 deferred pages initialised in 5ms
[    2.649559] devtmpfs: initialized
[    2.650257] x86/mm: Memory block size: 128MB
[    2.652517] clocksource: jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 1911260446275000 ns
[    2.655236] futex hash table entries: 2048 (order: 5, 131072 bytes, linear)
[    2.656299] pinctrl core: initialized pinctrl subsystem
[    2.658912] NET: Registered PF_NETLINK/PF_ROUTE protocol family
[    2.660313] DMA: preallocated 512 KiB GFP_KERNEL pool for atomic allocations
[    2.662233] DMA: preallocated 512 KiB GFP_KERNEL|GFP_DMA pool for atomic allocations
[    2.664234] DMA: preallocated 512 KiB GFP_KERNEL|GFP_DMA32 pool for atomic allocations
[    2.666239] audit: initializing netlink subsys (disabled)
[    2.668253] audit: type=2000 audit(1787746921.273:1): state=initialized audit_enabled=0 res=1
[    2.668309] thermal_sys: Registered thermal governor 'fair_share'
[    2.670233] thermal_sys: Registered thermal governor 'bang_bang'
[    2.672231] thermal_sys: Registered thermal governor 'step_wise'
[    2.673231] thermal_sys: Registered thermal governor 'user_space'
[    2.675246] cpuidle: using governor menu
[    2.677453] acpiphp: ACPI Hot Plug PCI Controller Driver version: 0.5
[    2.678380] PCI: Using configuration type 1 for base access
[    2.680310] kprobes: kprobe jump-optimization is enabled. All kprobes are optimized if possible.
[    2.683265] HugeTLB: registered 2.00 MiB page size, pre-allocated 0 pages
[    2.685232] HugeTLB: 28 KiB vmemmap can be freed for a 2.00 MiB page
[    2.707409] cryptd: max_cpu_qlen set to 1000
[    2.708296] ACPI: Added _OSI(Module Device)
[    2.710232] ACPI: Added _OSI(Processor Device)
[    2.711231] ACPI: Added _OSI(Processor Aggregator Device)
[    2.712803] ACPI: 1 ACPI AML tables successfully acquired and loaded
[    2.776520] ACPI: _OSC evaluation for CPUs failed, trying _PDC
[    2.778316] ACPI: Interpreter enabled
[    2.779241] ACPI: PM: (supports S0 S3 S4 S5)
[    2.780231] ACPI: Using IOAPIC for interrupt routing
[    2.782245] PCI: Using host bridge windows from ACPI; if necessary, use "pci=nocrs" and report a bug
[    2.784231] PCI: Using E820 reservations for host bridge windows
[    2.786322] ACPI: Enabled 2 GPEs in block 00 to 0F
[    2.789207] ACPI: PCI Root Bridge [PCI0] (domain 0000 [bus 00-ff])
[    2.791234] acpi PNP0A03:00: _OSC: OS supports [ASPM ClockPM Segments MSI EDR HPX-Type3]
[    2.793231] acpi PNP0A03:00: _OSC: not requesting OS control; OS requires [ExtendedConfig ASPM ClockPM MSI]
[    2.795237] acpi PNP0A03:00: fail to add MMCONFIG information, can't access extended configuration space under this bridge
[    2.798477] acpiphp: Slot [3] registered
[    2.799254] acpiphp: Slot [4] registered
[    2.800256] acpiphp: Slot [5] registered
[    2.802260] acpiphp: Slot [6] registered
[    2.803254] acpiphp: Slot [7] registered
[    2.804253] acpiphp: Slot [8] registered
[    2.805253] acpiphp: Slot [9] registered
[    2.806253] acpiphp: Slot [10] registered
[    2.807258] acpiphp: Slot [11] registered
[    2.808253] acpiphp: Slot [12] registered
[    2.809257] acpiphp: Slot [13] registered
[    2.810254] acpiphp: Slot [14] registered
[    2.811254] acpiphp: Slot [15] registered
[    2.813253] acpiphp: Slot [16] registered
[    2.814253] acpiphp: Slot [17] registered
[    2.815253] acpiphp: Slot [18] registered
[    2.816253] acpiphp: Slot [19] registered
[    2.817257] acpiphp: Slot [20] registered
[    2.818253] acpiphp: Slot [21] registered
[    2.819253] acpiphp: Slot [22] registered
[    2.820259] acpiphp: Slot [23] registered
[    2.822253] acpiphp: Slot [24] registered
[    2.823253] acpiphp: Slot [25] registered
[    2.824253] acpiphp: Slot [26] registered
[    2.825257] acpiphp: Slot [27] registered
[    2.826253] acpiphp: Slot [28] registered
[    2.827255] acpiphp: Slot [29] registered
[    2.829253] acpiphp: Slot [30] registered
[    2.830253] acpiphp: Slot [31] registered
[    2.831249] PCI host bridge to bus 0000:00
[    2.832232] pci_bus 0000:00: root bus resource [io  0x0000-0x0cf7 window]
[    2.834232] pci_bus 0000:00: root bus resource [io  0x0d00-0xffff window]
[    2.835232] pci_bus 0000:00: root bus resource [mem 0x000a0000-0x000bffff window]
[    2.837231] pci_bus 0000:00: root bus resource [mem 0xc0000000-0xfebfffff window]
[    2.839233] pci_bus 0000:00: root bus resource [mem 0x140000000-0x1bfffffff window]
[    2.841232] pci_bus 0000:00: root bus resource [bus 00-ff]
[    2.843313] pci 0000:00:00.0: [8086:1237] type 00 class 0x060000
[    2.845526] pci 0000:00:01.0: [8086:7000] type 00 class 0x060100
[    2.848105] pci 0000:00:01.1: [8086:7010] type 00 class 0x010180
[    2.853232] pci 0000:00:01.1: BAR 4 [io  0xc100-0xc10f]
[    2.854301] pci 0000:00:01.1: BAR 0 [io  0x01f0-0x01f7]: legacy IDE quirk
[    2.856231] pci 0000:00:01.1: BAR 1 [io  0x03f6]: legacy IDE quirk
[    2.858231] pci 0000:00:01.1: BAR 2 [io  0x0170-0x0177]: legacy IDE quirk
[    2.859232] pci 0000:00:01.1: BAR 3 [io  0x0376]: legacy IDE quirk
[    2.861473] pci 0000:00:01.3: [8086:7113] type 00 class 0x068000
[    2.863894] pci 0000:00:01.3: quirk: [io  0x0600-0x063f] claimed by PIIX4 ACPI
[    2.865247] pci 0000:00:01.3: quirk: [io  0x0700-0x070f] claimed by PIIX4 SMB
[    2.867634] pci 0000:00:02.0: [1234:1111] type 00 class 0x030000
[    2.872146] pci 0000:00:02.0: BAR 0 [mem 0xfd000000-0xfdffffff pref]
[    2.874261] pci 0000:00:02.0: BAR 2 [mem 0xfebd0000-0xfebd0fff]
[    2.875287] pci 0000:00:02.0: ROM [mem 0xfebc0000-0xfebcffff pref]
[    2.877393] pci 0000:00:02.0: Video device with shadowed ROM at [mem 0x000c0000-0x000dffff]
[    2.880419] pci 0000:00:03.0: [1af4:1009] type 00 class 0x000200
[    2.883758] pci 0000:00:03.0: BAR 0 [io  0xc080-0xc0bf]
[    2.885248] pci 0000:00:03.0: BAR 1 [mem 0xfebd1000-0xfebd1fff]
[    2.887287] pci 0000:00:03.0: BAR 4 [mem 0xfe000000-0xfe003fff 64bit pref]
[    2.890014] pci 0000:00:04.0: [1af4:1009] type 00 class 0x000200
[    2.893247] pci 0000:00:04.0: BAR 0 [io  0xc0c0-0xc0df]
[    2.894247] pci 0000:00:04.0: BAR 1 [mem 0xfebd2000-0xfebd2fff]
[    2.896287] pci 0000:00:04.0: BAR 4 [mem 0xfe004000-0xfe007fff 64bit pref]
[    2.900069] pci 0000:00:05.0: [1af4:1000] type 00 class 0x020000
[    2.902252] pci 0000:00:05.0: BAR 0 [io  0xc0e0-0xc0ff]
[    2.904247] pci 0000:00:05.0: BAR 1 [mem 0xfebd3000-0xfebd3fff]
[    2.905287] pci 0000:00:05.0: BAR 4 [mem 0xfe008000-0xfe00bfff 64bit pref]
[    2.907247] pci 0000:00:05.0: ROM [mem 0xfeb80000-0xfebbffff pref]
[    2.909821] pci 0000:00:06.0: [1af4:1001] type 00 class 0x010000
[    2.914249] pci 0000:00:06.0: BAR 0 [io  0xc000-0xc07f]
[    2.915247] pci 0000:00:06.0: BAR 1 [mem 0xfebd4000-0xfebd4fff]
[    2.917287] pci 0000:00:06.0: BAR 4 [mem 0xfe00c000-0xfe00ffff 64bit pref]
[    2.921316] ACPI: PCI: Interrupt link LNKA configured for IRQ 10
[    2.923232] ACPI: PCI: Interrupt link LNKB configured for IRQ 10
[    2.924365] ACPI: PCI: Interrupt link LNKC configured for IRQ 11
[    2.926364] ACPI: PCI: Interrupt link LNKD configured for IRQ 11
[    2.928304] ACPI: PCI: Interrupt link LNKS configured for IRQ 9
[    2.931246] iommu: Default domain type: Passthrough
[    2.932395] SCSI subsystem initialized
[    2.933293] libata version 3.00 loaded.
[    2.933293] ACPI: bus type USB registered
[    2.935271] usbcore: registered new interface driver usbfs
[    2.936241] usbcore: registered new interface driver hub
[    2.938250] usbcore: registered new device driver usb
[    2.939268] pps_core: LinuxPPS API ver. 1 registered
[    2.940230] pps_core: Software ver. 5.3.6 - Copyright 2005-2007 Rodolfo Giometti <giometti@linux.it>
[    2.943234] PTP clock support registered
[    2.944261] EDAC MC: Ver: 3.0.0
[    2.945542] NetLabel: Initializing
[    2.947231] NetLabel:  domain hash size = 128
[    2.948231] NetLabel:  protocols = UNLABELED CIPSOv4 CALIPSO
[    2.949259] NetLabel:  unlabeled traffic allowed by default
[    2.951236] PCI: Using ACPI for IRQ routing
[    2.952235] PCI: pci_cache_line_size set to 64 bytes
[    2.952507] e820: reserve RAM buffer [mem 0x0009fc00-0x0009ffff]
[    2.952512] e820: reserve RAM buffer [mem 0xbffdd000-0xbfffffff]
[    2.952565] pci 0000:00:02.0: vgaarb: setting as boot VGA device
[    2.953228] pci 0000:00:02.0: vgaarb: bridge control possible
[    2.955233] pci 0000:00:02.0: vgaarb: VGA device added: decodes=io+mem,owns=io+mem,locks=none
[    2.957232] vgaarb: loaded
[    2.958353] hpet0: at MMIO 0xfed00000, IRQs 2, 8, 0
[    2.960231] hpet0: 3 comparators, 64-bit 100.000000 MHz counter
[    2.965241] clocksource: Switched to clocksource kvm-clock
[    2.967762] VFS: Disk quotas dquot_6.6.0
[    2.969028] VFS: Dquot-cache hash table entries: 512 (order 0, 4096 bytes)
[    2.971090] pnp: PnP ACPI init
[    2.972109] pnp 00:02: [dma 2]
[    2.972374] pnp: PnP ACPI: found 6 devices
[    2.980249] clocksource: acpi_pm: mask: 0xffffff max_cycles: 0xffffff, max_idle_ns: 2085701024 ns
[    2.982629] NET: Registered PF_INET protocol family
[    2.984054] IP idents hash table entries: 65536 (order: 7, 524288 bytes, linear)
[    2.986887] tcp_listen_portaddr_hash hash table entries: 2048 (order: 3, 32768 bytes, linear)
[    2.989121] Table-perturb hash table entries: 65536 (order: 6, 262144 bytes, linear)
[    2.991149] TCP established hash table entries: 32768 (order: 6, 262144 bytes, linear)
[    2.993327] TCP bind hash table entries: 32768 (order: 8, 1048576 bytes, linear)
[    2.995623] TCP: Hash tables configured (established 32768 bind 32768)
[    2.997452] MPTCP token hash table entries: 4096 (order: 5, 98304 bytes, linear)
[    2.999412] UDP hash table entries: 2048 (order: 4, 65536 bytes, linear)
[    3.001344] UDP-Lite hash table entries: 2048 (order: 4, 65536 bytes, linear)
[    3.003310] NET: Registered PF_UNIX/PF_LOCAL protocol family
[    3.004843] NET: Registered PF_XDP protocol family
[    3.006192] pci_bus 0000:00: resource 4 [io  0x0000-0x0cf7 window]
[    3.007837] pci_bus 0000:00: resource 5 [io  0x0d00-0xffff window]
[    3.009496] pci_bus 0000:00: resource 6 [mem 0x000a0000-0x000bffff window]
[    3.011316] pci_bus 0000:00: resource 7 [mem 0xc0000000-0xfebfffff window]
[    3.013136] pci_bus 0000:00: resource 8 [mem 0x140000000-0x1bfffffff window]
[    3.015038] pci 0000:00:01.0: PIIX3: Enabling Passive Release
[    3.016615] pci 0000:00:00.0: Limiting direct PCI/PCI transfers
[    3.018468] PCI: CLS 0 bytes, default 64
[    3.019689] PCI-DMA: Using software bounce buffering for IO (SWIOTLB)
[    3.019807] Trying to unpack rootfs image as initramfs...
[    3.021420] software IO TLB: mapped [mem 0x0000000097000000-0x000000009b000000] (64MB)
[    3.021485] clocksource: tsc: mask: 0xffffffffffffffff max_cycles: 0x1fd3b6211b4, max_idle_ns: 440795230313 ns
[    3.038937] Initialise system trusted keyrings
[    3.040269] Key type blacklist registered
[    3.041605] workingset: timestamp_bits=38 max_order=20 bucket_order=0
[    3.043508] zbud: loaded
[    3.044753] SGI XFS with ACLs, security attributes, realtime, scrub, repair, quota, fatal assert, debug enabled
[    3.047816] 9p: Installing v9fs 9p2000 file system support
[    3.049482] MFS module loaded
[    3.051106] integrity: Platform Keyring initialized
[    3.058703] NET: Registered PF_ALG protocol family
[    3.060068] Key type asymmetric registered
[    3.061247] Asymmetric key parser 'x509' registered
[    3.062604] Asymmetric key parser 'pgp' registered
[    3.063964] Block layer SCSI generic (bsg) driver version 0.4 loaded (major 246)
[    3.066108] io scheduler mq-deadline registered
[    3.067409] io scheduler kyber registered
[    3.068578] io scheduler bfq registered
[    3.072554] shpchp: Standard Hot Plug PCI Controller Driver version: 0.4
[    3.074613] input: Power Button as /devices/LNXSYSTM:00/LNXPWRBN:00/input/input0
[    3.076797] ACPI: button: Power Button [PWRF]
[    3.090180] ACPI: \_SB_.LNKC: Enabled at IRQ 11
[    3.108122] ACPI: \_SB_.LNKD: Enabled at IRQ 10
[    3.122970] ACPI: \_SB_.LNKA: Enabled at IRQ 10
[    3.138469] ACPI: \_SB_.LNKB: Enabled at IRQ 11
[    3.141949] Serial: 8250/16550 driver, 4 ports, IRQ sharing enabled
[    3.143911] 00:04: ttyS0 at I/O 0x3f8 (irq = 4, base_baud = 115200) is a 16550A
[    3.146544] Non-volatile memory driver v1.3
[    3.153413] virtio_blk virtio3: 6/0/0 default/read/poll queues
[    3.158004] virtio_blk virtio3: [vda] 83886080 512-byte logical blocks (42.9 GB/40.0 GiB)
[    3.160966]  vda: vda1 vda2
[    3.162094] rdac: device handler registered
[    3.163498] hp_sw: device handler registered
[    3.164741] emc: device handler registered
[    3.166055] alua: device handler registered
[    3.167415] ata_piix 0000:00:01.1: version 2.13
[    3.168623] scsi host0: ata_piix
[    3.169910] scsi host1: ata_piix
[    3.170937] ata1: PATA max MWDMA2 cmd 0x1f0 ctl 0x3f6 bmdma 0xc100 irq 14
[    3.172766] ata2: PATA max MWDMA2 cmd 0x170 ctl 0x376 bmdma 0xc108 irq 15
[    3.177190] e1000: Intel(R) PRO/1000 Network Driver
[    3.178566] e1000: Copyright (c) 1999-2006 Intel Corporation.
[    3.180145] e1000e: Intel(R) PRO/1000 Network Driver
[    3.181512] e1000e: Copyright(c) 1999 - 2015 Intel Corporation.
[    3.183505] i8042: PNP: PS/2 Controller [PNP0303:KBD,PNP0f13:MOU] at 0x60,0x64 irq 1,12
[    3.186640] serio: i8042 KBD port at 0x60,0x64 irq 1
[    3.188021] serio: i8042 AUX port at 0x60,0x64 irq 12
[    3.189525] mousedev: PS/2 mouse device common for all mice
[    3.191204] rtc_cmos 00:05: RTC can wake from S4
[    3.193273] rtc_cmos 00:05: registered as rtc0
[    3.193743] input: AT Translated Set 2 keyboard as /devices/platform/i8042/serio0/input/input1
[    3.194877] rtc_cmos 00:05: setting system clock to 2026-08-26T12:22:01 UTC (1787746921)
[    3.199537] rtc_cmos 00:05: alarms up to one day, y3k, 242 bytes nvram, hpet irqs
[    3.201619] intel_pstate: CPU model not supported
[    3.203404] hid: raw HID events driver (C) Jiri Kosina
[    3.204927] usbcore: registered new interface driver usbhid
[    3.206527] usbhid: USB HID core driver
[    3.207739] drop_monitor: Initializing network drop monitor service
[    3.209831] Initializing XFRM netlink socket
[    3.211126] NET: Registered PF_INET6 protocol family
[    3.213147] Segment Routing with IPv6
[    3.228944] input: VirtualPS/2 VMware VMMouse as /devices/platform/i8042/serio1/input/input4
[    3.229679] In-situ OAM (IOAM) with IPv6
[    3.232824] input: VirtualPS/2 VMware VMMouse as /devices/platform/i8042/serio1/input/input3
[    3.233377] NET: Registered PF_PACKET protocol family
[    3.237165] Bridge firewalling registered
[    3.238659] 9pnet: Installing 9P2000 support
[    3.242339] mpls_gso: MPLS GSO support
[    3.245444] IPI shorthand broadcast: enabled
[    3.246731] AVX2 version of gcm_enc/dec engaged.
[    3.248753] AES CTR mode by8 optimization enabled
[    3.251979] sched_clock: Marking stable (3037001512, 213992517)->(3304977190, -53983161)
[    3.254789] registered taskstats version 1
[    3.271277] Loading compiled-in X.509 certificates
[    3.286039] Loaded X.509 cert 'Build time autogenerated kernel key: 38e78c89bbc8e50360f841a5256d1261e7074a6d'
[    3.288691] Load PGP public keys
[    3.329293] ata2: found unknown device (class 0)
[    3.331620] ata2.00: ATAPI: QEMU DVD-ROM, 2.5+, max UDMA/100
[    3.334850] scsi 1:0:0:0: CD-ROM            QEMU     QEMU DVD-ROM     2.5+ PQ: 0 ANSI: 5
[    3.349744] sd 1:0:0:0: Attached scsi generic sg0 type 5
[    3.956681] Freeing initrd memory: 75092K
[    3.961405] Key type encrypted registered
[    3.962627] ima: IMA RoT initializing tpm
[    3.963800] ima: No RoT found, activating RoT-bypass!
[    3.965244] Loading compiled-in module X.509 certificates
[    3.967132] Loaded X.509 cert 'Build time autogenerated kernel key: 38e78c89bbc8e50360f841a5256d1261e7074a6d'
[    3.969711] ima: Allocated hash algorithm: sha256
[    3.971072] ima: No architecture policies found
[    3.972384] evm: Initialising EVM extended attributes:
[    3.973827] evm: security.selinux
[    3.974830] evm: security.SMACK64 (disabled)
[    3.976075] evm: security.SMACK64EXEC (disabled)
[    3.977394] evm: security.SMACK64TRANSMUTE (disabled)
[    3.978806] evm: security.SMACK64MMAP (disabled)
[    3.980148] evm: security.apparmor
[    3.981176] evm: security.ima
[    3.982095] evm: security.capability
[    3.983159] evm: HMAC attrs: 0x1
[    4.141440] clk: Disabling unused clocks
[    4.143146] integrity: Unable to open file: /etc/keys/x509_ima.der (-2)
[    4.143149] integrity: Unable to open file: /etc/keys/x509_evm.der (-2)
[    4.145882] Freeing unused decrypted memory: 2028K
[    4.148852] Freeing unused kernel image (initmem) memory: 4108K
[    4.150053] Write protecting the kernel read-only data: 28672k
[    4.151443] Freeing unused kernel image (rodata/data gap) memory: 228K
[    4.152704] Run /init as init process
[    4.153457]   with arguments:
[    4.153458]     /init
[    4.153459]   with environment:
[    4.153459]     HOME=/
[    4.153460]     TERM=linux
[    4.160611] systemd[1]: systemd v255-50.oe2403sp3 running in system mode (+PAM +AUDIT +SELINUX -APPARMOR +IMA -SMACK +SECCOMP +GCRYPT +GNUTLS -OPENSSL +ACL +BLKID -CURL -ELFUTILS -FIDO2 +IDN2 -IDN -IPTC +KMOD +LIBCRYPTSETUP +LIBFDISK +PCRE2 -PWQUALITY +P11KIT -QRENCODE -TPM2 +BZIP2 +LZ4 +XZ +ZLIB -ZSTD -BPF_FRAMEWORK +XKBCOMMON +UTMP +SYSVINIT default-hierarchy=legacy)
[    4.165812] systemd[1]: Detected virtualization kvm.
[    4.166745] systemd[1]: Detected architecture x86-64.
[    4.167686] systemd[1]: Running in initrd.
[    4.170143] systemd[1]: No hostname configured, using default hostname.
[    4.171388] systemd[1]: Hostname set to <localhost>.
[    4.240476] systemd[1]: Queued start job for default target Initrd Default Target.
[    4.253468] systemd[1]: Started Dispatch Password Requests to Console Directory Watch.
[    4.256594] systemd[1]: Expecting device /dev/vda2...
[    4.258540] systemd[1]: Reached target Initrd /usr File System.
[    4.261169] systemd[1]: Reached target Path Units.
[    4.263150] systemd[1]: Reached target Slice Units.
[    4.265175] systemd[1]: Reached target Swaps.
[    4.267019] systemd[1]: Reached target Timer Units.
[    4.269130] systemd[1]: Listening on Journal Socket (/dev/log).
[    4.271560] systemd[1]: Listening on Journal Socket.
[    4.273681] systemd[1]: Listening on udev Control Socket.
[    4.276112] systemd[1]: Listening on udev Kernel Socket.
[    4.278321] systemd[1]: Reached target Socket Units.
[    4.292182] systemd[1]: Starting Create List of Static Device Nodes...
[    4.295376] systemd[1]: Started Hardware RNG Entropy Gatherer Daemon.
[    4.299533] systemd[1]: Starting Journal Service...
[    4.302032] systemd[1]: Starting Load Kernel Modules...
[    4.304609] systemd[1]: Starting Create Static Device Nodes in /dev...
[    4.307642] systemd[1]: Starting Virtual Console Setup...
[    4.310086] systemd[1]: Finished Create List of Static Device Nodes.
[    4.321105] systemd[1]: Finished Create Static Device Nodes in /dev.
[    4.322899] systemd[1]: Reached target Preparation for Local File Systems.
[    4.324583] systemd[1]: Reached target Local File Systems.
[    4.325076] systemd-journald[258]: Collecting audit messages is disabled.
[    4.367597] dm_mod: module verification failed: signature and/or required key missing - tainting kernel
[    4.367800] dm_mod: disagrees about version of symbol audit_log_start
[    4.367801] dm_mod: Unknown symbol audit_log_start (err -22)
[    4.399036] systemd[1]: Started Journal Service.
[    4.723787] dm_mod: disagrees about version of symbol audit_log_start
[    4.725319] dm_mod: Unknown symbol audit_log_start (err -22)
[    4.751506] dm_mod: disagrees about version of symbol audit_log_start
[    4.753010] dm_mod: Unknown symbol audit_log_start (err -22)
[    4.890594] virtio_net virtio2 ens5: renamed from eth0
[    5.089211] sr 1:0:0:0: [sr0] scsi3-mmc drive: 4x/4x cd/rw xa/form2 tray
[    5.091001] cdrom: Uniform CD-ROM driver Revision: 3.20
[    5.109131] sr 1:0:0:0: Attached scsi CD-ROM sr0
[    7.142265] EXT4-fs (vda2): mounted filesystem 0ccc83a8-ed16-4e9c-9d3f-63ceb708f8eb r/w with ordered data mode. Quota mode: none.
[    7.438687] systemd-journald[258]: Received SIGTERM from PID 1 (systemd).
[    7.625327] systemd[1]: systemd v255-50.oe2403sp3 running in system mode (+PAM +AUDIT +SELINUX -APPARMOR +IMA -SMACK +SECCOMP +GCRYPT +GNUTLS -OPENSSL +ACL +BLKID -CURL -ELFUTILS -FIDO2 +IDN2 -IDN -IPTC +KMOD +LIBCRYPTSETUP +LIBFDISK +PCRE2 -PWQUALITY +P11KIT -QRENCODE -TPM2 +BZIP2 +LZ4 +XZ +ZLIB -ZSTD -BPF_FRAMEWORK +XKBCOMMON +UTMP +SYSVINIT default-hierarchy=legacy)
[    7.630592] systemd[1]: Detected virtualization kvm.
[    7.631550] systemd[1]: Detected architecture x86-64.
[    7.656413] systemd-rc-local-generator[548]: /etc/rc.d/rc.local is not marked executable, skipping.
[    7.769949] systemd[1]: /usr/lib/systemd/system/dbus.socket:5: ListenStream= references a path below legacy directory /var/run/, updating /var/run/dbus/system_bus_socket \xe2\x86\x92 /run/dbus/system_bus_socket; please update the unit file accordingly.
[    7.805258] systemd[1]: initrd-switch-root.service: Deactivated successfully.
[    7.806694] systemd[1]: Stopped Switch Root.
[    7.809137] systemd[1]: systemd-journald.service: Scheduled restart job, restart counter is at 1.
[    7.810908] systemd[1]: Created slice Slice /system/getty.
[    7.813469] systemd[1]: Created slice Slice /system/serial-getty.
[    7.816063] systemd[1]: Created slice Slice /system/sshd-keygen.
[    7.818605] systemd[1]: Created slice User and Session Slice.
[    7.821050] systemd[1]: Started Dispatch Password Requests to Console Directory Watch.
[    7.824139] systemd[1]: Started Forward Password Requests to Wall Directory Watch.
[    7.827184] systemd[1]: Set up automount Arbitrary Executable File Formats File System Automount Point.
[    7.830623] systemd[1]: Expecting device /dev/disk/by-uuid/D4A1-5A26...
[    7.833010] systemd[1]: Expecting device /dev/ttyS0...
[    7.834944] systemd[1]: Stopped target Switch Root.
[    7.836893] systemd[1]: Stopped target Initrd File Systems.
[    7.839057] systemd[1]: Stopped target Initrd Root File System.
[    7.841752] systemd[1]: Reached target Path Units.
[    7.843722] systemd[1]: Reached target Remote File Systems.
[    7.845937] systemd[1]: Reached target Slice Units.
[    7.847914] systemd[1]: Reached target Swaps.
[    7.850757] systemd[1]: Listening on Process Core Dump Socket.
[    7.853032] systemd[1]: Listening on initctl Compatibility Named Pipe.
[    7.855682] systemd[1]: Listening on udev Control Socket.
[    7.858005] systemd[1]: Listening on udev Kernel Socket.
[    7.871156] systemd[1]: Mounting Huge Pages File System...
[    7.873901] systemd[1]: Mounting POSIX Message Queue File System...
[    7.877402] systemd[1]: Mounting Kernel Debug File System...
[    7.880472] systemd[1]: Mounting Kernel Trace File System...
[    7.883721] systemd[1]: Mounting Temporary Directory /tmp...
[    7.885888] systemd[1]: Create List of Static Device Nodes was skipped because of an unmet condition check (ConditionFileNotEmpty=/lib/modules/6.6.0+/modules.devname).
[    7.888895] systemd[1]: Starting Load Kernel Module configfs...
[    7.892274] systemd[1]: Starting Load Kernel Module drm...
[    7.895279] systemd[1]: Starting Load Kernel Module fuse...
[    7.897851] systemd[1]: systemd-fsck-root.service: Deactivated successfully.
[    7.899246] systemd[1]: Stopped File System Check on Root Device.
[    7.903254] systemd[1]: Starting Journal Service...
[    7.906344] systemd[1]: Load Kernel Modules was skipped because no trigger condition checks were met.
[    7.908655] systemd[1]: Starting Generate network units from Kernel command line...
[    7.912447] systemd[1]: Starting Remount Root and Kernel File Systems...
[    7.916121] systemd[1]: Starting Apply Kernel Variables...
[    7.918225] systemd-journald[563]: Collecting audit messages is disabled.
[    7.920703] systemd[1]: Starting Create Static Device Nodes in /dev gracefully...
[    7.924754] systemd[1]: Starting Coldplug All udev Devices...
[    7.928064] systemd[1]: Started Journal Service.
[    7.934328] EXT4-fs (vda2): re-mounted 0ccc83a8-ed16-4e9c-9d3f-63ceb708f8eb.
[    7.974238] systemd-journald[563]: Received client request to flush runtime journal.
[    8.308817] FAT-fs (vda1): Volume was not properly unmounted. Some data may be corrupt. Please run fsck.
[    9.440205] block vda: the capability attribute has been deprecated.
[  242.442799] smpboot: CPU 2 is now offline
[  242.557105] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  242.776202] smpboot: CPU 4 is now offline
[  242.899038] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  243.118235] smpboot: CPU 3 is now offline
[  243.259087] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  243.479351] smpboot: CPU 5 is now offline
[  243.596044] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  243.822135] smpboot: CPU 2 is now offline
[  243.941049] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  244.164139] smpboot: CPU 2 is now offline
[  244.288047] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  244.509067] smpboot: CPU 2 is now offline
[  244.520381] smpboot: CPU 3 is now offline
[  244.532203] smpboot: CPU 4 is now offline
[  244.541154] smpboot: CPU 5 is now offline
[  244.701107] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  244.723053] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  244.745038] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  244.763083] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  245.087088] smpboot: CPU 5 is now offline
[  245.208089] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  245.430054] smpboot: CPU 3 is now offline
[  245.550091] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  245.776110] smpboot: CPU 4 is now offline
[  245.898094] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  246.121039] smpboot: CPU 5 is now offline
[  246.234042] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  246.461064] smpboot: CPU 4 is now offline
[  246.601109] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  246.824081] smpboot: CPU 4 is now offline
[  246.937040] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  247.157155] smpboot: CPU 5 is now offline
[  247.273042] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  247.498976] smpboot: CPU 5 is now offline
[  247.617046] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  247.840059] smpboot: CPU 2 is now offline
[  247.853046] smpboot: CPU 3 is now offline
[  247.867003] smpboot: CPU 4 is now offline
[  247.875209] smpboot: CPU 5 is now offline
[  248.038081] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  248.056092] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  248.074086] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  248.098097] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  248.419097] smpboot: CPU 4 is now offline
[  248.541048] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  248.761073] smpboot: CPU 2 is now offline
[  248.875053] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  249.103034] smpboot: CPU 2 is now offline
[  249.115452] smpboot: CPU 3 is now offline
[  249.131794] smpboot: CPU 4 is now offline
[  249.139034] smpboot: CPU 5 is now offline
[  249.298115] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  249.320059] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  249.337087] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  249.356088] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  249.677186] smpboot: CPU 2 is now offline
[  249.795096] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  250.051018] smpboot: CPU 5 is now offline
[  250.166043] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  250.386176] smpboot: CPU 5 is now offline
[  250.500061] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  250.725138] smpboot: CPU 2 is now offline
[  250.735024] smpboot: CPU 3 is now offline
[  250.746998] smpboot: CPU 4 is now offline
[  250.754873] smpboot: CPU 5 is now offline
[  250.914035] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  250.932084] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  250.950091] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  250.968036] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  251.287003] smpboot: CPU 5 is now offline
[  251.407094] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  251.631016] smpboot: CPU 4 is now offline
[  251.750126] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  251.972043] smpboot: CPU 4 is now offline
[  252.087038] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  252.308043] smpboot: CPU 4 is now offline
[  252.423039] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  252.642043] smpboot: CPU 3 is now offline
[  252.761090] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  252.980112] smpboot: CPU 4 is now offline
[  253.101073] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  253.330150] smpboot: CPU 2 is now offline
[  253.444096] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  253.662968] smpboot: CPU 2 is now offline
[  253.675051] smpboot: CPU 3 is now offline
[  253.688058] smpboot: CPU 4 is now offline
[  253.694936] smpboot: CPU 5 is now offline
[  253.856048] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  253.874074] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  253.892096] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  253.913052] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  254.240157] smpboot: CPU 2 is now offline
[  254.362042] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  254.591947] smpboot: CPU 4 is now offline
[  254.710039] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  254.931006] smpboot: CPU 2 is now offline
[  254.942048] smpboot: CPU 3 is now offline
[  254.953006] smpboot: CPU 4 is now offline
[  254.960821] smpboot: CPU 5 is now offline
[  255.119042] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  255.141039] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  255.162054] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  255.180035] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  255.500064] smpboot: CPU 2 is now offline
[  255.618044] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  255.837022] smpboot: CPU 4 is now offline
[  255.956041] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  256.174984] smpboot: CPU 2 is now offline
[  256.290040] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  256.516036] smpboot: CPU 4 is now offline
[  256.630044] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  256.852078] smpboot: CPU 5 is now offline
[  256.975046] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  257.194071] smpboot: CPU 2 is now offline
[  257.312045] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  257.537044] smpboot: CPU 5 is now offline
[  257.673049] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  257.896028] smpboot: CPU 5 is now offline
[  258.015085] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  258.241565] smpboot: CPU 2 is now offline
[  258.253966] smpboot: CPU 3 is now offline
[  258.264876] smpboot: CPU 4 is now offline
[  258.270802] smpboot: CPU 5 is now offline
[  258.429083] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  258.446062] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  258.468064] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  258.486046] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  258.804019] smpboot: CPU 3 is now offline
[  258.927099] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  259.154987] smpboot: CPU 2 is now offline
[  259.274048] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  259.495018] smpboot: CPU 3 is now offline
[  259.611039] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  259.842023] smpboot: CPU 3 is now offline
[  259.961052] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  260.180050] smpboot: CPU 2 is now offline
[  260.192028] smpboot: CPU 3 is now offline
[  260.203888] smpboot: CPU 4 is now offline
[  260.211945] smpboot: CPU 5 is now offline
[  260.371041] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  260.390064] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  260.410090] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  260.433093] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  260.755026] smpboot: CPU 4 is now offline
[  260.870084] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  261.091000] smpboot: CPU 5 is now offline
[  261.209037] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  261.428044] smpboot: CPU 3 is now offline
[  261.547088] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  261.774022] smpboot: CPU 4 is now offline
[  261.891088] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  262.114146] smpboot: CPU 4 is now offline
[  262.229099] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  262.448059] smpboot: CPU 4 is now offline
[  262.566045] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  262.791210] smpboot: CPU 2 is now offline
[  262.802083] smpboot: CPU 3 is now offline
[  262.814915] smpboot: CPU 4 is now offline
[  262.822912] smpboot: CPU 5 is now offline
[  262.983044] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  263.004090] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  263.024084] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  263.042039] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  263.363109] smpboot: CPU 5 is now offline
[  263.483087] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  263.701982] smpboot: CPU 4 is now offline
[  263.822082] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  264.044160] smpboot: CPU 5 is now offline
[  264.159044] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  264.382997] smpboot: CPU 2 is now offline
[  264.393955] smpboot: CPU 3 is now offline
[  264.404863] smpboot: CPU 4 is now offline
[  264.410866] smpboot: CPU 5 is now offline
[  264.572092] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  264.592065] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  264.611063] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  264.632058] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  264.961966] smpboot: CPU 2 is now offline
[  265.081139] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  265.308039] smpboot: CPU 4 is now offline
[  265.422058] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  265.642030] smpboot: CPU 2 is now offline
[  265.761048] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  265.984064] smpboot: CPU 3 is now offline
[  266.103100] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  266.321970] smpboot: CPU 2 is now offline
[  266.438044] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  266.663968] smpboot: CPU 4 is now offline
[  266.786052] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  267.011043] smpboot: CPU 5 is now offline
[  267.128197] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  267.346948] smpboot: CPU 5 is now offline
[  267.475158] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  267.697031] smpboot: CPU 2 is now offline
[  267.813069] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  268.034014] smpboot: CPU 2 is now offline
[  268.152098] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  268.375738] smpboot: CPU 2 is now offline
[  268.495174] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  268.716943] smpboot: CPU 5 is now offline
[  268.837072] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  269.060938] smpboot: CPU 4 is now offline
[  269.174065] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  269.393065] smpboot: CPU 2 is now offline
[  269.403185] smpboot: CPU 3 is now offline
[  269.415882] smpboot: CPU 4 is now offline
[  269.423190] smpboot: CPU 5 is now offline
[  269.584080] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  269.603075] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  269.622100] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  269.642082] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  269.967002] smpboot: CPU 3 is now offline
[  270.080045] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  270.299031] smpboot: CPU 5 is now offline
[  270.422143] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  270.641336] smpboot: CPU 2 is now offline
[  270.756120] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  270.983967] smpboot: CPU 5 is now offline
[  271.105139] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  271.331014] smpboot: CPU 2 is now offline
[  271.452106] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  271.675174] smpboot: CPU 3 is now offline
[  271.794098] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  272.017068] smpboot: CPU 2 is now offline
[  272.131137] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  272.355161] smpboot: CPU 5 is now offline
[  272.472098] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  272.693095] smpboot: CPU 5 is now offline
[  272.811125] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  273.032910] smpboot: CPU 2 is now offline
[  273.044950] smpboot: CPU 3 is now offline
[  273.057957] smpboot: CPU 4 is now offline
[  273.065908] smpboot: CPU 5 is now offline
[  273.227068] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  273.247071] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  273.270130] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  273.293077] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  273.621190] smpboot: CPU 5 is now offline
[  273.737097] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  273.957939] smpboot: CPU 2 is now offline
[  273.970915] smpboot: CPU 3 is now offline
[  273.980952] smpboot: CPU 4 is now offline
[  273.990913] smpboot: CPU 5 is now offline
[  274.149064] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  274.172098] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  274.194111] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  274.212108] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  274.532216] smpboot: CPU 4 is now offline
[  274.651066] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  274.871926] smpboot: CPU 3 is now offline
[  274.985097] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  275.205923] smpboot: CPU 2 is now offline
[  275.214980] smpboot: CPU 3 is now offline
[  275.224953] smpboot: CPU 4 is now offline
[  275.235790] smpboot: CPU 5 is now offline
[  275.395092] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  275.415140] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  275.434143] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  275.453131] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  275.772061] smpboot: CPU 3 is now offline
[  275.894054] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  276.112987] smpboot: CPU 5 is now offline
[  276.233071] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  276.453974] smpboot: CPU 2 is now offline
[  276.465240] smpboot: CPU 3 is now offline
[  276.478550] smpboot: CPU 4 is now offline
[  276.486160] smpboot: CPU 5 is now offline
[  276.646090] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  276.667112] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  276.686081] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  276.707128] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  277.027002] smpboot: CPU 4 is now offline
[  277.143105] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  277.363410] smpboot: CPU 5 is now offline
[  277.478093] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  277.698906] smpboot: CPU 2 is now offline
[  277.812099] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  278.036955] smpboot: CPU 3 is now offline
[  278.157099] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  278.377062] smpboot: CPU 2 is now offline
[  278.496452] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  278.716101] smpboot: CPU 2 is now offline
[  278.728105] smpboot: CPU 3 is now offline
[  278.742980] smpboot: CPU 4 is now offline
[  278.750890] smpboot: CPU 5 is now offline
[  278.909143] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  278.924060] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  278.945101] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  278.965087] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  279.289021] smpboot: CPU 2 is now offline
[  279.411109] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  279.632230] smpboot: CPU 3 is now offline
[  279.752154] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  279.973887] smpboot: CPU 2 is now offline
[  280.093100] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  280.316892] smpboot: CPU 4 is now offline
[  280.432148] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  280.659903] smpboot: CPU 2 is now offline
[  280.674188] smpboot: CPU 3 is now offline
[  280.685047] smpboot: CPU 4 is now offline
[  280.693872] smpboot: CPU 5 is now offline
[  280.856097] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  280.875106] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  280.893094] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  280.913110] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  281.238068] smpboot: CPU 3 is now offline
[  281.353096] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  281.574235] smpboot: CPU 2 is now offline
[  281.688097] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  281.908899] smpboot: CPU 5 is now offline
[  282.028047] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  282.260946] smpboot: CPU 4 is now offline
[  282.380096] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  282.602043] smpboot: CPU 2 is now offline
[  282.716098] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  282.939857] smpboot: CPU 2 is now offline
[  283.054153] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  283.278928] smpboot: CPU 2 is now offline
[  283.398055] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  283.619898] smpboot: CPU 3 is now offline
[  283.735099] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  283.954153] smpboot: CPU 2 is now offline
[  284.074122] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  284.300431] smpboot: CPU 4 is now offline
[  284.415059] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  284.640525] smpboot: CPU 2 is now offline
[  284.651131] smpboot: CPU 3 is now offline
[  284.664863] smpboot: CPU 4 is now offline
[  284.671929] smpboot: CPU 5 is now offline
[  284.833069] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  284.851143] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  284.870098] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  284.890140] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  285.209944] smpboot: CPU 5 is now offline
[  285.325145] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  285.549082] smpboot: CPU 3 is now offline
[  285.662082] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  285.884146] smpboot: CPU 4 is now offline
[  286.001102] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  286.222854] smpboot: CPU 5 is now offline
[  286.340097] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  286.563008] smpboot: CPU 5 is now offline
[  286.682094] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  286.906858] smpboot: CPU 2 is now offline
[  287.022103] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  287.245887] smpboot: CPU 2 is now offline
[  287.257871] smpboot: CPU 3 is now offline
[  287.269867] smpboot: CPU 4 is now offline
[  287.277934] smpboot: CPU 5 is now offline
[  287.437098] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  287.457143] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  287.476151] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  287.495145] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  287.817928] smpboot: CPU 5 is now offline
[  287.937131] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  288.155928] smpboot: CPU 2 is now offline
[  288.167881] smpboot: CPU 3 is now offline
[  288.178092] smpboot: CPU 4 is now offline
[  288.187349] smpboot: CPU 5 is now offline
[  288.346090] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  288.365152] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  288.385116] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  288.403089] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  288.725845] smpboot: CPU 4 is now offline
[  288.840104] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  289.067316] smpboot: CPU 2 is now offline
[  289.190098] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  289.411587] smpboot: CPU 3 is now offline
[  289.527095] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  289.748861] smpboot: CPU 2 is now offline
[  289.760275] smpboot: CPU 3 is now offline
[  289.771149] smpboot: CPU 4 is now offline
[  289.780065] smpboot: CPU 5 is now offline
[  289.940084] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  289.959063] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  289.977068] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  289.995165] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  290.322249] smpboot: CPU 3 is now offline
[  290.437139] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  290.658843] smpboot: CPU 2 is now offline
[  290.666949] smpboot: CPU 3 is now offline
[  290.678830] smpboot: CPU 4 is now offline
[  290.685965] smpboot: CPU 5 is now offline
[  290.845064] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  290.864086] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  290.882150] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  290.905180] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  291.224125] smpboot: CPU 2 is now offline
[  291.341099] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  291.560274] smpboot: CPU 3 is now offline
[  291.674068] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  291.893106] smpboot: CPU 2 is now offline
[  292.007102] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  292.229047] smpboot: CPU 2 is now offline
[  292.342075] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  292.565934] smpboot: CPU 2 is now offline
[  292.679104] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  292.902079] smpboot: CPU 2 is now offline
[  293.021090] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  293.242037] smpboot: CPU 4 is now offline
[  293.362124] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  293.583135] smpboot: CPU 3 is now offline
[  293.704152] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  293.922046] smpboot: CPU 2 is now offline
[  294.041109] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  294.261943] smpboot: CPU 2 is now offline
[  294.274826] smpboot: CPU 3 is now offline
[  294.286828] smpboot: CPU 4 is now offline
[  294.296828] smpboot: CPU 5 is now offline
[  294.457083] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  294.480127] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  294.498077] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  294.516139] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  294.838137] smpboot: CPU 3 is now offline
[  294.954084] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  295.177821] smpboot: CPU 2 is now offline
[  295.292083] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  295.516817] smpboot: CPU 4 is now offline
[  295.639112] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  295.860792] smpboot: CPU 2 is now offline
[  295.872792] smpboot: CPU 3 is now offline
[  295.886792] smpboot: CPU 4 is now offline
[  295.894951] smpboot: CPU 5 is now offline
[  296.055152] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  296.073125] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  296.094126] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  296.111148] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  296.430046] smpboot: CPU 5 is now offline
[  296.546126] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  296.765178] smpboot: CPU 2 is now offline
[  296.776022] smpboot: CPU 3 is now offline
[  296.787966] smpboot: CPU 4 is now offline
[  296.795939] smpboot: CPU 5 is now offline
[  296.957105] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  296.975116] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  296.994160] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  297.015121] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  297.341098] smpboot: CPU 2 is now offline
[  297.454128] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  297.677076] smpboot: CPU 5 is now offline
[  297.799072] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  298.021131] smpboot: CPU 2 is now offline
[  298.032055] smpboot: CPU 3 is now offline
[  298.042945] smpboot: CPU 4 is now offline
[  298.059917] smpboot: CPU 5 is now offline
[  298.221070] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  298.240123] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  298.261099] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  298.280106] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  298.607152] smpboot: CPU 3 is now offline
[  298.728105] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  298.947013] smpboot: CPU 2 is now offline
[  299.067175] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  299.288780] smpboot: CPU 3 is now offline
[  299.408056] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  299.639011] smpboot: CPU 2 is now offline
[  299.759118] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  299.981806] smpboot: CPU 5 is now offline
[  300.099066] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  300.319780] smpboot: CPU 2 is now offline
[  300.438088] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  300.657160] smpboot: CPU 4 is now offline
[  300.771086] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  300.994098] smpboot: CPU 2 is now offline
[  301.110098] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  301.332166] smpboot: CPU 5 is now offline
[  301.453081] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  301.677097] smpboot: CPU 2 is now offline
[  301.798138] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  314.563017] smpboot: CPU 5 is now offline
[  314.683148] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  314.908739] smpboot: CPU 4 is now offline
[  315.031060] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  315.250005] smpboot: CPU 5 is now offline
[  315.370111] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  315.594704] smpboot: CPU 2 is now offline
[  315.604921] smpboot: CPU 3 is now offline
[  315.618183] smpboot: CPU 4 is now offline
[  315.626959] smpboot: CPU 5 is now offline
[  315.786133] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  315.801051] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  315.823084] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  315.842082] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  316.162710] smpboot: CPU 5 is now offline
[  316.278104] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  316.500702] smpboot: CPU 5 is now offline
[  316.614090] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  316.839114] smpboot: CPU 3 is now offline
[  316.955100] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  317.179703] smpboot: CPU 5 is now offline
[  317.294077] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  317.513350] smpboot: CPU 2 is now offline
[  317.630223] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  317.851705] smpboot: CPU 5 is now offline
[  317.967093] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  318.188747] smpboot: CPU 2 is now offline
[  318.302110] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  318.521196] smpboot: CPU 2 is now offline
[  318.532137] smpboot: CPU 3 is now offline
[  318.543230] smpboot: CPU 4 is now offline
[  318.551049] smpboot: CPU 5 is now offline
[  318.711115] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  318.729102] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  318.749113] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  318.768092] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  319.092481] smpboot: CPU 5 is now offline
[  319.206083] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  319.425180] smpboot: CPU 4 is now offline
[  319.544136] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  319.765990] smpboot: CPU 4 is now offline
[  319.885053] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  320.109695] smpboot: CPU 2 is now offline
[  320.123693] smpboot: CPU 3 is now offline
[  320.134088] smpboot: CPU 4 is now offline
[  320.142043] smpboot: CPU 5 is now offline
[  320.304100] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  320.322149] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  320.342145] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  320.362141] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  320.680246] smpboot: CPU 5 is now offline
[  320.800160] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  321.024088] smpboot: CPU 2 is now offline
[  321.036068] smpboot: CPU 3 is now offline
[  321.047161] smpboot: CPU 4 is now offline
[  321.056185] smpboot: CPU 5 is now offline
[  321.216117] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  321.235139] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  321.253149] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  321.275086] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  321.602143] smpboot: CPU 4 is now offline
[  321.716108] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  321.942153] smpboot: CPU 5 is now offline
[  322.056081] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  322.282161] smpboot: CPU 3 is now offline
[  322.402090] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  322.624189] smpboot: CPU 2 is now offline
[  322.634059] smpboot: CPU 3 is now offline
[  322.644965] smpboot: CPU 4 is now offline
[  322.650875] smpboot: CPU 5 is now offline
[  322.810165] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  322.826154] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  322.844073] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  322.866044] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  323.191754] smpboot: CPU 3 is now offline
[  323.311067] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  323.537737] smpboot: CPU 5 is now offline
[  323.655078] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  323.879085] smpboot: CPU 4 is now offline
[  323.993079] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  324.217706] smpboot: CPU 2 is now offline
[  324.233665] smpboot: CPU 3 is now offline
[  324.246665] smpboot: CPU 4 is now offline
[  324.253979] smpboot: CPU 5 is now offline
[  324.415088] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  324.435106] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  324.455133] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  324.474086] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  324.795077] smpboot: CPU 5 is now offline
[  324.912153] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  325.137697] smpboot: CPU 2 is now offline
[  325.253075] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  325.474662] smpboot: CPU 2 is now offline
[  325.488630] smpboot: CPU 3 is now offline
[  325.501631] smpboot: CPU 4 is now offline
[  325.510663] smpboot: CPU 5 is now offline
[  325.672109] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  325.690142] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  325.710142] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  325.732032] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  326.060060] smpboot: CPU 3 is now offline
[  326.180116] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  326.400149] smpboot: CPU 2 is now offline
[  326.518160] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  326.739657] smpboot: CPU 3 is now offline
[  326.859107] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  327.080667] smpboot: CPU 4 is now offline
[  327.195157] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  327.418186] smpboot: CPU 2 is now offline
[  327.429971] smpboot: CPU 3 is now offline
[  327.441667] smpboot: CPU 4 is now offline
[  327.448781] smpboot: CPU 5 is now offline
[  327.607112] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  327.623153] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  327.643149] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  327.664056] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  327.984716] smpboot: CPU 5 is now offline
[  328.105100] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  328.333653] smpboot: CPU 5 is now offline
[  328.447070] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  328.674247] smpboot: CPU 4 is now offline
[  328.793087] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  329.012671] smpboot: CPU 5 is now offline
[  329.132112] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  329.351035] smpboot: CPU 2 is now offline
[  329.362175] smpboot: CPU 3 is now offline
[  329.374067] smpboot: CPU 4 is now offline
[  329.382213] smpboot: CPU 5 is now offline
[  329.542109] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  329.560069] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  329.583101] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  329.603147] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  329.923198] smpboot: CPU 4 is now offline
[  330.041153] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  330.260654] smpboot: CPU 4 is now offline
[  330.381086] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  330.603092] smpboot: CPU 5 is now offline
[  330.717160] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  330.937079] smpboot: CPU 5 is now offline
[  331.060108] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  331.282044] smpboot: CPU 2 is now offline
[  331.296155] smpboot: CPU 3 is now offline
[  331.306157] smpboot: CPU 4 is now offline
[  331.314928] smpboot: CPU 5 is now offline
[  331.476107] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  331.495114] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  331.513079] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  331.533140] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  331.854265] smpboot: CPU 5 is now offline
[  331.972118] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  332.199096] smpboot: CPU 4 is now offline
[  332.313155] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  332.536563] smpboot: CPU 2 is now offline
[  332.652073] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  332.874021] smpboot: CPU 3 is now offline
[  332.994098] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  333.217129] smpboot: CPU 2 is now offline
[  333.227004] smpboot: CPU 3 is now offline
[  333.239604] smpboot: CPU 4 is now offline
[  333.247608] smpboot: CPU 5 is now offline
[  333.406164] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  333.424117] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  333.444149] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  333.472108] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  333.791237] smpboot: CPU 4 is now offline
[  333.905144] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  334.130142] smpboot: CPU 2 is now offline
[  334.140079] smpboot: CPU 3 is now offline
[  334.154024] smpboot: CPU 4 is now offline
[  334.162967] smpboot: CPU 5 is now offline
[  334.321141] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  334.336058] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  334.358103] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  334.385107] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  334.709663] smpboot: CPU 5 is now offline
[  334.830174] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  335.055293] smpboot: CPU 5 is now offline
[  335.171073] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  335.391099] smpboot: CPU 4 is now offline
[  335.503082] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  335.731618] smpboot: CPU 3 is now offline
[  335.853062] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  336.080605] smpboot: CPU 2 is now offline
[  336.092009] smpboot: CPU 3 is now offline
[  336.104118] smpboot: CPU 4 is now offline
[  336.111101] smpboot: CPU 5 is now offline
[  336.272112] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  336.291107] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  336.310108] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  336.331156] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  336.657611] smpboot: CPU 3 is now offline
[  336.771154] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  336.991635] smpboot: CPU 5 is now offline
[  337.109104] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  337.331620] smpboot: CPU 4 is now offline
[  337.451120] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  337.670605] smpboot: CPU 2 is now offline
[  337.790159] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  338.012978] smpboot: CPU 3 is now offline
[  338.127872] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  338.348090] smpboot: CPU 4 is now offline
[  338.466169] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  338.686251] smpboot: CPU 4 is now offline
[  338.805104] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  339.024081] smpboot: CPU 4 is now offline
[  339.141154] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  339.361043] smpboot: CPU 2 is now offline
[  339.476075] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  339.699097] smpboot: CPU 2 is now offline
[  339.813105] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  340.034046] smpboot: CPU 3 is now offline
[  340.153135] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  340.374567] smpboot: CPU 2 is now offline
[  340.488105] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  340.707099] smpboot: CPU 2 is now offline
[  340.823109] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  341.048590] smpboot: CPU 4 is now offline
[  341.168107] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  341.391601] smpboot: CPU 4 is now offline
[  341.510100] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  341.729178] smpboot: CPU 2 is now offline
[  341.847103] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  342.066173] smpboot: CPU 4 is now offline
[  342.184119] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  342.406669] smpboot: CPU 2 is now offline
[  342.522115] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  342.742560] smpboot: CPU 2 is now offline
[  342.757592] smpboot: CPU 3 is now offline
[  342.770585] smpboot: CPU 4 is now offline
[  342.781592] smpboot: CPU 5 is now offline
[  342.940116] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  342.959162] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  342.979215] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  342.999169] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  343.320138] smpboot: CPU 5 is now offline
[  343.436054] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  343.655062] smpboot: CPU 3 is now offline
[  343.777075] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  343.999115] smpboot: CPU 2 is now offline
[  344.011003] smpboot: CPU 3 is now offline
[  344.021109] smpboot: CPU 4 is now offline
[  344.029933] smpboot: CPU 5 is now offline
[  344.190107] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  344.211085] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  344.228133] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  344.247121] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  344.571102] smpboot: CPU 4 is now offline
[  344.686072] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  344.905338] smpboot: CPU 5 is now offline
[  345.020111] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  345.241056] smpboot: CPU 5 is now offline
[  345.356112] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  345.583566] smpboot: CPU 2 is now offline
[  345.597580] smpboot: CPU 3 is now offline
[  345.610535] smpboot: CPU 4 is now offline
[  345.619556] smpboot: CPU 5 is now offline
[  345.779161] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  345.797088] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  345.817068] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  345.838147] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  346.164722] smpboot: CPU 3 is now offline
[  346.284101] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  346.510727] smpboot: CPU 5 is now offline
[  346.628089] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  346.848588] smpboot: CPU 5 is now offline
[  346.964102] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  347.186075] smpboot: CPU 4 is now offline
[  347.300100] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  347.519254] smpboot: CPU 5 is now offline
[  347.633112] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  347.857547] smpboot: CPU 4 is now offline
[  347.971076] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  348.192244] smpboot: CPU 2 is now offline
[  348.311078] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  348.532086] smpboot: CPU 2 is now offline
[  348.544066] smpboot: CPU 3 is now offline
[  348.554141] smpboot: CPU 4 is now offline
[  348.561100] smpboot: CPU 5 is now offline
[  348.721078] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  348.744090] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  348.765151] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  348.783149] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  349.104145] smpboot: CPU 5 is now offline
[  349.223090] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  349.444140] smpboot: CPU 2 is now offline
[  349.456115] smpboot: CPU 3 is now offline
[  349.468142] smpboot: CPU 4 is now offline
[  349.475043] smpboot: CPU 5 is now offline
[  349.635150] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  349.653151] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  349.673044] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  349.693139] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  350.022202] smpboot: CPU 5 is now offline
[  350.136113] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  350.355073] smpboot: CPU 3 is now offline
[  350.469114] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  350.693132] smpboot: CPU 2 is now offline
[  350.813074] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  351.034230] smpboot: CPU 2 is now offline
[  351.154119] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  351.380007] smpboot: CPU 2 is now offline
[  351.499080] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  351.718973] smpboot: CPU 2 is now offline
[  351.730977] smpboot: CPU 3 is now offline
[  351.743191] smpboot: CPU 4 is now offline
[  351.751102] smpboot: CPU 5 is now offline
[  351.911087] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  351.930053] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  351.950141] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  351.970137] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  352.290165] smpboot: CPU 4 is now offline
[  352.404109] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  352.631515] smpboot: CPU 2 is now offline
[  352.745108] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  352.964050] smpboot: CPU 5 is now offline
[  353.083103] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  353.303534] smpboot: CPU 4 is now offline
[  353.416091] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  353.638583] smpboot: CPU 3 is now offline
[  353.752112] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  353.973590] smpboot: CPU 3 is now offline
[  354.088163] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  354.318573] smpboot: CPU 3 is now offline
[  354.433086] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  354.661509] smpboot: CPU 4 is now offline
[  354.780046] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  355.004557] smpboot: CPU 3 is now offline
[  355.124113] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  355.349223] smpboot: CPU 5 is now offline
[  355.463112] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  355.717090] smpboot: CPU 3 is now offline
[  355.836110] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  356.055150] smpboot: CPU 2 is now offline
[  356.170113] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  356.389518] smpboot: CPU 3 is now offline
[  356.505073] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  356.725158] smpboot: CPU 2 is now offline
[  356.738090] smpboot: CPU 3 is now offline
[  356.751100] smpboot: CPU 4 is now offline
[  356.760056] smpboot: CPU 5 is now offline
[  356.921119] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  356.939115] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  356.957103] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  356.975111] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  357.298221] smpboot: CPU 5 is now offline
[  357.415097] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  357.636089] smpboot: CPU 4 is now offline
[  357.751118] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  357.977524] smpboot: CPU 5 is now offline
[  358.094079] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  358.324542] smpboot: CPU 3 is now offline
[  358.442074] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  358.662071] smpboot: CPU 4 is now offline
[  358.782079] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  359.003185] smpboot: CPU 5 is now offline
[  359.122074] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  359.346482] smpboot: CPU 2 is now offline
[  359.359087] smpboot: CPU 3 is now offline
[  359.371156] smpboot: CPU 4 is now offline
[  359.378128] smpboot: CPU 5 is now offline
[  359.538137] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  359.553072] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  359.573059] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  359.592113] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  359.910162] smpboot: CPU 4 is now offline
[  360.026092] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  360.251504] smpboot: CPU 3 is now offline
[  360.365061] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  360.584473] smpboot: CPU 2 is now offline
[  360.597531] smpboot: CPU 3 is now offline
[  360.609117] smpboot: CPU 4 is now offline
[  360.618517] smpboot: CPU 5 is now offline
[  360.779105] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  360.797106] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  360.815176] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  360.835109] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  361.160519] smpboot: CPU 5 is now offline
[  361.280242] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  361.502509] smpboot: CPU 4 is now offline
[  361.618104] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  361.841196] smpboot: CPU 4 is now offline
[  361.955109] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  362.175116] smpboot: CPU 5 is now offline
[  362.289093] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  362.514010] smpboot: CPU 2 is now offline
[  362.525516] smpboot: CPU 3 is now offline
[  362.537014] smpboot: CPU 4 is now offline
[  362.545414] smpboot: CPU 5 is now offline
[  362.705106] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  362.725071] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  362.743081] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  362.763151] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  363.090074] smpboot: CPU 5 is now offline
[  363.209152] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  363.429481] smpboot: CPU 2 is now offline
[  363.441152] smpboot: CPU 3 is now offline
[  363.454106] smpboot: CPU 4 is now offline
[  363.460958] smpboot: CPU 5 is now offline
[  363.624144] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  363.642122] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  363.663114] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  363.681044] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  364.001075] smpboot: CPU 4 is now offline
[  364.122138] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  364.345732] smpboot: CPU 4 is now offline
[  364.459073] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  364.682031] smpboot: CPU 5 is now offline
[  364.796107] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  365.021023] smpboot: CPU 2 is now offline
[  365.033120] smpboot: CPU 3 is now offline
[  365.047917] smpboot: CPU 4 is now offline
[  365.055928] smpboot: CPU 5 is now offline
[  365.217082] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  365.234081] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  365.254074] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  365.270128] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  365.591525] smpboot: CPU 2 is now offline
[  365.705049] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  365.960230] smpboot: CPU 5 is now offline
[  366.075081] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  366.302471] smpboot: CPU 2 is now offline
[  366.319456] smpboot: CPU 3 is now offline
[  366.332435] smpboot: CPU 4 is now offline
[  366.341445] smpboot: CPU 5 is now offline
[  366.501108] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  366.521062] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  366.539112] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  366.557104] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  366.880986] smpboot: CPU 3 is now offline
[  366.995091] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  367.218106] smpboot: CPU 2 is now offline
[  367.337115] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  367.557690] smpboot: CPU 2 is now offline
[  367.678044] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  367.898987] smpboot: CPU 5 is now offline
[  368.013105] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  368.234065] smpboot: CPU 2 is now offline
[  368.348051] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  368.570081] smpboot: CPU 3 is now offline
[  368.689168] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  368.909443] smpboot: CPU 4 is now offline
[  369.030058] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  369.249082] smpboot: CPU 4 is now offline
[  369.369101] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  369.593191] smpboot: CPU 5 is now offline
[  369.709294] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  369.938116] smpboot: CPU 5 is now offline
[  370.057076] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  370.284692] smpboot: CPU 2 is now offline
[  370.405100] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  370.625464] smpboot: CPU 5 is now offline
[  370.744089] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  371.001456] smpboot: CPU 5 is now offline
[  371.119148] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  371.340156] smpboot: CPU 2 is now offline
[  371.351916] smpboot: CPU 3 is now offline
[  371.361953] smpboot: CPU 4 is now offline
[  371.368741] smpboot: CPU 5 is now offline
[  371.530097] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  371.548115] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  371.568090] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  371.588101] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  371.914516] smpboot: CPU 3 is now offline
[  372.030102] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  372.257420] smpboot: CPU 5 is now offline
[  372.373076] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  372.597448] smpboot: CPU 3 is now offline
[  372.716110] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  372.938438] smpboot: CPU 3 is now offline
[  373.056085] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  373.276509] smpboot: CPU 4 is now offline
[  373.397108] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  373.618083] smpboot: CPU 5 is now offline
[  373.737079] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  373.959140] smpboot: CPU 3 is now offline
[  374.076076] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  374.297071] smpboot: CPU 3 is now offline
[  374.416125] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  374.641387] smpboot: CPU 5 is now offline
[  374.760117] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  374.983133] smpboot: CPU 2 is now offline
[  374.993923] smpboot: CPU 3 is now offline
[  375.003874] smpboot: CPU 4 is now offline
[  375.011848] smpboot: CPU 5 is now offline
[  375.170066] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  375.185094] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  375.207106] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  375.227104] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  375.546135] smpboot: CPU 2 is now offline
[  375.666110] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  375.884909] smpboot: CPU 4 is now offline
[  376.031115] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  376.258044] smpboot: CPU 2 is now offline
[  376.269922] smpboot: CPU 3 is now offline
[  376.281030] smpboot: CPU 4 is now offline
[  376.288999] smpboot: CPU 5 is now offline
[  376.450031] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  376.470156] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  376.490163] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  376.511106] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  376.830065] smpboot: CPU 4 is now offline
[  376.943049] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  377.168050] smpboot: CPU 4 is now offline
[  377.284073] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  377.507128] smpboot: CPU 4 is now offline
[  377.628102] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  377.850923] smpboot: CPU 3 is now offline
[  377.971056] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  378.192376] smpboot: CPU 4 is now offline
[  378.309075] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  378.530233] smpboot: CPU 4 is now offline
[  378.649035] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  378.872140] smpboot: CPU 2 is now offline
[  378.997106] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  379.217395] smpboot: CPU 3 is now offline
[  379.332074] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  379.551017] smpboot: CPU 3 is now offline
[  379.667136] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  379.893011] smpboot: CPU 3 is now offline
[  380.007128] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  380.229113] smpboot: CPU 2 is now offline
[  380.241139] smpboot: CPU 3 is now offline
[  380.251944] smpboot: CPU 4 is now offline
[  380.258939] smpboot: CPU 5 is now offline
[  380.420125] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  380.436122] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  380.457044] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  380.475033] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  380.800033] smpboot: CPU 4 is now offline
[  380.919113] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  381.141140] smpboot: CPU 4 is now offline
[  381.257044] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  381.477399] smpboot: CPU 3 is now offline
[  381.594070] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  381.817026] smpboot: CPU 2 is now offline
[  381.931077] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  382.154389] smpboot: CPU 2 is now offline
[  382.165396] smpboot: CPU 3 is now offline
[  382.176547] smpboot: CPU 4 is now offline
[  382.183943] smpboot: CPU 5 is now offline
[  382.344041] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  382.363076] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  382.382073] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  382.399080] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  382.721443] smpboot: CPU 4 is now offline
[  382.840047] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  383.060096] smpboot: CPU 2 is now offline
[  383.177113] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  383.398391] smpboot: CPU 5 is now offline
[  383.519077] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  383.745232] smpboot: CPU 4 is now offline
[  383.860112] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  384.085229] smpboot: CPU 3 is now offline
[  384.204083] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  384.425030] smpboot: CPU 5 is now offline
[  384.542117] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  384.762117] smpboot: CPU 3 is now offline
[  384.884106] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  385.105025] smpboot: CPU 2 is now offline
[  385.117048] smpboot: CPU 3 is now offline
[  385.128825] smpboot: CPU 4 is now offline
[  385.136055] smpboot: CPU 5 is now offline
[  385.295132] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  385.316115] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  385.334107] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  385.353096] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  385.674357] smpboot: CPU 4 is now offline
[  385.793108] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  386.017254] smpboot: CPU 5 is now offline
[  386.137165] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  386.357381] smpboot: CPU 2 is now offline
[  386.473073] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  386.697351] smpboot: CPU 2 is now offline
[  386.710325] smpboot: CPU 3 is now offline
[  386.720901] smpboot: CPU 4 is now offline
[  386.730346] smpboot: CPU 5 is now offline
[  386.890095] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  386.908138] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  386.928164] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  386.948146] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  387.129678] ------------[ cut here ]------------
[  387.130591] WARNING: CPU: 0 PID: 5707 at kernel/cgroup/cpuset.c:2195 update_parent_effective_cpumask+0x71b/0x9d0
[  387.132348] Modules linked in: crct10dif_pclmul(E) crc32_pclmul(E) crc32c_intel(E) ghash_clmulni_intel(E) sha512_ssse3(E) sr_mod(E) cdrom(E) serio_raw(E)
[  387.135072] CPU: 0 PID: 5707 Comm: bash Kdump: loaded Tainted: G            E       6.6.0+ #1
[  387.136584] Hardware name: QEMU Standard PC (i440FX + PIIX, 1996), BIOS rel-1.16.0-0-gd239552ce722-prebuilt.qemu.org 04/01/2014
[  387.138490] RIP: 0010:update_parent_effective_cpumask+0x71b/0x9d0
[  387.139558] Code: 01 00 00 00 f7 db e9 8e fb ff ff 85 c0 0f 88 c0 00 00 00 83 e8 01 44 89 f3 45 31 ff 83 f8 01 0f 87 7c fb ff ff e9 37 fc ff ff <0f> 0b e9 a9 fb ff ff 48 8b 95 68 01 00 00 49 8b 7d 08 8b 0d 1d 50
[  387.142583] RSP: 0018:ffffd1d3840bbcf0 EFLAGS: 00010086
[  387.143520] RAX: 0000000000000001 RBX: 0000000000000002 RCX: 0000000000000002
[  387.144739] RDX: 000000000000003f RSI: ffff8ea9cf9cb2e0 RDI: 0000000000000004
[  387.145955] RBP: ffff8ea9cfb79000 R08: ffff8ea9cf9cb2e0 R09: 0000000000000001
[  387.147177] R10: 0000000000000000 R11: 0000000000000000 R12: ffff8ea9d8340400
[  387.148394] R13: ffffd1d3840bbd58 R14: 0000000000000002 R15: 00000000ffffffff
[  387.149615] FS:  00007f6da0922740(0000) GS:ffff8ea9fba00000(0000) knlGS:0000000000000000
[  387.151274] CS:  0010 DS: 0000 ES: 0000 CR0: 0000000080050033
[  387.152327] CR2: 0000563698cde112 CR3: 00000001021de002 CR4: 00000000003706f0
[  387.153581] Call Trace:
[  387.154103]  <TASK>
[  387.154612]  ? update_flag+0xd0/0x180
[  387.155359]  update_prstate+0x33a/0x390
[  387.156081]  sched_partition_write+0xb7/0x180
[  387.156925]  kernfs_fop_write_iter+0x12e/0x210
[  387.157788]  new_sync_write+0xcb/0x170
[  387.158546]  vfs_write+0x1d6/0x260
[  387.159207]  ksys_write+0x63/0xe0
[  387.159845]  do_syscall_64+0x55/0x100
[  387.160590]  entry_SYSCALL_64_after_hwframe+0x78/0xe2
[  387.161546] RIP: 0033:0x7f6da0a1b704
[  387.162242] Code: c7 00 16 00 00 00 b8 ff ff ff ff c3 66 2e 0f 1f 84 00 00 00 00 00 f3 0f 1e fa 80 3d 85 ac 0d 00 00 74 13 b8 01 00 00 00 0f 05 <48> 3d 00 f0 ff ff 77 54 c3 0f 1f 00 48 83 ec 28 48 89 54 24 18 48
[  387.165253] RSP: 002b:00007ffc5f9b5308 EFLAGS: 00000202 ORIG_RAX: 0000000000000001
[  387.166743] RAX: ffffffffffffffda RBX: 0000000000000007 RCX: 00007f6da0a1b704
[  387.167998] RDX: 0000000000000007 RSI: 0000563698cde110 RDI: 0000000000000001
[  387.169328] RBP: 0000563698cde110 R08: 0000000000000073 R09: 0000000000000001
[  387.170783] R10: 0000000000000000 R11: 0000000000000202 R12: 0000000000000007
[  387.172050] R13: 00007f6da0aef5c0 R14: 00007f6da0aecf40 R15: 000056366a6b6790
[  387.173363]  </TASK>
[  387.173839] Kernel panic - not syncing: kernel: panic_on_warn set ...
[  387.175368] CPU: 0 PID: 5707 Comm: bash Kdump: loaded Tainted: G            E       6.6.0+ #1
[  387.176840] Hardware name: QEMU Standard PC (i440FX + PIIX, 1996), BIOS rel-1.16.0-0-gd239552ce722-prebuilt.qemu.org 04/01/2014
[  387.178948] Call Trace:
[  387.179517]  <TASK>
[  387.179973]  dump_stack_lvl+0x32/0x50
[  387.180734]  panic+0x319/0x350
[  387.181396]  ? update_parent_effective_cpumask+0x71b/0x9d0
[  387.182434]  check_panic_on_warn+0x40/0x50
[  387.183247]  __warn+0x89/0x120
[  387.183849]  ? update_parent_effective_cpumask+0x71b/0x9d0
[  387.184889]  report_bug+0x159/0x180
[  387.185569]  ? update_parent_effective_cpumask+0x71b/0x9d0
[  387.186546]  ? update_parent_effective_cpumask+0x71d/0x9d0
[  387.187522]  handle_bug+0x91/0xc0
[  387.188166]  exc_invalid_op+0x13/0x60
[  387.188911]  asm_exc_invalid_op+0x16/0x20
[  387.189676] RIP: 0010:update_parent_effective_cpumask+0x71b/0x9d0
[  387.191075] Code: 01 00 00 00 f7 db e9 8e fb ff ff 85 c0 0f 88 c0 00 00 00 83 e8 01 44 89 f3 45 31 ff 83 f8 01 0f 87 7c fb ff ff e9 37 fc ff ff <0f> 0b e9 a9 fb ff ff 48 8b 95 68 01 00 00 49 8b 7d 08 8b 0d 1d 50
[  387.194165] RSP: 0018:ffffd1d3840bbcf0 EFLAGS: 00010086
[  387.195096] RAX: 0000000000000001 RBX: 0000000000000002 RCX: 0000000000000002
[  387.196322] RDX: 000000000000003f RSI: ffff8ea9cf9cb2e0 RDI: 0000000000000004
[  387.197541] RBP: ffff8ea9cfb79000 R08: ffff8ea9cf9cb2e0 R09: 0000000000000001
[  387.198761] R10: 0000000000000000 R11: 0000000000000000 R12: ffff8ea9d8340400
[  387.199978] R13: ffffd1d3840bbd58 R14: 0000000000000002 R15: 00000000ffffffff
[  387.201206]  ? update_flag+0xd0/0x180
[  387.201904]  update_prstate+0x33a/0x390
[  387.202636]  sched_partition_write+0xb7/0x180
[  387.203440]  kernfs_fop_write_iter+0x12e/0x210
[  387.204256]  new_sync_write+0xcb/0x170
[  387.204962]  vfs_write+0x1d6/0x260
[  387.205619]  ksys_write+0x63/0xe0
[  387.206447]  do_syscall_64+0x55/0x100
[  387.207142]  entry_SYSCALL_64_after_hwframe+0x78/0xe2
[  387.208322] RIP: 0033:0x7f6da0a1b704
[  387.209004] Code: c7 00 16 00 00 00 b8 ff ff ff ff c3 66 2e 0f 1f 84 00 00 00 00 00 f3 0f 1e fa 80 3d 85 ac 0d 00 00 74 13 b8 01 00 00 00 0f 05 <48> 3d 00 f0 ff ff 77 54 c3 0f 1f 00 48 83 ec 28 48 89 54 24 18 48
[  387.212005] RSP: 002b:00007ffc5f9b5308 EFLAGS: 00000202 ORIG_RAX: 0000000000000001
[  387.213293] RAX: ffffffffffffffda RBX: 0000000000000007 RCX: 00007f6da0a1b704
[  387.214504] RDX: 0000000000000007 RSI: 0000563698cde110 RDI: 0000000000000001
[  387.215712] RBP: 0000563698cde110 R08: 0000000000000073 R09: 0000000000000001
[  387.216926] R10: 0000000000000000 R11: 0000000000000202 R12: 0000000000000007
[  387.218140] R13: 00007f6da0aef5c0 R14: 00007f6da0aecf40 R15: 000056366a6b6790
[  387.219363]  </TASK>
[  387.221709] kexec: Bye!
```