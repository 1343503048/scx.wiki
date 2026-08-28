```
[    0.000000] Linux version 6.6.0+ (root@localhost.localdomain) (gcc (GCC) 12.3.1 (openEuler 12.3.1-105.oe2403sp3), GNU ld (GNU Binutils) 2.41) #1 SMP Thu Aug 27 00:50:19 CST 2026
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
[    0.000001] kvm-clock: using sched offset of 364311513 cycles
[    0.000003] clocksource: kvm-clock: mask: 0xffffffffffffffff max_cycles: 0x1cd42e4dffb, max_idle_ns: 881590591483 ns
[    0.000007] tsc: Detected 2207.998 MHz processor
[    0.002166] e820: update [mem 0x00000000-0x00000fff] usable ==> reserved
[    0.002173] e820: remove [mem 0x000a0000-0x000fffff] usable
[    0.002182] last_pfn = 0x140000 max_arch_pfn = 0x400000000
[    0.002205] MTRR map: 4 entries (3 fixed + 1 variable; max 19), built from 8 variable MTRRs
[    0.002209] x86/PAT: Configuration [0-7]: WB  WC  UC- UC  WB  WP  UC- WT  
[    0.002237] last_pfn = 0xbffdd max_arch_pfn = 0x400000000
[    0.010860] found SMP MP-table at [mem 0x000f5b80-0x000f5b8f]
[    0.011524] RAMDISK: [mem 0xbb67b000-0xbffcffff]
[    0.011532] ACPI: Early table checksum verification disabled
[    0.011537] ACPI: RSDP 0x00000000000F5980 000014 (v00 BOCHS )
[    0.011544] ACPI: RSDT 0x00000000BFFE1AEE 000034 (v01 BOCHS  BXPC     00000001 BXPC 00000001)
[    0.011554] ACPI: FACP 0x00000000BFFE197A 000074 (v01 BOCHS  BXPC     00000001 BXPC 00000001)
[    0.011568] ACPI: DSDT 0x00000000BFFE0040 00193A (v01 BOCHS  BXPC     00000001 BXPC 00000001)
[    0.011576] ACPI: FACS 0x00000000BFFE0000 000040
[    0.011590] ACPI: APIC 0x00000000BFFE19EE 0000A0 (v01 BOCHS  BXPC     00000001 BXPC 00000001)
[    0.011598] ACPI: HPET 0x00000000BFFE1A8E 000038 (v01 BOCHS  BXPC     00000001 BXPC 00000001)
[    0.011605] ACPI: WAET 0x00000000BFFE1AC6 000028 (v01 BOCHS  BXPC     00000001 BXPC 00000001)
[    0.011639] ACPI: Reserving FACP table memory at [mem 0xbffe197a-0xbffe19ed]
[    0.011641] ACPI: Reserving DSDT table memory at [mem 0xbffe0040-0xbffe1979]
[    0.011644] ACPI: Reserving FACS table memory at [mem 0xbffe0000-0xbffe003f]
[    0.011645] ACPI: Reserving APIC table memory at [mem 0xbffe19ee-0xbffe1a8d]
[    0.011647] ACPI: Reserving HPET table memory at [mem 0xbffe1a8e-0xbffe1ac5]
[    0.011649] ACPI: Reserving WAET table memory at [mem 0xbffe1ac6-0xbffe1aed]
[    0.012517] No NUMA configuration found
[    0.012520] Faking a node at [mem 0x0000000000000000-0x000000013fffffff]
[    0.012531] NODE_DATA(0) allocated [mem 0x13fff0000-0x13fffcfff]
[    0.012790] Reserving 512MB of memory at 2480MB for crashkernel (System RAM: 4095MB)
[    0.012809] Zone ranges:
[    0.012810]   DMA      [mem 0x0000000000001000-0x0000000000ffffff]
[    0.012813]   DMA32    [mem 0x0000000001000000-0x00000000ffffffff]
[    0.012816]   Normal   [mem 0x0000000100000000-0x000000013fffffff]
[    0.012818]   Device   empty
[    0.012820] Movable zone start for each node
[    0.012822] Early memory node ranges
[    0.012823]   node   0: [mem 0x0000000000001000-0x000000000009efff]
[    0.012825]   node   0: [mem 0x0000000000100000-0x00000000bffdcfff]
[    0.012827]   node   0: [mem 0x0000000100000000-0x000000013fffffff]
[    0.012830] Initmem setup node 0 [mem 0x0000000000001000-0x000000013fffffff]
[    0.012935] On node 0, zone DMA: 1 pages in unavailable ranges
[    0.013136] On node 0, zone DMA: 97 pages in unavailable ranges
[    0.058000] On node 0, zone Normal: 35 pages in unavailable ranges
[    0.302985] kasan: KernelAddressSanitizer initialized
[    0.303822] ACPI: PM-Timer IO Port: 0x608
[    0.303844] ACPI: LAPIC_NMI (acpi_id[0xff] dfl dfl lint[0x1])
[    0.303887] IOAPIC[0]: apic_id 0, version 17, address 0xfec00000, GSI 0-23
[    0.303893] ACPI: INT_SRC_OVR (bus 0 bus_irq 0 global_irq 2 dfl dfl)
[    0.303897] ACPI: INT_SRC_OVR (bus 0 bus_irq 5 global_irq 5 high level)
[    0.303899] ACPI: INT_SRC_OVR (bus 0 bus_irq 9 global_irq 9 high level)
[    0.303901] ACPI: INT_SRC_OVR (bus 0 bus_irq 10 global_irq 10 high level)
[    0.303903] ACPI: INT_SRC_OVR (bus 0 bus_irq 11 global_irq 11 high level)
[    0.303912] ACPI: Using ACPI (MADT) for SMP configuration information
[    0.303915] ACPI: HPET id: 0x8086a201 base: 0xfed00000
[    0.303920] TSC deadline timer available
[    0.303924] CPU topo: Max. logical packages:   1
[    0.303926] CPU topo: Max. logical nodes:      1
[    0.303927] CPU topo: Num. nodes per package:  1
[    0.303931] CPU topo: Max. logical dies:       1
[    0.303932] CPU topo: Max. dies per package:   1
[    0.303937] CPU topo: Max. threads per core:   2
[    0.303939] CPU topo: Num. cores per package:     3
[    0.303940] CPU topo: Num. threads per package:   6
[    0.303941] CPU topo: Allowing 6 present CPUs plus 0 hotplug CPUs
[    0.303963] kvm-guest: APIC: eoi() replaced with kvm_guest_apic_eoi_write()
[    0.303986] PM: hibernation: Registered nosave memory: [mem 0x00000000-0x00000fff]
[    0.303989] PM: hibernation: Registered nosave memory: [mem 0x0009f000-0x000fffff]
[    0.303992] PM: hibernation: Registered nosave memory: [mem 0xbffdd000-0xffffffff]
[    0.303995] [mem 0xc0000000-0xfeffbfff] available for PCI devices
[    0.303997] Booting paravirtualized kernel on KVM
[    0.304000] clocksource: refined-jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 1910969940391419 ns
[    0.314975] setup_percpu: NR_CPUS:8192 nr_cpumask_bits:6 nr_cpu_ids:6 nr_node_ids:1
[    0.318689] percpu: Embedded 82 pages/cpu s299008 r8192 d28672 u524288
[    0.318711] pcpu-alloc: s299008 r8192 d28672 u524288 alloc=1*2097152
[    0.318719] pcpu-alloc: [0] 0 1 2 3 [0] 4 5 - - 
[    0.318803] kvm-guest: PV spinlocks disabled, no host support
[    0.318805] Kernel command line: console=ttyS0 root=/dev/vda2 rw crashkernel=512M systemd.unified_cgroup_hierarchy=1 dynamic_affinity=enable
[    0.318982] random: crng init done
[    0.322881] Dentry cache hash table entries: 524288 (order: 10, 4194304 bytes, linear)
[    0.324449] Inode-cache hash table entries: 262144 (order: 9, 2097152 bytes, linear)
[    0.325010] Fallback order for Node 0: 0 
[    0.325020] Built 1 zonelists, mobility grouping on.  Total pages: 1031901
[    0.325024] Policy zone: Normal
[    0.325027] mem auto-init: stack:off, heap alloc:off, heap free:off
[    0.325031] stackdepot: allocating hash table via alloc_large_system_hash
[    0.330605] stackdepot hash table entries: 1048576 (order: 11, 8388608 bytes, linear)
[    0.330621] software IO TLB: area num 8.
[    0.408066] Memory: 2532572K/4193772K available (28672K kernel code, 12976K rwdata, 12728K rodata, 6916K init, 6588K bss, 1360576K reserved, 0K cma-reserved)
[    0.408666] SLUB: HWalign=64, Order=0-3, MinObjects=0, CPUs=6, Nodes=1
[    0.408720] Kernel/User page tables isolation: enabled
[    0.419650] ftrace: allocating 58078 entries in 228 pages
[    0.419655] ftrace: allocated 228 pages with 4 groups
[    0.422204] rcu: Hierarchical RCU implementation.
[    0.422207] rcu: 	RCU restricting CPUs from NR_CPUS=8192 to nr_cpu_ids=6.
[    0.422211] 	Rude variant of Tasks RCU enabled.
[    0.422212] 	Tracing variant of Tasks RCU enabled.
[    0.422213] rcu: RCU calculated value of scheduler-enlistment delay is 100 jiffies.
[    0.422215] rcu: Adjusting geometry for rcu_fanout_leaf=16, nr_cpu_ids=6
[    0.456377] NR_IRQS: 524544, nr_irqs: 472, preallocated irqs: 16
[    0.456971] rcu: srcu_init: Setting srcu_struct sizes based on contention.
[    0.477653] Console: colour VGA+ 80x25
[    0.477725] printk: console [ttyS0] enabled
[    0.689645] ACPI: Core revision 20230628
[    0.691261] clocksource: hpet: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 19112604467 ns
[    0.693901] APIC: Switch to symmetric I/O mode setup
[    0.695589] x2apic enabled
[    0.696749] APIC: Switched APIC routing to: physical x2apic
[    0.699527] ..TIMER: vector=0x30 apic1=0 pin1=2 apic2=-1 pin2=-1
[    0.701263] clocksource: tsc-early: mask: 0xffffffffffffffff max_cycles: 0x1fd3b6211b4, max_idle_ns: 440795230313 ns
[    0.704127] Calibrating delay loop (skipped) preset value.. 4415.99 BogoMIPS (lpj=2207998)
[    0.705274] Last level iTLB entries: 4KB 0, 2MB 0, 4MB 0
[    0.706126] Last level dTLB entries: 4KB 0, 2MB 0, 4MB 0, 1GB 0
[    0.707131] Spectre V1 : Mitigation: usercopy/swapgs barriers and __user pointer sanitization
[    0.708130] Spectre V2 : Mitigation: Retpolines
[    0.709126] Spectre V2 : Spectre v2 / SpectreRSB: Filling RSB on context switch and VMEXIT
[    0.710127] RETBleed: WARNING: Spectre v2 mitigation leaves CPU vulnerable to RETBleed attacks, data leaks possible!
[    0.711128] RETBleed: Vulnerable
[    0.712126] Speculative Store Bypass: Vulnerable
[    0.713136] MDS: Vulnerable: Clear CPU buffers attempted, no microcode
[    0.714125] MMIO Stale Data: Vulnerable: Clear CPU buffers attempted, no microcode
[    0.715126] SRBDS: Unknown: Dependent on hypervisor status
[    0.716127] GDS: Unknown: Dependent on hypervisor status
[    0.717140] x86/fpu: Supporting XSAVE feature 0x001: 'x87 floating point registers'
[    0.718130] x86/fpu: Supporting XSAVE feature 0x002: 'SSE registers'
[    0.719129] x86/fpu: Supporting XSAVE feature 0x004: 'AVX registers'
[    0.720129] x86/fpu: xstate_offset[2]:  576, xstate_sizes[2]:  256
[    0.721127] x86/fpu: Enabled xstate features 0x7, context size is 832 bytes, using 'compacted' format.
[    0.759511] Freeing SMP alternatives memory: 48K
[    0.760145] pid_max: default: 32768 minimum: 301
[    0.761322] LSM: initializing lsm=lockdown,capability,yama,selinux,bpf,integrity
[    0.763209] Yama: becoming mindful.
[    0.764179] SELinux:  Initializing.
[    0.766415] LSM support for eBPF active
[    0.768408] Mount-cache hash table entries: 8192 (order: 4, 65536 bytes, linear)
[    0.769143] Mountpoint-cache hash table entries: 8192 (order: 4, 65536 bytes, linear)
[    0.773325] smpboot: CPU0: Intel Core Processor (Skylake) (family: 0x6, model: 0x5e, stepping: 0x3)
[    0.775414] RCU Tasks Rude: Setting shift to 3 and lim to 1 rcu_task_cb_adjust=1 rcu_task_cpu_ids=6.
[    0.776285] RCU Tasks Trace: Setting shift to 3 and lim to 1 rcu_task_cb_adjust=1 rcu_task_cpu_ids=6.
[    0.777271] Performance Events: unsupported p6 CPU model 94 no PMU driver, software events only.
[    0.778181] signal: max sigframe size: 1776
[    0.779329] rcu: Hierarchical SRCU implementation.
[    0.780130] rcu: 	Max phase no-delay instances is 400.
[    0.783760] NMI watchdog: Perf NMI watchdog permanently disabled
[    0.784472] smp: Bringing up secondary CPUs ...
[    0.785696] smpboot: x86: Booting SMP configuration:
[    0.786153] .... node  #0, CPUs:      #2 #4 #1 #3 #5
[    0.791302] MDS CPU bug present and SMT on, data leak possible. See https://www.kernel.org/doc/html/latest/admin-guide/hw-vuln/mds.html for more details.
[    0.793133] MMIO Stale Data CPU bug present and SMT on, data leak possible. See https://www.kernel.org/doc/html/latest/admin-guide/hw-vuln/processor_mmio_stale_data.html for more details.
[    0.796285] smp: Brought up 1 node, 6 CPUs
[    0.797130] smpboot: Total of 6 processors activated (26495.97 BogoMIPS)
[    0.801801] node 0 deferred pages initialised in 2ms
[    0.804276] devtmpfs: initialized
[    0.805507] x86/mm: Memory block size: 128MB
[    0.816594] clocksource: jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 1911260446275000 ns
[    0.817141] futex hash table entries: 2048 (order: 5, 131072 bytes, linear)
[    0.818501] pinctrl core: initialized pinctrl subsystem
[    0.821789] NET: Registered PF_NETLINK/PF_ROUTE protocol family
[    0.825066] DMA: preallocated 512 KiB GFP_KERNEL pool for atomic allocations
[    0.826161] DMA: preallocated 512 KiB GFP_KERNEL|GFP_DMA pool for atomic allocations
[    0.829161] DMA: preallocated 512 KiB GFP_KERNEL|GFP_DMA32 pool for atomic allocations
[    0.831228] audit: initializing netlink subsys (disabled)
[    0.834214] audit: type=2000 audit(1787764426.660:1): state=initialized audit_enabled=0 res=1
[    0.834806] thermal_sys: Registered thermal governor 'fair_share'
[    0.836129] thermal_sys: Registered thermal governor 'bang_bang'
[    0.838135] thermal_sys: Registered thermal governor 'step_wise'
[    0.840131] thermal_sys: Registered thermal governor 'user_space'
[    0.842222] cpuidle: using governor menu
[    0.844661] acpiphp: ACPI Hot Plug PCI Controller Driver version: 0.5
[    0.846785] PCI: Using configuration type 1 for base access
[    0.848410] kprobes: kprobe jump-optimization is enabled. All kprobes are optimized if possible.
[    0.852408] HugeTLB: registered 2.00 MiB page size, pre-allocated 0 pages
[    0.854132] HugeTLB: 28 KiB vmemmap can be freed for a 2.00 MiB page
[    0.892449] cryptd: max_cpu_qlen set to 1000
[    0.894661] ACPI: Added _OSI(Module Device)
[    0.896130] ACPI: Added _OSI(Processor Device)
[    0.897130] ACPI: Added _OSI(Processor Aggregator Device)
[    0.939886] ACPI: 1 ACPI AML tables successfully acquired and loaded
[    0.946507] ACPI: _OSC evaluation for CPUs failed, trying _PDC
[    0.953168] ACPI: Interpreter enabled
[    0.954348] ACPI: PM: (supports S0 S3 S4 S5)
[    0.956131] ACPI: Using IOAPIC for interrupt routing
[    0.958245] PCI: Using host bridge windows from ACPI; if necessary, use "pci=nocrs" and report a bug
[    0.960129] PCI: Using E820 reservations for host bridge windows
[    0.963936] ACPI: Enabled 2 GPEs in block 00 to 0F
[    1.026165] ACPI: PCI Root Bridge [PCI0] (domain 0000 [bus 00-ff])
[    1.028157] acpi PNP0A03:00: _OSC: OS supports [ASPM ClockPM Segments MSI EDR HPX-Type3]
[    1.030130] acpi PNP0A03:00: _OSC: not requesting OS control; OS requires [ExtendedConfig ASPM ClockPM MSI]
[    1.033355] acpi PNP0A03:00: fail to add MMCONFIG information, can't access extended configuration space under this bridge
[    1.042130] acpiphp: Slot [3] registered
[    1.043348] acpiphp: Slot [4] registered
[    1.045366] acpiphp: Slot [5] registered
[    1.046353] acpiphp: Slot [6] registered
[    1.047358] acpiphp: Slot [7] registered
[    1.049347] acpiphp: Slot [8] registered
[    1.050336] acpiphp: Slot [9] registered
[    1.051359] acpiphp: Slot [10] registered
[    1.053369] acpiphp: Slot [11] registered
[    1.054345] acpiphp: Slot [12] registered
[    1.056338] acpiphp: Slot [13] registered
[    1.057354] acpiphp: Slot [14] registered
[    1.059349] acpiphp: Slot [15] registered
[    1.060351] acpiphp: Slot [16] registered
[    1.062523] acpiphp: Slot [17] registered
[    1.063495] acpiphp: Slot [18] registered
[    1.065383] acpiphp: Slot [19] registered
[    1.066382] acpiphp: Slot [20] registered
[    1.068536] acpiphp: Slot [21] registered
[    1.070535] acpiphp: Slot [22] registered
[    1.072525] acpiphp: Slot [23] registered
[    1.074553] acpiphp: Slot [24] registered
[    1.076540] acpiphp: Slot [25] registered
[    1.078131] acpiphp: Slot [26] registered
[    1.079546] acpiphp: Slot [27] registered
[    1.081546] acpiphp: Slot [28] registered
[    1.083539] acpiphp: Slot [29] registered
[    1.085523] acpiphp: Slot [30] registered
[    1.087534] acpiphp: Slot [31] registered
[    1.089346] PCI host bridge to bus 0000:00
[    1.091150] pci_bus 0000:00: root bus resource [io  0x0000-0x0cf7 window]
[    1.093147] pci_bus 0000:00: root bus resource [io  0x0d00-0xffff window]
[    1.095150] pci_bus 0000:00: root bus resource [mem 0x000a0000-0x000bffff window]
[    1.098149] pci_bus 0000:00: root bus resource [mem 0xc0000000-0xfebfffff window]
[    1.100147] pci_bus 0000:00: root bus resource [mem 0x140000000-0x1bfffffff window]
[    1.103148] pci_bus 0000:00: root bus resource [bus 00-ff]
[    1.105457] pci 0000:00:00.0: [8086:1237] type 00 class 0x060000
[    1.127129] pci 0000:00:01.0: [8086:7000] type 00 class 0x060100
[    1.131131] pci 0000:00:01.1: [8086:7010] type 00 class 0x010180
[    1.133204] pci 0000:00:01.1: BAR 4 [io  0xc100-0xc10f]
[    1.135225] pci 0000:00:01.1: BAR 0 [io  0x01f0-0x01f7]: legacy IDE quirk
[    1.137132] pci 0000:00:01.1: BAR 1 [io  0x03f6]: legacy IDE quirk
[    1.139130] pci 0000:00:01.1: BAR 2 [io  0x0170-0x0177]: legacy IDE quirk
[    1.140131] pci 0000:00:01.1: BAR 3 [io  0x0376]: legacy IDE quirk
[    1.143128] pci 0000:00:01.3: [8086:7113] type 00 class 0x068000
[    1.145131] pci 0000:00:01.3: quirk: [io  0x0600-0x063f] claimed by PIIX4 ACPI
[    1.147149] pci 0000:00:01.3: quirk: [io  0x0700-0x070f] claimed by PIIX4 SMB
[    1.149821] pci 0000:00:02.0: [1234:1111] type 00 class 0x030000
[    1.154173] pci 0000:00:02.0: BAR 0 [mem 0xfd000000-0xfdffffff pref]
[    1.155179] pci 0000:00:02.0: BAR 2 [mem 0xfebd0000-0xfebd0fff]
[    1.157193] pci 0000:00:02.0: ROM [mem 0xfebc0000-0xfebcffff pref]
[    1.159370] pci 0000:00:02.0: Video device with shadowed ROM at [mem 0x000c0000-0x000dffff]
[    1.180308] pci 0000:00:03.0: [1af4:1009] type 00 class 0x000200
[    1.183145] pci 0000:00:03.0: BAR 0 [io  0xc080-0xc0bf]
[    1.185148] pci 0000:00:03.0: BAR 1 [mem 0xfebd1000-0xfebd1fff]
[    1.186192] pci 0000:00:03.0: BAR 4 [mem 0xfe000000-0xfe003fff 64bit pref]
[    1.207426] pci 0000:00:04.0: [1af4:1009] type 00 class 0x000200
[    1.211153] pci 0000:00:04.0: BAR 0 [io  0xc0c0-0xc0df]
[    1.213146] pci 0000:00:04.0: BAR 1 [mem 0xfebd2000-0xfebd2fff]
[    1.214187] pci 0000:00:04.0: BAR 4 [mem 0xfe004000-0xfe007fff 64bit pref]
[    1.237464] pci 0000:00:05.0: [1af4:1000] type 00 class 0x020000
[    1.240143] pci 0000:00:05.0: BAR 0 [io  0xc0e0-0xc0ff]
[    1.241148] pci 0000:00:05.0: BAR 1 [mem 0xfebd3000-0xfebd3fff]
[    1.243193] pci 0000:00:05.0: BAR 4 [mem 0xfe008000-0xfe00bfff 64bit pref]
[    1.245149] pci 0000:00:05.0: ROM [mem 0xfeb80000-0xfebbffff pref]
[    1.271417] pci 0000:00:06.0: [1af4:1001] type 00 class 0x010000
[    1.276151] pci 0000:00:06.0: BAR 0 [io  0xc000-0xc07f]
[    1.277146] pci 0000:00:06.0: BAR 1 [mem 0xfebd4000-0xfebd4fff]
[    1.279186] pci 0000:00:06.0: BAR 4 [mem 0xfe00c000-0xfe00ffff 64bit pref]
[    1.307441] ACPI: PCI: Interrupt link LNKA configured for IRQ 10
[    1.311128] ACPI: PCI: Interrupt link LNKB configured for IRQ 10
[    1.314950] ACPI: PCI: Interrupt link LNKC configured for IRQ 11
[    1.317976] ACPI: PCI: Interrupt link LNKD configured for IRQ 11
[    1.319844] ACPI: PCI: Interrupt link LNKS configured for IRQ 9
[    1.337157] iommu: Default domain type: Passthrough
[    1.339066] SCSI subsystem initialized
[    1.340225] libata version 3.00 loaded.
[    1.340460] ACPI: bus type USB registered
[    1.342455] usbcore: registered new interface driver usbfs
[    1.344303] usbcore: registered new interface driver hub
[    1.346260] usbcore: registered new device driver usb
[    1.348463] pps_core: LinuxPPS API ver. 1 registered
[    1.350130] pps_core: Software ver. 5.3.6 - Copyright 2005-2007 Rodolfo Giometti <giometti@linux.it>
[    1.353179] PTP clock support registered
[    1.355241] EDAC MC: Ver: 3.0.0
[    1.358122] NetLabel: Initializing
[    1.360127] NetLabel:  domain hash size = 128
[    1.361126] NetLabel:  protocols = UNLABELED CIPSOv4 CALIPSO
[    1.363272] NetLabel:  unlabeled traffic allowed by default
[    1.364127] PCI: Using ACPI for IRQ routing
[    1.366128] PCI: pci_cache_line_size set to 64 bytes
[    1.366402] e820: reserve RAM buffer [mem 0x0009fc00-0x0009ffff]
[    1.366417] e820: reserve RAM buffer [mem 0xbffdd000-0xbfffffff]
[    1.366537] pci 0000:00:02.0: vgaarb: setting as boot VGA device
[    1.367122] pci 0000:00:02.0: vgaarb: bridge control possible
[    1.367122] pci 0000:00:02.0: vgaarb: VGA device added: decodes=io+mem,owns=io+mem,locks=none
[    1.372133] vgaarb: loaded
[    1.373298] hpet0: at MMIO 0xfed00000, IRQs 2, 8, 0
[    1.374126] hpet0: 3 comparators, 64-bit 100.000000 MHz counter
[    1.380319] clocksource: Switched to clocksource kvm-clock
[    1.382815] VFS: Disk quotas dquot_6.6.0
[    1.384031] VFS: Dquot-cache hash table entries: 512 (order 0, 4096 bytes)
[    1.386842] pnp: PnP ACPI init
[    1.388690] pnp 00:02: [dma 2]
[    1.393048] pnp: PnP ACPI: found 6 devices
[    1.413849] clocksource: acpi_pm: mask: 0xffffff max_cycles: 0xffffff, max_idle_ns: 2085701024 ns
[    1.418126] NET: Registered PF_INET protocol family
[    1.419670] IP idents hash table entries: 65536 (order: 7, 524288 bytes, linear)
[    1.423617] tcp_listen_portaddr_hash hash table entries: 2048 (order: 3, 32768 bytes, linear)
[    1.425925] Table-perturb hash table entries: 65536 (order: 6, 262144 bytes, linear)
[    1.428073] TCP established hash table entries: 32768 (order: 6, 262144 bytes, linear)
[    1.431258] TCP bind hash table entries: 32768 (order: 8, 1048576 bytes, linear)
[    1.433638] TCP: Hash tables configured (established 32768 bind 32768)
[    1.435789] MPTCP token hash table entries: 4096 (order: 5, 98304 bytes, linear)
[    1.437906] UDP hash table entries: 2048 (order: 4, 65536 bytes, linear)
[    1.439809] UDP-Lite hash table entries: 2048 (order: 4, 65536 bytes, linear)
[    1.442110] NET: Registered PF_UNIX/PF_LOCAL protocol family
[    1.443787] NET: Registered PF_XDP protocol family
[    1.445247] pci_bus 0000:00: resource 4 [io  0x0000-0x0cf7 window]
[    1.446976] pci_bus 0000:00: resource 5 [io  0x0d00-0xffff window]
[    1.448787] pci_bus 0000:00: resource 6 [mem 0x000a0000-0x000bffff window]
[    1.450700] pci_bus 0000:00: resource 7 [mem 0xc0000000-0xfebfffff window]
[    1.452598] pci_bus 0000:00: resource 8 [mem 0x140000000-0x1bfffffff window]
[    1.454996] pci 0000:00:01.0: PIIX3: Enabling Passive Release
[    1.456652] pci 0000:00:00.0: Limiting direct PCI/PCI transfers
[    1.458473] PCI: CLS 0 bytes, default 64
[    1.459848] PCI-DMA: Using software bounce buffering for IO (SWIOTLB)
[    1.460180] Trying to unpack rootfs image as initramfs...
[    1.461674] software IO TLB: mapped [mem 0x0000000097000000-0x000000009b000000] (64MB)
[    1.465524] clocksource: tsc: mask: 0xffffffffffffffff max_cycles: 0x1fd3b6211b4, max_idle_ns: 440795230313 ns
[    1.481413] Initialise system trusted keyrings
[    1.483190] Key type blacklist registered
[    1.486107] workingset: timestamp_bits=38 max_order=20 bucket_order=0
[    1.488005] zbud: loaded
[    1.490372] SGI XFS with ACLs, security attributes, realtime, scrub, repair, quota, fatal assert, debug enabled
[    1.495572] 9p: Installing v9fs 9p2000 file system support
[    1.498008] MFS module loaded
[    1.500710] integrity: Platform Keyring initialized
[    1.512652] NET: Registered PF_ALG protocol family
[    1.514071] Key type asymmetric registered
[    1.515290] Asymmetric key parser 'x509' registered
[    1.516679] Asymmetric key parser 'pgp' registered
[    1.519026] Block layer SCSI generic (bsg) driver version 0.4 loaded (major 246)
[    1.521369] io scheduler mq-deadline registered
[    1.522705] io scheduler kyber registered
[    1.523950] io scheduler bfq registered
[    1.529642] shpchp: Standard Hot Plug PCI Controller Driver version: 0.4
[    1.532276] input: Power Button as /devices/LNXSYSTM:00/LNXPWRBN:00/input/input0
[    1.534673] ACPI: button: Power Button [PWRF]
[    3.341722] ACPI: \_SB_.LNKC: Enabled at IRQ 11
[    3.994472] Freeing initrd memory: 75092K
[    5.096913] ACPI: \_SB_.LNKD: Enabled at IRQ 10
[    6.808930] ACPI: \_SB_.LNKA: Enabled at IRQ 10
[    8.514106] ACPI: \_SB_.LNKB: Enabled at IRQ 11
[    8.518072] Serial: 8250/16550 driver, 4 ports, IRQ sharing enabled
[    8.520523] 00:04: ttyS0 at I/O 0x3f8 (irq = 4, base_baud = 115200) is a 16550A
[    8.526688] Non-volatile memory driver v1.3
[    8.531242] virtio_blk virtio3: 6/0/0 default/read/poll queues
[    8.539423] virtio_blk virtio3: [vda] 83886080 512-byte logical blocks (42.9 GB/40.0 GiB)
[    8.546177]  vda: vda1 vda2
[    8.548235] rdac: device handler registered
[    8.549833] hp_sw: device handler registered
[    8.551048] emc: device handler registered
[    8.552543] alua: device handler registered
[    8.554225] ata_piix 0000:00:01.1: version 2.13
[    8.557663] scsi host0: ata_piix
[    8.559964] scsi host1: ata_piix
[    8.561413] ata1: PATA max MWDMA2 cmd 0x1f0 ctl 0x3f6 bmdma 0xc100 irq 14
[    8.563218] ata2: PATA max MWDMA2 cmd 0x170 ctl 0x376 bmdma 0xc108 irq 15
[    8.570707] e1000: Intel(R) PRO/1000 Network Driver
[    8.572099] e1000: Copyright (c) 1999-2006 Intel Corporation.
[    8.573790] e1000e: Intel(R) PRO/1000 Network Driver
[    8.575166] e1000e: Copyright(c) 1999 - 2015 Intel Corporation.
[    8.578023] i8042: PNP: PS/2 Controller [PNP0303:KBD,PNP0f13:MOU] at 0x60,0x64 irq 1,12
[    8.581423] serio: i8042 KBD port at 0x60,0x64 irq 1
[    8.582857] serio: i8042 AUX port at 0x60,0x64 irq 12
[    8.584752] mousedev: PS/2 mouse device common for all mice
[    8.586895] rtc_cmos 00:05: RTC can wake from S4
[    8.590085] rtc_cmos 00:05: registered as rtc0
[    8.590277] input: AT Translated Set 2 keyboard as /devices/platform/i8042/serio0/input/input1
[    8.591549] rtc_cmos 00:05: setting system clock to 2026-08-26T17:13:54 UTC (1787764434)
[    8.596083] rtc_cmos 00:05: alarms up to one day, y3k, 242 bytes nvram, hpet irqs
[    8.598152] intel_pstate: CPU model not supported
[    8.602504] hid: raw HID events driver (C) Jiri Kosina
[    8.604458] usbcore: registered new interface driver usbhid
[    8.606018] usbhid: USB HID core driver
[    8.607677] drop_monitor: Initializing network drop monitor service
[    8.609583] Initializing XFRM netlink socket
[    8.610976] NET: Registered PF_INET6 protocol family
[    8.614306] Segment Routing with IPv6
[    8.614653] input: VirtualPS/2 VMware VMMouse as /devices/platform/i8042/serio1/input/input4
[    8.615523] In-situ OAM (IOAM) with IPv6
[    8.619232] input: VirtualPS/2 VMware VMMouse as /devices/platform/i8042/serio1/input/input3
[    8.619263] NET: Registered PF_PACKET protocol family
[    8.623044] Bridge firewalling registered
[    8.624494] 9pnet: Installing 9P2000 support
[    8.629940] mpls_gso: MPLS GSO support
[    8.633351] IPI shorthand broadcast: enabled
[    8.634620] AVX2 version of gcm_enc/dec engaged.
[    8.636200] AES CTR mode by8 optimization enabled
[    8.670046] sched_clock: Marking stable (8427002463, 242139734)->(8752150101, -83007904)
[    8.673558] registered taskstats version 1
[    8.676444] Loading compiled-in X.509 certificates
[    8.707017] Loaded X.509 cert 'Build time autogenerated kernel key: 87fd358b002ba1082b91eefb59c736d48a0d5ff5'
[    8.710118] Load PGP public keys
[    8.722431] ata2: found unknown device (class 0)
[    8.724969] ata2.00: ATAPI: QEMU DVD-ROM, 2.5+, max UDMA/100
[    8.728522] scsi 1:0:0:0: CD-ROM            QEMU     QEMU DVD-ROM     2.5+ PQ: 0 ANSI: 5
[    8.758639] Key type encrypted registered
[    8.759779] scsi 1:0:0:0: Attached scsi generic sg0 type 5
[    8.759925] ima: IMA RoT initializing tpm
[    8.762593] ima: No RoT found, activating RoT-bypass!
[    8.764035] Loading compiled-in module X.509 certificates
[    8.766673] Loaded X.509 cert 'Build time autogenerated kernel key: 87fd358b002ba1082b91eefb59c736d48a0d5ff5'
[    8.769261] ima: Allocated hash algorithm: sha256
[    8.770648] ima: No architecture policies found
[    8.772078] evm: Initialising EVM extended attributes:
[    8.773506] evm: security.selinux
[    8.774498] evm: security.SMACK64 (disabled)
[    8.775715] evm: security.SMACK64EXEC (disabled)
[    8.777012] evm: security.SMACK64TRANSMUTE (disabled)
[    8.778562] evm: security.SMACK64MMAP (disabled)
[    8.779868] evm: security.apparmor
[    8.780890] evm: security.ima
[    8.781802] evm: security.capability
[    8.782860] evm: HMAC attrs: 0x1
[    9.073726] clk: Disabling unused clocks
[    9.075471] integrity: Unable to open file: /etc/keys/x509_ima.der (-2)
[    9.075506] integrity: Unable to open file: /etc/keys/x509_evm.der (-2)
[    9.086924] Freeing unused decrypted memory: 2028K
[    9.090548] Freeing unused kernel image (initmem) memory: 6916K
[    9.091832] Write protecting the kernel read-only data: 43008k
[    9.093993] Freeing unused kernel image (rodata/data gap) memory: 1608K
[    9.095319] Run /init as init process
[    9.096039]   with arguments:
[    9.096042]     /init
[    9.096044]   with environment:
[    9.096045]     HOME=/
[    9.096047]     TERM=linux
[    9.128467] systemd[1]: systemd v255-50.oe2403sp3 running in system mode (+PAM +AUDIT +SELINUX -APPARMOR +IMA -SMACK +SECCOMP +GCRYPT +GNUTLS -OPENSSL +ACL +BLKID -CURL -ELFUTILS -FIDO2 +IDN2 -IDN -IPTC +KMOD +LIBCRYPTSETUP +LIBFDISK +PCRE2 -PWQUALITY +P11KIT -QRENCODE -TPM2 +BZIP2 +LZ4 +XZ +ZLIB -ZSTD -BPF_FRAMEWORK +XKBCOMMON +UTMP +SYSVINIT default-hierarchy=legacy)
[    9.133674] systemd[1]: Detected virtualization kvm.
[    9.134978] systemd[1]: Detected architecture x86-64.
[    9.136307] systemd[1]: Running in initrd.
[    9.139760] systemd[1]: No hostname configured, using default hostname.
[    9.141366] systemd[1]: Hostname set to <localhost>.
[    9.337426] systemd[1]: Queued start job for default target Initrd Default Target.
[    9.354765] systemd[1]: Started Dispatch Password Requests to Console Directory Watch.
[    9.358026] systemd[1]: Expecting device /dev/vda2...
[    9.360025] systemd[1]: Reached target Initrd /usr File System.
[    9.362497] systemd[1]: Reached target Path Units.
[    9.364667] systemd[1]: Reached target Slice Units.
[    9.366768] systemd[1]: Reached target Swaps.
[    9.368714] systemd[1]: Reached target Timer Units.
[    9.371272] systemd[1]: Listening on Journal Socket (/dev/log).
[    9.374309] systemd[1]: Listening on Journal Socket.
[    9.376918] systemd[1]: Listening on udev Control Socket.
[    9.379519] systemd[1]: Listening on udev Kernel Socket.
[    9.382056] systemd[1]: Reached target Socket Units.
[    9.403561] systemd[1]: Starting Create List of Static Device Nodes...
[    9.411239] systemd[1]: Started Hardware RNG Entropy Gatherer Daemon.
[    9.425336] systemd[1]: Starting Journal Service...
[    9.432655] systemd[1]: Starting Load Kernel Modules...
[    9.439373] systemd[1]: Starting Create Static Device Nodes in /dev...
[    9.446577] systemd[1]: Starting Virtual Console Setup...
[    9.452948] systemd[1]: Finished Create List of Static Device Nodes.
[    9.472084] systemd-journald[255]: Collecting audit messages is disabled.
[    9.473680] dm_mod: disagrees about version of symbol module_layout
[    9.481964] systemd[1]: systemd-modules-load.service: Main process exited, code=exited, status=1/FAILURE
[    9.485271] systemd[1]: systemd-modules-load.service: Failed with result 'exit-code'.
[    9.487791] systemd[1]: Failed to start Load Kernel Modules.
[    9.511479] systemd[1]: Starting Apply Kernel Variables...
[    9.527140] systemd[1]: Finished Create Static Device Nodes in /dev.
[    9.530233] systemd[1]: Reached target Preparation for Local File Systems.
[    9.532405] systemd[1]: Reached target Local File Systems.
[    9.534580] systemd[1]: Started Journal Service.
[   10.344405] dm_mod: disagrees about version of symbol module_layout
[   10.369454] dm_mod: disagrees about version of symbol module_layout
[   11.043538] virtio_net virtio2 ens5: renamed from eth0
[   11.071906] serio_raw: disagrees about version of symbol module_layout
[   11.173037] cdrom: disagrees about version of symbol module_layout
[   11.180228] sha512_ssse3: disagrees about version of symbol module_layout
[   11.183568] sha512_ssse3: disagrees about version of symbol module_layout
[   11.192602] sha512_ssse3: disagrees about version of symbol module_layout
[   11.195328] ghash_clmulni_intel: disagrees about version of symbol module_layout
[   11.195642] sha512_ssse3: disagrees about version of symbol module_layout
[   11.198048] crc32c_intel: disagrees about version of symbol module_layout
[   11.200800] sha512_ssse3: disagrees about version of symbol module_layout
[   11.200986] ghash_clmulni_intel: disagrees about version of symbol module_layout
[   11.205537] crc32_pclmul: disagrees about version of symbol module_layout
[   11.206534] sha512_ssse3: disagrees about version of symbol module_layout
[   11.208501] crct10dif_pclmul: disagrees about version of symbol module_layout
[   11.213408] ghash_clmulni_intel: disagrees about version of symbol module_layout
[   11.213983] sha512_ssse3: disagrees about version of symbol module_layout
[   11.216065] crc32c_intel: disagrees about version of symbol module_layout
[   11.218847] sha512_ssse3: disagrees about version of symbol module_layout
[   11.219377] crc32_pclmul: disagrees about version of symbol module_layout
[   11.221789] ghash_clmulni_intel: disagrees about version of symbol module_layout
[   11.222847] crct10dif_pclmul: disagrees about version of symbol module_layout
[   11.224715] crc32c_intel: disagrees about version of symbol module_layout
[   11.227805] crc32_pclmul: disagrees about version of symbol module_layout
[   11.230251] crct10dif_pclmul: disagrees about version of symbol module_layout
[   11.577874] EXT4-fs (vda2): mounted filesystem 0ccc83a8-ed16-4e9c-9d3f-63ceb708f8eb r/w with ordered data mode. Quota mode: none.
[   12.409594] systemd-journald[255]: Received SIGTERM from PID 1 (systemd).
[   12.596750] systemd[1]: systemd v255-50.oe2403sp3 running in system mode (+PAM +AUDIT +SELINUX -APPARMOR +IMA -SMACK +SECCOMP +GCRYPT +GNUTLS -OPENSSL +ACL +BLKID -CURL -ELFUTILS -FIDO2 +IDN2 -IDN -IPTC +KMOD +LIBCRYPTSETUP +LIBFDISK +PCRE2 -PWQUALITY +P11KIT -QRENCODE -TPM2 +BZIP2 +LZ4 +XZ +ZLIB -ZSTD -BPF_FRAMEWORK +XKBCOMMON +UTMP +SYSVINIT default-hierarchy=legacy)
[   12.603613] systemd[1]: Detected virtualization kvm.
[   12.604718] systemd[1]: Detected architecture x86-64.
[   12.663355] systemd-rc-local-generator[518]: /etc/rc.d/rc.local is not marked executable, skipping.
[   12.819633] systemd[1]: /usr/lib/systemd/system/dbus.socket:5: ListenStream= references a path below legacy directory /var/run/, updating /var/run/dbus/system_bus_socket \xe2\x86\x92 /run/dbus/system_bus_socket; please update the unit file accordingly.
[   12.889549] systemd[1]: initrd-switch-root.service: Deactivated successfully.
[   12.891810] systemd[1]: Stopped Switch Root.
[   12.899338] systemd[1]: systemd-journald.service: Scheduled restart job, restart counter is at 1.
[   12.905182] systemd[1]: Created slice Slice /system/getty.
[   12.911470] systemd[1]: Created slice Slice /system/serial-getty.
[   12.917919] systemd[1]: Created slice Slice /system/sshd-keygen.
[   12.922428] systemd[1]: Created slice User and Session Slice.
[   12.925484] systemd[1]: Started Dispatch Password Requests to Console Directory Watch.
[   12.929059] systemd[1]: Started Forward Password Requests to Wall Directory Watch.
[   12.932963] systemd[1]: Set up automount Arbitrary Executable File Formats File System Automount Point.
[   12.936882] systemd[1]: Expecting device /dev/disk/by-uuid/D4A1-5A26...
[   12.940113] systemd[1]: Expecting device /dev/ttyS0...
[   12.943298] systemd[1]: Stopped target Switch Root.
[   12.946287] systemd[1]: Stopped target Initrd File Systems.
[   12.949578] systemd[1]: Stopped target Initrd Root File System.
[   12.953088] systemd[1]: Reached target Path Units.
[   12.955979] systemd[1]: Reached target Remote File Systems.
[   12.958734] systemd[1]: Reached target Slice Units.
[   12.961024] systemd[1]: Reached target Swaps.
[   12.965139] systemd[1]: Listening on Process Core Dump Socket.
[   12.968174] systemd[1]: Listening on initctl Compatibility Named Pipe.
[   12.971702] systemd[1]: Listening on udev Control Socket.
[   12.974780] systemd[1]: Listening on udev Kernel Socket.
[   12.991339] systemd[1]: Mounting Huge Pages File System...
[   12.998342] systemd[1]: Mounting POSIX Message Queue File System...
[   13.003963] systemd[1]: Mounting Kernel Debug File System...
[   13.009486] systemd[1]: Mounting Kernel Trace File System...
[   13.015763] systemd[1]: Mounting Temporary Directory /tmp...
[   13.018427] systemd[1]: Create List of Static Device Nodes was skipped because of an unmet condition check (ConditionFileNotEmpty=/lib/modules/6.6.0+/modules.devname).
[   13.025332] systemd[1]: Starting Load Kernel Module configfs...
[   13.030931] systemd[1]: Starting Load Kernel Module drm...
[   13.036213] systemd[1]: Starting Load Kernel Module fuse...
[   13.038771] systemd[1]: systemd-fsck-root.service: Deactivated successfully.
[   13.040309] systemd[1]: Stopped File System Check on Root Device.
[   13.053119] systemd[1]: Starting Journal Service...
[   13.057479] systemd[1]: Load Kernel Modules was skipped because no trigger condition checks were met.
[   13.062305] systemd[1]: Starting Generate network units from Kernel command line...
[   13.067832] systemd[1]: Starting Remount Root and Kernel File Systems...
[   13.073386] systemd[1]: Starting Apply Kernel Variables...
[   13.078559] systemd[1]: Starting Create Static Device Nodes in /dev gracefully...
[   13.087567] systemd[1]: Starting Coldplug All udev Devices...
[   13.094020] systemd[1]: Mounted Huge Pages File System.
[   13.097891] systemd[1]: Mounted POSIX Message Queue File System.
[   13.099353] systemd-journald[534]: Collecting audit messages is disabled.
[   13.104276] systemd[1]: Mounted Kernel Debug File System.
[   13.107710] systemd[1]: Mounted Kernel Trace File System.
[   13.108006] EXT4-fs (vda2): re-mounted 0ccc83a8-ed16-4e9c-9d3f-63ceb708f8eb.
[   13.113786] systemd[1]: Started Journal Service.
[   13.210368] systemd-journald[534]: Received client request to flush runtime journal.
[   13.647052] FAT-fs (vda1): Volume was not properly unmounted. Some data may be corrupt. Please run fsck.
[   15.252028] block vda: the capability attribute has been deprecated.
[   70.034586] smpboot: CPU 5 is now offline
[   70.097459] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   70.187552] smpboot: CPU 5 is now offline
[   70.246957] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   70.332109] smpboot: CPU 2 is now offline
[   70.350846] smpboot: CPU 3 is now offline
[   70.361065] smpboot: CPU 4 is now offline
[   70.378838] smpboot: CPU 5 is now offline
[   70.477291] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   70.503370] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   70.520340] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   70.539510] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   70.676462] smpboot: CPU 3 is now offline
[   70.731128] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   70.798498] process 1497 (cpu_sim) no longer affine to cpu2
[   70.811688] smpboot: CPU 2 is now offline
[   70.825377] smpboot: CPU 3 is now offline
[   70.831768] process 1545 (cpu_sim) no longer affine to cpu4
[   70.838024] smpboot: CPU 4 is now offline
[   70.843184] process 1545 (cpu_sim) no longer affine to cpu5
[   70.843205] process 1497 (cpu_sim) no longer affine to cpu5
[   70.860469] smpboot: CPU 5 is now offline
[   70.961309] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   70.984476] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   71.002372] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   71.021369] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   71.148921] smpboot: CPU 5 is now offline
[   71.194429] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   71.275507] smpboot: CPU 2 is now offline
[   71.286994] smpboot: CPU 3 is now offline
[   71.305158] process 1545 (cpu_sim) no longer affine to cpu4
[   71.305174] process 1497 (cpu_sim) no longer affine to cpu4
[   71.315873] smpboot: CPU 4 is now offline
[   71.320162] process 1545 (cpu_sim) no longer affine to cpu5
[   71.320251] process 1497 (cpu_sim) no longer affine to cpu5
[   71.334872] smpboot: CPU 5 is now offline
[   71.431350] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   71.465334] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   71.492857] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   71.520313] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   71.652409] smpboot: CPU 4 is now offline
[   71.706513] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   71.784403] process 1497 (cpu_sim) no longer affine to cpu2
[   71.793871] smpboot: CPU 2 is now offline
[   71.809161] smpboot: CPU 3 is now offline
[   71.829667] smpboot: CPU 4 is now offline
[   71.837160] process 1545 (cpu_sim) no longer affine to cpu5
[   71.849265] smpboot: CPU 5 is now offline
[   71.967296] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   71.989453] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   72.009520] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   72.029523] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   72.157755] smpboot: CPU 2 is now offline
[   72.208479] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   72.304570] smpboot: CPU 5 is now offline
[   72.362415] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   72.457484] smpboot: CPU 5 is now offline
[   72.528625] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   72.616192] smpboot: CPU 2 is now offline
[   72.638700] smpboot: CPU 3 is now offline
[   72.665505] smpboot: CPU 4 is now offline
[   72.688989] smpboot: CPU 5 is now offline
[   72.789508] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   72.817384] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   72.843996] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   72.864336] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   72.998166] smpboot: CPU 2 is now offline
[   73.054360] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   73.141630] smpboot: CPU 2 is now offline
[   73.161281] smpboot: CPU 3 is now offline
[   73.177450] smpboot: CPU 4 is now offline
[   73.202649] smpboot: CPU 5 is now offline
[   73.299027] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   73.326584] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   73.342409] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   73.363426] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   73.498531] smpboot: CPU 4 is now offline
[   73.551542] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   73.636734] smpboot: CPU 2 is now offline
[   73.659456] smpboot: CPU 3 is now offline
[   73.671274] smpboot: CPU 4 is now offline
[   73.693077] smpboot: CPU 5 is now offline
[   73.789766] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   73.811361] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   73.829336] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   73.847475] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   73.983271] smpboot: CPU 2 is now offline
[   74.039385] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   74.132567] smpboot: CPU 2 is now offline
[   74.148244] smpboot: CPU 3 is now offline
[   74.163422] smpboot: CPU 4 is now offline
[   74.192810] smpboot: CPU 5 is now offline
[   74.294013] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   74.318561] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   74.338352] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   74.362425] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   74.496427] smpboot: CPU 5 is now offline
[   74.545404] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   74.631326] smpboot: CPU 2 is now offline
[   74.650652] smpboot: CPU 3 is now offline
[   74.660076] smpboot: CPU 4 is now offline
[   74.673400] smpboot: CPU 5 is now offline
[   74.779300] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   74.800372] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   74.820386] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   74.841412] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   74.973444] smpboot: CPU 2 is now offline
[   75.030332] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   75.114453] smpboot: CPU 4 is now offline
[   75.160366] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   75.246449] smpboot: CPU 2 is now offline
[   75.270938] smpboot: CPU 3 is now offline
[   75.292262] smpboot: CPU 4 is now offline
[   75.311673] smpboot: CPU 5 is now offline
[   75.420115] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   75.442374] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   75.470418] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   75.494498] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   75.632464] smpboot: CPU 5 is now offline
[   75.688411] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   75.790454] smpboot: CPU 2 is now offline
[   75.804420] smpboot: CPU 3 is now offline
[   75.807509] select_fallback_rq: 30 callbacks suppressed
[   75.807515] process 1545 (cpu_sim) no longer affine to cpu4
[   75.821970] smpboot: CPU 4 is now offline
[   75.824475] process 1497 (cpu_sim) no longer affine to cpu5
[   75.836577] smpboot: CPU 5 is now offline
[   75.954562] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   75.979376] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   75.995362] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   76.012495] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   76.150462] smpboot: CPU 4 is now offline
[   76.203497] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   76.287245] smpboot: CPU 2 is now offline
[   76.338482] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   76.419968] smpboot: CPU 2 is now offline
[   76.433186] process 1497 (cpu_sim) no longer affine to cpu3
[   76.451429] smpboot: CPU 3 is now offline
[   76.468080] smpboot: CPU 4 is now offline
[   76.479165] process 1497 (cpu_sim) no longer affine to cpu5
[   76.479180] process 1545 (cpu_sim) no longer affine to cpu5
[   76.494429] smpboot: CPU 5 is now offline
[   76.597016] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   76.619365] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   76.643565] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   76.666373] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   76.801447] smpboot: CPU 4 is now offline
[   76.856535] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   76.939928] smpboot: CPU 2 is now offline
[   76.944169] process 1497 (cpu_sim) no longer affine to cpu3
[   76.955414] smpboot: CPU 3 is now offline
[   76.971332] smpboot: CPU 4 is now offline
[   76.982179] process 1545 (cpu_sim) no longer affine to cpu5
[   76.982199] process 1497 (cpu_sim) no longer affine to cpu5
[   76.998228] smpboot: CPU 5 is now offline
[   77.107867] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   77.128544] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   77.159391] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   77.186457] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   77.305306] process 1545 (cpu_sim) no longer affine to cpu5
[   77.315418] smpboot: CPU 5 is now offline
[   77.367463] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   77.456433] smpboot: CPU 2 is now offline
[   77.469255] smpboot: CPU 3 is now offline
[   77.476165] process 1497 (cpu_sim) no longer affine to cpu4
[   77.485673] smpboot: CPU 4 is now offline
[   77.508278] smpboot: CPU 5 is now offline
[   77.612290] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   77.634387] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   77.659973] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   77.686442] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   77.819929] smpboot: CPU 3 is now offline
[   77.872309] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   77.952421] smpboot: CPU 3 is now offline
[   78.003421] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   78.090568] smpboot: CPU 3 is now offline
[   78.145368] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   78.230906] smpboot: CPU 2 is now offline
[   78.245294] smpboot: CPU 3 is now offline
[   78.256413] smpboot: CPU 4 is now offline
[   78.272405] smpboot: CPU 5 is now offline
[   78.373349] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   78.399373] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   78.423358] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   78.449425] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   78.579308] smpboot: CPU 2 is now offline
[   78.632009] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   78.723400] smpboot: CPU 5 is now offline
[   78.772430] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   78.862399] smpboot: CPU 2 is now offline
[   78.876049] smpboot: CPU 3 is now offline
[   78.889889] smpboot: CPU 4 is now offline
[   78.903124] smpboot: CPU 5 is now offline
[   79.012246] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   79.043328] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   79.070395] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   79.096556] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   79.229511] smpboot: CPU 2 is now offline
[   79.316378] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   79.397029] smpboot: CPU 5 is now offline
[   79.447366] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   79.532898] smpboot: CPU 4 is now offline
[   79.587462] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   79.674823] smpboot: CPU 5 is now offline
[   79.721359] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   79.808627] smpboot: CPU 5 is now offline
[   79.857437] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   79.943438] smpboot: CPU 2 is now offline
[   79.962286] smpboot: CPU 3 is now offline
[   79.983640] smpboot: CPU 4 is now offline
[   80.002558] smpboot: CPU 5 is now offline
[   80.099300] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   80.120694] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   80.139359] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   80.156465] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   80.300423] smpboot: CPU 4 is now offline
[   80.350350] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   80.429349] smpboot: CPU 2 is now offline
[   80.442574] smpboot: CPU 3 is now offline
[   80.458354] smpboot: CPU 4 is now offline
[   80.487455] smpboot: CPU 5 is now offline
[   80.590364] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   80.612639] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   80.647776] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   80.678089] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   80.812588] smpboot: CPU 2 is now offline
[   80.863442] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   80.948680] smpboot: CPU 2 is now offline
[   80.968393] smpboot: CPU 3 is now offline
[   80.988402] smpboot: CPU 4 is now offline
[   80.990949] select_fallback_rq: 23 callbacks suppressed
[   80.990952] process 1497 (cpu_sim) no longer affine to cpu5
[   80.990965] process 1545 (cpu_sim) no longer affine to cpu5
[   81.004150] smpboot: CPU 5 is now offline
[   81.109075] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   81.129301] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   81.152325] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   81.186369] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   81.321547] smpboot: CPU 4 is now offline
[   81.375307] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   81.456031] smpboot: CPU 4 is now offline
[   81.511602] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   81.598978] smpboot: CPU 4 is now offline
[   81.648447] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   81.719077] process 1545 (cpu_sim) no longer affine to cpu2
[   81.729879] smpboot: CPU 2 is now offline
[   81.743951] smpboot: CPU 3 is now offline
[   81.761359] smpboot: CPU 4 is now offline
[   81.770168] process 1497 (cpu_sim) no longer affine to cpu5
[   81.772527] process 1545 (cpu_sim) no longer affine to cpu5
[   81.782595] smpboot: CPU 5 is now offline
[   81.885962] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   81.909433] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   81.926564] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   81.948361] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   82.080521] smpboot: CPU 2 is now offline
[   82.125463] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   82.205315] smpboot: CPU 2 is now offline
[   82.208916] process 1545 (cpu_sim) no longer affine to cpu3
[   82.219619] smpboot: CPU 3 is now offline
[   82.239647] smpboot: CPU 4 is now offline
[   82.249430] process 1497 (cpu_sim) no longer affine to cpu5
[   82.251410] process 1545 (cpu_sim) no longer affine to cpu5
[   82.263002] smpboot: CPU 5 is now offline
[   82.365284] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   82.389888] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   82.414115] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   82.441370] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   82.567353] process 1497 (cpu_sim) no longer affine to cpu4
[   82.572836] smpboot: CPU 4 is now offline
[   82.626308] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   82.700999] process 1497 (cpu_sim) no longer affine to cpu2
[   82.713691] smpboot: CPU 2 is now offline
[   82.769372] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   82.856597] smpboot: CPU 5 is now offline
[   82.910374] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   82.997425] smpboot: CPU 2 is now offline
[   83.016392] smpboot: CPU 3 is now offline
[   83.032290] smpboot: CPU 4 is now offline
[   83.057153] smpboot: CPU 5 is now offline
[   83.161527] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   83.186477] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   83.206341] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   83.237478] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   83.373398] smpboot: CPU 3 is now offline
[   83.429115] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   83.519516] smpboot: CPU 3 is now offline
[   83.566392] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   83.649408] smpboot: CPU 2 is now offline
[   83.666586] smpboot: CPU 3 is now offline
[   83.686427] smpboot: CPU 4 is now offline
[   83.706774] smpboot: CPU 5 is now offline
[   83.806534] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   83.827400] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   83.854438] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   83.877671] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   84.015683] smpboot: CPU 5 is now offline
[   84.071556] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   84.154486] smpboot: CPU 2 is now offline
[   84.174337] smpboot: CPU 3 is now offline
[   84.184262] smpboot: CPU 4 is now offline
[   84.206295] smpboot: CPU 5 is now offline
[   84.306451] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   84.362260] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   84.393888] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   84.428482] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   84.572605] smpboot: CPU 3 is now offline
[   84.626218] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   84.712728] smpboot: CPU 4 is now offline
[   84.762553] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   84.846552] smpboot: CPU 2 is now offline
[   84.906479] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   84.993014] smpboot: CPU 2 is now offline
[   85.043430] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   85.130374] smpboot: CPU 2 is now offline
[   85.141845] smpboot: CPU 3 is now offline
[   85.162041] smpboot: CPU 4 is now offline
[   85.182284] smpboot: CPU 5 is now offline
[   85.278207] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   85.310496] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   85.333412] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   85.358440] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   85.491786] smpboot: CPU 5 is now offline
[   85.546503] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   85.629709] smpboot: CPU 2 is now offline
[   85.645829] smpboot: CPU 3 is now offline
[   85.664369] smpboot: CPU 4 is now offline
[   85.692377] smpboot: CPU 5 is now offline
[   85.791339] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   85.812700] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   85.830373] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   85.855627] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   85.986714] smpboot: CPU 2 is now offline
[   86.040354] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   86.112159] select_fallback_rq: 19 callbacks suppressed
[   86.112171] process 1497 (cpu_sim) no longer affine to cpu2
[   86.112188] process 1545 (cpu_sim) no longer affine to cpu2
[   86.132755] smpboot: CPU 2 is now offline
[   86.148311] smpboot: CPU 3 is now offline
[   86.164185] smpboot: CPU 4 is now offline
[   86.166160] process 1545 (cpu_sim) no longer affine to cpu5
[   86.166333] process 1497 (cpu_sim) no longer affine to cpu5
[   86.178200] smpboot: CPU 5 is now offline
[   86.277705] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   86.301621] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   86.329415] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   86.356384] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   86.494566] smpboot: CPU 5 is now offline
[   86.541391] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   86.625962] smpboot: CPU 4 is now offline
[   86.676537] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   86.753897] smpboot: CPU 2 is now offline
[   86.758175] process 1545 (cpu_sim) no longer affine to cpu3
[   86.768831] smpboot: CPU 3 is now offline
[   86.773194] process 1497 (cpu_sim) no longer affine to cpu4
[   86.785918] smpboot: CPU 4 is now offline
[   86.798157] process 1497 (cpu_sim) no longer affine to cpu5
[   86.798310] process 1545 (cpu_sim) no longer affine to cpu5
[   86.813372] smpboot: CPU 5 is now offline
[   86.916296] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   86.934375] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   86.963001] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   86.991671] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   87.118934] process 1545 (cpu_sim) no longer affine to cpu2
[   87.132337] smpboot: CPU 2 is now offline
[   87.186685] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   87.267281] smpboot: CPU 4 is now offline
[   87.318523] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   87.397911] smpboot: CPU 2 is now offline
[   87.413394] smpboot: CPU 3 is now offline
[   87.419772] process 1497 (cpu_sim) no longer affine to cpu4
[   87.435700] smpboot: CPU 4 is now offline
[   87.454165] smpboot: CPU 5 is now offline
[   87.556706] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   87.585730] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   87.608407] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   87.630403] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   87.771029] smpboot: CPU 2 is now offline
[   87.825373] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   87.906421] smpboot: CPU 2 is now offline
[   87.957374] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   88.043543] smpboot: CPU 2 is now offline
[   88.097450] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   88.184528] smpboot: CPU 2 is now offline
[   88.240403] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   88.331686] smpboot: CPU 2 is now offline
[   88.350701] smpboot: CPU 3 is now offline
[   88.372703] smpboot: CPU 4 is now offline
[   88.391118] smpboot: CPU 5 is now offline
[   88.487305] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   88.521125] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   88.543416] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   88.568426] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   88.696348] smpboot: CPU 2 is now offline
[   88.754613] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   88.845486] smpboot: CPU 4 is now offline
[   88.892516] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   88.979187] smpboot: CPU 5 is now offline
[   89.029294] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   89.114895] smpboot: CPU 2 is now offline
[   89.127679] smpboot: CPU 3 is now offline
[   89.145455] smpboot: CPU 4 is now offline
[   89.172174] smpboot: CPU 5 is now offline
[   89.267352] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   89.291520] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   89.312486] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   89.342510] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   89.473675] smpboot: CPU 4 is now offline
[   89.527671] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   89.610381] smpboot: CPU 5 is now offline
[   89.664361] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   89.778265] smpboot: CPU 2 is now offline
[   89.802401] smpboot: CPU 3 is now offline
[   89.830590] smpboot: CPU 4 is now offline
[   89.848041] smpboot: CPU 5 is now offline
[   89.951042] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   89.976369] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   89.999681] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   90.028468] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   90.163319] smpboot: CPU 2 is now offline
[   90.213540] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   90.307915] smpboot: CPU 3 is now offline
[   90.365654] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   90.449352] smpboot: CPU 3 is now offline
[   90.508476] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   90.593890] smpboot: CPU 2 is now offline
[   90.617427] smpboot: CPU 3 is now offline
[   90.646196] smpboot: CPU 4 is now offline
[   90.666522] smpboot: CPU 5 is now offline
[   90.767254] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   90.787505] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   90.815393] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   90.835394] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   90.968621] smpboot: CPU 2 is now offline
[   91.024403] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   91.108404] smpboot: CPU 2 is now offline
[   91.128376] smpboot: CPU 3 is now offline
[   91.137162] select_fallback_rq: 26 callbacks suppressed
[   91.137166] process 1497 (cpu_sim) no longer affine to cpu4
[   91.137181] process 1545 (cpu_sim) no longer affine to cpu4
[   91.156156] smpboot: CPU 4 is now offline
[   91.178539] smpboot: CPU 5 is now offline
[   91.280411] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   91.298337] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   91.322359] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   91.347888] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   91.466911] process 1545 (cpu_sim) no longer affine to cpu3
[   91.478361] smpboot: CPU 3 is now offline
[   91.538331] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   91.613769] process 1497 (cpu_sim) no longer affine to cpu2
[   91.623360] smpboot: CPU 2 is now offline
[   91.676509] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   91.762340] smpboot: CPU 2 is now offline
[   91.765002] process 1545 (cpu_sim) no longer affine to cpu3
[   91.784369] smpboot: CPU 3 is now offline
[   91.790197] process 1545 (cpu_sim) no longer affine to cpu4
[   91.790212] process 1497 (cpu_sim) no longer affine to cpu4
[   91.805574] smpboot: CPU 4 is now offline
[   91.824413] smpboot: CPU 5 is now offline
[   91.922320] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   91.952448] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   91.975390] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   92.006396] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   92.129191] process 1545 (cpu_sim) no longer affine to cpu4
[   92.143356] smpboot: CPU 4 is now offline
[   92.198500] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   92.290095] smpboot: CPU 2 is now offline
[   92.302069] process 1545 (cpu_sim) no longer affine to cpu3
[   92.302084] process 1497 (cpu_sim) no longer affine to cpu3
[   92.318750] smpboot: CPU 3 is now offline
[   92.337495] smpboot: CPU 4 is now offline
[   92.355229] smpboot: CPU 5 is now offline
[   92.451486] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   92.477622] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   92.498364] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   92.521417] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   92.655073] smpboot: CPU 5 is now offline
[   92.709454] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   92.794458] smpboot: CPU 2 is now offline
[   92.820747] smpboot: CPU 3 is now offline
[   92.838507] smpboot: CPU 4 is now offline
[   92.857037] smpboot: CPU 5 is now offline
[   92.959370] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   92.976377] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   93.000404] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   93.022410] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   93.155352] smpboot: CPU 5 is now offline
[   93.207391] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   93.298336] smpboot: CPU 2 is now offline
[   93.317977] smpboot: CPU 3 is now offline
[   93.336685] smpboot: CPU 4 is now offline
[   93.366466] smpboot: CPU 5 is now offline
[   93.467234] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   93.489648] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   93.517529] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   93.551187] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   93.683387] smpboot: CPU 5 is now offline
[   93.733366] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   93.817262] smpboot: CPU 2 is now offline
[   93.838768] smpboot: CPU 3 is now offline
[   93.863684] smpboot: CPU 4 is now offline
[   93.888655] smpboot: CPU 5 is now offline
[   93.985371] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   94.009439] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   94.028459] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   94.052339] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   94.188358] smpboot: CPU 3 is now offline
[   94.240432] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   94.331356] smpboot: CPU 3 is now offline
[   94.381380] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   94.467136] smpboot: CPU 2 is now offline
[   94.485061] smpboot: CPU 3 is now offline
[   94.511149] smpboot: CPU 4 is now offline
[   94.524923] smpboot: CPU 5 is now offline
[   94.631519] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   94.659561] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   94.678394] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   94.726569] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   94.864302] smpboot: CPU 4 is now offline
[   94.919360] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   95.002106] smpboot: CPU 3 is now offline
[   95.064952] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   95.156779] smpboot: CPU 2 is now offline
[   95.177221] smpboot: CPU 3 is now offline
[   95.194315] smpboot: CPU 4 is now offline
[   95.219205] smpboot: CPU 5 is now offline
[   95.321330] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   95.342088] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   95.363390] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   95.389343] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   95.519684] smpboot: CPU 4 is now offline
[   95.576827] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   95.663625] smpboot: CPU 2 is now offline
[   95.682765] smpboot: CPU 3 is now offline
[   95.701058] smpboot: CPU 4 is now offline
[   95.729831] smpboot: CPU 5 is now offline
[   95.822813] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   95.844351] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   95.865666] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   95.893328] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   96.030567] smpboot: CPU 2 is now offline
[   96.081346] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   96.169043] smpboot: CPU 3 is now offline
[   96.227353] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   96.312354] smpboot: CPU 3 is now offline
[   96.377553] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   96.466379] smpboot: CPU 5 is now offline
[   96.516339] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   96.604808] smpboot: CPU 2 is now offline
[   96.618167] select_fallback_rq: 23 callbacks suppressed
[   96.618172] process 1545 (cpu_sim) no longer affine to cpu3
[   96.618186] process 1497 (cpu_sim) no longer affine to cpu3
[   96.635240] smpboot: CPU 3 is now offline
[   96.652332] smpboot: CPU 4 is now offline
[   96.677419] smpboot: CPU 5 is now offline
[   96.782533] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   96.806603] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   96.829736] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   96.859525] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   96.992595] smpboot: CPU 3 is now offline
[   97.047339] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   97.128168] process 1545 (cpu_sim) no longer affine to cpu3
[   97.128184] process 1497 (cpu_sim) no longer affine to cpu3
[   97.145565] smpboot: CPU 3 is now offline
[   97.204527] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   97.294970] smpboot: CPU 2 is now offline
[   97.357674] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   97.443369] smpboot: CPU 4 is now offline
[   97.500464] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   97.587402] smpboot: CPU 3 is now offline
[   97.649389] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   97.745618] smpboot: CPU 4 is now offline
[   97.804154] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   97.889476] smpboot: CPU 3 is now offline
[   97.945673] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   98.025717] smpboot: CPU 3 is now offline
[   98.077382] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   98.156644] process 1545 (cpu_sim) no longer affine to cpu2
[   98.166626] smpboot: CPU 2 is now offline
[   98.171074] process 1497 (cpu_sim) no longer affine to cpu3
[   98.171087] process 1545 (cpu_sim) no longer affine to cpu3
[   98.187333] smpboot: CPU 3 is now offline
[   98.212340] smpboot: CPU 4 is now offline
[   98.231672] smpboot: CPU 5 is now offline
[   98.331370] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   98.355477] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   98.378646] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   98.398576] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   98.536382] smpboot: CPU 3 is now offline
[   98.592371] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   98.663336] process 1545 (cpu_sim) no longer affine to cpu2
[   98.665906] process 1497 (cpu_sim) no longer affine to cpu2
[   98.676686] smpboot: CPU 2 is now offline
[   98.699881] smpboot: CPU 3 is now offline
[   98.707165] process 1497 (cpu_sim) no longer affine to cpu4
[   98.727517] smpboot: CPU 4 is now offline
[   98.760156] smpboot: CPU 5 is now offline
[   98.855014] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   98.879994] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   98.900356] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   98.927308] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   99.060480] smpboot: CPU 5 is now offline
[   99.109354] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   99.195367] smpboot: CPU 2 is now offline
[   99.225318] smpboot: CPU 3 is now offline
[   99.243502] smpboot: CPU 4 is now offline
[   99.261324] smpboot: CPU 5 is now offline
[   99.358285] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   99.380790] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   99.399315] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   99.425296] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   99.556347] smpboot: CPU 5 is now offline
[   99.608341] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   99.698174] smpboot: CPU 2 is now offline
[   99.755477] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   99.846262] smpboot: CPU 2 is now offline
[   99.869684] smpboot: CPU 3 is now offline
[   99.884310] smpboot: CPU 4 is now offline
[   99.905302] smpboot: CPU 5 is now offline
[  100.004255] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  100.034089] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  100.057310] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  100.084341] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  100.222931] smpboot: CPU 2 is now offline
[  100.278379] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  100.369186] smpboot: CPU 2 is now offline
[  100.384020] smpboot: CPU 3 is now offline
[  100.409300] smpboot: CPU 4 is now offline
[  100.427395] smpboot: CPU 5 is now offline
[  100.528411] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  100.545331] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  100.563381] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  100.587313] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  100.722246] smpboot: CPU 2 is now offline
[  100.779315] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  100.862343] smpboot: CPU 2 is now offline
[  100.891971] smpboot: CPU 3 is now offline
[  100.916930] smpboot: CPU 4 is now offline
[  100.929193] smpboot: CPU 5 is now offline
[  101.030289] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  101.054355] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  101.073295] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  101.099449] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  101.234800] smpboot: CPU 3 is now offline
[  101.291667] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  101.374713] smpboot: CPU 2 is now offline
[  101.401129] smpboot: CPU 3 is now offline
[  101.418741] smpboot: CPU 4 is now offline
[  101.435212] smpboot: CPU 5 is now offline
[  101.531309] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  101.557689] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  101.580297] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  101.602534] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  101.722152] select_fallback_rq: 14 callbacks suppressed
[  101.722158] process 1545 (cpu_sim) no longer affine to cpu3
[  101.731800] smpboot: CPU 3 is now offline
[  101.785338] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  101.879158] smpboot: CPU 2 is now offline
[  101.888156] process 1545 (cpu_sim) no longer affine to cpu3
[  101.888175] process 1497 (cpu_sim) no longer affine to cpu3
[  101.905725] smpboot: CPU 3 is now offline
[  101.927385] smpboot: CPU 4 is now offline
[  101.946411] smpboot: CPU 5 is now offline
[  102.043543] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  102.069873] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  102.090401] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  102.119643] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  102.261286] smpboot: CPU 2 is now offline
[  102.315823] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  102.396299] smpboot: CPU 2 is now offline
[  102.412159] process 1497 (cpu_sim) no longer affine to cpu3
[  102.413043] process 1545 (cpu_sim) no longer affine to cpu3
[  102.428652] smpboot: CPU 3 is now offline
[  102.448520] smpboot: CPU 4 is now offline
[  102.466161] smpboot: CPU 5 is now offline
[  102.562308] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  102.582403] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  102.608310] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  102.633444] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  102.766346] smpboot: CPU 4 is now offline
[  102.834641] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  102.920646] smpboot: CPU 2 is now offline
[  102.931159] process 1497 (cpu_sim) no longer affine to cpu3
[  102.931179] process 1545 (cpu_sim) no longer affine to cpu3
[  102.950859] smpboot: CPU 3 is now offline
[  102.963324] smpboot: CPU 4 is now offline
[  102.982476] smpboot: CPU 5 is now offline
[  103.078128] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  103.098336] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  103.117349] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  103.141477] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  103.273262] smpboot: CPU 2 is now offline
[  103.331372] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  103.405180] process 1497 (cpu_sim) no longer affine to cpu2
[  103.417669] smpboot: CPU 2 is now offline
[  103.435162] process 1545 (cpu_sim) no longer affine to cpu3
[  103.435686] process 1497 (cpu_sim) no longer affine to cpu3
[  103.457150] smpboot: CPU 3 is now offline
[  103.482428] smpboot: CPU 4 is now offline
[  103.506588] smpboot: CPU 5 is now offline
[  103.608956] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  103.627336] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  103.654824] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  103.683458] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  103.826471] smpboot: CPU 3 is now offline
[  103.885451] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  103.983254] smpboot: CPU 2 is now offline
[  104.013380] smpboot: CPU 3 is now offline
[  104.034183] smpboot: CPU 4 is now offline
[  104.050928] smpboot: CPU 5 is now offline
[  104.145463] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  104.168340] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  104.195349] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  104.216659] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  104.357330] smpboot: CPU 4 is now offline
[  104.416415] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  104.505736] smpboot: CPU 2 is now offline
[  104.568332] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  104.655694] smpboot: CPU 2 is now offline
[  104.684414] smpboot: CPU 3 is now offline
[  104.702361] smpboot: CPU 4 is now offline
[  104.719961] smpboot: CPU 5 is now offline
[  104.819663] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  104.843342] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  104.865385] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  104.886477] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  105.021299] smpboot: CPU 5 is now offline
[  105.074349] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  105.164338] smpboot: CPU 2 is now offline
[  105.191329] smpboot: CPU 3 is now offline
[  105.214518] smpboot: CPU 4 is now offline
[  105.231174] smpboot: CPU 5 is now offline
[  105.329383] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  105.360276] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  105.389304] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  105.417894] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  105.550350] smpboot: CPU 2 is now offline
[  105.611696] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  105.697341] smpboot: CPU 2 is now offline
[  105.721000] smpboot: CPU 3 is now offline
[  105.744193] smpboot: CPU 4 is now offline
[  105.765933] smpboot: CPU 5 is now offline
[  105.880278] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  105.901460] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  105.930601] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  105.957440] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  106.112374] smpboot: CPU 2 is now offline
[  106.166590] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  106.258465] smpboot: CPU 2 is now offline
[  106.306388] smpboot: CPU 3 is now offline
[  106.335982] smpboot: CPU 4 is now offline
[  106.349282] smpboot: CPU 5 is now offline
[  106.460292] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  106.480307] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  106.501355] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  106.536323] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  106.674178] smpboot: CPU 2 is now offline
[  106.729523] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  106.812117] smpboot: CPU 5 is now offline
[  106.870569] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  106.943439] select_fallback_rq: 14 callbacks suppressed
[  106.943443] process 1545 (cpu_sim) no longer affine to cpu2
[  106.961151] smpboot: CPU 2 is now offline
[  106.972159] process 1497 (cpu_sim) no longer affine to cpu3
[  106.989148] smpboot: CPU 3 is now offline
[  107.005519] smpboot: CPU 4 is now offline
[  107.029353] smpboot: CPU 5 is now offline
[  107.128289] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  107.150444] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  107.172310] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  107.197527] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  107.331828] smpboot: CPU 2 is now offline
[  107.395384] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  107.472161] process 1545 (cpu_sim) no longer affine to cpu2
[  107.474266] process 1497 (cpu_sim) no longer affine to cpu2
[  107.487245] smpboot: CPU 2 is now offline
[  107.493167] process 1497 (cpu_sim) no longer affine to cpu3
[  107.493179] process 1545 (cpu_sim) no longer affine to cpu3
[  107.515193] smpboot: CPU 3 is now offline
[  107.535148] smpboot: CPU 4 is now offline
[  107.555398] smpboot: CPU 5 is now offline
[  107.650463] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  107.674334] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  107.696374] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  107.718436] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  107.853839] smpboot: CPU 4 is now offline
[  107.913352] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  107.980653] process 1545 (cpu_sim) no longer affine to cpu2
[  107.994155] smpboot: CPU 2 is now offline
[  108.013202] process 1545 (cpu_sim) no longer affine to cpu3
[  108.013238] process 1497 (cpu_sim) no longer affine to cpu3
[  108.033330] smpboot: CPU 3 is now offline
[  108.071885] smpboot: CPU 4 is now offline
[  108.092669] smpboot: CPU 5 is now offline
[  108.192332] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  108.219948] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  108.250036] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  108.272413] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  108.399192] process 1497 (cpu_sim) no longer affine to cpu2
[  108.417113] smpboot: CPU 2 is now offline
[  108.471527] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  108.575558] smpboot: CPU 3 is now offline
[  108.638328] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  108.731851] smpboot: CPU 2 is now offline
[  108.795685] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  108.892383] smpboot: CPU 2 is now offline
[  108.931160] smpboot: CPU 3 is now offline
[  108.948210] smpboot: CPU 4 is now offline
[  108.973570] smpboot: CPU 5 is now offline
[  109.084491] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  109.113923] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  109.142524] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  109.173491] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  109.306925] smpboot: CPU 3 is now offline
[  109.365011] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  109.453698] smpboot: CPU 2 is now offline
[  109.483153] smpboot: CPU 3 is now offline
[  109.510500] smpboot: CPU 4 is now offline
[  109.534155] smpboot: CPU 5 is now offline
[  109.633719] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  109.659556] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  109.677539] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  109.704424] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  109.839933] smpboot: CPU 4 is now offline
[  109.894526] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  109.985409] smpboot: CPU 5 is now offline
[  110.037361] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  110.120431] smpboot: CPU 2 is now offline
[  110.175520] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  110.265120] smpboot: CPU 3 is now offline
[  110.328894] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  110.427986] smpboot: CPU 3 is now offline
[  110.490421] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  110.571781] smpboot: CPU 5 is now offline
[  110.627378] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  110.719258] smpboot: CPU 2 is now offline
[  110.779502] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  110.872929] smpboot: CPU 5 is now offline
[  110.927360] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  111.007278] smpboot: CPU 2 is now offline
[  111.044153] smpboot: CPU 3 is now offline
[  111.080157] smpboot: CPU 4 is now offline
[  111.097152] smpboot: CPU 5 is now offline
[  111.204292] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  111.257452] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  111.278729] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  111.306322] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  111.439998] smpboot: CPU 2 is now offline
[  111.495381] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  111.581701] smpboot: CPU 2 is now offline
[  111.631446] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  111.716902] smpboot: CPU 2 is now offline
[  111.750278] smpboot: CPU 3 is now offline
[  111.772105] smpboot: CPU 4 is now offline
[  111.788799] smpboot: CPU 5 is now offline
[  111.894291] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  111.920281] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  111.946541] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  111.967308] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  112.099292] smpboot: CPU 2 is now offline
[  112.154381] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  112.234272] select_fallback_rq: 15 callbacks suppressed
[  112.234276] process 1497 (cpu_sim) no longer affine to cpu3
[  112.242347] smpboot: CPU 3 is now offline
[  112.302353] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  112.388421] smpboot: CPU 2 is now offline
[  112.448463] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  112.538192] smpboot: CPU 2 is now offline
[  112.543169] process 1545 (cpu_sim) no longer affine to cpu3
[  112.543193] process 1497 (cpu_sim) no longer affine to cpu3
[  112.563400] smpboot: CPU 3 is now offline
[  112.585372] smpboot: CPU 4 is now offline
[  112.606105] smpboot: CPU 5 is now offline
[  112.702331] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  112.728189] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  112.747375] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  112.770382] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  112.892140] process 1497 (cpu_sim) no longer affine to cpu2
[  112.902645] smpboot: CPU 2 is now offline
[  112.962479] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  113.043790] smpboot: CPU 5 is now offline
[  113.099405] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  113.176216] process 1497 (cpu_sim) no longer affine to cpu3
[  113.186581] smpboot: CPU 3 is now offline
[  113.241825] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  113.323249] process 1545 (cpu_sim) no longer affine to cpu2
[  113.325242] process 1497 (cpu_sim) no longer affine to cpu2
[  113.340537] smpboot: CPU 2 is now offline
[  113.366646] smpboot: CPU 3 is now offline
[  113.386346] smpboot: CPU 4 is now offline
[  113.403490] smpboot: CPU 5 is now offline
[  113.504945] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  113.528435] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  113.553357] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  113.581829] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  113.712270] smpboot: CPU 4 is now offline
[  113.765423] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  113.851654] smpboot: CPU 4 is now offline
[  113.911330] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  113.997869] smpboot: CPU 3 is now offline
[  114.053530] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  114.141170] smpboot: CPU 2 is now offline
[  114.197599] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  114.282217] smpboot: CPU 5 is now offline
[  114.336361] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  114.432258] smpboot: CPU 3 is now offline
[  114.489379] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  114.566138] process 1545 (cpu_sim) no longer affine to cpu2
[  114.578269] smpboot: CPU 2 is now offline
[  114.588131] process 1497 (cpu_sim) no longer affine to cpu3
[  114.589956] process 1545 (cpu_sim) no longer affine to cpu3
[  114.607248] smpboot: CPU 3 is now offline
[  114.627150] smpboot: CPU 4 is now offline
[  114.643794] smpboot: CPU 5 is now offline
[  114.743818] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  114.766285] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  114.783406] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  114.812351] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  114.945236] smpboot: CPU 3 is now offline
[  114.998525] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  115.087243] smpboot: CPU 2 is now offline
[  115.110987] smpboot: CPU 3 is now offline
[  115.141150] smpboot: CPU 4 is now offline
[  115.158260] smpboot: CPU 5 is now offline
[  115.254546] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  115.277471] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  115.298480] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  115.325768] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  115.454506] smpboot: CPU 3 is now offline
[  115.511235] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  115.617539] smpboot: CPU 3 is now offline
[  115.678713] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  115.777341] smpboot: CPU 2 is now offline
[  115.809170] smpboot: CPU 3 is now offline
[  115.827930] smpboot: CPU 4 is now offline
[  115.840085] smpboot: CPU 5 is now offline
[  115.932348] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  115.962913] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  115.997269] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  116.032321] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  116.165443] smpboot: CPU 2 is now offline
[  116.219542] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  116.301670] smpboot: CPU 3 is now offline
[  116.360449] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  116.443000] smpboot: CPU 2 is now offline
[  116.497656] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  116.586543] smpboot: CPU 5 is now offline
[  116.642505] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  116.765749] smpboot: CPU 3 is now offline
[  116.820511] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  116.902247] smpboot: CPU 3 is now offline
[  116.956380] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  117.035011] smpboot: CPU 5 is now offline
[  117.086359] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  117.172833] smpboot: CPU 2 is now offline
[  117.199152] smpboot: CPU 3 is now offline
[  117.222188] smpboot: CPU 4 is now offline
[  117.233961] smpboot: CPU 5 is now offline
[  117.329979] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  117.351295] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  117.371334] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  117.401500] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  117.538613] smpboot: CPU 5 is now offline
[  117.597317] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  117.670159] select_fallback_rq: 12 callbacks suppressed
[  117.670164] process 1497 (cpu_sim) no longer affine to cpu2
[  117.673221] process 1545 (cpu_sim) no longer affine to cpu2
[  117.686550] smpboot: CPU 2 is now offline
[  117.694163] process 1497 (cpu_sim) no longer affine to cpu3
[  117.694178] process 1545 (cpu_sim) no longer affine to cpu3
[  117.716245] smpboot: CPU 3 is now offline
[  117.737879] smpboot: CPU 4 is now offline
[  117.760098] smpboot: CPU 5 is now offline
[  117.857335] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  117.882917] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  117.909506] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  117.940651] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  118.066427] process 1497 (cpu_sim) no longer affine to cpu2
[  118.080674] smpboot: CPU 2 is now offline
[  118.136391] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  118.218283] smpboot: CPU 4 is now offline
[  118.273314] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  118.353089] smpboot: CPU 2 is now offline
[  118.357170] process 1545 (cpu_sim) no longer affine to cpu3
[  118.357188] process 1497 (cpu_sim) no longer affine to cpu3
[  118.384467] smpboot: CPU 3 is now offline
[  118.415860] smpboot: CPU 4 is now offline
[  118.436412] smpboot: CPU 5 is now offline
[  118.534396] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  118.561728] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  118.594352] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  118.621289] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  118.760157] smpboot: CPU 4 is now offline
[  118.813345] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  118.883328] process 1497 (cpu_sim) no longer affine to cpu3
[  118.896921] smpboot: CPU 3 is now offline
[  118.946363] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  119.026582] process 1497 (cpu_sim) no longer affine to cpu3
[  119.037343] smpboot: CPU 3 is now offline
[  119.093775] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  119.180718] smpboot: CPU 5 is now offline
[  119.241375] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  119.314249] process 1545 (cpu_sim) no longer affine to cpu3
[  119.329672] smpboot: CPU 3 is now offline
[  119.383135] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  119.473329] smpboot: CPU 2 is now offline
[  119.504625] smpboot: CPU 3 is now offline
[  119.524151] smpboot: CPU 4 is now offline
[  119.541536] smpboot: CPU 5 is now offline
[  119.634461] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  119.658297] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  119.679305] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  119.714791] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  119.854169] smpboot: CPU 2 is now offline
[  119.911637] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  119.995245] smpboot: CPU 2 is now offline
[  120.024488] smpboot: CPU 3 is now offline
[  120.047475] smpboot: CPU 4 is now offline
[  120.065487] smpboot: CPU 5 is now offline
[  120.167355] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  120.199604] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  120.228832] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  120.254069] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  120.399629] smpboot: CPU 4 is now offline
[  120.470740] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  120.571929] smpboot: CPU 2 is now offline
[  120.607365] smpboot: CPU 3 is now offline
[  120.629159] smpboot: CPU 4 is now offline
[  120.647266] smpboot: CPU 5 is now offline
[  120.742953] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  120.770462] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  120.795341] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  120.830693] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  120.969163] smpboot: CPU 2 is now offline
[  121.027464] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  121.116972] smpboot: CPU 2 is now offline
[  121.146203] smpboot: CPU 3 is now offline
[  121.168277] smpboot: CPU 4 is now offline
[  121.192164] smpboot: CPU 5 is now offline
[  121.292312] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  121.317436] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  121.333502] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  121.363526] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  121.495835] smpboot: CPU 2 is now offline
[  121.556728] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  121.652212] smpboot: CPU 2 is now offline
[  121.679890] smpboot: CPU 3 is now offline
[  121.696970] smpboot: CPU 4 is now offline
[  121.715633] smpboot: CPU 5 is now offline
[  121.814985] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  121.840441] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  121.859472] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  121.883427] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  122.020446] smpboot: CPU 5 is now offline
[  122.077462] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  122.160392] smpboot: CPU 4 is now offline
[  122.215338] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  122.294107] smpboot: CPU 2 is now offline
[  122.323858] smpboot: CPU 3 is now offline
[  122.343430] smpboot: CPU 4 is now offline
[  122.368181] smpboot: CPU 5 is now offline
[  122.476706] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  122.502629] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  122.524311] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  122.550430] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  122.675161] select_fallback_rq: 18 callbacks suppressed
[  122.675165] process 1497 (cpu_sim) no longer affine to cpu3
[  122.691229] smpboot: CPU 3 is now offline
[  122.748537] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  122.834944] smpboot: CPU 5 is now offline
[  122.886497] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  122.971263] smpboot: CPU 4 is now offline
[  123.032528] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  123.113567] smpboot: CPU 5 is now offline
[  123.169484] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  123.257233] smpboot: CPU 2 is now offline
[  123.264292] process 1545 (cpu_sim) no longer affine to cpu3
[  123.267162] process 1497 (cpu_sim) no longer affine to cpu3
[  123.286188] smpboot: CPU 3 is now offline
[  123.310228] smpboot: CPU 4 is now offline
[  123.329397] smpboot: CPU 5 is now offline
[  123.433284] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  123.451297] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  123.470349] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  123.489938] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  123.612158] process 1545 (cpu_sim) no longer affine to cpu2
[  123.628226] smpboot: CPU 2 is now offline
[  123.681547] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  123.755169] process 1545 (cpu_sim) no longer affine to cpu2
[  123.768734] smpboot: CPU 2 is now offline
[  123.783182] process 1545 (cpu_sim) no longer affine to cpu3
[  123.783207] process 1497 (cpu_sim) no longer affine to cpu3
[  123.803446] smpboot: CPU 3 is now offline
[  123.830079] smpboot: CPU 4 is now offline
[  123.848744] smpboot: CPU 5 is now offline
[  123.946536] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  123.965474] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  123.994733] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  124.017468] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  124.140260] process 1545 (cpu_sim) no longer affine to cpu2
[  124.145117] process 1497 (cpu_sim) no longer affine to cpu2
[  124.158199] smpboot: CPU 2 is now offline
[  124.212582] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  124.287232] process 1545 (cpu_sim) no longer affine to cpu2
[  124.299481] smpboot: CPU 2 is now offline
[  124.331182] smpboot: CPU 3 is now offline
[  124.348640] smpboot: CPU 4 is now offline
[  124.366252] smpboot: CPU 5 is now offline
[  124.465302] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  124.488759] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  124.511409] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  124.543443] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  124.689734] smpboot: CPU 4 is now offline
[  124.745336] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  124.829212] smpboot: CPU 2 is now offline
[  124.858190] smpboot: CPU 3 is now offline
[  124.882149] smpboot: CPU 4 is now offline
[  124.906523] smpboot: CPU 5 is now offline
[  125.007278] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  125.026294] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  125.048303] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  125.070405] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  125.199880] smpboot: CPU 5 is now offline
[  125.258471] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  125.337900] smpboot: CPU 4 is now offline
[  125.388382] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  125.470412] smpboot: CPU 5 is now offline
[  125.534524] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  125.620461] smpboot: CPU 2 is now offline
[  125.652777] smpboot: CPU 3 is now offline
[  125.668651] smpboot: CPU 4 is now offline
[  125.684130] smpboot: CPU 5 is now offline
[  125.787751] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  125.811472] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  125.838357] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  125.868300] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  126.008816] smpboot: CPU 2 is now offline
[  126.059346] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  126.148859] smpboot: CPU 3 is now offline
[  126.213287] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  126.297287] smpboot: CPU 4 is now offline
[  126.347952] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  126.431262] smpboot: CPU 2 is now offline
[  126.480726] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  126.572238] smpboot: CPU 2 is now offline
[  126.595645] smpboot: CPU 3 is now offline
[  126.611753] smpboot: CPU 4 is now offline
[  126.635153] smpboot: CPU 5 is now offline
[  126.731371] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  126.758964] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  126.781413] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  126.805390] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  126.947202] smpboot: CPU 3 is now offline
[  127.002300] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  127.095208] smpboot: CPU 2 is now offline
[  127.129184] smpboot: CPU 3 is now offline
[  127.153148] smpboot: CPU 4 is now offline
[  127.169158] smpboot: CPU 5 is now offline
[  127.271509] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  127.295504] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  127.319351] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  127.353592] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  127.483349] smpboot: CPU 5 is now offline
[  127.542508] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  127.622875] smpboot: CPU 5 is now offline
[  127.677307] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  127.754248] smpboot: CPU 3 is now offline
[  127.810382] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  127.887160] select_fallback_rq: 20 callbacks suppressed
[  127.887164] process 1497 (cpu_sim) no longer affine to cpu2
[  127.887179] process 1545 (cpu_sim) no longer affine to cpu2
[  127.901895] smpboot: CPU 2 is now offline
[  127.911167] process 1545 (cpu_sim) no longer affine to cpu3
[  127.911191] process 1497 (cpu_sim) no longer affine to cpu3
[  127.930151] smpboot: CPU 3 is now offline
[  127.941757] smpboot: CPU 4 is now offline
[  127.964406] smpboot: CPU 5 is now offline
[  128.060445] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  128.079464] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  128.102864] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  128.137677] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  128.275010] smpboot: CPU 4 is now offline
[  128.332294] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  128.405223] process 1497 (cpu_sim) no longer affine to cpu3
[  128.407468] process 1545 (cpu_sim) no longer affine to cpu3
[  128.421465] smpboot: CPU 3 is now offline
[  128.480634] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  128.579205] smpboot: CPU 2 is now offline
[  128.590820] process 1497 (cpu_sim) no longer affine to cpu3
[  128.593137] process 1545 (cpu_sim) no longer affine to cpu3
[  128.603286] smpboot: CPU 3 is now offline
[  128.619634] smpboot: CPU 4 is now offline
[  128.637202] smpboot: CPU 5 is now offline
[  128.734076] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  128.759735] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  128.792488] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  128.815347] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  128.949847] smpboot: CPU 2 is now offline
[  129.004407] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  129.079272] process 1545 (cpu_sim) no longer affine to cpu2
[  129.093225] smpboot: CPU 2 is now offline
[  129.098864] process 1497 (cpu_sim) no longer affine to cpu3
[  129.119197] smpboot: CPU 3 is now offline
[  129.134602] smpboot: CPU 4 is now offline
[  129.143661] smpboot: CPU 5 is now offline
[  129.240382] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  129.258302] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  129.273302] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  129.294305] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  139.520570] smpboot: CPU 2 is now offline
[  139.572304] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  139.672170] smpboot: CPU 2 is now offline
[  139.722741] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  139.808133] smpboot: CPU 2 is now offline
[  139.826158] smpboot: CPU 3 is now offline
[  139.847631] smpboot: CPU 4 is now offline
[  139.865039] smpboot: CPU 5 is now offline
[  139.961283] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  139.978670] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  140.000300] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  140.024328] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  140.158117] smpboot: CPU 4 is now offline
[  140.205397] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  140.289116] smpboot: CPU 2 is now offline
[  140.310133] smpboot: CPU 3 is now offline
[  140.314160] select_fallback_rq: 1 callbacks suppressed
[  140.314163] process 14647 (cpu_sim) no longer affine to cpu4
[  140.325595] smpboot: CPU 4 is now offline
[  140.330161] process 14598 (cpu_sim) no longer affine to cpu5
[  140.330203] process 14647 (cpu_sim) no longer affine to cpu5
[  140.345881] smpboot: CPU 5 is now offline
[  140.445975] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  140.470575] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  140.507966] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  140.543893] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  140.679543] smpboot: CPU 3 is now offline
[  140.729713] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  140.813166] smpboot: CPU 4 is now offline
[  140.868367] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  140.953555] smpboot: CPU 4 is now offline
[  141.005343] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  141.088381] smpboot: CPU 3 is now offline
[  141.148406] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  141.225163] process 14598 (cpu_sim) no longer affine to cpu2
[  141.241873] smpboot: CPU 2 is now offline
[  141.260158] smpboot: CPU 3 is now offline
[  141.269705] smpboot: CPU 4 is now offline
[  141.273160] process 14598 (cpu_sim) no longer affine to cpu5
[  141.273173] process 14647 (cpu_sim) no longer affine to cpu5
[  141.287273] smpboot: CPU 5 is now offline
[  141.392148] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  141.416642] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  141.439359] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  141.460440] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  141.593574] smpboot: CPU 5 is now offline
[  141.641377] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  141.723997] smpboot: CPU 5 is now offline
[  141.787385] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  141.887893] smpboot: CPU 2 is now offline
[  141.902848] smpboot: CPU 3 is now offline
[  141.918305] smpboot: CPU 4 is now offline
[  141.926169] process 14647 (cpu_sim) no longer affine to cpu5
[  141.926189] process 14598 (cpu_sim) no longer affine to cpu5
[  141.935002] ------------[ cut here ]------------
[  141.935921] WARNING: CPU: 5 PID: 44 at kernel/cgroup/cpuset.c:1753 remote_partition_disable+0x21c/0x230
[  141.937582] Modules linked in:
[  141.938238] CPU: 5 PID: 44 Comm: cpuhp/5 Kdump: loaded Not tainted 6.6.0+ #1
[  141.939643] Hardware name: QEMU Standard PC (i440FX + PIIX, 1996), BIOS rel-1.16.0-0-gd239552ce722-prebuilt.qemu.org 04/01/2014
[  141.941766] RIP: 0010:remote_partition_disable+0x21c/0x230
[  141.943091] Code: da 92 ff ff 48 89 ea 31 f6 48 c7 c7 60 ff 74 85 48 83 c4 08 5b 5d 41 5c 41 5d 41 5e 41 5f e9 eb df ff ff 0f 0b e9 34 fe ff ff <0f> 0b e9 65 fe ff ff 66 66 2e 0f 1f 84 00 00 00 00 00 66 90 90 90
[  141.946342] RSP: 0000:ffff888100a07b70 EFLAGS: 00010246
[  141.947584] RAX: 0000000000000000 RBX: ffff888114d70000 RCX: 00000000fffffffa
[  141.949018] RDX: fffffffffffffff3 RSI: ffff8881001d6d98 RDI: ffff8881001d6d98
[  141.950376] RBP: ffff888100a07cd8 R08: 0000000000000001 R09: ffffed1020140f6a
[  141.951848] R10: ffff888100a07b57 R11: 0000000000000001 R12: ffff888114d70248
[  141.953281] R13: ffff888100a07ce8 R14: ffff88810cdcd7f8 R15: ffff8881001d6d98
[  141.954639] FS:  0000000000000000(0000) GS:ffff88811b480000(0000) knlGS:0000000000000000
[  141.956164] CS:  0010 DS: 0000 ES: 0000 CR0: 0000000080050033
[  141.957248] CR2: 00007f6c72d9696c CR3: 000000010ddc0003 CR4: 00000000003706e0
[  141.958622] Call Trace:
[  141.959248]  <TASK>
[  141.959784]  cpuset_hotplug_update_tasks+0x3a7/0x7f0
[  141.960750]  ? __pfx_cpuset_hotplug_update_tasks+0x10/0x10
[  141.961874]  ? mutex_unlock+0x80/0xd0
[  141.962770]  ? __pfx_mutex_unlock+0x10/0x10
[  141.963742]  ? __bitmap_andnot+0xe0/0x110
[  141.964628]  cpuset_handle_hotplug+0x506/0x770
[  141.965742]  ? _find_next_and_bit+0x55/0x100
[  141.966889]  ? __pfx_cpuset_handle_hotplug+0x10/0x10
[  141.968091]  ? dl_bw_manage+0x41e/0x640
[  141.969149]  sched_cpu_deactivate+0x2a7/0x2f0
[  141.970244]  cpuhp_invoke_callback+0x176/0x690
[  141.971376]  ? __pfx_sched_cpu_deactivate+0x10/0x10
[  141.972643]  ? __pfx___schedule+0x10/0x10
[  141.973780]  cpuhp_thread_fun+0x1b4/0x250
[  141.974851]  ? __pfx_cpuhp_thread_fun+0x10/0x10
[  141.976059]  ? __pfx_cpuhp_thread_fun+0x10/0x10
[  141.977263]  smpboot_thread_fn+0x145/0x260
[  141.978281]  ? __pfx_smpboot_thread_fn+0x10/0x10
[  141.979568]  kthread+0x159/0x190
[  141.980534]  ? __pfx_kthread+0x10/0x10
[  141.981588]  ret_from_fork+0x30/0x50
[  141.982695]  ? __pfx_kthread+0x10/0x10
[  141.983590]  ret_from_fork_asm+0x1b/0x30
[  141.984734]  </TASK>
[  141.985509] ---[ end trace 0000000000000000 ]---
[  141.993147] smpboot: CPU 5 is now offline
[  142.092490] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  142.123270] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  142.167618] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  142.198402] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  142.331100] smpboot: CPU 3 is now offline
[  142.386713] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  142.464671] smpboot: CPU 2 is now offline
[  142.511411] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  142.596666] smpboot: CPU 2 is now offline
[  142.602245] process 14647 (cpu_sim) no longer affine to cpu3
[  142.611689] smpboot: CPU 3 is now offline
[  142.617172] process 14598 (cpu_sim) no longer affine to cpu4
[  142.634130] smpboot: CPU 4 is now offline
[  142.649442] smpboot: CPU 5 is now offline
[  142.751916] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  142.788409] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  142.821290] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  142.851133] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  142.988391] smpboot: CPU 5 is now offline
[  143.045395] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  143.128138] smpboot: CPU 5 is now offline
[  143.186465] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  143.271623] smpboot: CPU 2 is now offline
[  143.288167] smpboot: CPU 3 is now offline
[  143.301349] smpboot: CPU 4 is now offline
[  143.322188] smpboot: CPU 5 is now offline
[  143.429427] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  143.467297] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  143.508328] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  143.542025] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  145.648213] smpboot: CPU 2 is now offline
[  145.706816] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  145.792118] smpboot: CPU 2 is now offline
[  145.828150] smpboot: CPU 3 is now offline
[  145.847109] smpboot: CPU 4 is now offline
[  145.866229] smpboot: CPU 5 is now offline
[  145.964267] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  145.990301] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  146.023272] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  146.049492] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  146.182274] smpboot: CPU 3 is now offline
[  146.231365] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  146.303156] select_fallback_rq: 5 callbacks suppressed
[  146.303160] process 15635 (cpu_sim) no longer affine to cpu2
[  146.306215] process 15588 (cpu_sim) no longer affine to cpu2
[  146.316472] smpboot: CPU 2 is now offline
[  146.366337] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  146.450993] smpboot: CPU 4 is now offline
[  146.500324] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  146.573319] process 15588 (cpu_sim) no longer affine to cpu2
[  146.585832] smpboot: CPU 2 is now offline
[  146.633771] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  146.724223] smpboot: CPU 2 is now offline
[  146.738100] smpboot: CPU 3 is now offline
[  146.756798] smpboot: CPU 4 is now offline
[  146.762162] process 15588 (cpu_sim) no longer affine to cpu5
[  146.762177] process 15635 (cpu_sim) no longer affine to cpu5
[  146.775586] smpboot: CPU 5 is now offline
[  146.874530] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  146.899296] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  146.929527] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  146.959394] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  147.082290] process 15588 (cpu_sim) no longer affine to cpu3
[  147.097135] smpboot: CPU 3 is now offline
[  147.150378] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  147.223180] process 15588 (cpu_sim) no longer affine to cpu2
[  147.234320] smpboot: CPU 2 is now offline
[  147.246211] smpboot: CPU 3 is now offline
[  147.265084] smpboot: CPU 4 is now offline
[  147.275320] process 15635 (cpu_sim) no longer affine to cpu5
[  147.277255] process 15588 (cpu_sim) no longer affine to cpu5
[  147.286704] smpboot: CPU 5 is now offline
[  147.384652] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  147.424327] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  147.455434] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  147.484454] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  147.619838] smpboot: CPU 4 is now offline
[  147.670316] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  147.746661] process 15635 (cpu_sim) no longer affine to cpu3
[  147.763105] smpboot: CPU 3 is now offline
[  147.817395] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  147.894748] smpboot: CPU 5 is now offline
[  147.943363] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  148.027580] smpboot: CPU 2 is now offline
[  148.045197] smpboot: CPU 3 is now offline
[  148.063834] smpboot: CPU 4 is now offline
[  148.076999] smpboot: CPU 5 is now offline
[  148.177818] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  148.215304] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  148.243788] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  148.269451] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  148.400934] smpboot: CPU 4 is now offline
[  148.459344] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  148.543750] smpboot: CPU 3 is now offline
[  148.599387] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  148.684334] smpboot: CPU 2 is now offline
[  148.706075] smpboot: CPU 3 is now offline
[  148.717017] smpboot: CPU 4 is now offline
[  148.733499] smpboot: CPU 5 is now offline
[  148.836175] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  148.863516] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  148.887411] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  148.912470] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  149.045031] smpboot: CPU 5 is now offline
[  149.102346] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  149.189546] smpboot: CPU 2 is now offline
[  149.242512] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  149.323792] smpboot: CPU 4 is now offline
[  149.372778] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  149.456106] smpboot: CPU 3 is now offline
[  149.509462] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  149.601059] smpboot: CPU 3 is now offline
[  149.657547] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  149.745290] smpboot: CPU 2 is now offline
[  149.802149] smpboot: CPU 3 is now offline
[  149.823152] smpboot: CPU 4 is now offline
[  149.843151] smpboot: CPU 5 is now offline
[  149.941425] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  149.962460] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  149.991417] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  150.013527] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  150.153155] smpboot: CPU 5 is now offline
[  150.198352] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  150.275711] smpboot: CPU 2 is now offline
[  150.291166] smpboot: CPU 3 is now offline
[  150.303039] smpboot: CPU 4 is now offline
[  150.324625] smpboot: CPU 5 is now offline
[  150.430294] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  150.454406] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  150.480376] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  150.501377] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  150.639670] smpboot: CPU 3 is now offline
[  150.692355] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  150.781346] smpboot: CPU 2 is now offline
[  150.807151] smpboot: CPU 3 is now offline
[  150.829623] smpboot: CPU 4 is now offline
[  150.844090] smpboot: CPU 5 is now offline
[  150.947073] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  150.973775] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  150.992341] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  151.014405] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  151.150072] smpboot: CPU 4 is now offline
[  151.200330] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  151.286132] smpboot: CPU 2 is now offline
[  151.305953] smpboot: CPU 3 is now offline
[  151.311173] select_fallback_rq: 20 callbacks suppressed
[  151.311178] process 15635 (cpu_sim) no longer affine to cpu4
[  151.327431] smpboot: CPU 4 is now offline
[  151.338694] process 15588 (cpu_sim) no longer affine to cpu5
[  151.351148] smpboot: CPU 5 is now offline
[  151.462003] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  151.484335] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  151.503343] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  151.527455] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  151.660002] smpboot: CPU 2 is now offline
[  151.715317] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  151.805062] smpboot: CPU 4 is now offline
[  151.858746] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  151.937969] smpboot: CPU 2 is now offline
[  151.945137] process 15635 (cpu_sim) no longer affine to cpu3
[  151.952507] smpboot: CPU 3 is now offline
[  151.958166] process 15635 (cpu_sim) no longer affine to cpu4
[  151.970190] smpboot: CPU 4 is now offline
[  151.982631] process 15588 (cpu_sim) no longer affine to cpu5
[  151.988482] smpboot: CPU 5 is now offline
[  152.086411] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  152.115285] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  152.150812] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  152.186355] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  152.319697] smpboot: CPU 3 is now offline
[  152.375359] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  152.457664] smpboot: CPU 2 is now offline
[  152.477547] smpboot: CPU 3 is now offline
[  152.495217] smpboot: CPU 4 is now offline
[  152.502163] process 15635 (cpu_sim) no longer affine to cpu5
[  152.504282] process 15588 (cpu_sim) no longer affine to cpu5
[  152.513658] smpboot: CPU 5 is now offline
[  152.608439] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  152.637422] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  152.656668] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  152.686415] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  152.821078] smpboot: CPU 3 is now offline
[  152.876475] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  152.964151] smpboot: CPU 2 is now offline
[  153.013370] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  153.096048] smpboot: CPU 2 is now offline
[  153.104159] process 15635 (cpu_sim) no longer affine to cpu3
[  153.104174] process 15588 (cpu_sim) no longer affine to cpu3
[  153.125150] smpboot: CPU 3 is now offline
[  153.158150] smpboot: CPU 4 is now offline
[  153.176412] smpboot: CPU 5 is now offline
[  153.278372] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  153.308561] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  153.334747] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  153.365428] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  153.499750] smpboot: CPU 4 is now offline
[  153.548356] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  153.639528] smpboot: CPU 2 is now offline
[  153.642599] process 15588 (cpu_sim) no longer affine to cpu3
[  153.656433] smpboot: CPU 3 is now offline
[  153.671078] smpboot: CPU 4 is now offline
[  153.696179] smpboot: CPU 5 is now offline
[  153.798303] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  153.825285] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  153.854595] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  153.885310] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  154.017961] smpboot: CPU 3 is now offline
[  154.078420] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  154.162943] smpboot: CPU 2 is now offline
[  154.178897] smpboot: CPU 3 is now offline
[  154.188899] smpboot: CPU 4 is now offline
[  154.215084] smpboot: CPU 5 is now offline
[  154.316149] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  154.350536] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  154.376663] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  154.410489] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  154.545169] smpboot: CPU 2 is now offline
[  154.598312] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  154.683176] smpboot: CPU 2 is now offline
[  154.699744] smpboot: CPU 3 is now offline
[  154.715290] smpboot: CPU 4 is now offline
[  154.749153] smpboot: CPU 5 is now offline
[  154.883817] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  154.909386] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  154.930328] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  154.956359] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  155.088970] smpboot: CPU 5 is now offline
[  155.146450] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  155.237258] smpboot: CPU 2 is now offline
[  155.263229] smpboot: CPU 3 is now offline
[  155.279774] smpboot: CPU 4 is now offline
[  155.294379] smpboot: CPU 5 is now offline
[  155.401575] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  155.440083] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  155.479822] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  155.510428] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  155.649096] smpboot: CPU 2 is now offline
[  155.713001] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  155.809192] smpboot: CPU 2 is now offline
[  155.867529] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  155.952128] smpboot: CPU 4 is now offline
[  156.001378] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  156.078879] smpboot: CPU 4 is now offline
[  156.124494] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  156.206919] smpboot: CPU 2 is now offline
[  156.234123] smpboot: CPU 3 is now offline
[  156.246267] smpboot: CPU 4 is now offline
[  156.274163] smpboot: CPU 5 is now offline
[  156.376320] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  156.397672] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  156.419356] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  156.445358] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  156.588086] smpboot: CPU 5 is now offline
[  156.644406] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  156.730614] smpboot: CPU 4 is now offline
[  156.782499] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  156.851512] select_fallback_rq: 13 callbacks suppressed
[  156.851516] process 15635 (cpu_sim) no longer affine to cpu5
[  156.863189] smpboot: CPU 5 is now offline
[  156.912592] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  156.994049] smpboot: CPU 4 is now offline
[  157.039351] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  157.111161] process 15588 (cpu_sim) no longer affine to cpu2
[  157.127435] smpboot: CPU 2 is now offline
[  157.186337] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  157.275793] smpboot: CPU 3 is now offline
[  157.339431] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  157.431974] smpboot: CPU 5 is now offline
[  157.496430] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  157.580976] smpboot: CPU 2 is now offline
[  157.632332] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  157.723963] smpboot: CPU 2 is now offline
[  157.756036] smpboot: CPU 3 is now offline
[  157.768725] smpboot: CPU 4 is now offline
[  157.777995] process 15588 (cpu_sim) no longer affine to cpu5
[  157.779985] process 15635 (cpu_sim) no longer affine to cpu5
[  157.791306] smpboot: CPU 5 is now offline
[  157.892561] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  157.914327] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  157.941354] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  157.972818] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  158.108428] smpboot: CPU 5 is now offline
[  158.159318] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  158.246328] smpboot: CPU 2 is now offline
[  158.262898] process 15588 (cpu_sim) no longer affine to cpu3
[  158.274034] smpboot: CPU 3 is now offline
[  158.286006] smpboot: CPU 4 is now offline
[  158.294162] process 15635 (cpu_sim) no longer affine to cpu5
[  158.294176] process 15588 (cpu_sim) no longer affine to cpu5
[  158.305223] smpboot: CPU 5 is now offline
[  158.404459] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  158.431526] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  158.456323] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  158.486378] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  158.628020] smpboot: CPU 4 is now offline
[  158.679419] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  158.763019] smpboot: CPU 4 is now offline
[  158.820355] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  158.905860] smpboot: CPU 2 is now offline
[  158.910667] process 15588 (cpu_sim) no longer affine to cpu3
[  158.920367] smpboot: CPU 3 is now offline
[  158.939732] smpboot: CPU 4 is now offline
[  158.945160] process 15635 (cpu_sim) no longer affine to cpu5
[  158.945175] process 15588 (cpu_sim) no longer affine to cpu5
[  158.961561] smpboot: CPU 5 is now offline
[  159.066302] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  159.091344] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  159.117452] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  159.142547] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  159.273185] smpboot: CPU 4 is now offline
[  159.326351] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  159.410549] smpboot: CPU 2 is now offline
[  159.438546] smpboot: CPU 3 is now offline
[  159.455886] smpboot: CPU 4 is now offline
[  159.476889] smpboot: CPU 5 is now offline
[  159.582356] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  159.600443] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  159.624328] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  159.648778] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  159.798163] smpboot: CPU 3 is now offline
[  159.855358] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  159.940375] smpboot: CPU 2 is now offline
[  159.956391] smpboot: CPU 3 is now offline
[  159.966954] smpboot: CPU 4 is now offline
[  159.987176] smpboot: CPU 5 is now offline
[  160.084454] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  160.111502] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  160.130371] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  160.154679] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  160.289855] smpboot: CPU 2 is now offline
[  160.339417] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  160.426187] smpboot: CPU 2 is now offline
[  160.455788] smpboot: CPU 3 is now offline
[  160.468512] smpboot: CPU 4 is now offline
[  160.489259] smpboot: CPU 5 is now offline
[  160.584364] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  160.608489] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  160.628327] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  160.657605] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  160.793436] smpboot: CPU 4 is now offline
[  160.842534] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  160.927240] smpboot: CPU 2 is now offline
[  160.980383] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  161.069000] smpboot: CPU 2 is now offline
[  161.092094] smpboot: CPU 3 is now offline
[  161.109624] smpboot: CPU 4 is now offline
[  161.132719] smpboot: CPU 5 is now offline
[  161.234135] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  161.258411] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  161.286678] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  161.315580] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  161.444293] smpboot: CPU 3 is now offline
[  161.497583] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  161.579652] smpboot: CPU 2 is now offline
[  161.634360] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  161.719827] smpboot: CPU 5 is now offline
[  161.776371] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  161.861023] smpboot: CPU 2 is now offline
[  161.881376] smpboot: CPU 3 is now offline
[  161.894065] smpboot: CPU 4 is now offline
[  161.901167] select_fallback_rq: 15 callbacks suppressed
[  161.901170] process 15588 (cpu_sim) no longer affine to cpu5
[  161.901185] process 15635 (cpu_sim) no longer affine to cpu5
[  161.916128] smpboot: CPU 5 is now offline
[  162.022300] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  162.044351] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  162.073494] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  162.098313] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  162.230550] smpboot: CPU 4 is now offline
[  162.285438] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  162.371933] smpboot: CPU 2 is now offline
[  162.428369] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  162.508123] smpboot: CPU 4 is now offline
[  162.551476] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  162.631031] smpboot: CPU 2 is now offline
[  162.684399] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  162.756160] process 15588 (cpu_sim) no longer affine to cpu2
[  162.756178] process 15635 (cpu_sim) no longer affine to cpu2
[  162.770027] smpboot: CPU 2 is now offline
[  162.777172] process 15635 (cpu_sim) no longer affine to cpu3
[  162.777191] process 15588 (cpu_sim) no longer affine to cpu3
[  162.800021] smpboot: CPU 3 is now offline
[  162.828635] smpboot: CPU 4 is now offline
[  162.848148] smpboot: CPU 5 is now offline
[  162.946296] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  162.969497] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  162.987347] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  163.012594] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  163.143034] smpboot: CPU 5 is now offline
[  163.198059] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  163.277248] smpboot: CPU 3 is now offline
[  163.334395] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  163.413170] process 15635 (cpu_sim) no longer affine to cpu3
[  163.413184] process 15588 (cpu_sim) no longer affine to cpu3
[  163.428591] smpboot: CPU 3 is now offline
[  163.481745] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  163.568465] smpboot: CPU 2 is now offline
[  163.587488] smpboot: CPU 3 is now offline
[  163.599401] smpboot: CPU 4 is now offline
[  163.606160] process 15635 (cpu_sim) no longer affine to cpu5
[  163.606173] process 15588 (cpu_sim) no longer affine to cpu5
[  163.621156] smpboot: CPU 5 is now offline
[  163.732305] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  163.748339] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  163.780725] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  163.802336] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  163.932547] smpboot: CPU 2 is now offline
[  163.983285] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  164.070065] smpboot: CPU 3 is now offline
[  164.127737] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  164.214765] smpboot: CPU 2 is now offline
[  164.240071] smpboot: CPU 3 is now offline
[  164.251113] smpboot: CPU 4 is now offline
[  164.273464] smpboot: CPU 5 is now offline
[  164.378285] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  164.398368] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  164.418363] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  164.450359] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  164.592991] smpboot: CPU 2 is now offline
[  164.644365] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  164.729073] smpboot: CPU 2 is now offline
[  164.781668] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  164.866580] smpboot: CPU 4 is now offline
[  164.909402] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  164.989464] smpboot: CPU 2 is now offline
[  165.010066] smpboot: CPU 3 is now offline
[  165.022559] smpboot: CPU 4 is now offline
[  165.039493] smpboot: CPU 5 is now offline
[  165.139303] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  165.164320] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  165.180369] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  165.205353] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  165.339297] smpboot: CPU 2 is now offline
[  165.393339] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  165.480274] smpboot: CPU 2 is now offline
[  165.503322] smpboot: CPU 3 is now offline
[  165.518669] smpboot: CPU 4 is now offline
[  165.531835] smpboot: CPU 5 is now offline
[  165.633041] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  165.668369] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  165.695320] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  165.728457] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  165.865419] smpboot: CPU 3 is now offline
[  165.922395] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  166.010447] smpboot: CPU 2 is now offline
[  166.032590] smpboot: CPU 3 is now offline
[  166.043091] smpboot: CPU 4 is now offline
[  166.055238] smpboot: CPU 5 is now offline
[  166.155286] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  166.177570] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  166.195362] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  166.221318] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  166.358768] smpboot: CPU 2 is now offline
[  166.416355] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  166.504165] smpboot: CPU 5 is now offline
[  166.555367] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  166.641045] smpboot: CPU 2 is now offline
[  166.695394] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  166.782304] smpboot: CPU 2 is now offline
[  166.838422] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  166.916049] select_fallback_rq: 17 callbacks suppressed
[  166.916054] process 15588 (cpu_sim) no longer affine to cpu5
[  166.926695] smpboot: CPU 5 is now offline
[  166.984304] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  167.074023] smpboot: CPU 2 is now offline
[  167.084166] process 15588 (cpu_sim) no longer affine to cpu3
[  167.084183] process 15635 (cpu_sim) no longer affine to cpu3
[  167.100406] smpboot: CPU 3 is now offline
[  167.110403] smpboot: CPU 4 is now offline
[  167.116170] process 15635 (cpu_sim) no longer affine to cpu5
[  167.116186] process 15588 (cpu_sim) no longer affine to cpu5
[  167.128850] smpboot: CPU 5 is now offline
[  167.235519] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  167.270279] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  167.296484] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  167.321703] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  167.459061] smpboot: CPU 2 is now offline
[  167.510447] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  167.602803] smpboot: CPU 3 is now offline
[  167.658681] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  167.751274] smpboot: CPU 2 is now offline
[  167.806714] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  167.891370] smpboot: CPU 5 is now offline
[  167.944449] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  168.031552] smpboot: CPU 4 is now offline
[  168.083701] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  168.170739] smpboot: CPU 2 is now offline
[  168.226517] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  168.311677] smpboot: CPU 2 is now offline
[  168.366358] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  168.447099] smpboot: CPU 2 is now offline
[  168.458702] process 15635 (cpu_sim) no longer affine to cpu3
[  168.461203] process 15588 (cpu_sim) no longer affine to cpu3
[  168.477499] smpboot: CPU 3 is now offline
[  168.491570] smpboot: CPU 4 is now offline
[  168.500162] process 15635 (cpu_sim) no longer affine to cpu5
[  168.500177] process 15588 (cpu_sim) no longer affine to cpu5
[  168.510607] smpboot: CPU 5 is now offline
[  168.606357] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  168.632444] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  168.654384] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  168.685463] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  168.815354] smpboot: CPU 4 is now offline
[  168.866500] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  168.954977] smpboot: CPU 5 is now offline
[  169.010383] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  169.099005] smpboot: CPU 3 is now offline
[  169.153389] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  169.241579] smpboot: CPU 5 is now offline
[  169.297603] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  169.376877] smpboot: CPU 4 is now offline
[  169.428538] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  169.511670] smpboot: CPU 2 is now offline
[  169.562389] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  169.640896] smpboot: CPU 4 is now offline
[  169.691527] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  169.773190] smpboot: CPU 2 is now offline
[  169.778441] process 15635 (cpu_sim) no longer affine to cpu3
[  169.790423] smpboot: CPU 3 is now offline
[  169.817764] smpboot: CPU 4 is now offline
[  169.835938] smpboot: CPU 5 is now offline
[  169.938788] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  169.963373] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  169.988428] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  170.019364] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  170.158663] smpboot: CPU 5 is now offline
[  170.218452] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  170.313357] smpboot: CPU 2 is now offline
[  170.366354] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  170.445036] smpboot: CPU 4 is now offline
[  170.493383] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  170.583410] smpboot: CPU 2 is now offline
[  170.603081] smpboot: CPU 3 is now offline
[  170.613835] smpboot: CPU 4 is now offline
[  170.625467] smpboot: CPU 5 is now offline
[  170.724532] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  170.758688] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  170.784528] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  170.806340] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  170.941298] smpboot: CPU 4 is now offline
[  170.990335] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  171.076303] smpboot: CPU 3 is now offline
[  171.128472] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  171.214006] smpboot: CPU 2 is now offline
[  171.264693] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  171.352982] smpboot: CPU 2 is now offline
[  171.372978] smpboot: CPU 3 is now offline
[  171.383939] smpboot: CPU 4 is now offline
[  171.402266] smpboot: CPU 5 is now offline
[  171.497277] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  171.519652] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  171.537362] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  171.571900] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  171.707996] smpboot: CPU 5 is now offline
[  171.760339] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  171.840010] smpboot: CPU 3 is now offline
[  171.890955] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  171.974166] smpboot: CPU 2 is now offline
[  171.980147] select_fallback_rq: 10 callbacks suppressed
[  171.980151] process 15588 (cpu_sim) no longer affine to cpu3
[  171.992026] smpboot: CPU 3 is now offline
[  172.011017] smpboot: CPU 4 is now offline
[  172.014013] process 15635 (cpu_sim) no longer affine to cpu5
[  172.014028] process 15588 (cpu_sim) no longer affine to cpu5
[  172.024199] smpboot: CPU 5 is now offline
[  172.127868] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  172.154221] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  172.188495] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  172.209857] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  172.342412] smpboot: CPU 2 is now offline
[  172.398373] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  172.483322] smpboot: CPU 3 is now offline
[  172.538659] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  172.617654] smpboot: CPU 4 is now offline
[  172.673344] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  172.756977] smpboot: CPU 2 is now offline
[  172.770191] process 15635 (cpu_sim) no longer affine to cpu3
[  172.778387] smpboot: CPU 3 is now offline
[  172.787022] smpboot: CPU 4 is now offline
[  172.799177] process 15635 (cpu_sim) no longer affine to cpu5
[  172.799193] process 15588 (cpu_sim) no longer affine to cpu5
[  172.811884] smpboot: CPU 5 is now offline
[  172.923361] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  172.950294] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  172.986514] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  173.016712] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  173.152475] smpboot: CPU 2 is now offline
[  173.211309] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  173.295343] smpboot: CPU 5 is now offline
[  173.352343] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  173.437073] smpboot: CPU 4 is now offline
[  173.486524] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  173.556157] process 15635 (cpu_sim) no longer affine to cpu3
[  173.558259] process 15588 (cpu_sim) no longer affine to cpu3
[  173.572061] smpboot: CPU 3 is now offline
[  173.628446] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  173.716743] smpboot: CPU 4 is now offline
[  173.774685] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  173.846923] process 15588 (cpu_sim) no longer affine to cpu3
[  173.861148] smpboot: CPU 3 is now offline
[  173.925197] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  174.000158] process 15588 (cpu_sim) no longer affine to cpu3
[  174.019549] smpboot: CPU 3 is now offline
[  174.078870] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  174.165249] smpboot: CPU 5 is now offline
[  174.225512] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  174.305855] smpboot: CPU 2 is now offline
[  174.355818] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  174.446635] smpboot: CPU 3 is now offline
[  174.501790] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  174.586117] smpboot: CPU 2 is now offline
[  174.640270] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  174.724557] smpboot: CPU 2 is now offline
[  174.775637] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  174.856430] smpboot: CPU 2 is now offline
[  174.869286] smpboot: CPU 3 is now offline
[  174.884262] smpboot: CPU 4 is now offline
[  174.897790] smpboot: CPU 5 is now offline
[  174.996883] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  175.026519] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  175.052506] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  175.079317] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  175.216627] smpboot: CPU 3 is now offline
[  175.275998] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  175.363814] smpboot: CPU 2 is now offline
[  175.380301] smpboot: CPU 3 is now offline
[  175.399288] smpboot: CPU 4 is now offline
[  175.426484] smpboot: CPU 5 is now offline
[  175.523304] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  175.558523] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  175.587317] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  175.610059] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  175.742496] smpboot: CPU 2 is now offline
[  175.792605] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  175.870651] smpboot: CPU 2 is now offline
[  175.886247] smpboot: CPU 3 is now offline
[  175.900340] smpboot: CPU 4 is now offline
[  175.918465] smpboot: CPU 5 is now offline
[  176.016750] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  176.050557] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  176.083682] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  176.106441] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  176.240380] smpboot: CPU 3 is now offline
[  176.296569] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  176.378557] smpboot: CPU 2 is now offline
[  176.397846] smpboot: CPU 3 is now offline
[  176.408240] smpboot: CPU 4 is now offline
[  176.421353] smpboot: CPU 5 is now offline
[  176.521864] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  176.553392] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  176.578772] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  176.599830] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  176.734523] smpboot: CPU 5 is now offline
[  176.787382] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  176.868790] smpboot: CPU 2 is now offline
[  176.885840] smpboot: CPU 3 is now offline
[  176.897716] smpboot: CPU 4 is now offline
[  176.924663] smpboot: CPU 5 is now offline
[  177.022304] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  177.052271] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  177.083850] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  177.123418] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  177.264950] smpboot: CPU 3 is now offline
[  177.315344] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  177.396951] smpboot: CPU 2 is now offline
[  177.408376] smpboot: CPU 3 is now offline
[  177.426966] smpboot: CPU 4 is now offline
[  177.429167] select_fallback_rq: 18 callbacks suppressed
[  177.429171] process 15635 (cpu_sim) no longer affine to cpu5
[  177.429183] process 15588 (cpu_sim) no longer affine to cpu5
[  177.445425] smpboot: CPU 5 is now offline
[  177.546751] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  177.576530] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  177.609472] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  177.639314] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  177.767710] process 15588 (cpu_sim) no longer affine to cpu5
[  177.768131] process 15635 (cpu_sim) no longer affine to cpu5
[  177.786938] smpboot: CPU 5 is now offline
[  177.839993] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  177.919348] process 15588 (cpu_sim) no longer affine to cpu5
[  177.922261] process 15635 (cpu_sim) no longer affine to cpu5
[  177.937347] smpboot: CPU 5 is now offline
[  178.003310] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  178.089055] smpboot: CPU 2 is now offline
[  178.144444] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  178.225950] smpboot: CPU 2 is now offline
[  178.243460] smpboot: CPU 3 is now offline
[  178.257689] smpboot: CPU 4 is now offline
[  178.262178] process 15588 (cpu_sim) no longer affine to cpu5
[  178.262197] process 15635 (cpu_sim) no longer affine to cpu5
[  178.278476] smpboot: CPU 5 is now offline
[  178.375999] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  178.402380] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  178.434278] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  178.472520] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  178.613013] smpboot: CPU 4 is now offline
[  178.666470] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  178.746965] smpboot: CPU 2 is now offline
[  178.759951] smpboot: CPU 3 is now offline
[  178.777060] smpboot: CPU 4 is now offline
[  178.782159] process 15588 (cpu_sim) no longer affine to cpu5
[  178.782174] process 15635 (cpu_sim) no longer affine to cpu5
[  178.796222] smpboot: CPU 5 is now offline
[  178.905344] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  178.934294] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  178.961949] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  178.996325] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  179.144159] smpboot: CPU 5 is now offline
[  179.216324] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  179.324238] smpboot: CPU 2 is now offline
[  179.346943] smpboot: CPU 3 is now offline
[  179.365418] smpboot: CPU 4 is now offline
[  179.387348] smpboot: CPU 5 is now offline
[  179.494308] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  179.523549] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  179.548403] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  179.578413] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  179.714110] smpboot: CPU 3 is now offline
[  179.764365] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  179.857163] smpboot: CPU 5 is now offline
[  179.925776] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  180.013513] smpboot: CPU 2 is now offline
[  180.033644] smpboot: CPU 3 is now offline
[  180.042718] smpboot: CPU 4 is now offline
[  180.058409] smpboot: CPU 5 is now offline
[  180.154380] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  180.182751] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  180.220901] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  180.256605] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  180.396944] smpboot: CPU 3 is now offline
[  180.453409] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  180.552010] smpboot: CPU 2 is now offline
[  180.574412] smpboot: CPU 3 is now offline
[  180.584672] smpboot: CPU 4 is now offline
[  180.599498] smpboot: CPU 5 is now offline
[  180.696608] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  180.725429] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  180.751829] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  180.784916] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  180.924710] smpboot: CPU 3 is now offline
[  180.978537] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  181.063457] smpboot: CPU 5 is now offline
[  181.124641] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  181.206606] smpboot: CPU 2 is now offline
[  181.259503] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  181.338246] smpboot: CPU 4 is now offline
[  181.386490] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  181.472931] smpboot: CPU 2 is now offline
[  181.485932] smpboot: CPU 3 is now offline
[  181.504276] smpboot: CPU 4 is now offline
[  181.521810] smpboot: CPU 5 is now offline
[  181.627353] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  181.656705] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  181.683763] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  181.718990] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  181.858630] smpboot: CPU 3 is now offline
[  181.917798] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  181.999869] smpboot: CPU 2 is now offline
[  182.054366] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  182.147694] smpboot: CPU 2 is now offline
[  182.165361] smpboot: CPU 3 is now offline
[  182.183028] smpboot: CPU 4 is now offline
[  182.202127] smpboot: CPU 5 is now offline
[  182.296775] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  182.325131] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  182.359685] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  182.388762] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  182.528014] smpboot: CPU 4 is now offline
[  182.584033] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  182.664916] smpboot: CPU 5 is now offline
[  182.722877] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  182.811993] smpboot: CPU 3 is now offline
[  182.867395] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  182.949124] smpboot: CPU 2 is now offline
[  182.975415] smpboot: CPU 3 is now offline
[  182.994180] smpboot: CPU 4 is now offline
[  183.011134] smpboot: CPU 5 is now offline
[  183.108392] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  183.137030] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  183.169484] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  183.198341] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  183.324624] select_fallback_rq: 14 callbacks suppressed
[  183.324628] process 15635 (cpu_sim) no longer affine to cpu5
[  183.324644] process 15588 (cpu_sim) no longer affine to cpu5
[  183.338859] smpboot: CPU 5 is now offline
[  183.402292] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  183.502212] smpboot: CPU 2 is now offline
[  183.550682] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  183.632945] smpboot: CPU 2 is now offline
[  183.646431] smpboot: CPU 3 is now offline
[  183.660815] smpboot: CPU 4 is now offline
[  183.665156] process 15588 (cpu_sim) no longer affine to cpu5
[  183.665172] process 15635 (cpu_sim) no longer affine to cpu5
[  183.678530] smpboot: CPU 5 is now offline
[  183.781428] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  183.808537] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  183.838614] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  183.869116] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  184.005935] smpboot: CPU 4 is now offline
[  184.056647] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  184.141278] smpboot: CPU 4 is now offline
[  184.192640] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  184.259827] process 15635 (cpu_sim) no longer affine to cpu5
[  184.259845] process 15588 (cpu_sim) no longer affine to cpu5
[  184.279148] smpboot: CPU 5 is now offline
[  184.335891] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  184.420051] smpboot: CPU 3 is now offline
[  184.477358] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  184.563236] smpboot: CPU 2 is now offline
[  184.581169] smpboot: CPU 3 is now offline
[  184.601618] smpboot: CPU 4 is now offline
[  184.614168] process 15588 (cpu_sim) no longer affine to cpu5
[  184.614190] process 15635 (cpu_sim) no longer affine to cpu5
[  184.628387] smpboot: CPU 5 is now offline
[  184.736160] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  184.772227] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  184.795278] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  184.825820] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  184.949158] process 15588 (cpu_sim) no longer affine to cpu5
[  184.949174] process 15635 (cpu_sim) no longer affine to cpu5
[  184.968987] smpboot: CPU 5 is now offline
[  185.035275] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  185.125906] smpboot: CPU 2 is now offline
[  185.183910] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  185.264003] smpboot: CPU 3 is now offline
[  185.321402] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  185.404988] smpboot: CPU 3 is now offline
[  185.460678] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  185.546117] smpboot: CPU 2 is now offline
[  185.562886] smpboot: CPU 3 is now offline
[  185.572790] smpboot: CPU 4 is now offline
[  185.612488] smpboot: CPU 5 is now offline
[  185.712279] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  185.736317] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  185.770007] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  185.797792] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  185.946879] smpboot: CPU 2 is now offline
[  185.998519] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  186.085982] smpboot: CPU 2 is now offline
[  186.103383] smpboot: CPU 3 is now offline
[  186.113635] smpboot: CPU 4 is now offline
[  186.126337] smpboot: CPU 5 is now offline
[  186.225334] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  186.248714] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  186.277282] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  186.301552] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  186.446534] smpboot: CPU 5 is now offline
[  186.508416] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  186.596412] smpboot: CPU 2 is now offline
[  186.650771] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  186.732262] smpboot: CPU 2 is now offline
[  186.748896] smpboot: CPU 3 is now offline
[  186.760773] smpboot: CPU 4 is now offline
[  186.781845] smpboot: CPU 5 is now offline
[  186.882290] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  186.908057] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  186.938170] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  186.971306] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  187.106648] smpboot: CPU 4 is now offline
[  187.159520] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  187.240922] smpboot: CPU 2 is now offline
[  187.252981] smpboot: CPU 3 is now offline
[  187.268588] smpboot: CPU 4 is now offline
[  187.281602] smpboot: CPU 5 is now offline
[  187.379395] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  187.401167] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  187.438990] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  187.478440] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  187.613429] smpboot: CPU 2 is now offline
[  187.672400] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  187.748767] smpboot: CPU 2 is now offline
[  187.805409] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  187.893815] smpboot: CPU 5 is now offline
[  187.961455] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  188.054906] smpboot: CPU 2 is now offline
[  188.074886] smpboot: CPU 3 is now offline
[  188.092901] smpboot: CPU 4 is now offline
[  188.112234] smpboot: CPU 5 is now offline
[  188.209288] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  188.241755] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  188.277734] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  188.312323] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  188.444823] smpboot: CPU 2 is now offline
[  188.497182] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  188.592012] smpboot: CPU 2 is now offline
[  188.608881] smpboot: CPU 3 is now offline
[  188.621747] smpboot: CPU 4 is now offline
[  188.626168] select_fallback_rq: 14 callbacks suppressed
[  188.626172] process 15635 (cpu_sim) no longer affine to cpu5
[  188.626606] process 15588 (cpu_sim) no longer affine to cpu5
[  188.639782] smpboot: CPU 5 is now offline
[  188.742280] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  188.773274] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  188.800276] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  188.830427] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  188.964059] process 15635 (cpu_sim) no longer affine to cpu5
[  188.965898] process 15588 (cpu_sim) no longer affine to cpu5
[  188.981163] smpboot: CPU 5 is now offline
[  189.042566] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  189.131176] smpboot: CPU 2 is now offline
[  189.149792] smpboot: CPU 3 is now offline
[  189.158105] smpboot: CPU 4 is now offline
[  189.166949] process 15635 (cpu_sim) no longer affine to cpu5
[  189.166970] process 15588 (cpu_sim) no longer affine to cpu5
[  189.181451] smpboot: CPU 5 is now offline
[  189.290810] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  189.311503] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  189.346344] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  189.373235] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  189.515958] smpboot: CPU 2 is now offline
[  189.566763] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  189.646946] smpboot: CPU 3 is now offline
[  189.702518] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  189.786270] smpboot: CPU 3 is now offline
[  189.845027] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  189.926589] smpboot: CPU 2 is now offline
[  189.938754] smpboot: CPU 3 is now offline
[  189.949639] smpboot: CPU 4 is now offline
[  189.952159] process 15588 (cpu_sim) no longer affine to cpu5
[  189.952174] process 15635 (cpu_sim) no longer affine to cpu5
[  189.975031] smpboot: CPU 5 is now offline
[  190.075339] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  190.103215] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  190.131295] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  190.161226] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  190.300048] smpboot: CPU 3 is now offline
[  190.349371] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  190.429391] smpboot: CPU 2 is now offline
[  190.446775] smpboot: CPU 3 is now offline
[  190.467763] smpboot: CPU 4 is now offline
[  190.469160] process 15635 (cpu_sim) no longer affine to cpu5
[  190.469174] process 15588 (cpu_sim) no longer affine to cpu5
[  190.481130] smpboot: CPU 5 is now offline
[  190.578359] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  190.638303] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  190.664831] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  190.697296] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  190.832927] smpboot: CPU 4 is now offline
[  190.895503] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  190.985952] smpboot: CPU 2 is now offline
[  191.041083] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  191.125328] smpboot: CPU 2 is now offline
[  191.178596] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  191.268041] smpboot: CPU 4 is now offline
[  191.330874] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  191.436406] smpboot: CPU 5 is now offline
[  191.515592] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  191.621182] smpboot: CPU 2 is now offline
[  191.641004] smpboot: CPU 3 is now offline
[  191.655170] smpboot: CPU 4 is now offline
[  191.670575] smpboot: CPU 5 is now offline
[  191.780295] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  191.806853] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  191.840569] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  191.872462] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  192.025907] smpboot: CPU 2 is now offline
[  192.079443] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  192.160897] smpboot: CPU 3 is now offline
[  192.214048] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  192.295252] smpboot: CPU 2 is now offline
[  192.307190] smpboot: CPU 3 is now offline
[  192.320310] smpboot: CPU 4 is now offline
[  192.335743] smpboot: CPU 5 is now offline
[  192.438289] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  192.464272] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  192.498816] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  192.529428] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  192.668826] smpboot: CPU 3 is now offline
[  192.720360] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  192.804890] smpboot: CPU 2 is now offline
[  192.821368] smpboot: CPU 3 is now offline
[  192.836171] smpboot: CPU 4 is now offline
[  192.859889] smpboot: CPU 5 is now offline
[  192.964402] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  192.987991] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  193.022369] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  193.055050] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  193.197845] smpboot: CPU 2 is now offline
[  193.253337] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  193.337337] smpboot: CPU 3 is now offline
[  193.398489] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  193.482872] smpboot: CPU 2 is now offline
[  193.512889] smpboot: CPU 3 is now offline
[  193.528038] smpboot: CPU 4 is now offline
[  193.549796] smpboot: CPU 5 is now offline
[  193.649724] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  193.683574] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  193.716888] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  193.742562] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  193.871843] smpboot: CPU 4 is now offline
[  193.928978] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  194.014862] smpboot: CPU 4 is now offline
[  194.066808] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  194.151914] smpboot: CPU 2 is now offline
[  194.169687] smpboot: CPU 3 is now offline
[  194.182226] smpboot: CPU 4 is now offline
[  194.190165] select_fallback_rq: 10 callbacks suppressed
[  194.190169] process 15635 (cpu_sim) no longer affine to cpu5
[  194.190184] process 15588 (cpu_sim) no longer affine to cpu5
[  194.205155] smpboot: CPU 5 is now offline
[  194.320108] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  194.359048] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  194.390565] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  194.421595] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  194.553698] smpboot: CPU 2 is now offline
[  194.611909] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  194.700532] smpboot: CPU 2 is now offline
[  194.716845] smpboot: CPU 3 is now offline
[  194.733494] smpboot: CPU 4 is now offline
[  194.740236] process 15635 (cpu_sim) no longer affine to cpu5
[  194.740254] process 15588 (cpu_sim) no longer affine to cpu5
[  194.755342] smpboot: CPU 5 is now offline
[  194.863342] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  194.888619] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  194.922522] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  194.951472] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  195.088818] smpboot: CPU 4 is now offline
[  195.141871] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  195.223951] smpboot: CPU 3 is now offline
[  195.282333] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  195.366958] smpboot: CPU 2 is now offline
[  195.389152] smpboot: CPU 3 is now offline
[  195.409099] smpboot: CPU 4 is now offline
[  195.428406] smpboot: CPU 5 is now offline
[  195.525340] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  195.548424] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  195.577421] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  195.601925] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  195.734476] smpboot: CPU 2 is now offline
[  195.788608] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  195.874273] smpboot: CPU 2 is now offline
[  195.893700] smpboot: CPU 3 is now offline
[  195.902702] smpboot: CPU 4 is now offline
[  195.911211] process 15588 (cpu_sim) no longer affine to cpu5
[  195.911226] process 15635 (cpu_sim) no longer affine to cpu5
[  195.925249] smpboot: CPU 5 is now offline
[  196.023968] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  196.061394] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  196.096324] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  196.130419] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  196.267864] smpboot: CPU 2 is now offline
[  196.322672] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  196.405165] smpboot: CPU 2 is now offline
[  196.460390] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  196.539009] smpboot: CPU 2 is now offline
[  196.553825] smpboot: CPU 3 is now offline
[  196.563607] smpboot: CPU 4 is now offline
[  196.570169] process 15588 (cpu_sim) no longer affine to cpu5
[  196.570183] process 15635 (cpu_sim) no longer affine to cpu5
[  196.584655] smpboot: CPU 5 is now offline
[  196.690855] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  196.724914] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  196.756555] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  196.785694] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  196.924922] smpboot: CPU 3 is now offline
[  196.974781] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  197.055814] smpboot: CPU 2 is now offline
[  197.106562] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  197.190612] smpboot: CPU 3 is now offline
[  197.245918] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  197.324502] smpboot: CPU 2 is now offline
[  197.339885] smpboot: CPU 3 is now offline
[  197.350493] smpboot: CPU 4 is now offline
[  197.358524] process 15635 (cpu_sim) no longer affine to cpu5
[  197.361192] process 15588 (cpu_sim) no longer affine to cpu5
[  197.373148] smpboot: CPU 5 is now offline
[  197.474287] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  197.504547] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  197.535155] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  197.571210] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  197.715827] smpboot: CPU 2 is now offline
[  197.772042] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  197.853070] smpboot: CPU 2 is now offline
[  197.867750] smpboot: CPU 3 is now offline
[  197.878765] smpboot: CPU 4 is now offline
[  197.900808] smpboot: CPU 5 is now offline
[  198.008830] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  198.041587] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  198.074811] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  198.109737] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  198.250579] smpboot: CPU 4 is now offline
[  198.313332] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  198.403516] smpboot: CPU 3 is now offline
[  198.455954] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  198.536632] smpboot: CPU 2 is now offline
[  198.554880] smpboot: CPU 3 is now offline
[  198.567887] smpboot: CPU 4 is now offline
[  198.588197] smpboot: CPU 5 is now offline
[  198.690600] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  198.721297] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  198.749197] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  198.783457] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  198.917832] smpboot: CPU 4 is now offline
[  198.977448] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  199.059095] smpboot: CPU 2 is now offline
[  199.073164] smpboot: CPU 3 is now offline
[  199.083845] smpboot: CPU 4 is now offline
[  199.103497] smpboot: CPU 5 is now offline
[  199.218581] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  199.248033] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  199.272421] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  199.308269] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  199.446002] smpboot: CPU 2 is now offline
[  199.514819] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  199.598617] smpboot: CPU 4 is now offline
[  199.648550] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  199.740865] smpboot: CPU 2 is now offline
[  199.793893] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  199.876822] smpboot: CPU 2 is now offline
[  199.892555] smpboot: CPU 3 is now offline
[  199.909593] smpboot: CPU 4 is now offline
[  199.913230] select_fallback_rq: 6 callbacks suppressed
[  199.913233] process 15588 (cpu_sim) no longer affine to cpu5
[  199.913824] process 15635 (cpu_sim) no longer affine to cpu5
[  199.925888] smpboot: CPU 5 is now offline
[  200.027600] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  200.064486] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  200.097168] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  200.134883] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  200.270340] smpboot: CPU 3 is now offline
[  200.328456] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  200.401162] process 15588 (cpu_sim) no longer affine to cpu5
[  200.401183] process 15635 (cpu_sim) no longer affine to cpu5
[  200.422528] smpboot: CPU 5 is now offline
[  200.481286] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  200.576268] smpboot: CPU 3 is now offline
[  200.632913] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  200.718060] smpboot: CPU 2 is now offline
[  200.730293] smpboot: CPU 3 is now offline
[  200.747819] smpboot: CPU 4 is now offline
[  200.752173] process 15588 (cpu_sim) no longer affine to cpu5
[  200.752195] process 15635 (cpu_sim) no longer affine to cpu5
[  200.767503] smpboot: CPU 5 is now offline
[  200.873281] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  200.900370] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  200.931527] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  200.957320] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  201.096250] smpboot: CPU 2 is now offline
[  201.155272] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  201.248860] smpboot: CPU 2 is now offline
[  201.305389] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  201.389124] smpboot: CPU 2 is now offline
[  201.407826] smpboot: CPU 3 is now offline
[  201.418016] smpboot: CPU 4 is now offline
[  201.426160] process 15588 (cpu_sim) no longer affine to cpu5
[  201.426688] process 15635 (cpu_sim) no longer affine to cpu5
[  201.439517] smpboot: CPU 5 is now offline
[  201.539287] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  201.564877] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  201.595952] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  201.628245] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  201.775865] smpboot: CPU 3 is now offline
[  201.822398] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  201.907866] smpboot: CPU 3 is now offline
[  201.958531] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  202.038641] smpboot: CPU 4 is now offline
[  202.094627] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  202.174732] smpboot: CPU 2 is now offline
[  202.234367] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  202.303433] process 15588 (cpu_sim) no longer affine to cpu5
[  202.303448] process 15635 (cpu_sim) no longer affine to cpu5
[  202.322853] smpboot: CPU 5 is now offline
[  202.380426] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  202.482430] smpboot: CPU 2 is now offline
[  202.500685] smpboot: CPU 3 is now offline
[  202.519126] smpboot: CPU 4 is now offline
[  202.545315] smpboot: CPU 5 is now offline
[  202.644231] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  202.679281] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  202.711076] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  202.739609] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  202.889121] smpboot: CPU 3 is now offline
[  202.945607] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  203.032064] smpboot: CPU 4 is now offline
[  203.098425] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  203.194835] smpboot: CPU 3 is now offline
[  203.252122] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  203.339404] smpboot: CPU 2 is now offline
[  203.360708] smpboot: CPU 3 is now offline
[  203.373029] smpboot: CPU 4 is now offline
[  203.390268] smpboot: CPU 5 is now offline
[  203.501431] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  203.536508] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  203.578326] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  203.616558] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  203.757637] smpboot: CPU 3 is now offline
[  203.812553] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  203.903228] smpboot: CPU 2 is now offline
[  203.917227] smpboot: CPU 3 is now offline
[  203.931057] smpboot: CPU 4 is now offline
[  203.946166] smpboot: CPU 5 is now offline
[  204.060387] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  204.087269] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  204.116377] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  204.151355] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  204.292834] smpboot: CPU 3 is now offline
[  204.382343] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  204.464915] smpboot: CPU 2 is now offline
[  204.476820] smpboot: CPU 3 is now offline
[  204.493512] smpboot: CPU 4 is now offline
[  204.509283] smpboot: CPU 5 is now offline
[  204.612282] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  204.639272] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  204.664965] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  204.697629] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  204.836871] smpboot: CPU 3 is now offline
[  204.886376] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  204.968711] smpboot: CPU 3 is now offline
[  205.021744] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  205.103402] smpboot: CPU 5 is now offline
[  205.152337] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  205.232463] smpboot: CPU 2 is now offline
[  205.242749] smpboot: CPU 3 is now offline
[  205.257703] smpboot: CPU 4 is now offline
[  205.266657] smpboot: CPU 5 is now offline
[  205.360355] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  205.381355] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  205.403370] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  205.425402] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  208.260436] smpboot: CPU 4 is now offline
[  208.314326] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  208.400910] smpboot: CPU 3 is now offline
[  208.453508] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  208.542798] smpboot: CPU 2 is now offline
[  208.559321] smpboot: CPU 3 is now offline
[  208.574821] smpboot: CPU 4 is now offline
[  208.584683] smpboot: CPU 5 is now offline
[  208.685282] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  208.709355] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  208.737893] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  208.766856] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  208.900890] smpboot: CPU 5 is now offline
[  208.947402] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  209.019774] select_fallback_rq: 7 callbacks suppressed
[  209.019777] process 28906 (cpu_sim) no longer affine to cpu3
[  209.029452] smpboot: CPU 3 is now offline
[  209.084576] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  209.156159] process 28906 (cpu_sim) no longer affine to cpu3
[  209.168006] smpboot: CPU 3 is now offline
[  209.219381] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  209.309467] smpboot: CPU 2 is now offline
[  209.361858] smpboot: CPU 3 is now offline
[  209.367600] process 28957 (cpu_sim) no longer affine to cpu4
[  209.377793] smpboot: CPU 4 is now offline
[  209.386087] process 28957 (cpu_sim) no longer affine to cpu5
[  209.387966] process 28906 (cpu_sim) no longer affine to cpu5
[  209.403157] smpboot: CPU 5 is now offline
[  209.506799] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  209.528824] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  209.544325] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  209.571350] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  209.698810] smpboot: CPU 4 is now offline
[  209.748468] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  209.823170] process 28906 (cpu_sim) no longer affine to cpu2
[  209.837875] smpboot: CPU 2 is now offline
[  209.851341] smpboot: CPU 3 is now offline
[  209.853850] process 28957 (cpu_sim) no longer affine to cpu4
[  209.861837] smpboot: CPU 4 is now offline
[  209.869969] process 28957 (cpu_sim) no longer affine to cpu5
[  209.871837] process 28906 (cpu_sim) no longer affine to cpu5
[  209.882027] smpboot: CPU 5 is now offline
[  209.984758] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  210.002362] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  210.024387] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  210.044422] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  210.174358] smpboot: CPU 3 is now offline
[  210.230597] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  210.314786] smpboot: CPU 2 is now offline
[  210.361347] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  210.443806] smpboot: CPU 3 is now offline
[  210.493598] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  210.573385] smpboot: CPU 2 is now offline
[  210.622313] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  210.709095] smpboot: CPU 2 is now offline
[  210.723156] smpboot: CPU 3 is now offline
[  210.735179] process 28906 (cpu_sim) no longer affine to cpu4
[  210.745258] smpboot: CPU 4 is now offline
[  210.762804] smpboot: CPU 5 is now offline
[  210.866451] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  210.887484] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  210.912376] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  210.940015] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  211.072282] smpboot: CPU 5 is now offline
[  211.124407] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  211.204495] smpboot: CPU 3 is now offline
[  211.257421] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  211.343561] smpboot: CPU 2 is now offline
[  211.354734] smpboot: CPU 3 is now offline
[  211.368639] smpboot: CPU 4 is now offline
[  211.383693] smpboot: CPU 5 is now offline
[  211.484548] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  211.510490] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  211.541727] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  211.569452] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  211.709320] smpboot: CPU 2 is now offline
[  211.765363] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  211.855543] smpboot: CPU 5 is now offline
[  211.916455] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  212.004941] smpboot: CPU 2 is now offline
[  212.016207] smpboot: CPU 3 is now offline
[  212.033385] smpboot: CPU 4 is now offline
[  212.056542] smpboot: CPU 5 is now offline
[  212.154414] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  212.173321] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  212.192348] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  212.218470] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  212.354803] smpboot: CPU 5 is now offline
[  212.407426] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  212.491856] smpboot: CPU 4 is now offline
[  212.545595] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  212.626456] smpboot: CPU 5 is now offline
[  212.677382] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  212.756804] smpboot: CPU 2 is now offline
[  212.769815] smpboot: CPU 3 is now offline
[  212.797148] smpboot: CPU 4 is now offline
[  212.814783] smpboot: CPU 5 is now offline
[  212.914016] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  212.933032] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  212.950368] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  212.969515] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  213.099775] smpboot: CPU 5 is now offline
[  213.157465] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  213.243052] smpboot: CPU 2 is now offline
[  213.304387] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  213.391842] smpboot: CPU 2 is now offline
[  213.414230] smpboot: CPU 3 is now offline
[  213.440151] smpboot: CPU 4 is now offline
[  213.464603] smpboot: CPU 5 is now offline
[  213.569899] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  213.597571] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  213.619344] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  213.638493] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  213.769773] smpboot: CPU 5 is now offline
[  213.814558] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  213.896799] smpboot: CPU 4 is now offline
[  213.954393] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  214.034556] smpboot: CPU 2 is now offline
[  214.098403] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  214.182762] smpboot: CPU 2 is now offline
[  214.200009] smpboot: CPU 3 is now offline
[  214.225164] select_fallback_rq: 17 callbacks suppressed
[  214.225168] process 28957 (cpu_sim) no longer affine to cpu4
[  214.225183] process 28906 (cpu_sim) no longer affine to cpu4
[  214.239148] smpboot: CPU 4 is now offline
[  214.258667] smpboot: CPU 5 is now offline
[  214.364350] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  214.417404] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  214.437443] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  214.458314] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  214.589857] smpboot: CPU 5 is now offline
[  214.636528] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  214.722858] smpboot: CPU 2 is now offline
[  214.731176] process 28957 (cpu_sim) no longer affine to cpu3
[  214.731203] process 28906 (cpu_sim) no longer affine to cpu3
[  214.748354] smpboot: CPU 3 is now offline
[  214.757185] process 28906 (cpu_sim) no longer affine to cpu4
[  214.757218] process 28957 (cpu_sim) no longer affine to cpu4
[  214.780093] smpboot: CPU 4 is now offline
[  214.800510] smpboot: CPU 5 is now offline
[  214.906673] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  214.935419] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  214.956435] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  214.974332] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  215.110394] smpboot: CPU 4 is now offline
[  215.167429] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  215.253135] smpboot: CPU 2 is now offline
[  215.268188] process 28906 (cpu_sim) no longer affine to cpu3
[  215.268217] process 28957 (cpu_sim) no longer affine to cpu3
[  215.285908] smpboot: CPU 3 is now offline
[  215.323163] smpboot: CPU 4 is now offline
[  215.346156] smpboot: CPU 5 is now offline
[  215.458284] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  215.476329] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  215.500382] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  215.523408] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  215.653700] smpboot: CPU 5 is now offline
[  215.707362] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  215.795806] smpboot: CPU 2 is now offline
[  215.805807] process 28957 (cpu_sim) no longer affine to cpu3
[  215.820816] smpboot: CPU 3 is now offline
[  215.828165] process 28906 (cpu_sim) no longer affine to cpu4
[  215.849113] smpboot: CPU 4 is now offline
[  215.888246] smpboot: CPU 5 is now offline
[  215.993374] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  216.014607] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  216.031349] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  216.053398] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  216.187746] smpboot: CPU 2 is now offline
[  216.242351] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  216.325547] smpboot: CPU 2 is now offline
[  216.341247] smpboot: CPU 3 is now offline
[  216.360436] smpboot: CPU 4 is now offline
[  216.378812] smpboot: CPU 5 is now offline
[  216.475298] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  216.496804] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  216.523836] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  216.548509] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  216.682249] smpboot: CPU 3 is now offline
[  216.736369] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  216.820366] smpboot: CPU 2 is now offline
[  216.845677] smpboot: CPU 3 is now offline
[  216.874307] smpboot: CPU 4 is now offline
[  216.889875] smpboot: CPU 5 is now offline
[  216.991291] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  217.010490] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  217.029336] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  217.051607] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  217.179285] smpboot: CPU 5 is now offline
[  217.224399] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  217.310774] smpboot: CPU 2 is now offline
[  217.326573] smpboot: CPU 3 is now offline
[  217.349543] smpboot: CPU 4 is now offline
[  217.363462] smpboot: CPU 5 is now offline
[  217.461046] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  217.484497] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  217.504289] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  217.525350] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  217.660691] smpboot: CPU 5 is now offline
[  217.711345] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  217.799832] smpboot: CPU 2 is now offline
[  217.818379] smpboot: CPU 3 is now offline
[  217.841271] smpboot: CPU 4 is now offline
[  217.861647] smpboot: CPU 5 is now offline
[  217.957409] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  217.976363] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  217.992370] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  218.023328] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  218.155562] smpboot: CPU 5 is now offline
[  218.204498] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  218.289809] smpboot: CPU 4 is now offline
[  218.346378] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  218.431080] smpboot: CPU 2 is now offline
[  218.453192] smpboot: CPU 3 is now offline
[  218.471047] smpboot: CPU 4 is now offline
[  218.486444] smpboot: CPU 5 is now offline
[  218.581434] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  218.602449] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  218.621351] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  218.639431] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  218.769612] smpboot: CPU 5 is now offline
[  218.829478] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  218.909030] smpboot: CPU 3 is now offline
[  218.967423] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  219.055908] smpboot: CPU 2 is now offline
[  219.076745] smpboot: CPU 3 is now offline
[  219.102517] smpboot: CPU 4 is now offline
[  219.123681] smpboot: CPU 5 is now offline
[  219.218431] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  219.238376] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  219.256510] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  219.280400] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  219.403561] select_fallback_rq: 19 callbacks suppressed
[  219.403565] process 28957 (cpu_sim) no longer affine to cpu2
[  219.452673] smpboot: CPU 2 is now offline
[  219.504369] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  219.589497] smpboot: CPU 5 is now offline
[  219.644466] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  219.726819] smpboot: CPU 4 is now offline
[  219.776428] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  219.859927] process 28957 (cpu_sim) no longer affine to cpu2
[  219.869737] smpboot: CPU 2 is now offline
[  219.883352] process 28906 (cpu_sim) no longer affine to cpu3
[  219.897795] smpboot: CPU 3 is now offline
[  219.903168] process 28957 (cpu_sim) no longer affine to cpu4
[  219.920332] smpboot: CPU 4 is now offline
[  219.936654] smpboot: CPU 5 is now offline
[  220.037287] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  220.062325] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  220.084461] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  220.116467] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  220.255739] smpboot: CPU 2 is now offline
[  220.313679] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  220.399129] smpboot: CPU 2 is now offline
[  220.416573] smpboot: CPU 3 is now offline
[  220.423167] process 28957 (cpu_sim) no longer affine to cpu4
[  220.425499] process 28906 (cpu_sim) no longer affine to cpu4
[  220.443294] smpboot: CPU 4 is now offline
[  220.454763] smpboot: CPU 5 is now offline
[  220.555565] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  220.586897] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  220.617862] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  220.651511] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  220.787358] smpboot: CPU 5 is now offline
[  220.842516] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  220.922853] smpboot: CPU 3 is now offline
[  220.975347] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  221.048841] process 28957 (cpu_sim) no longer affine to cpu2
[  221.057738] smpboot: CPU 2 is now offline
[  221.077086] smpboot: CPU 3 is now offline
[  221.083170] process 28906 (cpu_sim) no longer affine to cpu4
[  221.083189] process 28957 (cpu_sim) no longer affine to cpu4
[  221.100161] smpboot: CPU 4 is now offline
[  221.121677] smpboot: CPU 5 is now offline
[  221.215355] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  221.234387] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  221.260343] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  221.296694] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  221.437131] smpboot: CPU 2 is now offline
[  221.490469] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  221.579740] smpboot: CPU 2 is now offline
[  221.594723] smpboot: CPU 3 is now offline
[  221.600170] process 28957 (cpu_sim) no longer affine to cpu4
[  221.618158] smpboot: CPU 4 is now offline
[  221.636731] smpboot: CPU 5 is now offline
[  221.732151] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  221.764476] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  221.795297] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  221.837682] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  221.969857] smpboot: CPU 3 is now offline
[  222.021315] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  222.101330] smpboot: CPU 2 is now offline
[  222.114097] smpboot: CPU 3 is now offline
[  222.138414] smpboot: CPU 4 is now offline
[  222.151005] smpboot: CPU 5 is now offline
[  222.250291] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  222.276323] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  222.303905] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  222.328336] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  222.460784] smpboot: CPU 5 is now offline
[  222.509181] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  222.590109] smpboot: CPU 2 is now offline
[  222.607088] smpboot: CPU 3 is now offline
[  222.633652] smpboot: CPU 4 is now offline
[  222.649695] smpboot: CPU 5 is now offline
[  222.744518] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  222.768432] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  222.797278] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  222.826954] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  222.961987] smpboot: CPU 4 is now offline
[  223.015563] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  223.106186] smpboot: CPU 2 is now offline
[  223.126904] smpboot: CPU 3 is now offline
[  223.146835] smpboot: CPU 4 is now offline
[  223.167321] smpboot: CPU 5 is now offline
[  223.264387] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  223.294019] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  223.325081] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  223.362365] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  223.489686] smpboot: CPU 2 is now offline
[  223.542067] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  223.623762] smpboot: CPU 2 is now offline
[  223.645317] smpboot: CPU 3 is now offline
[  223.667148] smpboot: CPU 4 is now offline
[  223.679862] smpboot: CPU 5 is now offline
[  223.773391] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  223.802309] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  223.832046] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  223.861829] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  224.001736] smpboot: CPU 5 is now offline
[  224.055308] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  224.144765] smpboot: CPU 2 is now offline
[  224.206640] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  224.301729] smpboot: CPU 2 is now offline
[  224.327738] smpboot: CPU 3 is now offline
[  224.346408] smpboot: CPU 4 is now offline
[  224.378479] smpboot: CPU 5 is now offline
[  224.473832] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  224.535329] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  224.579617] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  224.612337] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  224.730157] select_fallback_rq: 8 callbacks suppressed
[  224.730161] process 28957 (cpu_sim) no longer affine to cpu4
[  224.730176] process 28906 (cpu_sim) no longer affine to cpu4
[  224.750121] smpboot: CPU 4 is now offline
[  224.814655] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  224.902723] smpboot: CPU 3 is now offline
[  224.963358] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  225.050711] smpboot: CPU 2 is now offline
[  225.109378] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  225.179329] process 28957 (cpu_sim) no longer affine to cpu4
[  225.189386] smpboot: CPU 4 is now offline
[  225.251347] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  225.339868] smpboot: CPU 4 is now offline
[  225.400615] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  225.475169] process 28957 (cpu_sim) no longer affine to cpu4
[  225.475524] process 28906 (cpu_sim) no longer affine to cpu4
[  225.493735] smpboot: CPU 4 is now offline
[  225.557365] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  225.648171] smpboot: CPU 3 is now offline
[  225.705391] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  225.792442] smpboot: CPU 2 is now offline
[  225.807486] smpboot: CPU 3 is now offline
[  225.815158] process 28957 (cpu_sim) no longer affine to cpu4
[  225.815173] process 28906 (cpu_sim) no longer affine to cpu4
[  225.832206] smpboot: CPU 4 is now offline
[  225.847687] smpboot: CPU 5 is now offline
[  225.951882] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  225.987748] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  226.028772] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  226.054314] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  226.188478] smpboot: CPU 3 is now offline
[  226.250399] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  226.335177] smpboot: CPU 5 is now offline
[  226.401329] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  226.501816] smpboot: CPU 2 is now offline
[  226.566421] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  226.669606] smpboot: CPU 2 is now offline
[  226.688473] smpboot: CPU 3 is now offline
[  226.708213] smpboot: CPU 4 is now offline
[  226.722707] smpboot: CPU 5 is now offline
[  226.828531] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  226.871994] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  226.903391] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  226.935915] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  227.072129] smpboot: CPU 2 is now offline
[  227.132376] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  227.225777] smpboot: CPU 2 is now offline
[  227.244711] smpboot: CPU 3 is now offline
[  227.255178] process 28957 (cpu_sim) no longer affine to cpu4
[  227.255200] process 28906 (cpu_sim) no longer affine to cpu4
[  227.283777] smpboot: CPU 4 is now offline
[  227.305156] smpboot: CPU 5 is now offline
[  227.407178] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  227.434281] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  227.466993] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  227.501750] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  227.636074] smpboot: CPU 3 is now offline
[  227.701324] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  227.784736] smpboot: CPU 2 is now offline
[  227.819780] smpboot: CPU 3 is now offline
[  227.829803] process 28957 (cpu_sim) no longer affine to cpu0
[  227.838785] smpboot: CPU 4 is now offline
[  227.863456] smpboot: CPU 5 is now offline
[  227.973400] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  228.005334] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  228.043283] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  228.077629] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  228.208849] smpboot: CPU 2 is now offline
[  228.259402] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  228.343812] smpboot: CPU 2 is now offline
[  228.359133] smpboot: CPU 3 is now offline
[  228.386579] smpboot: CPU 4 is now offline
[  228.401452] smpboot: CPU 5 is now offline
[  228.494347] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  228.528951] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  228.557687] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  228.589415] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  228.728940] smpboot: CPU 2 is now offline
[  228.780704] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  228.860689] smpboot: CPU 2 is now offline
[  228.873221] smpboot: CPU 3 is now offline
[  228.900281] smpboot: CPU 4 is now offline
[  228.928149] smpboot: CPU 5 is now offline
[  229.025280] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  229.054468] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  229.077310] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  229.108349] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  229.239730] smpboot: CPU 2 is now offline
[  229.298596] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  229.378992] smpboot: CPU 2 is now offline
[  229.392424] smpboot: CPU 3 is now offline
[  229.410009] smpboot: CPU 4 is now offline
[  229.425003] smpboot: CPU 5 is now offline
[  229.519511] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  229.575291] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  229.604340] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  229.637933] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  229.769708] smpboot: CPU 5 is now offline
[  229.828727] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  229.911711] smpboot: CPU 3 is now offline
[  229.965350] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  230.048995] smpboot: CPU 2 is now offline
[  230.067296] smpboot: CPU 3 is now offline
[  230.080605] select_fallback_rq: 7 callbacks suppressed
[  230.080609] process 28906 (cpu_sim) no longer affine to cpu4
[  230.083279] process 28957 (cpu_sim) no longer affine to cpu4
[  230.094637] smpboot: CPU 4 is now offline
[  230.110452] smpboot: CPU 5 is now offline
[  230.213677] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  230.244376] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  230.281282] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  230.313463] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  230.435159] process 28957 (cpu_sim) no longer affine to cpu4
[  230.435570] process 28906 (cpu_sim) no longer affine to cpu4
[  230.450621] smpboot: CPU 4 is now offline
[  230.519677] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  230.608948] smpboot: CPU 3 is now offline
[  230.666972] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  230.757130] smpboot: CPU 5 is now offline
[  230.815372] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  230.894172] smpboot: CPU 2 is now offline
[  230.908824] smpboot: CPU 3 is now offline
[  230.919158] process 28957 (cpu_sim) no longer affine to cpu4
[  230.919174] process 28906 (cpu_sim) no longer affine to cpu4
[  230.937466] smpboot: CPU 4 is now offline
[  230.951955] smpboot: CPU 5 is now offline
[  231.050733] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  231.084595] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  231.111446] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  231.145380] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  231.275439] smpboot: CPU 2 is now offline
[  231.336184] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  231.422969] smpboot: CPU 2 is now offline
[  231.443839] smpboot: CPU 3 is now offline
[  231.448173] process 28906 (cpu_sim) no longer affine to cpu4
[  231.464690] smpboot: CPU 4 is now offline
[  231.477987] smpboot: CPU 5 is now offline
[  231.578997] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  231.612896] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  231.642410] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  231.690260] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  231.828330] smpboot: CPU 5 is now offline
[  231.880629] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  231.966538] smpboot: CPU 5 is now offline
[  232.026622] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  232.109462] smpboot: CPU 2 is now offline
[  232.122531] smpboot: CPU 3 is now offline
[  232.130079] process 28957 (cpu_sim) no longer affine to cpu4
[  232.132488] process 28906 (cpu_sim) no longer affine to cpu4
[  232.146465] smpboot: CPU 4 is now offline
[  232.160309] smpboot: CPU 5 is now offline
[  232.269561] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  232.301869] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  232.344333] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  232.376880] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  232.496155] process 28957 (cpu_sim) no longer affine to cpu4
[  232.517391] smpboot: CPU 4 is now offline
[  232.570615] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  232.660453] smpboot: CPU 2 is now offline
[  232.680440] smpboot: CPU 3 is now offline
[  232.696672] smpboot: CPU 4 is now offline
[  232.713933] smpboot: CPU 5 is now offline
[  232.814492] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  232.847964] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  232.880336] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  232.912348] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  233.044098] smpboot: CPU 2 is now offline
[  233.104274] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  233.188748] smpboot: CPU 2 is now offline
[  233.204661] smpboot: CPU 3 is now offline
[  233.227159] smpboot: CPU 4 is now offline
[  233.242722] smpboot: CPU 5 is now offline
[  233.338408] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  233.367310] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  233.392293] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  233.427955] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  233.560531] smpboot: CPU 2 is now offline
[  233.614332] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  233.691011] smpboot: CPU 2 is now offline
[  233.704903] smpboot: CPU 3 is now offline
[  233.728541] smpboot: CPU 4 is now offline
[  233.742281] smpboot: CPU 5 is now offline
[  233.845278] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  233.873776] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  233.915532] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  233.950147] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  234.084653] smpboot: CPU 3 is now offline
[  234.139601] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  234.223462] smpboot: CPU 2 is now offline
[  234.235907] smpboot: CPU 3 is now offline
[  234.265516] smpboot: CPU 4 is now offline
[  234.284485] smpboot: CPU 5 is now offline
[  234.388281] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  234.418629] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  234.447264] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  234.476885] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  234.614587] smpboot: CPU 3 is now offline
[  234.686668] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  234.775012] smpboot: CPU 3 is now offline
[  234.827677] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  234.912589] smpboot: CPU 2 is now offline
[  234.929401] smpboot: CPU 3 is now offline
[  234.951017] smpboot: CPU 4 is now offline
[  234.974123] smpboot: CPU 5 is now offline
[  235.068363] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  235.098063] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  235.124829] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  235.159445] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  235.295545] smpboot: CPU 3 is now offline
[  235.345315] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  235.422156] select_fallback_rq: 9 callbacks suppressed
[  235.422160] process 28906 (cpu_sim) no longer affine to cpu4
[  235.425199] process 28957 (cpu_sim) no longer affine to cpu4
[  235.442022] smpboot: CPU 4 is now offline
[  235.502286] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  235.584957] smpboot: CPU 2 is now offline
[  235.603734] smpboot: CPU 3 is now offline
[  235.618157] process 28906 (cpu_sim) no longer affine to cpu4
[  235.620258] process 28957 (cpu_sim) no longer affine to cpu4
[  235.629258] smpboot: CPU 4 is now offline
[  235.647631] smpboot: CPU 5 is now offline
[  235.745295] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  235.776280] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  235.809869] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  235.840478] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  235.976437] smpboot: CPU 3 is now offline
[  236.031696] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  236.115762] smpboot: CPU 3 is now offline
[  236.170478] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  236.250593] smpboot: CPU 2 is now offline
[  236.284847] smpboot: CPU 3 is now offline
[  236.295402] process 28906 (cpu_sim) no longer affine to cpu4
[  236.295414] process 28957 (cpu_sim) no longer affine to cpu4
[  236.315188] smpboot: CPU 4 is now offline
[  236.328195] smpboot: CPU 5 is now offline
[  236.424919] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  236.451015] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  236.480413] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  236.511370] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  236.642648] smpboot: CPU 5 is now offline
[  236.695434] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  236.777783] smpboot: CPU 2 is now offline
[  236.830581] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  236.914802] smpboot: CPU 2 is now offline
[  236.936380] smpboot: CPU 3 is now offline
[  236.944889] process 28906 (cpu_sim) no longer affine to cpu4
[  236.957263] smpboot: CPU 4 is now offline
[  236.975172] smpboot: CPU 5 is now offline
[  237.070619] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  237.097622] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  237.131423] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  237.163385] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  237.293970] smpboot: CPU 2 is now offline
[  237.342467] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  237.424912] smpboot: CPU 2 is now offline
[  237.438691] smpboot: CPU 3 is now offline
[  237.441160] process 28906 (cpu_sim) no longer affine to cpu4
[  237.441173] process 28957 (cpu_sim) no longer affine to cpu4
[  237.459685] smpboot: CPU 4 is now offline
[  237.472682] smpboot: CPU 5 is now offline
[  237.578880] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  237.603830] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  237.634501] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  237.667860] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  237.812670] smpboot: CPU 2 is now offline
[  237.869431] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  237.951761] smpboot: CPU 5 is now offline
[  238.006591] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  238.090592] smpboot: CPU 3 is now offline
[  238.147516] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  238.238245] smpboot: CPU 2 is now offline
[  238.262035] smpboot: CPU 3 is now offline
[  238.267162] process 28906 (cpu_sim) no longer affine to cpu4
[  238.289709] smpboot: CPU 4 is now offline
[  238.315160] smpboot: CPU 5 is now offline
[  238.420645] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  238.455314] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  238.499418] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  238.531623] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  238.675537] smpboot: CPU 4 is now offline
[  238.731749] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  238.834564] smpboot: CPU 3 is now offline
[  238.890980] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  238.978058] smpboot: CPU 2 is now offline
[  238.998886] smpboot: CPU 3 is now offline
[  239.027151] smpboot: CPU 4 is now offline
[  239.053410] smpboot: CPU 5 is now offline
[  239.150351] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  239.175780] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  239.208557] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  239.250574] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  239.382043] smpboot: CPU 3 is now offline
[  239.442051] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  239.538989] smpboot: CPU 2 is now offline
[  239.560127] smpboot: CPU 3 is now offline
[  239.582173] smpboot: CPU 4 is now offline
[  239.602726] smpboot: CPU 5 is now offline
[  239.708403] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  239.738872] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  239.777300] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  239.808398] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  239.939169] smpboot: CPU 3 is now offline
[  239.994462] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  240.075714] smpboot: CPU 3 is now offline
[  240.130389] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  240.209738] smpboot: CPU 2 is now offline
[  240.265360] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  240.349932] smpboot: CPU 2 is now offline
[  240.363406] smpboot: CPU 3 is now offline
[  240.383915] smpboot: CPU 4 is now offline
[  240.398279] smpboot: CPU 5 is now offline
[  240.501372] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  240.540309] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  240.577539] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  240.611613] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  240.744638] smpboot: CPU 3 is now offline
[  240.808483] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  240.911156] smpboot: CPU 2 is now offline
[  240.930003] smpboot: CPU 3 is now offline
[  240.949969] smpboot: CPU 4 is now offline
[  240.961805] smpboot: CPU 5 is now offline
[  241.062337] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  241.086265] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  241.117489] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  241.147732] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  241.276050] select_fallback_rq: 7 callbacks suppressed
[  241.276055] process 28957 (cpu_sim) no longer affine to cpu4
[  241.280563] process 28906 (cpu_sim) no longer affine to cpu4
[  241.292289] smpboot: CPU 4 is now offline
[  241.364305] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  241.457611] smpboot: CPU 2 is now offline
[  241.506533] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  241.587216] smpboot: CPU 2 is now offline
[  241.600531] smpboot: CPU 3 is now offline
[  241.603727] process 28957 (cpu_sim) no longer affine to cpu4
[  241.615616] smpboot: CPU 4 is now offline
[  241.632902] smpboot: CPU 5 is now offline
[  241.732278] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  241.754403] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  241.789167] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  241.824736] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  241.956983] smpboot: CPU 5 is now offline
[  242.010613] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  242.092102] smpboot: CPU 2 is now offline
[  242.146372] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  242.227939] smpboot: CPU 2 is now offline
[  242.239708] smpboot: CPU 3 is now offline
[  242.243386] process 28957 (cpu_sim) no longer affine to cpu4
[  242.243399] process 28906 (cpu_sim) no longer affine to cpu4
[  242.258352] smpboot: CPU 4 is now offline
[  242.272671] smpboot: CPU 5 is now offline
[  242.373540] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  242.399508] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  242.432268] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  242.464798] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  242.597155] smpboot: CPU 2 is now offline
[  242.660449] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  242.746092] smpboot: CPU 2 is now offline
[  242.760711] smpboot: CPU 3 is now offline
[  242.767860] process 28906 (cpu_sim) no longer affine to cpu4
[  242.770708] process 28957 (cpu_sim) no longer affine to cpu4
[  242.779480] smpboot: CPU 4 is now offline
[  242.794152] smpboot: CPU 5 is now offline
[  242.896285] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  242.928665] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  242.960960] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  242.989442] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  243.107156] process 28906 (cpu_sim) no longer affine to cpu4
[  243.107652] process 28957 (cpu_sim) no longer affine to cpu4
[  243.124695] smpboot: CPU 4 is now offline
[  243.183581] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  243.273727] smpboot: CPU 5 is now offline
[  243.328147] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  243.411919] smpboot: CPU 2 is now offline
[  243.430963] smpboot: CPU 3 is now offline
[  243.433379] process 28906 (cpu_sim) no longer affine to cpu4
[  243.451634] smpboot: CPU 4 is now offline
[  243.470326] smpboot: CPU 5 is now offline
[  243.571291] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  243.593268] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  243.621677] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  243.648900] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  243.782735] smpboot: CPU 5 is now offline
[  243.836827] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  243.918956] smpboot: CPU 2 is now offline
[  243.933658] smpboot: CPU 3 is now offline
[  243.963621] smpboot: CPU 4 is now offline
[  243.979394] smpboot: CPU 5 is now offline
[  244.078291] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  244.106338] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  244.143859] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  244.172473] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  244.311979] smpboot: CPU 3 is now offline
[  244.367456] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  244.449620] smpboot: CPU 2 is now offline
[  244.469608] smpboot: CPU 3 is now offline
[  244.497637] smpboot: CPU 4 is now offline
[  244.515441] smpboot: CPU 5 is now offline
[  244.619843] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  244.651484] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  244.689685] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  244.720452] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  244.866257] smpboot: CPU 4 is now offline
[  244.923390] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  245.023499] smpboot: CPU 2 is now offline
[  245.042172] smpboot: CPU 3 is now offline
[  245.069218] smpboot: CPU 4 is now offline
[  245.084312] smpboot: CPU 5 is now offline
[  245.180574] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  245.212449] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  245.240363] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  245.270612] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  245.396755] smpboot: CPU 3 is now offline
[  245.449581] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  245.547231] smpboot: CPU 2 is now offline
[  245.580280] smpboot: CPU 3 is now offline
[  245.598410] smpboot: CPU 4 is now offline
[  245.618454] smpboot: CPU 5 is now offline
[  245.723032] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  245.749322] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  245.779959] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  245.818557] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  245.946601] smpboot: CPU 5 is now offline
[  245.997832] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  246.082864] smpboot: CPU 2 is now offline
[  246.097245] smpboot: CPU 3 is now offline
[  246.120518] smpboot: CPU 4 is now offline
[  246.135544] smpboot: CPU 5 is now offline
[  246.231347] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  246.260277] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  246.290867] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  246.331491] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  246.460858] smpboot: CPU 2 is now offline
[  246.518514] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  246.600811] smpboot: CPU 2 is now offline
[  246.617819] smpboot: CPU 3 is now offline
[  246.621161] select_fallback_rq: 10 callbacks suppressed
[  246.621164] process 28957 (cpu_sim) no longer affine to cpu4
[  246.624738] process 28906 (cpu_sim) no longer affine to cpu4
[  246.638349] smpboot: CPU 4 is now offline
[  246.654864] smpboot: CPU 5 is now offline
[  246.770312] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  246.802580] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  246.832583] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  246.863641] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  246.996697] smpboot: CPU 5 is now offline
[  247.053736] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  247.133381] smpboot: CPU 2 is now offline
[  247.188762] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  247.275648] smpboot: CPU 5 is now offline
[  247.327540] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  247.404526] smpboot: CPU 3 is now offline
[  247.461083] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  247.542128] smpboot: CPU 2 is now offline
[  247.557600] smpboot: CPU 3 is now offline
[  247.563163] process 28906 (cpu_sim) no longer affine to cpu4
[  247.563181] process 28957 (cpu_sim) no longer affine to cpu4
[  247.576203] smpboot: CPU 4 is now offline
[  247.588843] smpboot: CPU 5 is now offline
[  247.682370] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  247.715732] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  247.745702] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  247.781530] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  247.911488] smpboot: CPU 5 is now offline
[  247.961121] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  248.042090] smpboot: CPU 2 is now offline
[  248.054811] smpboot: CPU 3 is now offline
[  248.059163] process 28906 (cpu_sim) no longer affine to cpu4
[  248.061260] process 28957 (cpu_sim) no longer affine to cpu4
[  248.069350] smpboot: CPU 4 is now offline
[  248.094123] smpboot: CPU 5 is now offline
[  248.207008] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  248.243429] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  248.272498] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  248.298515] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  248.430613] smpboot: CPU 3 is now offline
[  248.487190] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  248.569832] smpboot: CPU 2 is now offline
[  248.585166] smpboot: CPU 3 is now offline
[  248.607147] smpboot: CPU 4 is now offline
[  248.621765] smpboot: CPU 5 is now offline
[  248.721384] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  248.749302] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  248.784326] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  248.819729] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  248.954151] smpboot: CPU 5 is now offline
[  249.007323] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  249.088999] smpboot: CPU 2 is now offline
[  249.100618] smpboot: CPU 3 is now offline
[  249.108157] process 28957 (cpu_sim) no longer affine to cpu4
[  249.110620] process 28906 (cpu_sim) no longer affine to cpu4
[  249.124004] smpboot: CPU 4 is now offline
[  249.148629] smpboot: CPU 5 is now offline
[  249.247349] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  249.271427] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  249.302353] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  249.335530] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  249.470282] smpboot: CPU 3 is now offline
[  249.532065] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  249.630603] smpboot: CPU 3 is now offline
[  249.693938] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  249.799148] smpboot: CPU 2 is now offline
[  249.867810] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  249.952640] smpboot: CPU 2 is now offline
[  249.974516] process 28957 (cpu_sim) no longer affine to cpu3
[  249.976291] process 28906 (cpu_sim) no longer affine to cpu3
[  249.999191] smpboot: CPU 3 is now offline
[  250.026651] smpboot: CPU 4 is now offline
[  250.047442] smpboot: CPU 5 is now offline
[  250.148399] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  250.174448] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  250.204423] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  250.237766] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  250.381657] smpboot: CPU 3 is now offline
[  250.460461] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  250.559890] smpboot: CPU 2 is now offline
[  250.589495] smpboot: CPU 3 is now offline
[  250.612356] smpboot: CPU 4 is now offline
[  250.634732] smpboot: CPU 5 is now offline
[  250.740745] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  250.776312] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  250.810245] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  250.845467] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  251.010357] smpboot: CPU 3 is now offline
[  251.080789] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  251.171014] smpboot: CPU 2 is now offline
[  251.198173] smpboot: CPU 3 is now offline
[  251.213446] smpboot: CPU 4 is now offline
[  251.232921] smpboot: CPU 5 is now offline
[  251.333470] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  251.364283] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  251.401005] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  251.436295] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  251.586656] smpboot: CPU 2 is now offline
[  251.651014] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  251.746593] smpboot: CPU 2 is now offline
[  251.768898] smpboot: CPU 3 is now offline
[  251.799151] smpboot: CPU 4 is now offline
[  251.811920] smpboot: CPU 5 is now offline
[  251.916340] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  251.936290] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  251.964359] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  251.995160] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  252.138114] smpboot: CPU 3 is now offline
[  252.188414] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  252.256157] select_fallback_rq: 6 callbacks suppressed
[  252.256161] process 28957 (cpu_sim) no longer affine to cpu2
[  252.272581] smpboot: CPU 2 is now offline
[  252.337270] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  252.421374] smpboot: CPU 3 is now offline
[  252.471634] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  252.543160] process 28957 (cpu_sim) no longer affine to cpu2
[  252.545359] process 28906 (cpu_sim) no longer affine to cpu2
[  252.568622] smpboot: CPU 2 is now offline
[  252.626951] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  252.726773] smpboot: CPU 2 is now offline
[  252.748521] smpboot: CPU 3 is now offline
[  252.774101] smpboot: CPU 4 is now offline
[  252.796738] smpboot: CPU 5 is now offline
[  252.901806] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  252.928346] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  252.950536] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  252.975522] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  253.115602] smpboot: CPU 3 is now offline
[  253.169367] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  253.251417] smpboot: CPU 3 is now offline
[  253.306892] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  253.389915] smpboot: CPU 4 is now offline
[  253.450569] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  253.528648] smpboot: CPU 3 is now offline
[  253.589421] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  253.672686] smpboot: CPU 5 is now offline
[  253.728068] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  253.806156] process 28957 (cpu_sim) no longer affine to cpu2
[  253.808411] process 28906 (cpu_sim) no longer affine to cpu2
[  253.827075] smpboot: CPU 2 is now offline
[  253.857248] smpboot: CPU 3 is now offline
[  253.878584] smpboot: CPU 4 is now offline
[  253.895777] smpboot: CPU 5 is now offline
[  254.006321] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  254.026312] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  254.051532] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  254.082487] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  254.216580] smpboot: CPU 5 is now offline
[  254.275408] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  254.351158] process 28906 (cpu_sim) no longer affine to cpu2
[  254.351176] process 28957 (cpu_sim) no longer affine to cpu2
[  254.364471] smpboot: CPU 2 is now offline
[  254.419337] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  254.506170] process 28957 (cpu_sim) no longer affine to cpu2
[  254.506196] process 28906 (cpu_sim) no longer affine to cpu2
[  254.518327] smpboot: CPU 2 is now offline
[  254.582271] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  254.665845] smpboot: CPU 3 is now offline
[  254.724346] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  254.812245] smpboot: CPU 5 is now offline
[  254.870401] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  254.949873] smpboot: CPU 5 is now offline
[  255.007333] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  255.091704] process 28957 (cpu_sim) no longer affine to cpu2
[  255.109154] smpboot: CPU 2 is now offline
[  255.178751] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  255.266583] smpboot: CPU 2 is now offline
[  255.289586] smpboot: CPU 3 is now offline
[  255.311562] smpboot: CPU 4 is now offline
[  255.331407] smpboot: CPU 5 is now offline
[  255.429928] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  255.457457] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  255.482847] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  255.512331] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  255.647590] smpboot: CPU 4 is now offline
[  255.702608] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  255.789205] smpboot: CPU 5 is now offline
[  255.844558] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  255.943154] smpboot: CPU 2 is now offline
[  256.007315] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  256.100602] smpboot: CPU 2 is now offline
[  256.165424] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  256.254090] smpboot: CPU 3 is now offline
[  256.314399] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  256.403196] smpboot: CPU 2 is now offline
[  256.419553] smpboot: CPU 3 is now offline
[  256.437153] smpboot: CPU 4 is now offline
[  256.448666] smpboot: CPU 5 is now offline
[  256.549447] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  256.572332] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  256.594429] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  256.617374] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  256.751578] smpboot: CPU 3 is now offline
[  256.810044] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  256.898329] smpboot: CPU 2 is now offline
[  256.936237] smpboot: CPU 3 is now offline
[  256.954725] smpboot: CPU 4 is now offline
[  256.970648] smpboot: CPU 5 is now offline
[  257.068992] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  257.103439] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  257.126427] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  257.150294] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  257.282932] smpboot: CPU 5 is now offline
[  257.343948] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  257.434914] smpboot: CPU 3 is now offline
[  257.498277] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  257.581717] smpboot: CPU 4 is now offline
[  257.632623] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  257.712610] smpboot: CPU 5 is now offline
[  257.765162] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  257.841249] select_fallback_rq: 9 callbacks suppressed
[  257.841252] process 28957 (cpu_sim) no longer affine to cpu2
[  257.844163] process 28906 (cpu_sim) no longer affine to cpu2
[  257.860778] smpboot: CPU 2 is now offline
[  257.879457] smpboot: CPU 3 is now offline
[  257.906450] smpboot: CPU 4 is now offline
[  257.926967] smpboot: CPU 5 is now offline
[  258.027493] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  258.044486] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  258.067324] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  258.090329] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  258.225218] smpboot: CPU 3 is now offline
[  258.280985] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  258.351161] process 28906 (cpu_sim) no longer affine to cpu2
[  258.352057] process 28957 (cpu_sim) no longer affine to cpu2
[  258.371153] smpboot: CPU 2 is now offline
[  258.394149] smpboot: CPU 3 is now offline
[  258.415524] smpboot: CPU 4 is now offline
[  258.437370] smpboot: CPU 5 is now offline
[  258.543276] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  258.566511] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  258.587803] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  258.611357] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  258.755153] smpboot: CPU 4 is now offline
[  258.817340] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  258.889158] process 28906 (cpu_sim) no longer affine to cpu2
[  258.891291] process 28957 (cpu_sim) no longer affine to cpu2
[  258.908279] smpboot: CPU 2 is now offline
[  258.933273] smpboot: CPU 3 is now offline
[  258.955149] smpboot: CPU 4 is now offline
[  258.971869] smpboot: CPU 5 is now offline
[  259.065523] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  259.085308] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  259.105300] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  259.126654] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  259.259907] smpboot: CPU 3 is now offline
[  259.313620] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  259.398822] smpboot: CPU 5 is now offline
[  259.451528] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  259.531175] process 28957 (cpu_sim) no longer affine to cpu2
[  259.531197] process 28906 (cpu_sim) no longer affine to cpu2
[  259.548553] smpboot: CPU 2 is now offline
[  259.567570] smpboot: CPU 3 is now offline
[  259.587649] smpboot: CPU 4 is now offline
[  259.601521] smpboot: CPU 5 is now offline
[  259.699694] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  259.719343] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  259.744394] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  259.770574] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  259.906481] smpboot: CPU 3 is now offline
[  259.961524] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  260.040562] smpboot: CPU 4 is now offline
[  260.097615] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  260.179559] smpboot: CPU 4 is now offline
[  260.229485] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  260.310539] smpboot: CPU 5 is now offline
[  260.365333] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  260.446561] smpboot: CPU 3 is now offline
[  260.498747] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  260.568480] process 28906 (cpu_sim) no longer affine to cpu2
[  260.570787] process 28957 (cpu_sim) no longer affine to cpu2
[  260.587674] smpboot: CPU 2 is now offline
[  260.605657] smpboot: CPU 3 is now offline
[  260.636151] smpboot: CPU 4 is now offline
[  260.649490] smpboot: CPU 5 is now offline
[  260.750667] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  260.772386] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  260.794208] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  260.816449] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  260.948900] smpboot: CPU 4 is now offline
[  261.002161] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  261.099660] smpboot: CPU 2 is now offline
[  261.119085] smpboot: CPU 3 is now offline
[  261.138371] smpboot: CPU 4 is now offline
[  261.149909] smpboot: CPU 5 is now offline
[  261.249292] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  261.271349] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  261.292375] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  261.320384] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  261.452903] smpboot: CPU 4 is now offline
[  261.513495] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  261.596527] smpboot: CPU 2 is now offline
[  261.616571] smpboot: CPU 3 is now offline
[  261.636650] smpboot: CPU 4 is now offline
[  261.657147] smpboot: CPU 5 is now offline
[  261.757286] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  261.780503] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  261.800319] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  261.825554] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  261.967224] smpboot: CPU 5 is now offline
[  262.025622] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  262.110518] smpboot: CPU 4 is now offline
[  262.172462] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  262.262762] smpboot: CPU 4 is now offline
[  262.313815] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  262.413252] smpboot: CPU 2 is now offline
[  262.484150] smpboot: CPU 3 is now offline
[  262.505445] smpboot: CPU 4 is now offline
[  262.529550] smpboot: CPU 5 is now offline
[  262.637361] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  262.661324] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  262.689069] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  262.723445] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  262.859708] smpboot: CPU 5 is now offline
[  262.919613] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  262.999543] smpboot: CPU 3 is now offline
[  263.070640] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  263.171897] smpboot: CPU 5 is now offline
[  263.225415] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  263.306820] smpboot: CPU 4 is now offline
[  263.362353] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  263.443168] select_fallback_rq: 6 callbacks suppressed
[  263.443174] process 28906 (cpu_sim) no longer affine to cpu2
[  263.446272] process 28957 (cpu_sim) no longer affine to cpu2
[  263.457943] smpboot: CPU 2 is now offline
[  263.478760] smpboot: CPU 3 is now offline
[  263.496431] smpboot: CPU 4 is now offline
[  263.512629] smpboot: CPU 5 is now offline
[  263.617078] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  263.640307] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  263.668512] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  263.692573] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  263.817943] process 28957 (cpu_sim) no longer affine to cpu2
[  263.817958] process 28906 (cpu_sim) no longer affine to cpu2
[  263.834546] smpboot: CPU 2 is now offline
[  263.896298] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  263.973973] smpboot: CPU 3 is now offline
[  264.030408] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  264.110575] smpboot: CPU 5 is now offline
[  264.173693] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  264.255167] process 28957 (cpu_sim) no longer affine to cpu2
[  264.273149] smpboot: CPU 2 is now offline
[  264.296555] smpboot: CPU 3 is now offline
[  264.311110] smpboot: CPU 4 is now offline
[  264.328212] smpboot: CPU 5 is now offline
[  264.429668] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  264.455452] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  264.484512] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  264.507674] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  264.643534] smpboot: CPU 4 is now offline
[  264.692591] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  264.773884] smpboot: CPU 3 is now offline
[  264.827494] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  264.903157] process 28906 (cpu_sim) no longer affine to cpu2
[  264.903785] process 28957 (cpu_sim) no longer affine to cpu2
[  264.931466] smpboot: CPU 2 is now offline
[  264.957490] smpboot: CPU 3 is now offline
[  264.989617] smpboot: CPU 4 is now offline
[  265.008154] smpboot: CPU 5 is now offline
[  265.111295] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  265.135308] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  265.156313] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  265.185385] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  265.303392] process 28906 (cpu_sim) no longer affine to cpu2
[  265.305281] process 28957 (cpu_sim) no longer affine to cpu2
[  265.321808] smpboot: CPU 2 is now offline
[  265.374969] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  265.465687] smpboot: CPU 4 is now offline
[  265.520315] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  265.597161] process 28957 (cpu_sim) no longer affine to cpu2
[  265.614838] smpboot: CPU 2 is now offline
[  265.645495] smpboot: CPU 3 is now offline
[  265.664340] smpboot: CPU 4 is now offline
[  265.681609] smpboot: CPU 5 is now offline
[  265.779831] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  265.801586] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  265.826288] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  265.845589] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  265.981350] smpboot: CPU 5 is now offline
[  266.038410] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  266.123452] smpboot: CPU 2 is now offline
[  266.143793] smpboot: CPU 3 is now offline
[  266.160666] smpboot: CPU 4 is now offline
[  266.173113] smpboot: CPU 5 is now offline
[  266.283290] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  266.302291] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  266.323601] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  266.350385] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  266.486788] smpboot: CPU 4 is now offline
[  266.545893] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  266.633531] smpboot: CPU 2 is now offline
[  266.657515] smpboot: CPU 3 is now offline
[  266.683251] smpboot: CPU 4 is now offline
[  266.702731] smpboot: CPU 5 is now offline
[  266.814961] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  266.840378] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  266.865225] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  266.895797] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  267.029617] smpboot: CPU 4 is now offline
[  267.085539] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  267.168510] smpboot: CPU 4 is now offline
[  267.223160] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  267.302440] smpboot: CPU 2 is now offline
[  267.320287] smpboot: CPU 3 is now offline
[  267.338851] smpboot: CPU 4 is now offline
[  267.355525] smpboot: CPU 5 is now offline
[  267.454324] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  267.473519] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  267.495282] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  267.518355] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  267.660575] smpboot: CPU 2 is now offline
[  267.718323] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  267.825185] smpboot: CPU 2 is now offline
[  267.839095] smpboot: CPU 3 is now offline
[  267.855512] smpboot: CPU 4 is now offline
[  267.869891] smpboot: CPU 5 is now offline
[  267.968351] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  268.001386] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  268.023418] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  268.048415] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  271.121945] smpboot: CPU 4 is now offline
[  271.185542] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  271.275506] smpboot: CPU 2 is now offline
[  271.290109] smpboot: CPU 3 is now offline
[  271.302642] smpboot: CPU 4 is now offline
[  271.317068] smpboot: CPU 5 is now offline
[  271.421344] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  271.452263] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  271.490301] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  271.516433] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  271.644704] smpboot: CPU 4 is now offline
[  271.692352] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  271.776481] smpboot: CPU 3 is now offline
[  271.823377] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  271.896194] select_fallback_rq: 11 callbacks suppressed
[  271.896198] process 42128 (cpu_sim) no longer affine to cpu2
[  271.910493] smpboot: CPU 2 is now offline
[  271.961386] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  272.035534] process 42128 (cpu_sim) no longer affine to cpu3
[  272.044511] smpboot: CPU 3 is now offline
[  272.092350] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  272.175279] smpboot: CPU 2 is now offline
[  272.227794] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  272.309484] smpboot: CPU 4 is now offline
[  272.354406] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  272.439370] smpboot: CPU 3 is now offline
[  272.496504] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  272.577159] process 42128 (cpu_sim) no longer affine to cpu2
[  272.587508] smpboot: CPU 2 is now offline
[  272.600585] smpboot: CPU 3 is now offline
[  272.612188] smpboot: CPU 4 is now offline
[  272.618157] process 42128 (cpu_sim) no longer affine to cpu5
[  272.619164] process 42178 (cpu_sim) no longer affine to cpu5
[  272.629805] smpboot: CPU 5 is now offline
[  272.734279] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  272.758384] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  272.783672] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  272.805379] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  272.932545] smpboot: CPU 4 is now offline
[  272.982363] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  273.052579] process 42128 (cpu_sim) no longer affine to cpu2
[  273.060780] smpboot: CPU 2 is now offline
[  273.121492] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  273.191515] process 42128 (cpu_sim) no longer affine to cpu2
[  273.202527] smpboot: CPU 2 is now offline
[  273.227491] smpboot: CPU 3 is now offline
[  273.235179] process 42128 (cpu_sim) no longer affine to cpu4
[  273.249210] smpboot: CPU 4 is now offline
[  273.260726] process 42178 (cpu_sim) no longer affine to cpu5
[  273.269929] smpboot: CPU 5 is now offline
[  273.367654] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  273.389481] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  273.412329] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  273.441402] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  273.576332] smpboot: CPU 4 is now offline
[  273.623367] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  273.706338] smpboot: CPU 2 is now offline
[  273.714181] process 42178 (cpu_sim) no longer affine to cpu3
[  273.725747] smpboot: CPU 3 is now offline
[  273.742466] smpboot: CPU 4 is now offline
[  273.761421] smpboot: CPU 5 is now offline
[  273.880349] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  273.899381] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  273.919415] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  273.943492] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  274.077308] smpboot: CPU 2 is now offline
[  274.121361] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  274.211512] smpboot: CPU 2 is now offline
[  274.230780] smpboot: CPU 3 is now offline
[  274.247386] smpboot: CPU 4 is now offline
[  274.267798] smpboot: CPU 5 is now offline
[  274.367563] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  274.396370] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  274.416370] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  274.443467] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  274.582747] smpboot: CPU 3 is now offline
[  274.634441] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  274.718899] smpboot: CPU 2 is now offline
[  274.753110] smpboot: CPU 3 is now offline
[  274.774851] smpboot: CPU 4 is now offline
[  274.802633] smpboot: CPU 5 is now offline
[  274.897372] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  274.923436] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  274.946410] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  274.971395] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  275.103496] smpboot: CPU 4 is now offline
[  275.147513] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  275.227872] smpboot: CPU 2 is now offline
[  275.242040] smpboot: CPU 3 is now offline
[  275.262436] smpboot: CPU 4 is now offline
[  275.278898] smpboot: CPU 5 is now offline
[  275.401853] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  275.432472] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  275.457481] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  275.478373] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  275.603404] smpboot: CPU 3 is now offline
[  275.655798] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  275.739579] smpboot: CPU 2 is now offline
[  275.755861] smpboot: CPU 3 is now offline
[  275.770484] smpboot: CPU 4 is now offline
[  275.786643] smpboot: CPU 5 is now offline
[  275.882314] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  275.909344] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  275.927392] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  275.947353] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  276.076356] smpboot: CPU 5 is now offline
[  276.125382] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  276.208480] smpboot: CPU 4 is now offline
[  276.258368] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  276.337502] smpboot: CPU 4 is now offline
[  276.384468] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  276.468446] smpboot: CPU 2 is now offline
[  276.481294] smpboot: CPU 3 is now offline
[  276.498353] smpboot: CPU 4 is now offline
[  276.513227] smpboot: CPU 5 is now offline
[  276.607385] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  276.637118] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  276.657367] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  276.683478] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  276.821506] smpboot: CPU 5 is now offline
[  276.870875] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  276.950532] smpboot: CPU 3 is now offline
[  277.005494] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  277.075341] select_fallback_rq: 25 callbacks suppressed
[  277.075356] process 42128 (cpu_sim) no longer affine to cpu4
[  277.079084] process 42178 (cpu_sim) no longer affine to cpu5
[  277.087300] smpboot: CPU 5 is now offline
[  277.143282] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  277.224508] smpboot: CPU 3 is now offline
[  277.274311] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  277.354730] smpboot: CPU 2 is now offline
[  277.372883] smpboot: CPU 3 is now offline
[  277.374816] process 42128 (cpu_sim) no longer affine to cpu4
[  277.385310] smpboot: CPU 4 is now offline
[  277.389189] process 42178 (cpu_sim) no longer affine to cpu5
[  277.389204] process 42128 (cpu_sim) no longer affine to cpu5
[  277.403805] smpboot: CPU 5 is now offline
[  277.512589] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  277.542325] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  277.564762] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  277.588385] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  277.730734] smpboot: CPU 5 is now offline
[  277.784415] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  277.867749] smpboot: CPU 2 is now offline
[  277.885413] smpboot: CPU 3 is now offline
[  277.895412] process 42178 (cpu_sim) no longer affine to cpu4
[  277.905282] smpboot: CPU 4 is now offline
[  277.907995] process 42128 (cpu_sim) no longer affine to cpu5
[  277.919178] smpboot: CPU 5 is now offline
[  278.017486] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  278.045050] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  278.065440] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  278.086405] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  278.223805] smpboot: CPU 5 is now offline
[  278.278865] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  278.367772] smpboot: CPU 2 is now offline
[  278.417432] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  278.497808] smpboot: CPU 2 is now offline
[  278.514376] smpboot: CPU 3 is now offline
[  278.517907] process 42128 (cpu_sim) no longer affine to cpu4
[  278.524979] smpboot: CPU 4 is now offline
[  278.533161] process 42178 (cpu_sim) no longer affine to cpu5
[  278.533174] process 42128 (cpu_sim) no longer affine to cpu5
[  278.545357] smpboot: CPU 5 is now offline
[  278.648360] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  278.672974] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  278.696368] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  278.719364] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  278.854813] smpboot: CPU 2 is now offline
[  278.898344] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  278.981468] smpboot: CPU 2 is now offline
[  278.999470] smpboot: CPU 3 is now offline
[  279.023525] smpboot: CPU 4 is now offline
[  279.053443] smpboot: CPU 5 is now offline
[  279.153282] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  279.183566] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  279.205713] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  279.232221] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  279.374386] smpboot: CPU 3 is now offline
[  279.432584] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  279.521051] smpboot: CPU 2 is now offline
[  279.536597] smpboot: CPU 3 is now offline
[  279.552821] smpboot: CPU 4 is now offline
[  279.570233] smpboot: CPU 5 is now offline
[  279.671350] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  279.696516] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  279.716347] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  279.746465] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  279.876685] smpboot: CPU 5 is now offline
[  279.932310] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  280.012442] smpboot: CPU 2 is now offline
[  280.068753] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  280.157492] smpboot: CPU 4 is now offline
[  280.212390] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  280.293030] smpboot: CPU 3 is now offline
[  280.372421] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  280.470935] smpboot: CPU 4 is now offline
[  280.517399] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  280.594751] smpboot: CPU 2 is now offline
[  280.608830] smpboot: CPU 3 is now offline
[  280.622509] smpboot: CPU 4 is now offline
[  280.637716] smpboot: CPU 5 is now offline
[  280.733370] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  280.751194] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  280.773347] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  280.799602] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  280.940351] smpboot: CPU 2 is now offline
[  280.990537] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  281.075213] smpboot: CPU 2 is now offline
[  281.086838] smpboot: CPU 3 is now offline
[  281.100183] smpboot: CPU 4 is now offline
[  281.122180] smpboot: CPU 5 is now offline
[  281.226320] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  281.249402] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  281.274388] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  281.294437] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  281.436567] smpboot: CPU 2 is now offline
[  281.489485] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  281.575589] smpboot: CPU 2 is now offline
[  281.593334] smpboot: CPU 3 is now offline
[  281.606190] smpboot: CPU 4 is now offline
[  281.629348] smpboot: CPU 5 is now offline
[  281.732288] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  281.753555] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  281.773349] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  281.789366] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  281.925473] smpboot: CPU 5 is now offline
[  281.980482] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  282.064378] smpboot: CPU 5 is now offline
[  282.113418] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  282.206002] smpboot: CPU 2 is now offline
[  282.227533] smpboot: CPU 3 is now offline
[  282.242016] smpboot: CPU 4 is now offline
[  282.260161] select_fallback_rq: 25 callbacks suppressed
[  282.260164] process 42128 (cpu_sim) no longer affine to cpu5
[  282.260180] process 42178 (cpu_sim) no longer affine to cpu5
[  282.272328] smpboot: CPU 5 is now offline
[  282.377372] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  282.409664] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  282.426434] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  282.451412] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  282.578625] smpboot: CPU 3 is now offline
[  282.627411] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  282.697276] process 42128 (cpu_sim) no longer affine to cpu2
[  282.708490] smpboot: CPU 2 is now offline
[  282.722936] smpboot: CPU 3 is now offline
[  282.728995] process 42178 (cpu_sim) no longer affine to cpu4
[  282.739192] smpboot: CPU 4 is now offline
[  282.744170] process 42178 (cpu_sim) no longer affine to cpu5
[  282.744185] process 42128 (cpu_sim) no longer affine to cpu5
[  282.755745] smpboot: CPU 5 is now offline
[  282.852351] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  282.878654] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  282.902333] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  282.925484] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  283.049662] process 42128 (cpu_sim) no longer affine to cpu4
[  283.057867] smpboot: CPU 4 is now offline
[  283.104398] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  283.183170] smpboot: CPU 3 is now offline
[  283.235680] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  283.322434] smpboot: CPU 5 is now offline
[  283.368421] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  283.445348] smpboot: CPU 5 is now offline
[  283.493359] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  283.568559] process 42178 (cpu_sim) no longer affine to cpu2
[  283.575578] smpboot: CPU 2 is now offline
[  283.588618] smpboot: CPU 3 is now offline
[  283.607489] smpboot: CPU 4 is now offline
[  283.617161] process 42128 (cpu_sim) no longer affine to cpu5
[  283.617177] process 42178 (cpu_sim) no longer affine to cpu5
[  283.631515] smpboot: CPU 5 is now offline
[  283.736327] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  283.757506] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  283.777448] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  283.796391] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  283.942469] smpboot: CPU 4 is now offline
[  284.003287] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  284.103521] smpboot: CPU 4 is now offline
[  284.163391] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  284.245060] smpboot: CPU 2 is now offline
[  284.262397] smpboot: CPU 3 is now offline
[  284.280619] smpboot: CPU 4 is now offline
[  284.294429] smpboot: CPU 5 is now offline
[  284.393286] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  284.421355] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  284.443364] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  284.465386] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  284.603438] smpboot: CPU 2 is now offline
[  284.662521] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  284.748516] smpboot: CPU 2 is now offline
[  284.772003] smpboot: CPU 3 is now offline
[  284.792632] smpboot: CPU 4 is now offline
[  284.806775] smpboot: CPU 5 is now offline
[  284.909284] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  284.929355] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  284.951717] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  284.976541] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  285.110732] smpboot: CPU 5 is now offline
[  285.161347] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  285.238729] smpboot: CPU 5 is now offline
[  285.286381] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  285.375652] smpboot: CPU 2 is now offline
[  285.455577] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  285.537466] smpboot: CPU 4 is now offline
[  285.589408] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  285.681219] smpboot: CPU 2 is now offline
[  285.708166] smpboot: CPU 3 is now offline
[  285.734520] smpboot: CPU 4 is now offline
[  285.751504] smpboot: CPU 5 is now offline
[  285.847838] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  285.875554] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  285.894349] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  285.919599] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  286.067519] smpboot: CPU 2 is now offline
[  286.117545] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  286.210786] smpboot: CPU 3 is now offline
[  286.270685] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  286.363937] smpboot: CPU 2 is now offline
[  286.394958] smpboot: CPU 3 is now offline
[  286.417164] smpboot: CPU 4 is now offline
[  286.437105] smpboot: CPU 5 is now offline
[  286.536694] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  286.576295] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  286.611428] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  286.638351] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  286.780478] smpboot: CPU 3 is now offline
[  286.839343] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  286.928296] smpboot: CPU 3 is now offline
[  286.982533] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  287.069097] smpboot: CPU 3 is now offline
[  287.123780] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  287.215797] smpboot: CPU 2 is now offline
[  287.237243] smpboot: CPU 3 is now offline
[  287.257304] smpboot: CPU 4 is now offline
[  287.274647] smpboot: CPU 5 is now offline
[  287.373361] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  287.395341] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  287.416470] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  287.435346] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  287.559990] select_fallback_rq: 19 callbacks suppressed
[  287.559994] process 42178 (cpu_sim) no longer affine to cpu4
[  287.564716] process 42128 (cpu_sim) no longer affine to cpu4
[  287.574285] smpboot: CPU 4 is now offline
[  287.630879] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  287.715353] smpboot: CPU 2 is now offline
[  287.721658] process 42178 (cpu_sim) no longer affine to cpu3
[  287.732952] smpboot: CPU 3 is now offline
[  287.742033] process 42128 (cpu_sim) no longer affine to cpu4
[  287.744187] process 42178 (cpu_sim) no longer affine to cpu4
[  287.758577] smpboot: CPU 4 is now offline
[  287.772910] smpboot: CPU 5 is now offline
[  287.873293] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  287.896452] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  287.919484] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  287.945397] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  288.087705] smpboot: CPU 3 is now offline
[  288.144688] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  288.229615] smpboot: CPU 2 is now offline
[  288.288834] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  288.363176] process 42178 (cpu_sim) no longer affine to cpu4
[  288.363202] process 42128 (cpu_sim) no longer affine to cpu4
[  288.382414] smpboot: CPU 4 is now offline
[  288.439662] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  288.523828] smpboot: CPU 5 is now offline
[  288.573461] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  288.656414] smpboot: CPU 2 is now offline
[  288.672401] smpboot: CPU 3 is now offline
[  288.679155] process 42128 (cpu_sim) no longer affine to cpu4
[  288.699428] smpboot: CPU 4 is now offline
[  288.715730] smpboot: CPU 5 is now offline
[  288.809342] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  288.832576] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  288.855476] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  288.875474] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  289.006015] smpboot: CPU 3 is now offline
[  289.060528] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  289.143282] smpboot: CPU 5 is now offline
[  289.193357] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  289.273340] smpboot: CPU 2 is now offline
[  289.333570] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  289.415756] smpboot: CPU 5 is now offline
[  289.470544] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  289.553751] smpboot: CPU 2 is now offline
[  289.577653] smpboot: CPU 3 is now offline
[  289.586074] process 42178 (cpu_sim) no longer affine to cpu4
[  289.587834] process 42128 (cpu_sim) no longer affine to cpu4
[  289.596385] smpboot: CPU 4 is now offline
[  289.608993] smpboot: CPU 5 is now offline
[  289.707943] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  289.729695] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  289.759528] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  289.784489] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  289.915660] smpboot: CPU 5 is now offline
[  289.960428] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  290.042564] smpboot: CPU 2 is now offline
[  290.094393] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  290.176993] smpboot: CPU 2 is now offline
[  290.203260] smpboot: CPU 3 is now offline
[  290.224603] smpboot: CPU 4 is now offline
[  290.235681] smpboot: CPU 5 is now offline
[  290.332367] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  290.360715] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  290.384768] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  290.438401] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  290.581778] smpboot: CPU 2 is now offline
[  290.633535] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  290.722907] smpboot: CPU 2 is now offline
[  290.742873] smpboot: CPU 3 is now offline
[  290.771627] smpboot: CPU 4 is now offline
[  290.790152] smpboot: CPU 5 is now offline
[  290.890782] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  290.915277] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  290.945321] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  290.966440] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  291.097602] smpboot: CPU 2 is now offline
[  291.152437] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  291.245500] smpboot: CPU 2 is now offline
[  291.279683] smpboot: CPU 3 is now offline
[  291.301064] smpboot: CPU 4 is now offline
[  291.315944] smpboot: CPU 5 is now offline
[  291.411537] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  291.440459] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  291.461451] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  291.485418] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  291.625394] smpboot: CPU 3 is now offline
[  291.678566] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  291.766421] smpboot: CPU 2 is now offline
[  291.785923] smpboot: CPU 3 is now offline
[  291.809128] smpboot: CPU 4 is now offline
[  291.821203] smpboot: CPU 5 is now offline
[  291.922579] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  291.943607] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  291.972026] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  292.004434] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  292.141393] smpboot: CPU 5 is now offline
[  292.189514] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  292.277427] smpboot: CPU 2 is now offline
[  292.301410] smpboot: CPU 3 is now offline
[  292.332772] smpboot: CPU 4 is now offline
[  292.348176] smpboot: CPU 5 is now offline
[  292.451288] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  292.472058] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  292.491506] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  292.509332] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  292.635966] smpboot: CPU 5 is now offline
[  292.686410] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  292.771701] smpboot: CPU 2 is now offline
[  292.781866] select_fallback_rq: 17 callbacks suppressed
[  292.781869] process 42128 (cpu_sim) no longer affine to cpu3
[  292.789407] smpboot: CPU 3 is now offline
[  292.795161] process 42128 (cpu_sim) no longer affine to cpu4
[  292.795174] process 42178 (cpu_sim) no longer affine to cpu4
[  292.816150] smpboot: CPU 4 is now offline
[  292.832954] smpboot: CPU 5 is now offline
[  292.930328] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  292.954331] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  292.978386] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  292.999620] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  293.132575] smpboot: CPU 5 is now offline
[  293.179422] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  293.252345] process 42128 (cpu_sim) no longer affine to cpu2
[  293.261999] smpboot: CPU 2 is now offline
[  293.318552] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  293.401614] smpboot: CPU 4 is now offline
[  293.454493] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  293.532224] process 42178 (cpu_sim) no longer affine to cpu2
[  293.547416] smpboot: CPU 2 is now offline
[  293.570409] smpboot: CPU 3 is now offline
[  293.577158] process 42128 (cpu_sim) no longer affine to cpu4
[  293.577174] process 42178 (cpu_sim) no longer affine to cpu4
[  293.593511] smpboot: CPU 4 is now offline
[  293.610513] smpboot: CPU 5 is now offline
[  293.706471] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  293.727634] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  293.750386] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  293.774309] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  293.908401] smpboot: CPU 2 is now offline
[  293.961601] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  294.049383] smpboot: CPU 5 is now offline
[  294.097388] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  294.180239] process 42128 (cpu_sim) no longer affine to cpu2
[  294.182270] process 42178 (cpu_sim) no longer affine to cpu2
[  294.190393] smpboot: CPU 2 is now offline
[  294.251349] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  294.324521] process 42178 (cpu_sim) no longer affine to cpu2
[  294.336500] smpboot: CPU 2 is now offline
[  294.356425] smpboot: CPU 3 is now offline
[  294.372180] smpboot: CPU 4 is now offline
[  294.390597] smpboot: CPU 5 is now offline
[  294.499288] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  294.518335] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  294.539421] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  294.558450] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  294.703402] smpboot: CPU 2 is now offline
[  294.762396] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  294.848395] smpboot: CPU 2 is now offline
[  294.863703] smpboot: CPU 3 is now offline
[  294.885958] smpboot: CPU 4 is now offline
[  294.912997] smpboot: CPU 5 is now offline
[  295.008404] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  295.037008] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  295.070518] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  295.099506] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  295.231546] smpboot: CPU 5 is now offline
[  295.286421] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  295.366823] smpboot: CPU 2 is now offline
[  295.384648] smpboot: CPU 3 is now offline
[  295.414571] smpboot: CPU 4 is now offline
[  295.432988] smpboot: CPU 5 is now offline
[  295.536293] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  295.567279] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  295.606542] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  295.631525] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  295.762921] smpboot: CPU 5 is now offline
[  295.819058] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  295.898930] smpboot: CPU 2 is now offline
[  295.916340] smpboot: CPU 3 is now offline
[  295.941643] smpboot: CPU 4 is now offline
[  295.966519] smpboot: CPU 5 is now offline
[  296.061290] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  296.087271] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  296.124350] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  296.156963] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  296.294205] smpboot: CPU 2 is now offline
[  296.353518] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  296.438832] smpboot: CPU 4 is now offline
[  296.495448] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  296.576529] smpboot: CPU 2 is now offline
[  296.594646] smpboot: CPU 3 is now offline
[  296.627493] smpboot: CPU 4 is now offline
[  296.640825] smpboot: CPU 5 is now offline
[  296.749927] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  296.781312] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  296.808430] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  296.834329] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  296.980754] smpboot: CPU 4 is now offline
[  297.040567] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  297.120523] smpboot: CPU 3 is now offline
[  297.175465] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  297.252957] smpboot: CPU 5 is now offline
[  297.306405] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  297.388508] smpboot: CPU 3 is now offline
[  297.445942] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  297.534471] smpboot: CPU 3 is now offline
[  297.593444] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  297.674685] smpboot: CPU 2 is now offline
[  297.694792] smpboot: CPU 3 is now offline
[  297.726185] smpboot: CPU 4 is now offline
[  297.746833] smpboot: CPU 5 is now offline
[  297.849837] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  297.884477] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  297.927343] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  297.961735] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  298.095417] select_fallback_rq: 17 callbacks suppressed
[  298.095421] process 42128 (cpu_sim) no longer affine to cpu4
[  298.107411] smpboot: CPU 4 is now offline
[  298.167902] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  298.260422] smpboot: CPU 2 is now offline
[  298.280592] smpboot: CPU 3 is now offline
[  298.292204] process 42128 (cpu_sim) no longer affine to cpu4
[  298.292228] process 42178 (cpu_sim) no longer affine to cpu4
[  298.309160] smpboot: CPU 4 is now offline
[  298.345409] smpboot: CPU 5 is now offline
[  298.449581] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  298.480326] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  298.513446] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  298.544645] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  298.680403] smpboot: CPU 5 is now offline
[  298.732366] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  298.815829] smpboot: CPU 2 is now offline
[  298.818629] process 42128 (cpu_sim) no longer affine to cpu3
[  298.829112] smpboot: CPU 3 is now offline
[  298.839975] process 42128 (cpu_sim) no longer affine to cpu4
[  298.842429] process 42178 (cpu_sim) no longer affine to cpu4
[  298.853696] smpboot: CPU 4 is now offline
[  298.877645] smpboot: CPU 5 is now offline
[  298.992379] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  299.022401] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  299.053439] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  299.075368] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  299.207009] smpboot: CPU 2 is now offline
[  299.263401] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  299.353438] smpboot: CPU 2 is now offline
[  299.361358] process 42128 (cpu_sim) no longer affine to cpu3
[  299.373975] smpboot: CPU 3 is now offline
[  299.382096] process 42178 (cpu_sim) no longer affine to cpu4
[  299.383530] process 42128 (cpu_sim) no longer affine to cpu4
[  299.400200] smpboot: CPU 4 is now offline
[  299.420539] smpboot: CPU 5 is now offline
[  299.516115] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  299.540805] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  299.570468] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  299.595501] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  299.715166] process 42178 (cpu_sim) no longer affine to cpu3
[  299.727364] smpboot: CPU 3 is now offline
[  299.783357] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  299.864790] smpboot: CPU 5 is now offline
[  299.920919] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  300.005921] smpboot: CPU 5 is now offline
[  300.068594] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  300.148632] smpboot: CPU 5 is now offline
[  300.207394] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  300.292401] smpboot: CPU 2 is now offline
[  300.312903] smpboot: CPU 3 is now offline
[  300.335149] smpboot: CPU 4 is now offline
[  300.352411] smpboot: CPU 5 is now offline
[  300.449349] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  300.478289] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  300.507345] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  300.531420] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  300.666960] smpboot: CPU 2 is now offline
[  300.722731] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  300.809048] smpboot: CPU 2 is now offline
[  300.865388] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  300.947359] smpboot: CPU 5 is now offline
[  300.999357] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  301.085868] smpboot: CPU 2 is now offline
[  301.109787] smpboot: CPU 3 is now offline
[  301.127968] smpboot: CPU 4 is now offline
[  301.141182] smpboot: CPU 5 is now offline
[  301.250337] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  301.277074] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  301.307351] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  301.339382] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  301.479716] smpboot: CPU 4 is now offline
[  301.535331] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  301.627282] smpboot: CPU 2 is now offline
[  301.646537] smpboot: CPU 3 is now offline
[  301.668265] smpboot: CPU 4 is now offline
[  301.681767] smpboot: CPU 5 is now offline
[  301.784967] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  301.811156] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  301.843347] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  301.874689] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  302.001630] smpboot: CPU 5 is now offline
[  302.052430] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  302.134422] smpboot: CPU 4 is now offline
[  302.189597] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  302.274357] smpboot: CPU 5 is now offline
[  302.324345] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  302.404869] smpboot: CPU 2 is now offline
[  302.419362] smpboot: CPU 3 is now offline
[  302.446457] smpboot: CPU 4 is now offline
[  302.457864] smpboot: CPU 5 is now offline
[  302.555339] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  302.586312] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  302.615703] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  302.641325] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  302.781355] smpboot: CPU 3 is now offline
[  302.833327] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  302.922543] smpboot: CPU 3 is now offline
[  302.986931] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  303.073354] smpboot: CPU 3 is now offline
[  303.132100] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  303.218043] smpboot: CPU 2 is now offline
[  303.279713] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  303.364354] smpboot: CPU 2 is now offline
[  303.389362] smpboot: CPU 3 is now offline
[  303.401233] smpboot: CPU 4 is now offline
[  303.411772] select_fallback_rq: 9 callbacks suppressed
[  303.411776] process 42178 (cpu_sim) no longer affine to cpu5
[  303.414207] process 42128 (cpu_sim) no longer affine to cpu5
[  303.423432] smpboot: CPU 5 is now offline
[  303.535574] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  303.569478] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  303.598380] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  303.628597] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  303.762637] smpboot: CPU 2 is now offline
[  303.824507] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  303.901360] smpboot: CPU 2 is now offline
[  303.906188] process 42128 (cpu_sim) no longer affine to cpu3
[  303.920182] smpboot: CPU 3 is now offline
[  303.938156] smpboot: CPU 4 is now offline
[  303.941528] process 42178 (cpu_sim) no longer affine to cpu5
[  303.952493] smpboot: CPU 5 is now offline
[  304.055384] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  304.085318] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  304.112250] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  304.137866] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  304.292796] smpboot: CPU 5 is now offline
[  304.349407] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  304.431123] smpboot: CPU 4 is now offline
[  304.490572] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  304.567843] smpboot: CPU 2 is now offline
[  304.620557] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  304.693157] process 42178 (cpu_sim) no longer affine to cpu5
[  304.696038] process 42128 (cpu_sim) no longer affine to cpu5
[  304.710412] smpboot: CPU 5 is now offline
[  304.773548] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  304.858183] smpboot: CPU 2 is now offline
[  304.863595] process 42178 (cpu_sim) no longer affine to cpu3
[  304.876949] smpboot: CPU 3 is now offline
[  304.894374] smpboot: CPU 4 is now offline
[  304.902358] process 42128 (cpu_sim) no longer affine to cpu5
[  304.909906] smpboot: CPU 5 is now offline
[  305.013325] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  305.044526] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  305.083560] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  305.111688] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  305.242694] smpboot: CPU 2 is now offline
[  305.295361] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  305.377379] smpboot: CPU 2 is now offline
[  305.381173] process 42178 (cpu_sim) no longer affine to cpu3
[  305.381191] process 42128 (cpu_sim) no longer affine to cpu3
[  305.407345] smpboot: CPU 3 is now offline
[  305.422402] smpboot: CPU 4 is now offline
[  305.448488] smpboot: CPU 5 is now offline
[  305.540341] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  305.566279] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  305.602671] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  305.624445] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  305.757907] smpboot: CPU 4 is now offline
[  305.808595] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  305.896729] smpboot: CPU 2 is now offline
[  305.910456] smpboot: CPU 3 is now offline
[  305.924939] smpboot: CPU 4 is now offline
[  305.939919] smpboot: CPU 5 is now offline
[  306.039353] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  306.064737] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  306.094790] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  306.123335] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  306.251337] smpboot: CPU 5 is now offline
[  306.303507] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  306.386429] smpboot: CPU 4 is now offline
[  306.445642] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  306.531352] smpboot: CPU 2 is now offline
[  306.561047] smpboot: CPU 3 is now offline
[  306.582269] smpboot: CPU 4 is now offline
[  306.601864] smpboot: CPU 5 is now offline
[  306.700911] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  306.730545] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  306.760328] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  306.785777] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  306.923563] smpboot: CPU 4 is now offline
[  306.981351] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  307.069713] smpboot: CPU 3 is now offline
[  307.122369] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  307.205774] smpboot: CPU 3 is now offline
[  307.260380] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  307.343006] smpboot: CPU 2 is now offline
[  307.370514] smpboot: CPU 3 is now offline
[  307.387555] smpboot: CPU 4 is now offline
[  307.407460] smpboot: CPU 5 is now offline
[  307.505498] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  307.542835] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  307.574737] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  307.598106] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  307.733618] smpboot: CPU 2 is now offline
[  307.786670] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  307.875173] smpboot: CPU 3 is now offline
[  307.928920] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  308.010334] smpboot: CPU 2 is now offline
[  308.029374] smpboot: CPU 3 is now offline
[  308.041153] smpboot: CPU 4 is now offline
[  308.059449] smpboot: CPU 5 is now offline
[  308.154348] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  308.183486] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  308.219552] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  308.249668] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  308.394342] smpboot: CPU 3 is now offline
[  308.453382] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  308.540853] smpboot: CPU 2 is now offline
[  308.597185] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  308.693967] smpboot: CPU 4 is now offline
[  308.751849] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  308.844930] smpboot: CPU 2 is now offline
[  308.903318] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  308.996554] smpboot: CPU 2 is now offline
[  309.021274] smpboot: CPU 3 is now offline
[  309.032542] smpboot: CPU 4 is now offline
[  309.040206] select_fallback_rq: 13 callbacks suppressed
[  309.040209] process 42128 (cpu_sim) no longer affine to cpu5
[  309.040220] process 42178 (cpu_sim) no longer affine to cpu5
[  309.052752] smpboot: CPU 5 is now offline
[  309.146468] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  309.172647] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  309.198326] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  309.223262] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  309.363391] smpboot: CPU 2 is now offline
[  309.418852] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  309.500542] smpboot: CPU 2 is now offline
[  309.505255] process 42128 (cpu_sim) no longer affine to cpu3
[  309.519945] smpboot: CPU 3 is now offline
[  309.540445] smpboot: CPU 4 is now offline
[  309.554173] process 42128 (cpu_sim) no longer affine to cpu5
[  309.554194] process 42178 (cpu_sim) no longer affine to cpu5
[  309.572911] smpboot: CPU 5 is now offline
[  309.692595] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  309.721408] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  309.759654] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  309.785430] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  309.925849] smpboot: CPU 4 is now offline
[  309.979376] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  310.064270] smpboot: CPU 2 is now offline
[  310.083797] smpboot: CPU 3 is now offline
[  310.107347] smpboot: CPU 4 is now offline
[  310.121184] process 42178 (cpu_sim) no longer affine to cpu5
[  310.121211] process 42128 (cpu_sim) no longer affine to cpu5
[  310.133186] smpboot: CPU 5 is now offline
[  310.236415] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  310.264415] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  310.297522] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  310.325421] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  310.463396] smpboot: CPU 4 is now offline
[  310.517348] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  310.602259] smpboot: CPU 4 is now offline
[  310.656359] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  310.742388] smpboot: CPU 2 is now offline
[  310.769841] smpboot: CPU 3 is now offline
[  310.783249] smpboot: CPU 4 is now offline
[  310.793567] process 42128 (cpu_sim) no longer affine to cpu5
[  310.795271] process 42178 (cpu_sim) no longer affine to cpu5
[  310.803261] smpboot: CPU 5 is now offline
[  310.902672] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  310.934282] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  310.972520] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  310.998322] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  311.125986] process 42178 (cpu_sim) no longer affine to cpu5
[  311.138857] smpboot: CPU 5 is now offline
[  311.187308] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  311.271581] smpboot: CPU 2 is now offline
[  311.294335] smpboot: CPU 3 is now offline
[  311.307157] smpboot: CPU 4 is now offline
[  311.323726] smpboot: CPU 5 is now offline
[  311.438422] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  311.467864] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  311.493622] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  311.523396] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  311.668737] smpboot: CPU 5 is now offline
[  311.724007] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  311.813385] smpboot: CPU 5 is now offline
[  311.874664] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  311.961095] smpboot: CPU 3 is now offline
[  312.016379] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  312.093865] smpboot: CPU 4 is now offline
[  312.146521] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  312.230684] smpboot: CPU 2 is now offline
[  312.247034] smpboot: CPU 3 is now offline
[  312.271522] smpboot: CPU 4 is now offline
[  312.290153] smpboot: CPU 5 is now offline
[  312.394322] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  312.427288] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  312.461359] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  312.484509] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  312.614273] smpboot: CPU 3 is now offline
[  312.672330] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  312.755219] smpboot: CPU 2 is now offline
[  312.771694] smpboot: CPU 3 is now offline
[  312.784713] smpboot: CPU 4 is now offline
[  312.800630] smpboot: CPU 5 is now offline
[  312.897787] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  312.930467] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  312.993498] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  313.021552] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  313.154855] smpboot: CPU 5 is now offline
[  313.206595] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  313.290803] smpboot: CPU 2 is now offline
[  313.305628] smpboot: CPU 3 is now offline
[  313.318041] smpboot: CPU 4 is now offline
[  313.337162] smpboot: CPU 5 is now offline
[  313.431352] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  313.460984] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  313.497582] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  313.526378] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  313.658426] smpboot: CPU 5 is now offline
[  313.716286] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  313.803934] smpboot: CPU 2 is now offline
[  313.825754] smpboot: CPU 3 is now offline
[  313.844150] smpboot: CPU 4 is now offline
[  313.862104] smpboot: CPU 5 is now offline
[  313.956230] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  313.990536] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  314.019516] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  314.043721] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  314.179310] smpboot: CPU 2 is now offline
[  314.233663] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  314.312608] smpboot: CPU 2 is now offline
[  314.363328] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  314.443324] smpboot: CPU 2 is now offline
[  314.461173] smpboot: CPU 3 is now offline
[  314.477053] smpboot: CPU 4 is now offline
[  314.484638] select_fallback_rq: 13 callbacks suppressed
[  314.484641] process 42178 (cpu_sim) no longer affine to cpu5
[  314.487151] process 42128 (cpu_sim) no longer affine to cpu5
[  314.498868] smpboot: CPU 5 is now offline
[  314.600885] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  314.628083] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  314.653682] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  314.683066] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  314.821853] process 42128 (cpu_sim) no longer affine to cpu5
[  314.826415] process 42178 (cpu_sim) no longer affine to cpu5
[  314.838593] smpboot: CPU 5 is now offline
[  314.890529] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  314.974651] smpboot: CPU 2 is now offline
[  314.979211] process 42178 (cpu_sim) no longer affine to cpu3
[  314.979233] process 42128 (cpu_sim) no longer affine to cpu3
[  314.997325] smpboot: CPU 3 is now offline
[  315.011117] smpboot: CPU 4 is now offline
[  315.023174] process 42178 (cpu_sim) no longer affine to cpu5
[  315.023188] process 42128 (cpu_sim) no longer affine to cpu5
[  315.037644] smpboot: CPU 5 is now offline
[  315.134422] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  315.167277] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  315.199626] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  315.229362] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  315.360774] smpboot: CPU 4 is now offline
[  315.413325] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  315.496504] smpboot: CPU 2 is now offline
[  315.503170] process 42128 (cpu_sim) no longer affine to cpu3
[  315.503193] process 42178 (cpu_sim) no longer affine to cpu3
[  315.516356] smpboot: CPU 3 is now offline
[  315.528668] smpboot: CPU 4 is now offline
[  315.549884] smpboot: CPU 5 is now offline
[  315.650585] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  315.680551] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  315.717339] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  315.748397] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  315.884064] smpboot: CPU 3 is now offline
[  315.945657] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  316.040587] smpboot: CPU 4 is now offline
[  316.095640] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  316.175280] smpboot: CPU 2 is now offline
[  316.189227] smpboot: CPU 3 is now offline
[  316.200506] smpboot: CPU 4 is now offline
[  316.216210] smpboot: CPU 5 is now offline
[  316.317730] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  316.346387] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  316.377655] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  316.399390] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  316.534429] smpboot: CPU 5 is now offline
[  316.588980] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  316.671228] smpboot: CPU 2 is now offline
[  316.689803] smpboot: CPU 3 is now offline
[  316.700706] smpboot: CPU 4 is now offline
[  316.713158] smpboot: CPU 5 is now offline
[  316.819745] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  316.850389] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  316.889283] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  316.913582] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  317.046317] smpboot: CPU 3 is now offline
[  317.111115] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  317.192117] smpboot: CPU 2 is now offline
[  317.246364] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  317.327145] smpboot: CPU 2 is now offline
[  317.348252] smpboot: CPU 3 is now offline
[  317.360549] smpboot: CPU 4 is now offline
[  317.373508] smpboot: CPU 5 is now offline
[  317.480309] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  317.501505] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  317.534313] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  317.556915] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  317.690859] smpboot: CPU 4 is now offline
[  317.751373] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  317.838355] smpboot: CPU 2 is now offline
[  317.870434] smpboot: CPU 3 is now offline
[  317.888190] smpboot: CPU 4 is now offline
[  317.910148] smpboot: CPU 5 is now offline
[  318.006853] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  318.063954] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  318.092560] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  318.117575] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  318.247429] smpboot: CPU 4 is now offline
[  318.299468] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  318.379775] smpboot: CPU 2 is now offline
[  318.400670] smpboot: CPU 3 is now offline
[  318.415480] smpboot: CPU 4 is now offline
[  318.434626] smpboot: CPU 5 is now offline
[  318.531499] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  318.561734] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  318.595107] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  318.622045] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  318.761298] smpboot: CPU 5 is now offline
[  318.824427] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  318.908697] smpboot: CPU 2 is now offline
[  318.927169] smpboot: CPU 3 is now offline
[  318.945308] smpboot: CPU 4 is now offline
[  318.962790] smpboot: CPU 5 is now offline
[  319.067407] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  319.095378] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  319.123964] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  319.151699] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  319.288345] smpboot: CPU 3 is now offline
[  319.337292] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  319.423717] smpboot: CPU 3 is now offline
[  319.477705] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  319.571364] smpboot: CPU 3 is now offline
[  319.625594] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  319.710240] smpboot: CPU 2 is now offline
[  319.727034] smpboot: CPU 3 is now offline
[  319.737622] smpboot: CPU 4 is now offline
[  319.745793] select_fallback_rq: 20 callbacks suppressed
[  319.745797] process 42178 (cpu_sim) no longer affine to cpu5
[  319.748384] process 42128 (cpu_sim) no longer affine to cpu5
[  319.758176] smpboot: CPU 5 is now offline
[  319.859331] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  319.885318] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  319.920333] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  319.948678] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  320.087103] smpboot: CPU 5 is now offline
[  320.141533] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  320.231246] smpboot: CPU 3 is now offline
[  320.298452] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  320.385246] smpboot: CPU 2 is now offline
[  320.410786] smpboot: CPU 3 is now offline
[  320.423271] smpboot: CPU 4 is now offline
[  320.435172] process 42128 (cpu_sim) no longer affine to cpu5
[  320.436037] process 42178 (cpu_sim) no longer affine to cpu5
[  320.446409] smpboot: CPU 5 is now offline
[  320.546395] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  320.575398] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  320.602644] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  320.627281] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  320.765152] smpboot: CPU 3 is now offline
[  320.817750] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  320.905614] smpboot: CPU 4 is now offline
[  320.960326] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  321.038017] process 42178 (cpu_sim) no longer affine to cpu3
[  321.047513] smpboot: CPU 3 is now offline
[  321.119916] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  321.229608] smpboot: CPU 5 is now offline
[  321.281550] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  321.369856] smpboot: CPU 4 is now offline
[  321.436598] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  321.528276] smpboot: CPU 2 is now offline
[  321.535171] process 42178 (cpu_sim) no longer affine to cpu3
[  321.555316] smpboot: CPU 3 is now offline
[  321.564319] smpboot: CPU 4 is now offline
[  321.574168] process 42128 (cpu_sim) no longer affine to cpu5
[  321.574185] process 42178 (cpu_sim) no longer affine to cpu5
[  321.590943] smpboot: CPU 5 is now offline
[  321.690389] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  321.718307] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  321.751741] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  321.784369] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  321.925639] smpboot: CPU 4 is now offline
[  321.978363] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  322.061310] smpboot: CPU 2 is now offline
[  322.081396] smpboot: CPU 3 is now offline
[  322.101179] smpboot: CPU 4 is now offline
[  322.108177] process 42128 (cpu_sim) no longer affine to cpu5
[  322.108204] process 42178 (cpu_sim) no longer affine to cpu5
[  322.122953] smpboot: CPU 5 is now offline
[  322.225380] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  322.259795] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  322.292007] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  322.316320] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  322.459293] smpboot: CPU 3 is now offline
[  322.513268] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  322.595826] smpboot: CPU 2 is now offline
[  322.611183] smpboot: CPU 3 is now offline
[  322.626870] smpboot: CPU 4 is now offline
[  322.657019] smpboot: CPU 5 is now offline
[  322.764318] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  322.791301] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  322.819451] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  322.844817] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  322.975514] smpboot: CPU 4 is now offline
[  323.028519] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  323.147417] smpboot: CPU 2 is now offline
[  323.166683] smpboot: CPU 3 is now offline
[  323.186348] smpboot: CPU 4 is now offline
[  323.204389] smpboot: CPU 5 is now offline
[  323.309331] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  323.337540] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  323.373356] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  323.402287] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  323.533311] smpboot: CPU 2 is now offline
[  323.585600] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  323.667276] smpboot: CPU 2 is now offline
[  323.681401] smpboot: CPU 3 is now offline
[  323.697751] smpboot: CPU 4 is now offline
[  323.714580] smpboot: CPU 5 is now offline
[  323.822314] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  323.852538] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  323.881685] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  323.906307] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  324.045489] smpboot: CPU 2 is now offline
[  324.099338] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  324.185534] smpboot: CPU 2 is now offline
[  324.200219] smpboot: CPU 3 is now offline
[  324.212248] smpboot: CPU 4 is now offline
[  324.233784] smpboot: CPU 5 is now offline
[  324.339292] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  324.369900] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  324.397355] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  324.428337] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  324.563411] smpboot: CPU 2 is now offline
[  324.617386] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  324.701298] smpboot: CPU 4 is now offline
[  324.759305] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  324.843405] smpboot: CPU 4 is now offline
[  324.901672] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  324.977592] select_fallback_rq: 9 callbacks suppressed
[  324.977595] process 42178 (cpu_sim) no longer affine to cpu3
[  324.990399] smpboot: CPU 3 is now offline
[  325.053335] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  325.138729] smpboot: CPU 2 is now offline
[  325.158342] smpboot: CPU 3 is now offline
[  325.168847] smpboot: CPU 4 is now offline
[  325.174361] process 42178 (cpu_sim) no longer affine to cpu5
[  325.175058] process 42128 (cpu_sim) no longer affine to cpu5
[  325.185519] smpboot: CPU 5 is now offline
[  325.281878] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  325.313576] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  325.337306] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  325.359612] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  325.491281] smpboot: CPU 3 is now offline
[  325.545575] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  325.627100] smpboot: CPU 2 is now offline
[  325.634167] process 42178 (cpu_sim) no longer affine to cpu3
[  325.649122] smpboot: CPU 3 is now offline
[  325.670922] smpboot: CPU 4 is now offline
[  325.672477] process 42128 (cpu_sim) no longer affine to cpu5
[  325.673076] process 42178 (cpu_sim) no longer affine to cpu5
[  325.682751] smpboot: CPU 5 is now offline
[  325.784434] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  325.816313] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  325.839435] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  325.883299] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  326.010450] smpboot: CPU 2 is now offline
[  326.066297] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  326.139163] process 42128 (cpu_sim) no longer affine to cpu3
[  326.139179] process 42178 (cpu_sim) no longer affine to cpu3
[  326.155279] smpboot: CPU 3 is now offline
[  326.219355] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  326.308098] process 42128 (cpu_sim) no longer affine to cpu3
[  326.321094] smpboot: CPU 3 is now offline
[  326.376456] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  326.461304] smpboot: CPU 2 is now offline
[  326.466166] process 42128 (cpu_sim) no longer affine to cpu3
[  326.482928] smpboot: CPU 3 is now offline
[  326.494555] smpboot: CPU 4 is now offline
[  326.517456] smpboot: CPU 5 is now offline
[  326.614308] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  326.637133] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  326.665462] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  326.693852] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  326.823433] smpboot: CPU 2 is now offline
[  326.874379] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  326.955865] smpboot: CPU 2 is now offline
[  326.985270] smpboot: CPU 3 is now offline
[  327.000081] smpboot: CPU 4 is now offline
[  327.013574] smpboot: CPU 5 is now offline
[  327.115834] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  327.144288] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  327.185807] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  327.217320] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  327.349780] smpboot: CPU 5 is now offline
[  327.400528] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  327.486542] smpboot: CPU 2 is now offline
[  327.509672] smpboot: CPU 3 is now offline
[  327.529722] smpboot: CPU 4 is now offline
[  327.549444] smpboot: CPU 5 is now offline
[  327.652308] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  327.682445] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  327.716060] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  327.744664] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  327.874256] smpboot: CPU 4 is now offline
[  327.939329] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  328.021233] smpboot: CPU 2 is now offline
[  328.049445] smpboot: CPU 3 is now offline
[  328.072739] smpboot: CPU 4 is now offline
[  328.089517] smpboot: CPU 5 is now offline
[  328.183724] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  328.212328] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  328.243545] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  328.273128] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  328.406659] smpboot: CPU 4 is now offline
[  328.468340] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  328.546826] smpboot: CPU 2 is now offline
[  328.571241] smpboot: CPU 3 is now offline
[  328.592868] smpboot: CPU 4 is now offline
[  328.610497] smpboot: CPU 5 is now offline
[  328.713299] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  328.740963] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  328.776496] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  328.802465] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  328.930628] smpboot: CPU 5 is now offline
[  328.979160] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  329.064368] smpboot: CPU 2 is now offline
[  329.083911] smpboot: CPU 3 is now offline
[  329.107593] smpboot: CPU 4 is now offline
[  329.121870] smpboot: CPU 5 is now offline
[  329.218689] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  329.248298] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  329.278316] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  329.306377] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  329.445567] smpboot: CPU 3 is now offline
[  329.507376] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  329.589456] smpboot: CPU 2 is now offline
[  329.614529] smpboot: CPU 3 is now offline
[  329.634011] smpboot: CPU 4 is now offline
[  329.659888] smpboot: CPU 5 is now offline
[  329.753431] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  329.782279] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  329.816466] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  329.845541] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  329.986420] smpboot: CPU 3 is now offline
[  330.056537] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  334.188911] smpboot: CPU 2 is now offline
[  334.244523] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  334.330535] smpboot: CPU 2 is now offline
[  334.346837] smpboot: CPU 3 is now offline
[  334.374028] smpboot: CPU 4 is now offline
[  334.392300] smpboot: CPU 5 is now offline
[  334.508300] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  334.539276] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  334.566489] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  334.592322] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  334.712166] select_fallback_rq: 16 callbacks suppressed
[  334.712170] process 55559 (cpu_sim) no longer affine to cpu3
[  334.729197] smpboot: CPU 3 is now offline
[  334.785366] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  334.874288] smpboot: CPU 2 is now offline
[  334.892747] smpboot: CPU 3 is now offline
[  334.900051] process 55559 (cpu_sim) no longer affine to cpu4
[  334.907257] smpboot: CPU 4 is now offline
[  334.912832] process 55511 (cpu_sim) no longer affine to cpu5
[  334.919606] smpboot: CPU 5 is now offline
[  335.020868] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  335.044367] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  335.065305] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  335.091352] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  335.233460] smpboot: CPU 4 is now offline
[  335.283563] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  335.371550] smpboot: CPU 4 is now offline
[  335.424348] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  335.509468] smpboot: CPU 5 is now offline
[  335.564560] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  335.635092] process 55511 (cpu_sim) no longer affine to cpu4
[  335.643716] smpboot: CPU 4 is now offline
[  335.694374] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  335.765166] process 55559 (cpu_sim) no longer affine to cpu2
[  335.776748] smpboot: CPU 2 is now offline
[  335.792412] smpboot: CPU 3 is now offline
[  335.808395] smpboot: CPU 4 is now offline
[  335.812166] process 55511 (cpu_sim) no longer affine to cpu5
[  335.812183] process 55559 (cpu_sim) no longer affine to cpu5
[  335.823963] smpboot: CPU 5 is now offline
[  335.931796] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  335.962501] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  335.981307] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  336.006408] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  336.139521] smpboot: CPU 2 is now offline
[  336.191412] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  336.281212] smpboot: CPU 2 is now offline
[  336.297191] smpboot: CPU 3 is now offline
[  336.307159] process 55511 (cpu_sim) no longer affine to cpu4
[  336.307192] process 55559 (cpu_sim) no longer affine to cpu4
[  336.318287] smpboot: CPU 4 is now offline
[  336.328167] process 55511 (cpu_sim) no longer affine to cpu5
[  336.344191] smpboot: CPU 5 is now offline
[  336.443285] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  336.462556] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  336.482320] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  336.531299] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  336.660216] smpboot: CPU 3 is now offline
[  336.717298] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  336.805210] smpboot: CPU 5 is now offline
[  336.859301] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  336.950429] smpboot: CPU 2 is now offline
[  336.972543] smpboot: CPU 3 is now offline
[  336.988148] smpboot: CPU 4 is now offline
[  337.007654] smpboot: CPU 5 is now offline
[  337.111291] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  337.132312] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  337.152299] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  337.172525] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  337.312232] smpboot: CPU 4 is now offline
[  337.364617] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  337.447705] smpboot: CPU 2 is now offline
[  337.465331] smpboot: CPU 3 is now offline
[  337.494801] smpboot: CPU 4 is now offline
[  337.509230] smpboot: CPU 5 is now offline
[  337.607325] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  337.630381] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  337.654283] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  337.683490] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  337.819319] smpboot: CPU 3 is now offline
[  337.869350] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  337.949189] smpboot: CPU 2 is now offline
[  337.969196] smpboot: CPU 3 is now offline
[  337.996154] smpboot: CPU 4 is now offline
[  338.015163] smpboot: CPU 5 is now offline
[  338.123922] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  338.149320] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  338.168317] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  338.201684] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  338.333457] smpboot: CPU 5 is now offline
[  338.382340] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  338.465241] smpboot: CPU 3 is now offline
[  338.517316] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  338.602787] smpboot: CPU 2 is now offline
[  338.617689] smpboot: CPU 3 is now offline
[  338.633047] smpboot: CPU 4 is now offline
[  338.649395] smpboot: CPU 5 is now offline
[  338.746302] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  338.765608] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  338.793290] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  338.821299] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  338.956325] smpboot: CPU 3 is now offline
[  339.013335] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  339.096548] smpboot: CPU 2 is now offline
[  339.111439] smpboot: CPU 3 is now offline
[  339.120258] smpboot: CPU 4 is now offline
[  339.136194] smpboot: CPU 5 is now offline
[  339.240332] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  339.262296] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  339.297614] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  339.322306] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  339.459380] smpboot: CPU 2 is now offline
[  339.505368] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  339.596211] smpboot: CPU 2 is now offline
[  339.616525] smpboot: CPU 3 is now offline
[  339.636088] smpboot: CPU 4 is now offline
[  339.657224] smpboot: CPU 5 is now offline
[  339.761300] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  339.780284] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  339.799307] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  339.830394] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  339.965570] smpboot: CPU 3 is now offline
[  340.021698] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  340.091657] select_fallback_rq: 28 callbacks suppressed
[  340.091661] process 55511 (cpu_sim) no longer affine to cpu4
[  340.103191] smpboot: CPU 4 is now offline
[  340.151336] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  340.237120] smpboot: CPU 3 is now offline
[  340.283317] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  340.353158] process 55511 (cpu_sim) no longer affine to cpu2
[  340.355239] process 55559 (cpu_sim) no longer affine to cpu2
[  340.369172] smpboot: CPU 2 is now offline
[  340.383179] smpboot: CPU 3 is now offline
[  340.397794] smpboot: CPU 4 is now offline
[  340.407160] process 55559 (cpu_sim) no longer affine to cpu5
[  340.407176] process 55511 (cpu_sim) no longer affine to cpu5
[  340.418671] smpboot: CPU 5 is now offline
[  340.524618] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  340.550468] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  340.575455] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  340.601353] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  340.731525] smpboot: CPU 2 is now offline
[  340.785479] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  340.868242] smpboot: CPU 5 is now offline
[  340.916346] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  341.001946] process 55511 (cpu_sim) no longer affine to cpu3
[  341.009174] smpboot: CPU 3 is now offline
[  341.059336] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  341.152255] smpboot: CPU 2 is now offline
[  341.210333] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  341.302224] smpboot: CPU 3 is now offline
[  341.352475] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  341.438179] smpboot: CPU 2 is now offline
[  341.487399] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  341.597762] smpboot: CPU 2 is now offline
[  341.611211] smpboot: CPU 3 is now offline
[  341.622429] smpboot: CPU 4 is now offline
[  341.632114] process 55559 (cpu_sim) no longer affine to cpu5
[  341.633262] process 55511 (cpu_sim) no longer affine to cpu5
[  341.643174] smpboot: CPU 5 is now offline
[  341.737153] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  341.762005] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  341.788324] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  341.809388] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  341.948177] smpboot: CPU 2 is now offline
[  341.997308] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  342.077568] smpboot: CPU 5 is now offline
[  342.121503] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  342.160645] ------------[ cut here ]------------
[  342.161771] list_add double add: new=ffff888115a8b248, prev=ffffffff86f05b60, next=ffff888115a8b248.
[  342.163793] WARNING: CPU: 0 PID: 55503 at lib/list_debug.c:35 __list_add_valid_or_report+0xc2/0xd0
[  342.165893] Modules linked in:
[  342.166764] CPU: 0 PID: 55503 Comm: bash Kdump: loaded Tainted: G        W           6.6.0+ #1
[  342.168785] Hardware name: QEMU Standard PC (i440FX + PIIX, 1996), BIOS rel-1.16.0-0-gd239552ce722-prebuilt.qemu.org 04/01/2014
[  342.171084] RIP: 0010:__list_add_valid_or_report+0xc2/0xd0
[  342.172124] Code: 48 89 de 48 c7 c7 80 be 74 84 e8 29 50 42 ff 0f 0b 31 c0 eb 9e 48 89 d9 48 89 ea 4c 89 e6 48 c7 c7 00 bf 74 84 e8 0e 50 42 ff <0f> 0b 31 c0 eb 83 0f 1f 84 00 00 00 00 00 90 90 90 90 90 90 90 90
[  342.175415] RSP: 0018:ffff88811778fab8 EFLAGS: 00010086
[  342.176408] RAX: 0000000000000000 RBX: ffff888115a8b248 RCX: 0000000000000027
[  342.177684] RDX: 0000000000000027 RSI: ffffffff82c03b1e RDI: ffff88811b231648
[  342.178965] RBP: ffffffff86f05b60 R08: 0000000000000001 R09: ffffed10236462c9
[  342.180250] R10: ffff88811b23164b R11: 0000000000000001 R12: ffff888115a8b248
[  342.181541] R13: ffffffff86f05b60 R14: ffff888115a8b248 R15: ffff88811778fb48
[  342.182825] FS:  00007fb1eea5f740(0000) GS:ffff88811b200000(0000) knlGS:0000000000000000
[  342.184270] CS:  0010 DS: 0000 ES: 0000 CR0: 0000000080050033
[  342.185332] CR2: 000055810371e5d0 CR3: 00000001046f2003 CR4: 00000000003706f0
[  342.186613] Call Trace:
[  342.187164]  <TASK>
[  342.187645]  remote_partition_enable+0x1c8/0x260
[  342.188540]  update_prstate+0x530/0x590
[  342.189316]  ? __pfx_update_prstate+0x10/0x10
[  342.190170]  ? __pfx_mutex_lock+0x10/0x10
[  342.190971]  sched_partition_write+0x101/0x240
[  342.191989]  cgroup_file_write+0x17a/0x2c0
[  342.192876]  ? __pfx_cgroup_file_write+0x10/0x10
[  342.193771]  ? __pfx_mutex_lock+0x10/0x10
[  342.194567]  ? __check_object_size.part.0+0x2a8/0x3f0
[  342.195532]  kernfs_fop_write_iter+0x1ee/0x2e0
[  342.196391]  ? __pfx_cgroup_file_write+0x10/0x10
[  342.197284]  new_sync_write+0x154/0x260
[  342.198059]  ? __pfx_new_sync_write+0x10/0x10
[  342.198898]  ? __pfx_bpf_lsm_file_permission+0x10/0x10
[  342.199881]  ? security_file_permission+0x2f/0x2b0
[  342.200798]  vfs_write+0x246/0x390
[  342.201496]  ksys_write+0xbd/0x160
[  342.202192]  ? __pfx_ksys_write+0x10/0x10
[  342.202984]  ? up_read+0x14/0x80
[  342.203649]  do_syscall_64+0x55/0x100
[  342.204399]  entry_SYSCALL_64_after_hwframe+0x78/0xe2
[  342.205366] RIP: 0033:0x7fb1eeb58704
[  342.206108] Code: c7 00 16 00 00 00 b8 ff ff ff ff c3 66 2e 0f 1f 84 00 00 00 00 00 f3 0f 1e fa 80 3d 85 ac 0d 00 00 74 13 b8 01 00 00 00 0f 05 <48> 3d 00 f0 ff ff 77 54 c3 0f 1f 00 48 83 ec 28 48 89 54 24 18 48
[  342.209231] RSP: 002b:00007ffd7f24b728 EFLAGS: 00000202 ORIG_RAX: 0000000000000001
[  342.210581] RAX: ffffffffffffffda RBX: 0000000000000005 RCX: 00007fb1eeb58704
[  342.211866] RDX: 0000000000000005 RSI: 000055810371e5d0 RDI: 0000000000000001
[  342.213160] RBP: 000055810371e5d0 R08: 0000000000000073 R09: 0000000000000001
[  342.214443] R10: 0000000000000000 R11: 0000000000000202 R12: 0000000000000005
[  342.215722] R13: 00007fb1eec2c5c0 R14: 00007fb1eec29f40 R15: 00005580f7083790
[  342.217027]  </TASK>
[  342.217530] ---[ end trace 0000000000000000 ]---
[  342.234571] process 55559 (cpu_sim) no longer affine to cpu3
[  342.244467] smpboot: CPU 3 is now offline
[  343.481353] smpboot: Booting Node 0 Processor 3 APIC 0x3
[23888.033681] smpboot: CPU 4 is now offline
[23888.079529] smpboot: Booting Node 0 Processor 4 APIC 0x4
[23888.144630] smpboot: CPU 5 is now offline
[23888.188662] smpboot: Booting Node 0 Processor 5 APIC 0x5
[23888.256732] smpboot: CPU 2 is now offline
[23888.298377] smpboot: Booting Node 0 Processor 2 APIC 0x2
[23888.365859] smpboot: CPU 2 is now offline
[23888.378165] process 58346 (cpu_sim) no longer affine to cpu3
[23888.391557] smpboot: CPU 3 is now offline
[23888.407592] smpboot: CPU 4 is now offline
[23888.430180] process 58346 (cpu_sim) no longer affine to cpu5
[23888.430205] process 58294 (cpu_sim) no longer affine to cpu5
[23888.448647] smpboot: CPU 5 is now offline
[23888.533306] smpboot: Booting Node 0 Processor 2 APIC 0x2
[23888.559619] smpboot: Booting Node 0 Processor 3 APIC 0x3
[23888.583395] smpboot: Booting Node 0 Processor 4 APIC 0x4
[23888.615567] smpboot: Booting Node 0 Processor 5 APIC 0x5
[23888.723162] process 58294 (cpu_sim) no longer affine to cpu4
[23888.737951] smpboot: CPU 4 is now offline
[23888.783898] smpboot: Booting Node 0 Processor 4 APIC 0x4
[23888.843568] smpboot: CPU 3 is now offline
[23888.888364] smpboot: Booting Node 0 Processor 3 APIC 0x3
[23888.951054] smpboot: CPU 2 is now offline
[23888.969922] smpboot: CPU 3 is now offline
[23888.973194] process 58346 (cpu_sim) no longer affine to cpu4
[23888.975530] process 58294 (cpu_sim) no longer affine to cpu4
[23888.985531] smpboot: CPU 4 is now offline
[23889.015176] process 58294 (cpu_sim) no longer affine to cpu5
[23889.015194] process 58346 (cpu_sim) no longer affine to cpu5
[23889.027217] smpboot: CPU 5 is now offline
[23889.109052] smpboot: Booting Node 0 Processor 2 APIC 0x2
[23889.134547] smpboot: Booting Node 0 Processor 3 APIC 0x3
[23889.160881] smpboot: Booting Node 0 Processor 4 APIC 0x4
[23889.186463] smpboot: Booting Node 0 Processor 5 APIC 0x5
[23889.296753] smpboot: CPU 4 is now offline
[23889.347674] smpboot: Booting Node 0 Processor 4 APIC 0x4
[23889.414679] smpboot: CPU 2 is now offline
[23889.432202] smpboot: CPU 3 is now offline
[23889.445663] smpboot: CPU 4 is now offline
[23889.451421] process 58346 (cpu_sim) no longer affine to cpu5
[23889.451435] process 58294 (cpu_sim) no longer affine to cpu5
[23889.464621] smpboot: CPU 5 is now offline
[23889.537992] smpboot: Booting Node 0 Processor 2 APIC 0x2
[23889.573410] smpboot: Booting Node 0 Processor 3 APIC 0x3
[23889.606836] smpboot: Booting Node 0 Processor 4 APIC 0x4
[23889.633977] smpboot: Booting Node 0 Processor 5 APIC 0x5
[23889.752508] smpboot: CPU 2 is now offline
[23889.807684] smpboot: Booting Node 0 Processor 2 APIC 0x2
[23889.866715] smpboot: CPU 4 is now offline
[23889.918600] smpboot: Booting Node 0 Processor 4 APIC 0x4
[23889.985353] smpboot: CPU 2 is now offline
[23890.028271] ==================================================================
[23890.029579] BUG: KASAN: slab-use-after-free in __list_del_entry_valid_or_report+0x67/0x120
[23890.031010] Read of size 8 at addr ffff888113907a50 by task kworker/1:2/57525
[23890.032261] 
[23890.032651] CPU: 1 PID: 57525 Comm: kworker/1:2 Kdump: loaded Tainted: G        W           6.6.0+ #1
[23890.034229] Hardware name: QEMU Standard PC (i440FX + PIIX, 1996), BIOS rel-1.16.0-0-gd239552ce722-prebuilt.qemu.org 04/01/2014
[23890.036157] Workqueue: cgroup_offline css_killed_work_fn
[23890.037135] Call Trace:
[23890.037673]  <TASK>
[23890.038144]  dump_stack_lvl+0x32/0x50
[23890.038877]  print_address_description.constprop.0+0x6b/0x3c0
[23890.039919]  ? __list_del_entry_valid_or_report+0x67/0x120
[23890.040922]  print_report+0xbe/0x280
[23890.041631]  ? _find_next_and_bit+0x55/0x100
[23890.042441]  ? __virt_addr_valid+0xcc/0x160
[23890.043231]  ? __list_del_entry_valid_or_report+0x67/0x120
[23890.044230]  kasan_report+0xad/0xe0
[23890.044919]  ? __list_del_entry_valid_or_report+0x67/0x120
[23890.045919]  __list_del_entry_valid_or_report+0x67/0x120
[23890.046891]  remote_partition_disable+0x139/0x230
[23890.047767]  update_prstate+0x394/0x590
[23890.048515]  ? __pfx_update_prstate+0x10/0x10
[23890.049338]  ? __pfx_mutex_lock+0x10/0x10
[23890.050105]  ? mutex_lock+0x86/0xe0
[23890.050797]  ? __pfx_mutex_lock+0x10/0x10
[23890.051571]  cpuset_css_offline+0x3d/0x110
[23890.052365]  css_killed_work_fn+0x5b/0x180
[23890.053144]  process_one_work+0x2f2/0x5d0
[23890.053918]  worker_thread+0x2ef/0x450
[23890.054654]  ? __pfx_worker_thread+0x10/0x10
[23890.055464]  kthread+0x159/0x190
[23890.056108]  ? __pfx_kthread+0x10/0x10
[23890.056848]  ret_from_fork+0x30/0x50
[23890.057567]  ? __pfx_kthread+0x10/0x10
[23890.058295]  ret_from_fork_asm+0x1b/0x30
[23890.059063]  </TASK>
[23890.059561] 
[23890.059937] Allocated by task 58641:
[23890.060656]  kasan_save_stack+0x21/0x40
[23890.061404]  kasan_set_track+0x21/0x30
[23890.062139]  __kasan_kmalloc+0x8b/0x90
[23890.062883]  cpuset_css_alloc+0x41/0x280
[23890.063641]  css_create+0x6e/0x330
[23890.064306]  cgroup_apply_control_enable+0x20f/0x240
[23890.065224]  cgroup_mkdir+0x13e/0x210
[23890.065953]  kernfs_iop_mkdir+0xa1/0xd0
[23890.066706]  vfs_mkdir+0x274/0x350
[23890.067381]  do_mkdirat+0x1d0/0x200
[23890.068057]  __x64_sys_mkdir+0x3d/0x50
[23890.068787]  do_syscall_64+0x55/0x100
[23890.069506]  entry_SYSCALL_64_after_hwframe+0x78/0xe2
[23890.070437] 
[23890.070812] Freed by task 58687:
[23890.071459]  kasan_save_stack+0x21/0x40
[23890.072197]  kasan_set_track+0x21/0x30
[23890.072930]  kasan_save_free_info+0x27/0x40
[23890.073731]  __kasan_slab_free+0x106/0x180
[23890.074515]  __kmem_cache_free+0x162/0x350
[23890.075291]  css_free_rwork_fn+0x7c/0x2f0
[23890.076061]  process_one_work+0x2f2/0x5d0
[23890.076835]  worker_thread+0x2ef/0x450
[23890.077568]  kthread+0x159/0x190
[23890.078211]  ret_from_fork+0x30/0x50
[23890.078925]  ret_from_fork_asm+0x1b/0x30
[23890.079688] 
[23890.080064] Last potentially related work creation:
[23890.080966]  kasan_save_stack+0x21/0x40
[23890.081711]  __kasan_record_aux_stack+0x94/0xa0
[23890.082568]  insert_work+0x29/0x100
[23890.083249]  __queue_work.part.0+0x441/0x480
[23890.084056]  rcu_work_rcufn+0x29/0x40
[23890.084775]  rcu_do_batch+0x30a/0x7d0
[23890.085494]  rcu_core+0x1ae/0x3a0
[23890.086147]  handle_softirqs+0x10c/0x390
[23890.086905]  irq_exit_rcu+0xdd/0x100
[23890.087610]  sysvec_apic_timer_interrupt+0x3a/0x90
[23890.088494]  asm_sysvec_apic_timer_interrupt+0x16/0x20
[23890.089438] 
[23890.089813] Second to last potentially related work creation:
[23890.090849]  kasan_save_stack+0x21/0x40
[23890.091605]  __kasan_record_aux_stack+0x94/0xa0
[23890.092454]  __call_rcu_common.constprop.0+0xa4/0x560
[23890.093592]  queue_rcu_work+0x54/0x70
[23890.094306]  process_one_work+0x2f2/0x5d0
[23890.095097]  worker_thread+0x2ef/0x450
[23890.095837]  kthread+0x159/0x190
[23890.096497]  ret_from_fork+0x30/0x50
[23890.097196]  ret_from_fork_asm+0x1b/0x30
[23890.097960] 
[23890.098342] The buggy address belongs to the object at ffff888113907800
 which belongs to the cache kmalloc-1k of size 1024
[23890.100519] The buggy address is located 592 bytes inside of
 freed 1024-byte region [ffff888113907800, ffff888113907c00)
[23890.102667] 
[23890.103042] The buggy address belongs to the physical page:
[23890.104050] page: refcount:1 mapcount:0 mapping:0000000000000000 index:0x0 pfn:0x113900
[23890.105442] head: order:3 entire_mapcount:0 nr_pages_mapped:0 pincount:0
[23890.106629] anon flags: 0x5fffff00000840(slab|head|node=0|zone=2|lastcpupid=0x1fffff)
[23890.107999] raw: 005fffff00000840 ffff888100042dc0 0000000000000000 dead000000000001
[23890.109526] raw: 0000000000000000 0000000000100010 00000001ffffffff 0000000000000000
[23890.110879] head: 005fffff00000840 ffff888100042dc0 0000000000000000 dead000000000001
[23890.112241] head: 0000000000000000 0000000000100010 00000001ffffffff 0000000000000000
[23890.113610] head: 005fffff00000003 ffffea00044e4001 dead000000000122 00000000ffffffff
[23890.114966] head: 0000000800000000 0000000000000000 00000000ffffffff 0000000000000000
[23890.116324] page dumped because: kasan: bad access detected
[23890.117331] 
[23890.117710] Memory state around the buggy address:
[23890.118593]  ffff888113907900: fb fb fb fb fb fb fb fb fb fb fb fb fb fb fb fb
[23890.119850]  ffff888113907980: fb fb fb fb fb fb fb fb fb fb fb fb fb fb fb fb
[23890.121106] >ffff888113907a00: fb fb fb fb fb fb fb fb fb fb fb fb fb fb fb fb
[23890.122369]                                                  ^
[23890.123421]  ffff888113907a80: fb fb fb fb fb fb fb fb fb fb fb fb fb fb fb fb
[23890.124683]  ffff888113907b00: fb fb fb fb fb fb fb fb fb fb fb fb fb fb fb fb
[23890.126042] ==================================================================
[23890.127305] Disabling lock debugging due to kernel taint
[23890.144775] smpboot: Booting Node 0 Processor 2 APIC 0x2
[23936.900336] ------------[ cut here ]------------
[23936.901277] list_add corruption. next->prev should be prev (ffffffff86f05b60), but was 00000000000002d4. (next=ffff888113907a48).
[23936.903286] WARNING: CPU: 0 PID: 59404 at lib/list_debug.c:29 __list_add_valid_or_report+0x8f/0xd0
[23936.904812] Modules linked in:
[23936.905535] CPU: 0 PID: 59404 Comm: bash Kdump: loaded Tainted: G    B   W           6.6.0+ #1
[23936.907024] Hardware name: QEMU Standard PC (i440FX + PIIX, 1996), BIOS rel-1.16.0-0-gd239552ce722-prebuilt.qemu.org 04/01/2014
[23936.908979] RIP: 0010:__list_add_valid_or_report+0x8f/0xd0
[23936.910404] Code: c0 eb e3 48 c7 c7 a0 bd 74 84 e8 5c 50 42 ff 0f 0b 31 c0 eb d1 48 89 d9 4c 89 ea 48 89 ee 48 c7 c7 00 be 74 84 e8 41 50 42 ff <0f> 0b 31 c0 eb b6 4c 89 e9 48 89 de 48 c7 c7 80 be 74 84 e8 29 50
[23936.913778] RSP: 0018:ffff888115e7fab8 EFLAGS: 00010086
[23936.914841] RAX: 0000000000000000 RBX: ffff888113907a48 RCX: 0000000000000027
[23936.916142] RDX: 0000000000000027 RSI: ffffffff82c03b1e RDI: ffff88811b231648
[23936.917428] RBP: ffffffff86f05b60 R08: 0000000000000001 R09: ffffed10236462c9
[23936.918691] R10: ffff88811b23164b R11: 0000000000000001 R12: ffff88811550ba48
[23936.919945] R13: 00000000000002d4 R14: ffff888113907a48 R15: ffff888115e7fb48
[23936.921292] FS:  00007fe508496740(0000) GS:ffff88811b200000(0000) knlGS:0000000000000000
[23936.922707] CS:  0010 DS: 0000 ES: 0000 CR0: 0000000080050033
[23936.923754] CR2: 00007ffdd8dcf060 CR3: 00000001120d6006 CR4: 00000000003706f0
[23936.925033] Call Trace:
[23936.925612]  <TASK>
[23936.926058]  remote_partition_enable+0x1c8/0x260
[23936.926963]  update_prstate+0x530/0x590
[23936.927779]  ? __pfx_update_prstate+0x10/0x10
[23936.928653]  ? __pfx_mutex_lock+0x10/0x10
[23936.929553]  sched_partition_write+0x101/0x240
[23936.930422]  cgroup_file_write+0x17a/0x2c0
[23936.931241]  ? __pfx_cgroup_file_write+0x10/0x10
[23936.932057]  ? __pfx_mutex_lock+0x10/0x10
[23936.932870]  ? __check_object_size.part.0+0x2a8/0x3f0
[23936.933860]  kernfs_fop_write_iter+0x1ee/0x2e0
[23936.934725]  ? __pfx_cgroup_file_write+0x10/0x10
[23936.935618]  new_sync_write+0x154/0x260
[23936.936402]  ? __pfx_new_sync_write+0x10/0x10
[23936.937297]  ? __pfx__raw_spin_lock+0x10/0x10
[23936.938086]  ? alloc_fd+0x19e/0x240
[23936.938802]  ? __pfx_bpf_lsm_file_permission+0x10/0x10
[23936.939800]  ? security_file_permission+0x2f/0x2b0
[23936.940761]  vfs_write+0x246/0x390
[23936.941477]  ksys_write+0xbd/0x160
[23936.942176]  ? __pfx_ksys_write+0x10/0x10
[23936.942926]  ? dnotify_flush+0x34/0x250
[23936.943735]  do_syscall_64+0x55/0x100
[23936.944494]  entry_SYSCALL_64_after_hwframe+0x78/0xe2
[23936.945461] RIP: 0033:0x7fe50858f704
[23936.946198] Code: c7 00 16 00 00 00 b8 ff ff ff ff c3 66 2e 0f 1f 84 00 00 00 00 00 f3 0f 1e fa 80 3d 85 ac 0d 00 00 74 13 b8 01 00 00 00 0f 05 <48> 3d 00 f0 ff ff 77 54 c3 0f 1f 00 48 83 ec 28 48 89 54 24 18 48
[23936.949358] RSP: 002b:00007ffdd8dcf0c8 EFLAGS: 00000202 ORIG_RAX: 0000000000000001
[23936.950678] RAX: ffffffffffffffda RBX: 0000000000000005 RCX: 00007fe50858f704
[23936.951933] RDX: 0000000000000005 RSI: 0000555b739aa710 RDI: 0000000000000001
[23936.953240] RBP: 0000555b739aa710 R08: 0000000000000073 R09: 0000000000000001
[23936.954498] R10: 0000000000000000 R11: 0000000000000202 R12: 0000000000000005
[23936.955753] R13: 00007fe5086635c0 R14: 00007fe508660f40 R15: 0000555b6a4ae790
[23936.957009]  </TASK>
[23936.957512] ---[ end trace 0000000000000000 ]---
[23937.002120] ------------[ cut here ]------------
[23937.003018] list_add corruption. next->prev should be prev (ffffffff86f05b60), but was 00000000000002d4. (next=ffff888113907a48).
[23937.004992] WARNING: CPU: 0 PID: 59404 at lib/list_debug.c:29 __list_add_valid_or_report+0x8f/0xd0
[23937.006550] Modules linked in:
[23937.007181] CPU: 0 PID: 59404 Comm: bash Kdump: loaded Tainted: G    B   W           6.6.0+ #1
[23937.008756] Hardware name: QEMU Standard PC (i440FX + PIIX, 1996), BIOS rel-1.16.0-0-gd239552ce722-prebuilt.qemu.org 04/01/2014
[23937.010785] RIP: 0010:__list_add_valid_or_report+0x8f/0xd0
[23937.011795] Code: c0 eb e3 48 c7 c7 a0 bd 74 84 e8 5c 50 42 ff 0f 0b 31 c0 eb d1 48 89 d9 4c 89 ea 48 89 ee 48 c7 c7 00 be 74 84 e8 41 50 42 ff <0f> 0b 31 c0 eb b6 4c 89 e9 48 89 de 48 c7 c7 80 be 74 84 e8 29 50
[23937.014859] RSP: 0018:ffff888115e7fab8 EFLAGS: 00010086
[23937.015826] RAX: 0000000000000000 RBX: ffff888113907a48 RCX: 0000000000000027
[23937.017093] RDX: 0000000000000027 RSI: ffffffff82c03b1e RDI: ffff88811b231648
[23937.018352] RBP: ffffffff86f05b60 R08: 0000000000000001 R09: ffffed10236462c9
[23937.019607] R10: ffff88811b23164b R11: 0000000000000001 R12: ffff888117dd9a48
[23937.020862] R13: 00000000000002d4 R14: ffff888113907a48 R15: ffff888115e7fb48
[23937.022126] FS:  00007fe508496740(0000) GS:ffff88811b200000(0000) knlGS:0000000000000000
[23937.023541] CS:  0010 DS: 0000 ES: 0000 CR0: 0000000080050033
[23937.024699] CR2: 00007ffdd8dcf060 CR3: 00000001120d6006 CR4: 00000000003706f0
[23937.025966] Call Trace:
[23937.026509]  <TASK>
[23937.026981]  remote_partition_enable+0x1c8/0x260
[23937.027862]  update_prstate+0x530/0x590
[23937.028619]  ? __pfx_update_prstate+0x10/0x10
[23937.029458]  ? __pfx_mutex_lock+0x10/0x10
[23937.030241]  sched_partition_write+0x101/0x240
[23937.031075]  cgroup_file_write+0x17a/0x2c0
[23937.031871]  ? __pfx_cgroup_file_write+0x10/0x10
[23937.032742]  ? __pfx_mutex_lock+0x10/0x10
[23937.033523]  ? __check_object_size.part.0+0x2a8/0x3f0
[23937.034467]  kernfs_fop_write_iter+0x1ee/0x2e0
[23937.035312]  ? __pfx_cgroup_file_write+0x10/0x10
[23937.036183]  new_sync_write+0x154/0x260
[23937.036927]  ? __pfx_new_sync_write+0x10/0x10
[23937.037767]  ? __pfx__raw_spin_lock+0x10/0x10
[23937.038599]  ? alloc_fd+0x19e/0x240
[23937.039296]  ? __pfx_bpf_lsm_file_permission+0x10/0x10
[23937.040251]  ? security_file_permission+0x2f/0x2b0
[23937.041275]  vfs_write+0x246/0x390
[23937.041953]  ksys_write+0xbd/0x160
[23937.042642]  ? __pfx_ksys_write+0x10/0x10
[23937.043424]  ? dnotify_flush+0x34/0x250
[23937.044178]  do_syscall_64+0x55/0x100
[23937.044898]  entry_SYSCALL_64_after_hwframe+0x78/0xe2
[23937.045852] RIP: 0033:0x7fe50858f704
[23937.046569] Code: c7 00 16 00 00 00 b8 ff ff ff ff c3 66 2e 0f 1f 84 00 00 00 00 00 f3 0f 1e fa 80 3d 85 ac 0d 00 00 74 13 b8 01 00 00 00 0f 05 <48> 3d 00 f0 ff ff 77 54 c3 0f 1f 00 48 83 ec 28 48 89 54 24 18 48
[23937.049622] RSP: 002b:00007ffdd8dcf0c8 EFLAGS: 00000202 ORIG_RAX: 0000000000000001
[23937.050944] RAX: ffffffffffffffda RBX: 0000000000000005 RCX: 00007fe50858f704
[23937.052210] RDX: 0000000000000005 RSI: 0000555b739aa710 RDI: 0000000000000001
[23937.053465] RBP: 0000555b739aa710 R08: 0000000000000073 R09: 0000000000000001
[23937.054723] R10: 0000000000000000 R11: 0000000000000202 R12: 0000000000000005
[23937.055979] R13: 00007fe5086635c0 R14: 00007fe508660f40 R15: 0000555b6a4ae790
[23937.057395]  </TASK>
[23937.057888] ---[ end trace 0000000000000000 ]---
[23937.102568] ------------[ cut here ]------------
[23937.103475] list_add corruption. next->prev should be prev (ffffffff86f05b60), but was 00000000000002d4. (next=ffff888113907a48).
[23937.105462] WARNING: CPU: 0 PID: 59404 at lib/list_debug.c:29 __list_add_valid_or_report+0x8f/0xd0
[23937.107004] Modules linked in:
[23937.107638] CPU: 0 PID: 59404 Comm: bash Kdump: loaded Tainted: G    B   W           6.6.0+ #1
[23937.109135] Hardware name: QEMU Standard PC (i440FX + PIIX, 1996), BIOS rel-1.16.0-0-gd239552ce722-prebuilt.qemu.org 04/01/2014
[23937.111064] RIP: 0010:__list_add_valid_or_report+0x8f/0xd0
[23937.112073] Code: c0 eb e3 48 c7 c7 a0 bd 74 84 e8 5c 50 42 ff 0f 0b 31 c0 eb d1 48 89 d9 4c 89 ea 48 89 ee 48 c7 c7 00 be 74 84 e8 41 50 42 ff <0f> 0b 31 c0 eb b6 4c 89 e9 48 89 de 48 c7 c7 80 be 74 84 e8 29 50
[23937.115162] RSP: 0018:ffff888115e7fab8 EFLAGS: 00010086
[23937.116120] RAX: 0000000000000000 RBX: ffff888113907a48 RCX: 0000000000000027
[23937.117383] RDX: 0000000000000027 RSI: ffffffff82c03b1e RDI: ffff88811b231648
[23937.118640] RBP: ffffffff86f05b60 R08: 0000000000000001 R09: ffffed10236462c9
[23937.119893] R10: ffff88811b23164b R11: 0000000000000001 R12: ffff88810209ea48
[23937.121163] R13: 00000000000002d4 R14: ffff888113907a48 R15: ffff888115e7fb48
[23937.122430] FS:  00007fe508496740(0000) GS:ffff88811b200000(0000) knlGS:0000000000000000
[23937.123843] CS:  0010 DS: 0000 ES: 0000 CR0: 0000000080050033
[23937.124892] CR2: 00007ffdd8dcf060 CR3: 00000001120d6006 CR4: 00000000003706f0
[23937.126154] Call Trace:
[23937.126689]  <TASK>
[23937.127170]  remote_partition_enable+0x1c8/0x260
[23937.128034]  update_prstate+0x530/0x590
[23937.128839]  ? __pfx_update_prstate+0x10/0x10
[23937.129674]  ? __pfx_mutex_lock+0x10/0x10
[23937.130466]  sched_partition_write+0x101/0x240
[23937.131315]  cgroup_file_write+0x17a/0x2c0
[23937.132105]  ? __pfx_cgroup_file_write+0x10/0x10
[23937.132975]  ? __pfx_mutex_lock+0x10/0x10
[23937.133758]  ? __check_object_size.part.0+0x2a8/0x3f0
[23937.134713]  kernfs_fop_write_iter+0x1ee/0x2e0
[23937.135559]  ? __pfx_cgroup_file_write+0x10/0x10
[23937.136431]  new_sync_write+0x154/0x260
[23937.137189]  ? __pfx_new_sync_write+0x10/0x10
[23937.138013]  ? __pfx__raw_spin_lock+0x10/0x10
[23937.138848]  ? alloc_fd+0x19e/0x240
[23937.139741]  ? __pfx_bpf_lsm_file_permission+0x10/0x10
[23937.140725]  ? security_file_permission+0x2f/0x2b0
[23937.141633]  vfs_write+0x246/0x390
[23937.142321]  ksys_write+0xbd/0x160
[23937.142993]  ? __pfx_ksys_write+0x10/0x10
[23937.143778]  ? dnotify_flush+0x34/0x250
[23937.144543]  do_syscall_64+0x55/0x100
[23937.145297]  entry_SYSCALL_64_after_hwframe+0x78/0xe2
[23937.146241] RIP: 0033:0x7fe50858f704
[23937.146946] Code: c7 00 16 00 00 00 b8 ff ff ff ff c3 66 2e 0f 1f 84 00 00 00 00 00 f3 0f 1e fa 80 3d 85 ac 0d 00 00 74 13 b8 01 00 00 00 0f 05 <48> 3d 00 f0 ff ff 77 54 c3 0f 1f 00 48 83 ec 28 48 89 54 24 18 48
[23937.150008] RSP: 002b:00007ffdd8dcf0c8 EFLAGS: 00000202 ORIG_RAX: 0000000000000001
[23937.151340] RAX: ffffffffffffffda RBX: 0000000000000005 RCX: 00007fe50858f704
[23937.152600] RDX: 0000000000000005 RSI: 0000555b739aa710 RDI: 0000000000000001
[23937.153858] RBP: 0000555b739aa710 R08: 0000000000000073 R09: 0000000000000001
[23937.155226] R10: 0000000000000000 R11: 0000000000000202 R12: 0000000000000005
[23937.156530] R13: 00007fe5086635c0 R14: 00007fe508660f40 R15: 0000555b6a4ae790
[23937.157792]  </TASK>
[23937.158296] ---[ end trace 0000000000000000 ]---
[23937.202735] ------------[ cut here ]------------
[23937.203636] list_add corruption. next->prev should be prev (ffffffff86f05b60), but was 00000000000002d4. (next=ffff888113907a48).
[23937.205619] WARNING: CPU: 0 PID: 59404 at lib/list_debug.c:29 __list_add_valid_or_report+0x8f/0xd0
[23937.207180] Modules linked in:
[23937.207803] CPU: 0 PID: 59404 Comm: bash Kdump: loaded Tainted: G    B   W           6.6.0+ #1
[23937.209301] Hardware name: QEMU Standard PC (i440FX + PIIX, 1996), BIOS rel-1.16.0-0-gd239552ce722-prebuilt.qemu.org 04/01/2014
[23937.211240] RIP: 0010:__list_add_valid_or_report+0x8f/0xd0
[23937.212251] Code: c0 eb e3 48 c7 c7 a0 bd 74 84 e8 5c 50 42 ff 0f 0b 31 c0 eb d1 48 89 d9 4c 89 ea 48 89 ee 48 c7 c7 00 be 74 84 e8 41 50 42 ff <0f> 0b 31 c0 eb b6 4c 89 e9 48 89 de 48 c7 c7 80 be 74 84 e8 29 50
[23937.215331] RSP: 0018:ffff888115e7fab8 EFLAGS: 00010086
[23937.216316] RAX: 0000000000000000 RBX: ffff888113907a48 RCX: 0000000000000027
[23937.217567] RDX: 0000000000000027 RSI: ffffffff82c03b1e RDI: ffff88811b231648
[23937.218822] RBP: ffffffff86f05b60 R08: 0000000000000001 R09: ffffed10236462c9
[23937.220080] R10: ffff88811b23164b R11: 0000000000000001 R12: ffff88810e554248
[23937.221349] R13: 00000000000002d4 R14: ffff888113907a48 R15: ffff888115e7fb48
[23937.222610] FS:  00007fe508496740(0000) GS:ffff88811b200000(0000) knlGS:0000000000000000
[23937.224021] CS:  0010 DS: 0000 ES: 0000 CR0: 0000000080050033
[23937.225142] CR2: 00007ffdd8dcf060 CR3: 00000001120d6006 CR4: 00000000003706f0
[23937.226443] Call Trace:
[23937.226973]  <TASK>
[23937.227459]  remote_partition_enable+0x1c8/0x260
[23937.228331]  update_prstate+0x530/0x590
[23937.229081]  ? __pfx_update_prstate+0x10/0x10
[23937.229912]  ? __pfx_mutex_lock+0x10/0x10
[23937.230696]  sched_partition_write+0x101/0x240
[23937.231542]  cgroup_file_write+0x17a/0x2c0
[23937.232347]  ? __pfx_cgroup_file_write+0x10/0x10
[23937.233221]  ? __pfx_mutex_lock+0x10/0x10
[23937.233998]  ? __check_object_size.part.0+0x2a8/0x3f0
[23937.234945]  kernfs_fop_write_iter+0x1ee/0x2e0
[23937.235800]  ? __pfx_cgroup_file_write+0x10/0x10
[23937.236672]  new_sync_write+0x154/0x260
[23937.237429]  ? __pfx_new_sync_write+0x10/0x10
[23937.238264]  ? __pfx__raw_spin_lock+0x10/0x10
[23937.239093]  ? alloc_fd+0x19e/0x240
[23937.239789]  ? __pfx_bpf_lsm_file_permission+0x10/0x10
[23937.240750]  ? security_file_permission+0x2f/0x2b0
[23937.241648]  vfs_write+0x246/0x390
[23937.242332]  ksys_write+0xbd/0x160
[23937.243008]  ? __pfx_ksys_write+0x10/0x10
[23937.243791]  ? dnotify_flush+0x34/0x250
[23937.244552]  do_syscall_64+0x55/0x100
[23937.245286]  entry_SYSCALL_64_after_hwframe+0x78/0xe2
[23937.246249] RIP: 0033:0x7fe50858f704
[23937.246960] Code: c7 00 16 00 00 00 b8 ff ff ff ff c3 66 2e 0f 1f 84 00 00 00 00 00 f3 0f 1e fa 80 3d 85 ac 0d 00 00 74 13 b8 01 00 00 00 0f 05 <48> 3d 00 f0 ff ff 77 54 c3 0f 1f 00 48 83 ec 28 48 89 54 24 18 48
[23937.250034] RSP: 002b:00007ffdd8dcf0c8 EFLAGS: 00000202 ORIG_RAX: 0000000000000001
[23937.251374] RAX: ffffffffffffffda RBX: 0000000000000005 RCX: 00007fe50858f704
[23937.252645] RDX: 0000000000000005 RSI: 0000555b739aa710 RDI: 0000000000000001
[23937.253866] RBP: 0000555b739aa710 R08: 0000000000000073 R09: 0000000000000001
[23937.255140] R10: 0000000000000000 R11: 0000000000000202 R12: 0000000000000005
[23937.256383] R13: 00007fe5086635c0 R14: 00007fe508660f40 R15: 0000555b6a4ae790
[23937.257607]  </TASK>
[23937.258092] ---[ end trace 0000000000000000 ]---
[23937.330279] smpboot: CPU 2 is now offline
[23937.380990] smpboot: Booting Node 0 Processor 2 APIC 0x2
[23937.452717] smpboot: CPU 2 is now offline
[23937.514304] smpboot: Booting Node 0 Processor 2 APIC 0x2
[23937.584458] smpboot: CPU 2 is now offline
[23937.646324] smpboot: Booting Node 0 Processor 2 APIC 0x2
[23937.724528] smpboot: CPU 2 is now offline
[23937.764225] smpboot: CPU 3 is now offline
[23937.765806] BUG: kernel NULL pointer dereference, address: 0000000000000bf0
[23937.767069] #PF: supervisor read access in kernel mode
[23937.768030] #PF: error_code(0x0000) - not-present page
[23937.768989] PGD 0 P4D 0 
[23937.769560] Oops: 0000 [#1] SMP KASAN PTI
[23937.770354] CPU: 0 PID: 59451 Comm: bash Kdump: loaded Tainted: G    B   W           6.6.0+ #1
[23937.771855] Hardware name: QEMU Standard PC (i440FX + PIIX, 1996), BIOS rel-1.16.0-0-gd239552ce722-prebuilt.qemu.org 04/01/2014
[23937.773802] RIP: 0010:__bitmap_intersects+0x96/0xd0
[23937.774718] Code: 41 5f c3 cc cc cc cc 31 c0 41 f6 c5 3f 74 e5 4c 8b 3c 24 45 89 e4 49 c1 e4 03 4d 01 e7 4c 89 ff e8 2f b8 93 ff 4c 8b 74 24 08 <49> 8b 1f 4d 01 e6 4c 89 f7 e8 1c b8 93 ff 44 89 e9 48 c7 c0 ff ff
[23937.777799] RSP: 0018:ffff888115657a70 EFLAGS: 00010282
[23937.778780] RAX: 0000000000000000 RBX: 0000000000006b88 RCX: 0000000000000000
[23937.780064] RDX: 0000000000000000 RSI: 0000000000000008 RDI: 0000000000000bf0
[23937.781340] RBP: ffff888113907800 R08: ffff88811aa56e58 R09: fffffbfff0cc3cc3
[23937.782602] R10: ffffffff8661e61f R11: ffff88810193de10 R12: 0000000000000000
[23937.783868] R13: 0000000000000006 R14: ffff88810193d320 R15: 0000000000000bf0
[23937.785142] FS:  00007fe508496740(0000) GS:ffff88811b200000(0000) knlGS:0000000000000000
[23937.786561] CS:  0010 DS: 0000 ES: 0000 CR0: 0000000080050033
[23937.787612] CR2: 0000000000000bf0 CR3: 0000000114e06001 CR4: 00000000003706f0
[23937.788879] Call Trace:
[23937.789422]  <TASK>
[23937.789901]  remote_partition_check.isra.0+0xf8/0x130
[23937.791021]  update_exclusive_cpumask+0x56e/0x6a0
[23937.791956]  ? __pfx_update_exclusive_cpumask+0x10/0x10
[23937.792936]  ? __asan_memcpy+0x38/0x60
[23937.793691]  ? alloc_trial_cpuset+0x272/0x300
[23937.794537]  cpuset_write_resmask+0x24d/0x260
[23937.795382]  cgroup_file_write+0x17a/0x2c0
[23937.796187]  ? __pfx_cgroup_file_write+0x10/0x10
[23937.797051]  ? __pfx_mutex_lock+0x10/0x10
[23937.797847]  ? __check_object_size.part.0+0x2a8/0x3f0
[23937.798803]  kernfs_fop_write_iter+0x1ee/0x2e0
[23937.799670]  ? __pfx_cgroup_file_write+0x10/0x10
[23937.800553]  new_sync_write+0x154/0x260
[23937.801397]  ? __pfx_new_sync_write+0x10/0x10
[23937.802249]  ? __pfx_bpf_lsm_file_permission+0x10/0x10
[23937.803233]  ? security_file_permission+0x2f/0x2b0
[23937.804138]  vfs_write+0x246/0x390
[23937.804814]  ksys_write+0xbd/0x160
[23937.805506]  ? __pfx_ksys_write+0x10/0x10
[23937.806295]  ? up_read+0x14/0x80
[23937.806947]  do_syscall_64+0x55/0x100
[23937.807685]  entry_SYSCALL_64_after_hwframe+0x78/0xe2
[23937.808634] RIP: 0033:0x7fe50858f704
[23937.809360] Code: c7 00 16 00 00 00 b8 ff ff ff ff c3 66 2e 0f 1f 84 00 00 00 00 00 f3 0f 1e fa 80 3d 85 ac 0d 00 00 74 13 b8 01 00 00 00 0f 05 <48> 3d 00 f0 ff ff 77 54 c3 0f 1f 00 48 83 ec 28 48 89 54 24 18 48
[23937.812433] RSP: 002b:00007ffdd8dcf138 EFLAGS: 00000202 ORIG_RAX: 0000000000000001
[23937.813753] RAX: ffffffffffffffda RBX: 0000000000000004 RCX: 00007fe50858f704
[23937.815014] RDX: 0000000000000004 RSI: 0000555b739aa710 RDI: 0000000000000001
[23937.816292] RBP: 0000555b739aa710 R08: 0000000000000073 R09: 0000000000000001
[23937.817553] R10: 0000000000000000 R11: 0000000000000202 R12: 0000000000000004
[23937.818822] R13: 00007fe5086635c0 R14: 00007fe508660f40 R15: 0000555b6a4ae790
[23937.820099]  </TASK>
[23937.820596] Modules linked in:
[23937.821241] CR2: 0000000000000bf0
[23937.823784] kexec: Bye!
```