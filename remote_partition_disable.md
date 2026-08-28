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
[    0.000000] kvm-clock: using sched offset of 38057097357258 cycles
[    0.000002] clocksource: kvm-clock: mask: 0xffffffffffffffff max_cycles: 0x1cd42e4dffb, max_idle_ns: 881590591483 ns
[    0.000004] tsc: Detected 2207.998 MHz processor
[    0.000861] e820: update [mem 0x00000000-0x00000fff] usable ==> reserved
[    0.000864] e820: remove [mem 0x000a0000-0x000fffff] usable
[    0.000867] last_pfn = 0x140000 max_arch_pfn = 0x400000000
[    0.000887] MTRR map: 4 entries (3 fixed + 1 variable; max 19), built from 8 variable MTRRs
[    0.000889] x86/PAT: Configuration [0-7]: WB  WC  UC- UC  WB  WP  UC- WT  
[    0.000915] last_pfn = 0xbffdd max_arch_pfn = 0x400000000
[    0.006973] found SMP MP-table at [mem 0x000f5b80-0x000f5b8f]
[    0.007046] RAMDISK: [mem 0xbb67b000-0xbffcffff]
[    0.007051] ACPI: Early table checksum verification disabled
[    0.007054] ACPI: RSDP 0x00000000000F5980 000014 (v00 BOCHS )
[    0.007058] ACPI: RSDT 0x00000000BFFE1AEE 000034 (v01 BOCHS  BXPC     00000001 BXPC 00000001)
[    0.007063] ACPI: FACP 0x00000000BFFE197A 000074 (v01 BOCHS  BXPC     00000001 BXPC 00000001)
[    0.007072] ACPI: DSDT 0x00000000BFFE0040 00193A (v01 BOCHS  BXPC     00000001 BXPC 00000001)
[    0.007075] ACPI: FACS 0x00000000BFFE0000 000040
[    0.007078] ACPI: APIC 0x00000000BFFE19EE 0000A0 (v01 BOCHS  BXPC     00000001 BXPC 00000001)
[    0.007081] ACPI: HPET 0x00000000BFFE1A8E 000038 (v01 BOCHS  BXPC     00000001 BXPC 00000001)
[    0.007085] ACPI: WAET 0x00000000BFFE1AC6 000028 (v01 BOCHS  BXPC     00000001 BXPC 00000001)
[    0.007087] ACPI: Reserving FACP table memory at [mem 0xbffe197a-0xbffe19ed]
[    0.007088] ACPI: Reserving DSDT table memory at [mem 0xbffe0040-0xbffe1979]
[    0.007089] ACPI: Reserving FACS table memory at [mem 0xbffe0000-0xbffe003f]
[    0.007089] ACPI: Reserving APIC table memory at [mem 0xbffe19ee-0xbffe1a8d]
[    0.007090] ACPI: Reserving HPET table memory at [mem 0xbffe1a8e-0xbffe1ac5]
[    0.007090] ACPI: Reserving WAET table memory at [mem 0xbffe1ac6-0xbffe1aed]
[    0.007576] No NUMA configuration found
[    0.007577] Faking a node at [mem 0x0000000000000000-0x000000013fffffff]
[    0.007580] NODE_DATA(0) allocated [mem 0x13fff3000-0x13fffffff]
[    0.007669] Reserving 512MB of memory at 2480MB for crashkernel (System RAM: 4095MB)
[    0.007692] Zone ranges:
[    0.007693]   DMA      [mem 0x0000000000001000-0x0000000000ffffff]
[    0.007694]   DMA32    [mem 0x0000000001000000-0x00000000ffffffff]
[    0.007695]   Normal   [mem 0x0000000100000000-0x000000013fffffff]
[    0.007696]   Device   empty
[    0.007697] Movable zone start for each node
[    0.007698] Early memory node ranges
[    0.007698]   node   0: [mem 0x0000000000001000-0x000000000009efff]
[    0.007699]   node   0: [mem 0x0000000000100000-0x00000000bffdcfff]
[    0.007700]   node   0: [mem 0x0000000100000000-0x000000013fffffff]
[    0.007701] Initmem setup node 0 [mem 0x0000000000001000-0x000000013fffffff]
[    0.007709] On node 0, zone DMA: 1 pages in unavailable ranges
[    0.007726] On node 0, zone DMA: 97 pages in unavailable ranges
[    0.011620] On node 0, zone Normal: 35 pages in unavailable ranges
[    0.012389] ACPI: PM-Timer IO Port: 0x608
[    0.012402] ACPI: LAPIC_NMI (acpi_id[0xff] dfl dfl lint[0x1])
[    0.012432] IOAPIC[0]: apic_id 0, version 17, address 0xfec00000, GSI 0-23
[    0.012435] ACPI: INT_SRC_OVR (bus 0 bus_irq 0 global_irq 2 dfl dfl)
[    0.012436] ACPI: INT_SRC_OVR (bus 0 bus_irq 5 global_irq 5 high level)
[    0.012437] ACPI: INT_SRC_OVR (bus 0 bus_irq 9 global_irq 9 high level)
[    0.012438] ACPI: INT_SRC_OVR (bus 0 bus_irq 10 global_irq 10 high level)
[    0.012439] ACPI: INT_SRC_OVR (bus 0 bus_irq 11 global_irq 11 high level)
[    0.012443] ACPI: Using ACPI (MADT) for SMP configuration information
[    0.012444] ACPI: HPET id: 0x8086a201 base: 0xfed00000
[    0.012447] TSC deadline timer available
[    0.012449] CPU topo: Max. logical packages:   1
[    0.012450] CPU topo: Max. logical nodes:      1
[    0.012450] CPU topo: Num. nodes per package:  1
[    0.012451] CPU topo: Max. logical dies:       1
[    0.012452] CPU topo: Max. dies per package:   1
[    0.012455] CPU topo: Max. threads per core:   2
[    0.012455] CPU topo: Num. cores per package:     3
[    0.012456] CPU topo: Num. threads per package:   6
[    0.012456] CPU topo: Allowing 6 present CPUs plus 0 hotplug CPUs
[    0.012469] kvm-guest: APIC: eoi() replaced with kvm_guest_apic_eoi_write()
[    0.012478] PM: hibernation: Registered nosave memory: [mem 0x00000000-0x00000fff]
[    0.012480] PM: hibernation: Registered nosave memory: [mem 0x0009f000-0x000fffff]
[    0.012481] PM: hibernation: Registered nosave memory: [mem 0xbffdd000-0xffffffff]
[    0.012482] [mem 0xc0000000-0xfeffbfff] available for PCI devices
[    0.012483] Booting paravirtualized kernel on KVM
[    0.012484] clocksource: refined-jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 1910969940391419 ns
[    0.017354] setup_percpu: NR_CPUS:8192 nr_cpumask_bits:6 nr_cpu_ids:6 nr_node_ids:1
[    0.017722] percpu: Embedded 66 pages/cpu s233472 r8192 d28672 u524288
[    0.017728] pcpu-alloc: s233472 r8192 d28672 u524288 alloc=1*2097152
[    0.017729] pcpu-alloc: [0] 0 1 2 3 [0] 4 5 - - 
[    0.017747] kvm-guest: PV spinlocks disabled, no host support
[    0.017748] Kernel command line: console=ttyS0 root=/dev/vda2 rw crashkernel=512M systemd.unified_cgroup_hierarchy=1 dynamic_affinity=enable
[    0.017815] random: crng init done
[    0.018075] Dentry cache hash table entries: 524288 (order: 10, 4194304 bytes, linear)
[    0.018220] Inode-cache hash table entries: 262144 (order: 9, 2097152 bytes, linear)
[    0.018361] Fallback order for Node 0: 0 
[    0.018363] Built 1 zonelists, mobility grouping on.  Total pages: 1031901
[    0.018364] Policy zone: Normal
[    0.018365] mem auto-init: stack:off, heap alloc:off, heap free:off
[    0.018368] software IO TLB: area num 8.
[    0.032626] Memory: 2610460K/4193772K available (20480K kernel code, 6147K rwdata, 7964K rodata, 4108K init, 6176K bss, 791000K reserved, 0K cma-reserved)
[    0.032739] SLUB: HWalign=64, Order=0-3, MinObjects=0, CPUs=6, Nodes=1
[    0.032752] Kernel/User page tables isolation: enabled
[    0.040139] ftrace: allocating 57917 entries in 228 pages
[    0.040141] ftrace: allocated 228 pages with 4 groups
[    0.040231] rcu: Hierarchical RCU implementation.
[    0.040231] rcu: 	RCU restricting CPUs from NR_CPUS=8192 to nr_cpu_ids=6.
[    0.040232] 	Rude variant of Tasks RCU enabled.
[    0.040233] 	Tracing variant of Tasks RCU enabled.
[    0.040233] rcu: RCU calculated value of scheduler-enlistment delay is 100 jiffies.
[    0.040234] rcu: Adjusting geometry for rcu_fanout_leaf=16, nr_cpu_ids=6
[    0.043384] NR_IRQS: 524544, nr_irqs: 472, preallocated irqs: 16
[    0.043564] rcu: srcu_init: Setting srcu_struct sizes based on contention.
[    0.064844] Console: colour VGA+ 80x25
[    0.064911] printk: console [ttyS0] enabled
[    0.261737] ACPI: Core revision 20230628
[    0.263080] clocksource: hpet: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 19112604467 ns
[    0.265595] APIC: Switch to symmetric I/O mode setup
[    0.267204] x2apic enabled
[    0.268322] APIC: Switched APIC routing to: physical x2apic
[    0.270767] ..TIMER: vector=0x30 apic1=0 pin1=2 apic2=-1 pin2=-1
[    0.272499] clocksource: tsc-early: mask: 0xffffffffffffffff max_cycles: 0x1fd3b6211b4, max_idle_ns: 440795230313 ns
[    0.275276] Calibrating delay loop (skipped) preset value.. 4415.99 BogoMIPS (lpj=2207998)
[    0.276373] Last level iTLB entries: 4KB 0, 2MB 0, 4MB 0
[    0.277275] Last level dTLB entries: 4KB 0, 2MB 0, 4MB 0, 1GB 0
[    0.278277] Spectre V1 : Mitigation: usercopy/swapgs barriers and __user pointer sanitization
[    0.279276] Spectre V2 : Mitigation: Retpolines
[    0.280275] Spectre V2 : Spectre v2 / SpectreRSB: Filling RSB on context switch and VMEXIT
[    0.281275] RETBleed: WARNING: Spectre v2 mitigation leaves CPU vulnerable to RETBleed attacks, data leaks possible!
[    0.282275] RETBleed: Vulnerable
[    0.283275] Speculative Store Bypass: Vulnerable
[    0.284278] MDS: Vulnerable: Clear CPU buffers attempted, no microcode
[    0.285275] MMIO Stale Data: Vulnerable: Clear CPU buffers attempted, no microcode
[    0.286275] SRBDS: Unknown: Dependent on hypervisor status
[    0.287275] GDS: Unknown: Dependent on hypervisor status
[    0.288283] x86/fpu: Supporting XSAVE feature 0x001: 'x87 floating point registers'
[    0.289275] x86/fpu: Supporting XSAVE feature 0x002: 'SSE registers'
[    0.290275] x86/fpu: Supporting XSAVE feature 0x004: 'AVX registers'
[    0.291275] x86/fpu: xstate_offset[2]:  576, xstate_sizes[2]:  256
[    0.292275] x86/fpu: Enabled xstate features 0x7, context size is 832 bytes, using 'compacted' format.
[    0.307539] Freeing SMP alternatives memory: 48K
[    0.308281] pid_max: default: 32768 minimum: 301
[    0.309307] LSM: initializing lsm=lockdown,capability,yama,selinux,bpf,integrity
[    0.310292] Yama: becoming mindful.
[    0.311277] SELinux:  Initializing.
[    0.313289] LSM support for eBPF active
[    0.314299] Mount-cache hash table entries: 8192 (order: 4, 65536 bytes, linear)
[    0.315278] Mountpoint-cache hash table entries: 8192 (order: 4, 65536 bytes, linear)
[    0.316519] smpboot: CPU0: Intel Core Processor (Skylake) (family: 0x6, model: 0x5e, stepping: 0x3)
[    0.317369] RCU Tasks Rude: Setting shift to 3 and lim to 1 rcu_task_cb_adjust=1 rcu_task_cpu_ids=6.
[    0.318291] RCU Tasks Trace: Setting shift to 3 and lim to 1 rcu_task_cb_adjust=1 rcu_task_cpu_ids=6.
[    0.319290] Performance Events: unsupported p6 CPU model 94 no PMU driver, software events only.
[    0.320290] signal: max sigframe size: 1776
[    0.321299] rcu: Hierarchical SRCU implementation.
[    0.322276] rcu: 	Max phase no-delay instances is 400.
[    0.323443] NMI watchdog: Perf NMI watchdog permanently disabled
[    0.324328] smp: Bringing up secondary CPUs ...
[    0.325350] smpboot: x86: Booting SMP configuration:
[    0.326278] .... node  #0, CPUs:      #2 #4 #1 #3 #5
[    0.329438] MDS CPU bug present and SMT on, data leak possible. See https://www.kernel.org/doc/html/latest/admin-guide/hw-vuln/mds.html for more details.
[    0.331276] MMIO Stale Data CPU bug present and SMT on, data leak possible. See https://www.kernel.org/doc/html/latest/admin-guide/hw-vuln/processor_mmio_stale_data.html for more details.
[    0.334502] smp: Brought up 1 node, 6 CPUs
[    0.335276] smpboot: Total of 6 processors activated (26495.97 BogoMIPS)
[    0.337733] node 0 deferred pages initialised in 1ms
[    0.339528] devtmpfs: initialized
[    0.340298] x86/mm: Memory block size: 128MB
[    0.341550] clocksource: jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 1911260446275000 ns
[    0.342286] futex hash table entries: 2048 (order: 5, 131072 bytes, linear)
[    0.343335] pinctrl core: initialized pinctrl subsystem
[    0.344847] NET: Registered PF_NETLINK/PF_ROUTE protocol family
[    0.346360] DMA: preallocated 512 KiB GFP_KERNEL pool for atomic allocations
[    0.348279] DMA: preallocated 512 KiB GFP_KERNEL|GFP_DMA pool for atomic allocations
[    0.350278] DMA: preallocated 512 KiB GFP_KERNEL|GFP_DMA32 pool for atomic allocations
[    0.352289] audit: initializing netlink subsys (disabled)
[    0.354278] audit: type=2000 audit(1787754714.383:1): state=initialized audit_enabled=0 res=1
[    0.354343] thermal_sys: Registered thermal governor 'fair_share'
[    0.356280] thermal_sys: Registered thermal governor 'bang_bang'
[    0.358276] thermal_sys: Registered thermal governor 'step_wise'
[    0.359276] thermal_sys: Registered thermal governor 'user_space'
[    0.361289] cpuidle: using governor menu
[    0.363530] acpiphp: ACPI Hot Plug PCI Controller Driver version: 0.5
[    0.364418] PCI: Using configuration type 1 for base access
[    0.366350] kprobes: kprobe jump-optimization is enabled. All kprobes are optimized if possible.
[    0.369308] HugeTLB: registered 2.00 MiB page size, pre-allocated 0 pages
[    0.371277] HugeTLB: 28 KiB vmemmap can be freed for a 2.00 MiB page
[    0.393311] cryptd: max_cpu_qlen set to 1000
[    0.394322] ACPI: Added _OSI(Module Device)
[    0.396277] ACPI: Added _OSI(Processor Device)
[    0.397276] ACPI: Added _OSI(Processor Aggregator Device)
[    0.398805] ACPI: 1 ACPI AML tables successfully acquired and loaded
[    0.401306] ACPI: _OSC evaluation for CPUs failed, trying _PDC
[    0.403362] ACPI: Interpreter enabled
[    0.404287] ACPI: PM: (supports S0 S3 S4 S5)
[    0.405276] ACPI: Using IOAPIC for interrupt routing
[    0.406305] PCI: Using host bridge windows from ACPI; if necessary, use "pci=nocrs" and report a bug
[    0.409276] PCI: Using E820 reservations for host bridge windows
[    0.410365] ACPI: Enabled 2 GPEs in block 00 to 0F
[    0.414163] ACPI: PCI Root Bridge [PCI0] (domain 0000 [bus 00-ff])
[    0.415279] acpi PNP0A03:00: _OSC: OS supports [ASPM ClockPM Segments MSI EDR HPX-Type3]
[    0.417276] acpi PNP0A03:00: _OSC: not requesting OS control; OS requires [ExtendedConfig ASPM ClockPM MSI]
[    0.420283] acpi PNP0A03:00: fail to add MMCONFIG information, can't access extended configuration space under this bridge
[    0.423565] acpiphp: Slot [3] registered
[    0.424299] acpiphp: Slot [4] registered
[    0.425299] acpiphp: Slot [5] registered
[    0.426299] acpiphp: Slot [6] registered
[    0.427299] acpiphp: Slot [7] registered
[    0.428298] acpiphp: Slot [8] registered
[    0.429299] acpiphp: Slot [9] registered
[    0.431298] acpiphp: Slot [10] registered
[    0.432298] acpiphp: Slot [11] registered
[    0.433299] acpiphp: Slot [12] registered
[    0.434297] acpiphp: Slot [13] registered
[    0.435306] acpiphp: Slot [14] registered
[    0.437300] acpiphp: Slot [15] registered
[    0.438298] acpiphp: Slot [16] registered
[    0.439298] acpiphp: Slot [17] registered
[    0.440300] acpiphp: Slot [18] registered
[    0.441299] acpiphp: Slot [19] registered
[    0.442300] acpiphp: Slot [20] registered
[    0.444298] acpiphp: Slot [21] registered
[    0.445298] acpiphp: Slot [22] registered
[    0.446298] acpiphp: Slot [23] registered
[    0.447298] acpiphp: Slot [24] registered
[    0.448299] acpiphp: Slot [25] registered
[    0.449300] acpiphp: Slot [26] registered
[    0.450299] acpiphp: Slot [27] registered
[    0.452301] acpiphp: Slot [28] registered
[    0.453299] acpiphp: Slot [29] registered
[    0.454300] acpiphp: Slot [30] registered
[    0.455300] acpiphp: Slot [31] registered
[    0.456297] PCI host bridge to bus 0000:00
[    0.457278] pci_bus 0000:00: root bus resource [io  0x0000-0x0cf7 window]
[    0.459277] pci_bus 0000:00: root bus resource [io  0x0d00-0xffff window]
[    0.461277] pci_bus 0000:00: root bus resource [mem 0x000a0000-0x000bffff window]
[    0.463277] pci_bus 0000:00: root bus resource [mem 0xc0000000-0xfebfffff window]
[    0.465277] pci_bus 0000:00: root bus resource [mem 0x140000000-0x1bfffffff window]
[    0.467277] pci_bus 0000:00: root bus resource [bus 00-ff]
[    0.468356] pci 0000:00:00.0: [8086:1237] type 00 class 0x060000
[    0.471563] pci 0000:00:01.0: [8086:7000] type 00 class 0x060100
[    0.474142] pci 0000:00:01.1: [8086:7010] type 00 class 0x010180
[    0.476219] pci 0000:00:01.1: BAR 4 [io  0xc100-0xc10f]
[    0.478346] pci 0000:00:01.1: BAR 0 [io  0x01f0-0x01f7]: legacy IDE quirk
[    0.479277] pci 0000:00:01.1: BAR 1 [io  0x03f6]: legacy IDE quirk
[    0.481277] pci 0000:00:01.1: BAR 2 [io  0x0170-0x0177]: legacy IDE quirk
[    0.483277] pci 0000:00:01.1: BAR 3 [io  0x0376]: legacy IDE quirk
[    0.485277] pci 0000:00:01.3: [8086:7113] type 00 class 0x068000
[    0.487277] pci 0000:00:01.3: quirk: [io  0x0600-0x063f] claimed by PIIX4 ACPI
[    0.489292] pci 0000:00:01.3: quirk: [io  0x0700-0x070f] claimed by PIIX4 SMB
[    0.491277] pci 0000:00:02.0: [1234:1111] type 00 class 0x030000
[    0.495158] pci 0000:00:02.0: BAR 0 [mem 0xfd000000-0xfdffffff pref]
[    0.496306] pci 0000:00:02.0: BAR 2 [mem 0xfebd0000-0xfebd0fff]
[    0.498332] pci 0000:00:02.0: ROM [mem 0xfebc0000-0xfebcffff pref]
[    0.499416] pci 0000:00:02.0: Video device with shadowed ROM at [mem 0x000c0000-0x000dffff]
[    0.503345] pci 0000:00:03.0: [1af4:1009] type 00 class 0x000200
[    0.505800] pci 0000:00:03.0: BAR 0 [io  0xc080-0xc0bf]
[    0.507293] pci 0000:00:03.0: BAR 1 [mem 0xfebd1000-0xfebd1fff]
[    0.509333] pci 0000:00:03.0: BAR 4 [mem 0xfe000000-0xfe003fff 64bit pref]
[    0.512879] pci 0000:00:04.0: [1af4:1009] type 00 class 0x000200
[    0.515872] pci 0000:00:04.0: BAR 0 [io  0xc0c0-0xc0df]
[    0.517294] pci 0000:00:04.0: BAR 1 [mem 0xfebd2000-0xfebd2fff]
[    0.518333] pci 0000:00:04.0: BAR 4 [mem 0xfe004000-0xfe007fff 64bit pref]
[    0.521917] pci 0000:00:05.0: [1af4:1000] type 00 class 0x020000
[    0.524292] pci 0000:00:05.0: BAR 0 [io  0xc0e0-0xc0ff]
[    0.526294] pci 0000:00:05.0: BAR 1 [mem 0xfebd3000-0xfebd3fff]
[    0.528338] pci 0000:00:05.0: BAR 4 [mem 0xfe008000-0xfe00bfff 64bit pref]
[    0.529292] pci 0000:00:05.0: ROM [mem 0xfeb80000-0xfebbffff pref]
[    0.533277] pci 0000:00:06.0: [1af4:1001] type 00 class 0x010000
[    0.536008] pci 0000:00:06.0: BAR 0 [io  0xc000-0xc07f]
[    0.537292] pci 0000:00:06.0: BAR 1 [mem 0xfebd4000-0xfebd4fff]
[    0.539332] pci 0000:00:06.0: BAR 4 [mem 0xfe00c000-0xfe00ffff 64bit pref]
[    0.543279] ACPI: PCI: Interrupt link LNKA configured for IRQ 10
[    0.544413] ACPI: PCI: Interrupt link LNKB configured for IRQ 10
[    0.546408] ACPI: PCI: Interrupt link LNKC configured for IRQ 11
[    0.548407] ACPI: PCI: Interrupt link LNKD configured for IRQ 11
[    0.549353] ACPI: PCI: Interrupt link LNKS configured for IRQ 9
[    0.552356] iommu: Default domain type: Passthrough
[    0.553385] SCSI subsystem initialized
[    0.554293] libata version 3.00 loaded.
[    0.554319] ACPI: bus type USB registered
[    0.556296] usbcore: registered new interface driver usbfs
[    0.557287] usbcore: registered new interface driver hub
[    0.559283] usbcore: registered new device driver usb
[    0.560293] pps_core: LinuxPPS API ver. 1 registered
[    0.561277] pps_core: Software ver. 5.3.6 - Copyright 2005-2007 Rodolfo Giometti <giometti@linux.it>
[    0.564284] PTP clock support registered
[    0.565314] EDAC MC: Ver: 3.0.0
[    0.566566] NetLabel: Initializing
[    0.567276] NetLabel:  domain hash size = 128
[    0.569276] NetLabel:  protocols = UNLABELED CIPSOv4 CALIPSO
[    0.570292] NetLabel:  unlabeled traffic allowed by default
[    0.572280] PCI: Using ACPI for IRQ routing
[    0.573281] PCI: pci_cache_line_size set to 64 bytes
[    0.573539] e820: reserve RAM buffer [mem 0x0009fc00-0x0009ffff]
[    0.573543] e820: reserve RAM buffer [mem 0xbffdd000-0xbfffffff]
[    0.573565] pci 0000:00:02.0: vgaarb: setting as boot VGA device
[    0.574273] pci 0000:00:02.0: vgaarb: bridge control possible
[    0.574273] pci 0000:00:02.0: vgaarb: VGA device added: decodes=io+mem,owns=io+mem,locks=none
[    0.579277] vgaarb: loaded
[    0.580345] hpet0: at MMIO 0xfed00000, IRQs 2, 8, 0
[    0.581277] hpet0: 3 comparators, 64-bit 100.000000 MHz counter
[    0.588380] clocksource: Switched to clocksource kvm-clock
[    0.589983] VFS: Disk quotas dquot_6.6.0
[    0.591131] VFS: Dquot-cache hash table entries: 512 (order 0, 4096 bytes)
[    0.593124] pnp: PnP ACPI init
[    0.594127] pnp 00:02: [dma 2]
[    0.594371] pnp: PnP ACPI: found 6 devices
[    0.602060] clocksource: acpi_pm: mask: 0xffffff max_cycles: 0xffffff, max_idle_ns: 2085701024 ns
[    0.604480] NET: Registered PF_INET protocol family
[    0.605905] IP idents hash table entries: 65536 (order: 7, 524288 bytes, linear)
[    0.608536] tcp_listen_portaddr_hash hash table entries: 2048 (order: 3, 32768 bytes, linear)
[    0.610799] Table-perturb hash table entries: 65536 (order: 6, 262144 bytes, linear)
[    0.612872] TCP established hash table entries: 32768 (order: 6, 262144 bytes, linear)
[    0.615019] TCP bind hash table entries: 32768 (order: 8, 1048576 bytes, linear)
[    0.617116] TCP: Hash tables configured (established 32768 bind 32768)
[    0.619152] MPTCP token hash table entries: 4096 (order: 5, 98304 bytes, linear)
[    0.621160] UDP hash table entries: 2048 (order: 4, 65536 bytes, linear)
[    0.623004] UDP-Lite hash table entries: 2048 (order: 4, 65536 bytes, linear)
[    0.625062] NET: Registered PF_UNIX/PF_LOCAL protocol family
[    0.626649] NET: Registered PF_XDP protocol family
[    0.628020] pci_bus 0000:00: resource 4 [io  0x0000-0x0cf7 window]
[    0.629717] pci_bus 0000:00: resource 5 [io  0x0d00-0xffff window]
[    0.631402] pci_bus 0000:00: resource 6 [mem 0x000a0000-0x000bffff window]
[    0.633265] pci_bus 0000:00: resource 7 [mem 0xc0000000-0xfebfffff window]
[    0.635360] pci_bus 0000:00: resource 8 [mem 0x140000000-0x1bfffffff window]
[    0.637388] pci 0000:00:01.0: PIIX3: Enabling Passive Release
[    0.639008] pci 0000:00:00.0: Limiting direct PCI/PCI transfers
[    0.640801] PCI: CLS 0 bytes, default 64
[    0.642036] PCI-DMA: Using software bounce buffering for IO (SWIOTLB)
[    0.642170] Trying to unpack rootfs image as initramfs...
[    0.643897] software IO TLB: mapped [mem 0x0000000097000000-0x000000009b000000] (64MB)
[    0.644000] clocksource: tsc: mask: 0xffffffffffffffff max_cycles: 0x1fd3b6211b4, max_idle_ns: 440795230313 ns
[    0.657567] Initialise system trusted keyrings
[    0.658862] Key type blacklist registered
[    0.660133] workingset: timestamp_bits=38 max_order=20 bucket_order=0
[    0.661932] zbud: loaded
[    0.663036] SGI XFS with ACLs, security attributes, realtime, scrub, repair, quota, fatal assert, debug enabled
[    0.666067] 9p: Installing v9fs 9p2000 file system support
[    0.667699] MFS module loaded
[    0.669045] integrity: Platform Keyring initialized
[    0.676575] NET: Registered PF_ALG protocol family
[    0.677912] Key type asymmetric registered
[    0.679064] Asymmetric key parser 'x509' registered
[    0.680425] Asymmetric key parser 'pgp' registered
[    0.681802] Block layer SCSI generic (bsg) driver version 0.4 loaded (major 246)
[    0.683887] io scheduler mq-deadline registered
[    0.685166] io scheduler kyber registered
[    0.686324] io scheduler bfq registered
[    0.690363] shpchp: Standard Hot Plug PCI Controller Driver version: 0.4
[    0.692230] input: Power Button as /devices/LNXSYSTM:00/LNXPWRBN:00/input/input0
[    0.695167] ACPI: button: Power Button [PWRF]
[    0.708240] ACPI: \_SB_.LNKC: Enabled at IRQ 11
[    0.722622] ACPI: \_SB_.LNKD: Enabled at IRQ 10
[    0.738517] ACPI: \_SB_.LNKA: Enabled at IRQ 10
[    0.752994] ACPI: \_SB_.LNKB: Enabled at IRQ 11
[    0.756137] Serial: 8250/16550 driver, 4 ports, IRQ sharing enabled
[    0.758048] 00:04: ttyS0 at I/O 0x3f8 (irq = 4, base_baud = 115200) is a 16550A
[    0.760580] Non-volatile memory driver v1.3
[    0.763320] virtio_blk virtio3: 6/0/0 default/read/poll queues
[    0.767738] virtio_blk virtio3: [vda] 83886080 512-byte logical blocks (42.9 GB/40.0 GiB)
[    0.770616]  vda: vda1 vda2
[    0.771682] rdac: device handler registered
[    0.772984] hp_sw: device handler registered
[    0.774249] emc: device handler registered
[    0.775531] alua: device handler registered
[    0.776822] ata_piix 0000:00:01.1: version 2.13
[    0.777641] scsi host0: ata_piix
[    0.778947] scsi host1: ata_piix
[    0.779989] ata1: PATA max MWDMA2 cmd 0x1f0 ctl 0x3f6 bmdma 0xc100 irq 14
[    0.781839] ata2: PATA max MWDMA2 cmd 0x170 ctl 0x376 bmdma 0xc108 irq 15
[    0.786052] e1000: Intel(R) PRO/1000 Network Driver
[    0.787489] e1000: Copyright (c) 1999-2006 Intel Corporation.
[    0.789091] e1000e: Intel(R) PRO/1000 Network Driver
[    0.790508] e1000e: Copyright(c) 1999 - 2015 Intel Corporation.
[    0.792300] i8042: PNP: PS/2 Controller [PNP0303:KBD,PNP0f13:MOU] at 0x60,0x64 irq 1,12
[    0.795493] serio: i8042 KBD port at 0x60,0x64 irq 1
[    0.796926] serio: i8042 AUX port at 0x60,0x64 irq 12
[    0.798510] mousedev: PS/2 mouse device common for all mice
[    0.800377] rtc_cmos 00:05: RTC can wake from S4
[    0.802646] rtc_cmos 00:05: registered as rtc0
[    0.804059] rtc_cmos 00:05: setting system clock to 2026-08-26T14:31:54 UTC (1787754714)
[    0.806371] rtc_cmos 00:05: alarms up to one day, y3k, 242 bytes nvram, hpet irqs
[    0.808405] intel_pstate: CPU model not supported
[    0.810197] hid: raw HID events driver (C) Jiri Kosina
[    0.810663] input: AT Translated Set 2 keyboard as /devices/platform/i8042/serio0/input/input1
[    0.811813] usbcore: registered new interface driver usbhid
[    0.815670] usbhid: USB HID core driver
[    0.816982] drop_monitor: Initializing network drop monitor service
[    0.818839] Initializing XFRM netlink socket
[    0.820097] NET: Registered PF_INET6 protocol family
[    0.821962] Segment Routing with IPv6
[    0.823063] In-situ OAM (IOAM) with IPv6
[    0.824226] NET: Registered PF_PACKET protocol family
[    0.825667] Bridge firewalling registered
[    0.827025] 9pnet: Installing 9P2000 support
[    0.830567] mpls_gso: MPLS GSO support
[    0.832438] IPI shorthand broadcast: enabled
[    0.832618] input: VirtualPS/2 VMware VMMouse as /devices/platform/i8042/serio1/input/input4
[    0.833870] AVX2 version of gcm_enc/dec engaged.
[    0.837018] input: VirtualPS/2 VMware VMMouse as /devices/platform/i8042/serio1/input/input3
[    0.840394] AES CTR mode by8 optimization enabled
[    0.843226] sched_clock: Marking stable (616002436, 226703489)->(894344296, -51638371)
[    0.845695] registered taskstats version 1
[    0.853193] Loading compiled-in X.509 certificates
[    0.867735] Loaded X.509 cert 'Build time autogenerated kernel key: 38e78c89bbc8e50360f841a5256d1261e7074a6d'
[    0.870323] Load PGP public keys
[    0.942009] ata2: found unknown device (class 0)
[    0.944352] ata2.00: ATAPI: QEMU DVD-ROM, 2.5+, max UDMA/100
[    0.947523] scsi 1:0:0:0: CD-ROM            QEMU     QEMU DVD-ROM     2.5+ PQ: 0 ANSI: 5
[    0.959526] scsi 1:0:0:0: Attached scsi generic sg0 type 5
[    1.452937] Freeing initrd memory: 75092K
[    1.457491] Key type encrypted registered
[    1.458786] ima: IMA RoT initializing tpm
[    1.460007] ima: No RoT found, activating RoT-bypass!
[    1.461489] Loading compiled-in module X.509 certificates
[    1.463478] Loaded X.509 cert 'Build time autogenerated kernel key: 38e78c89bbc8e50360f841a5256d1261e7074a6d'
[    1.466262] ima: Allocated hash algorithm: sha256
[    1.467677] ima: No architecture policies found
[    1.469074] evm: Initialising EVM extended attributes:
[    1.470609] evm: security.selinux
[    1.471668] evm: security.SMACK64 (disabled)
[    1.472987] evm: security.SMACK64EXEC (disabled)
[    1.474355] evm: security.SMACK64TRANSMUTE (disabled)
[    1.475919] evm: security.SMACK64MMAP (disabled)
[    1.477287] evm: security.apparmor
[    1.478363] evm: security.ima
[    1.479329] evm: security.capability
[    1.480441] evm: HMAC attrs: 0x1
[    1.519031] clk: Disabling unused clocks
[    1.520725] integrity: Unable to open file: /etc/keys/x509_ima.der (-2)
[    1.520728] integrity: Unable to open file: /etc/keys/x509_evm.der (-2)
[    1.522895] Freeing unused decrypted memory: 2028K
[    1.525949] Freeing unused kernel image (initmem) memory: 4108K
[    1.527202] Write protecting the kernel read-only data: 28672k
[    1.528550] Freeing unused kernel image (rodata/data gap) memory: 228K
[    1.529918] Run /init as init process
[    1.530894]   with arguments:
[    1.530896]     /init
[    1.530897]   with environment:
[    1.530897]     HOME=/
[    1.530898]     TERM=linux
[    1.536893] systemd[1]: systemd v255-50.oe2403sp3 running in system mode (+PAM +AUDIT +SELINUX -APPARMOR +IMA -SMACK +SECCOMP +GCRYPT +GNUTLS -OPENSSL +ACL +BLKID -CURL -ELFUTILS -FIDO2 +IDN2 -IDN -IPTC +KMOD +LIBCRYPTSETUP +LIBFDISK +PCRE2 -PWQUALITY +P11KIT -QRENCODE -TPM2 +BZIP2 +LZ4 +XZ +ZLIB -ZSTD -BPF_FRAMEWORK +XKBCOMMON +UTMP +SYSVINIT default-hierarchy=legacy)
[    1.542219] systemd[1]: Detected virtualization kvm.
[    1.543183] systemd[1]: Detected architecture x86-64.
[    1.544151] systemd[1]: Running in initrd.
[    1.546734] systemd[1]: No hostname configured, using default hostname.
[    1.548023] systemd[1]: Hostname set to <localhost>.
[    1.600757] systemd[1]: Queued start job for default target Initrd Default Target.
[    1.617058] systemd[1]: Started Dispatch Password Requests to Console Directory Watch.
[    1.620276] systemd[1]: Expecting device /dev/vda2...
[    1.622267] systemd[1]: Reached target Initrd /usr File System.
[    1.624755] systemd[1]: Reached target Path Units.
[    1.626677] systemd[1]: Reached target Slice Units.
[    1.628654] systemd[1]: Reached target Swaps.
[    1.630499] systemd[1]: Reached target Timer Units.
[    1.632624] systemd[1]: Listening on Journal Socket (/dev/log).
[    1.635186] systemd[1]: Listening on Journal Socket.
[    1.637374] systemd[1]: Listening on udev Control Socket.
[    1.639657] systemd[1]: Listening on udev Kernel Socket.
[    1.641884] systemd[1]: Reached target Socket Units.
[    1.657882] systemd[1]: Starting Create List of Static Device Nodes...
[    1.661117] systemd[1]: Started Hardware RNG Entropy Gatherer Daemon.
[    1.665863] systemd[1]: Starting Journal Service...
[    1.669051] systemd[1]: Starting Load Kernel Modules...
[    1.672136] systemd[1]: Starting Create Static Device Nodes in /dev...
[    1.675988] systemd[1]: Starting Virtual Console Setup...
[    1.679097] systemd[1]: Finished Create List of Static Device Nodes.
[    1.680194] systemd-journald[258]: Collecting audit messages is disabled.
[    1.689260] dm_mod: module verification failed: signature and/or required key missing - tainting kernel
[    1.691092] dm_mod: disagrees about version of symbol audit_log_start
[    1.692231] dm_mod: Unknown symbol audit_log_start (err -22)
[    1.696767] systemd[1]: Started Journal Service.
[    2.101544] dm_mod: disagrees about version of symbol audit_log_start
[    2.103018] dm_mod: Unknown symbol audit_log_start (err -22)
[    2.126925] dm_mod: disagrees about version of symbol audit_log_start
[    2.128440] dm_mod: Unknown symbol audit_log_start (err -22)
[    2.252757] virtio_net virtio2 ens5: renamed from eth0
[    2.301793] sr 1:0:0:0: [sr0] scsi3-mmc drive: 4x/4x cd/rw xa/form2 tray
[    2.303270] cdrom: Uniform CD-ROM driver Revision: 3.20
[    2.319406] sr 1:0:0:0: Attached scsi CD-ROM sr0
[    2.655361] EXT4-fs (vda2): mounted filesystem 0ccc83a8-ed16-4e9c-9d3f-63ceb708f8eb r/w with ordered data mode. Quota mode: none.
[    2.962350] systemd-journald[258]: Received SIGTERM from PID 1 (systemd).
[    3.003098] systemd[1]: systemd v255-50.oe2403sp3 running in system mode (+PAM +AUDIT +SELINUX -APPARMOR +IMA -SMACK +SECCOMP +GCRYPT +GNUTLS -OPENSSL +ACL +BLKID -CURL -ELFUTILS -FIDO2 +IDN2 -IDN -IPTC +KMOD +LIBCRYPTSETUP +LIBFDISK +PCRE2 -PWQUALITY +P11KIT -QRENCODE -TPM2 +BZIP2 +LZ4 +XZ +ZLIB -ZSTD -BPF_FRAMEWORK +XKBCOMMON +UTMP +SYSVINIT default-hierarchy=legacy)
[    3.008347] systemd[1]: Detected virtualization kvm.
[    3.009302] systemd[1]: Detected architecture x86-64.
[    3.028877] systemd-rc-local-generator[545]: /etc/rc.d/rc.local is not marked executable, skipping.
[    3.073337] systemd[1]: /usr/lib/systemd/system/dbus.socket:5: ListenStream= references a path below legacy directory /var/run/, updating /var/run/dbus/system_bus_socket \xe2\x86\x92 /run/dbus/system_bus_socket; please update the unit file accordingly.
[    3.101868] systemd[1]: initrd-switch-root.service: Deactivated successfully.
[    3.103296] systemd[1]: Stopped Switch Root.
[    3.105633] systemd[1]: systemd-journald.service: Scheduled restart job, restart counter is at 1.
[    3.107453] systemd[1]: Created slice Slice /system/getty.
[    3.109902] systemd[1]: Created slice Slice /system/serial-getty.
[    3.112975] systemd[1]: Created slice Slice /system/sshd-keygen.
[    3.115578] systemd[1]: Created slice User and Session Slice.
[    3.117978] systemd[1]: Started Dispatch Password Requests to Console Directory Watch.
[    3.121059] systemd[1]: Started Forward Password Requests to Wall Directory Watch.
[    3.124099] systemd[1]: Set up automount Arbitrary Executable File Formats File System Automount Point.
[    3.127710] systemd[1]: Expecting device /dev/disk/by-uuid/D4A1-5A26...
[    3.130157] systemd[1]: Expecting device /dev/ttyS0...
[    3.132091] systemd[1]: Stopped target Switch Root.
[    3.134107] systemd[1]: Stopped target Initrd File Systems.
[    3.136385] systemd[1]: Stopped target Initrd Root File System.
[    3.138770] systemd[1]: Reached target Path Units.
[    3.140731] systemd[1]: Reached target Remote File Systems.
[    3.143080] systemd[1]: Reached target Slice Units.
[    3.145330] systemd[1]: Reached target Swaps.
[    3.148210] systemd[1]: Listening on Process Core Dump Socket.
[    3.150591] systemd[1]: Listening on initctl Compatibility Named Pipe.
[    3.153253] systemd[1]: Listening on udev Control Socket.
[    3.155511] systemd[1]: Listening on udev Kernel Socket.
[    3.163858] systemd[1]: Mounting Huge Pages File System...
[    3.166910] systemd[1]: Mounting POSIX Message Queue File System...
[    3.169759] systemd[1]: Mounting Kernel Debug File System...
[    3.172691] systemd[1]: Mounting Kernel Trace File System...
[    3.175901] systemd[1]: Mounting Temporary Directory /tmp...
[    3.178278] systemd[1]: Create List of Static Device Nodes was skipped because of an unmet condition check (ConditionFileNotEmpty=/lib/modules/6.6.0+/modules.devname).
[    3.181647] systemd[1]: Starting Load Kernel Module configfs...
[    3.185005] systemd[1]: Starting Load Kernel Module drm...
[    3.188253] systemd[1]: Starting Load Kernel Module fuse...
[    3.190455] systemd[1]: systemd-fsck-root.service: Deactivated successfully.
[    3.191784] systemd[1]: Stopped File System Check on Root Device.
[    3.195643] systemd[1]: Starting Journal Service...
[    3.198202] systemd[1]: Load Kernel Modules was skipped because no trigger condition checks were met.
[    3.200411] systemd[1]: Starting Generate network units from Kernel command line...
[    3.203794] systemd[1]: Starting Remount Root and Kernel File Systems...
[    3.207665] systemd[1]: Starting Apply Kernel Variables...
[    3.208517] systemd-journald[560]: Collecting audit messages is disabled.
[    3.211999] systemd[1]: Starting Create Static Device Nodes in /dev gracefully...
[    3.215581] systemd[1]: Starting Coldplug All udev Devices...
[    3.217833] EXT4-fs (vda2): re-mounted 0ccc83a8-ed16-4e9c-9d3f-63ceb708f8eb.
[    3.220225] systemd[1]: Started Journal Service.
[    3.257666] systemd-journald[560]: Received client request to flush runtime journal.
[    3.339491] FAT-fs (vda1): Volume was not properly unmounted. Some data may be corrupt. Please run fsck.
[    4.037341] block vda: the capability attribute has been deprecated.
[   51.166102] smpboot: CPU 2 is now offline
[   51.281872] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   51.450051] smpboot: CPU 3 is now offline
[   51.567866] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   51.737005] smpboot: CPU 4 is now offline
[   51.850779] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   52.021044] smpboot: CPU 5 is now offline
[   52.135828] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   52.306805] smpboot: CPU 5 is now offline
[   52.426820] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   52.628888] smpboot: CPU 2 is now offline
[   52.639857] smpboot: CPU 3 is now offline
[   52.649936] smpboot: CPU 4 is now offline
[   52.659952] smpboot: CPU 5 is now offline
[   52.870868] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   52.888812] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   52.911828] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   52.929825] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   53.248782] smpboot: CPU 3 is now offline
[   53.362781] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   53.535450] smpboot: CPU 3 is now offline
[   53.660767] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   53.829903] smpboot: CPU 2 is now offline
[   53.948832] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   54.122376] smpboot: CPU 5 is now offline
[   54.235818] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   54.414406] smpboot: CPU 2 is now offline
[   54.428365] smpboot: CPU 3 is now offline
[   54.442427] smpboot: CPU 4 is now offline
[   54.451492] smpboot: CPU 5 is now offline
[   54.661782] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   54.680813] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   54.699803] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   54.720792] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   55.040862] smpboot: CPU 2 is now offline
[   55.160875] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   55.329849] smpboot: CPU 5 is now offline
[   55.450869] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   55.634690] smpboot: CPU 4 is now offline
[   55.748816] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   55.924753] smpboot: CPU 5 is now offline
[   56.039864] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   56.213847] smpboot: CPU 3 is now offline
[   56.333862] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   56.503736] smpboot: CPU 2 is now offline
[   56.517729] smpboot: CPU 3 is now offline
[   56.529661] smpboot: CPU 4 is now offline
[   56.536525] smpboot: CPU 5 is now offline
[   56.746787] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   56.768800] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   56.786835] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   56.804846] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   57.126414] smpboot: CPU 3 is now offline
[   57.249828] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   57.425846] smpboot: CPU 2 is now offline
[   57.549811] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   57.726425] smpboot: CPU 5 is now offline
[   57.842815] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   58.016802] smpboot: CPU 5 is now offline
[   58.137853] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   58.314839] smpboot: CPU 2 is now offline
[   58.429817] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   58.601384] smpboot: CPU 2 is now offline
[   58.612646] smpboot: CPU 3 is now offline
[   58.624615] smpboot: CPU 4 is now offline
[   58.630531] smpboot: CPU 5 is now offline
[   58.838802] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   58.865876] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   58.885884] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   58.909797] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   59.230975] smpboot: CPU 3 is now offline
[   59.348815] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   59.524362] smpboot: CPU 2 is now offline
[   59.535735] smpboot: CPU 3 is now offline
[   59.549854] smpboot: CPU 4 is now offline
[   59.559677] smpboot: CPU 5 is now offline
[   59.768813] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   59.787863] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   59.806847] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   59.824809] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   60.146349] smpboot: CPU 4 is now offline
[   60.260799] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   60.431422] smpboot: CPU 5 is now offline
[   60.545865] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   60.751712] smpboot: CPU 3 is now offline
[   60.865753] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   61.038384] smpboot: CPU 2 is now offline
[   61.047616] smpboot: CPU 3 is now offline
[   61.059590] smpboot: CPU 4 is now offline
[   61.067504] smpboot: CPU 5 is now offline
[   61.275867] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   61.290747] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   61.307812] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   61.331824] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   61.655753] smpboot: CPU 4 is now offline
[   61.769821] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   61.938852] smpboot: CPU 2 is now offline
[   61.949917] smpboot: CPU 3 is now offline
[   61.960896] smpboot: CPU 4 is now offline
[   61.967620] smpboot: CPU 5 is now offline
[   62.176831] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   62.200809] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   62.221810] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   62.239811] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   62.558813] smpboot: CPU 5 is now offline
[   62.676813] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   62.848419] smpboot: CPU 4 is now offline
[   62.963793] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   63.138378] smpboot: CPU 2 is now offline
[   63.149678] smpboot: CPU 3 is now offline
[   63.159552] smpboot: CPU 4 is now offline
[   63.167663] smpboot: CPU 5 is now offline
[   63.375815] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   63.396869] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   63.416865] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   63.437754] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   63.760378] smpboot: CPU 2 is now offline
[   63.877824] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   64.051848] smpboot: CPU 3 is now offline
[   64.164827] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   64.338889] smpboot: CPU 2 is now offline
[   64.349731] smpboot: CPU 3 is now offline
[   64.360627] smpboot: CPU 4 is now offline
[   64.367622] smpboot: CPU 5 is now offline
[   64.575818] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   64.595783] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   64.613781] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   64.634894] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   64.954843] smpboot: CPU 2 is now offline
[   65.074864] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   65.248849] smpboot: CPU 2 is now offline
[   65.260737] smpboot: CPU 3 is now offline
[   65.272574] smpboot: CPU 4 is now offline
[   65.278666] smpboot: CPU 5 is now offline
[   65.487816] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   65.507828] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   65.527811] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   65.553822] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   65.910351] smpboot: CPU 3 is now offline
[   66.025791] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   66.199349] smpboot: CPU 4 is now offline
[   66.312833] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   66.482375] smpboot: CPU 5 is now offline
[   66.597864] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   66.773428] smpboot: CPU 2 is now offline
[   66.785345] smpboot: CPU 3 is now offline
[   66.797397] smpboot: CPU 4 is now offline
[   66.814321] smpboot: CPU 5 is now offline
[   67.024864] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   67.039817] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   67.062792] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   67.082840] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   67.401872] smpboot: CPU 5 is now offline
[   67.515817] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   67.697348] smpboot: CPU 3 is now offline
[   67.810815] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   67.984651] smpboot: CPU 3 is now offline
[   68.102877] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   68.277898] smpboot: CPU 2 is now offline
[   68.290692] smpboot: CPU 3 is now offline
[   68.304867] smpboot: CPU 4 is now offline
[   68.312761] smpboot: CPU 5 is now offline
[   68.522768] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   68.537793] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   68.558847] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   68.582775] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   68.907346] smpboot: CPU 4 is now offline
[   69.020772] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   69.197002] smpboot: CPU 2 is now offline
[   69.208617] smpboot: CPU 3 is now offline
[   69.220695] smpboot: CPU 4 is now offline
[   69.227741] smpboot: CPU 5 is now offline
[   69.438771] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   69.464804] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   69.489848] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   69.514871] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   69.835785] smpboot: CPU 2 is now offline
[   69.955750] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   70.127308] smpboot: CPU 4 is now offline
[   70.242868] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   70.416680] smpboot: CPU 4 is now offline
[   70.529766] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   70.703722] smpboot: CPU 2 is now offline
[   70.747753] smpboot: CPU 3 is now offline
[   70.758653] smpboot: CPU 4 is now offline
[   70.767383] smpboot: CPU 5 is now offline
[   70.977810] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   70.998813] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   71.018907] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   71.037765] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   71.356870] smpboot: CPU 4 is now offline
[   71.470815] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   71.643020] smpboot: CPU 2 is now offline
[   71.654633] smpboot: CPU 3 is now offline
[   71.664584] smpboot: CPU 4 is now offline
[   71.671557] smpboot: CPU 5 is now offline
[   71.882822] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   71.905827] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   71.925870] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   71.945800] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   72.269918] smpboot: CPU 4 is now offline
[   72.387823] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   72.564274] smpboot: CPU 3 is now offline
[   72.678867] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   72.848822] smpboot: CPU 4 is now offline
[   72.968808] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   73.141016] smpboot: CPU 2 is now offline
[   73.152571] smpboot: CPU 3 is now offline
[   73.163775] smpboot: CPU 4 is now offline
[   73.170569] smpboot: CPU 5 is now offline
[   73.379757] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   73.397862] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   73.416858] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   73.435860] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   73.761353] smpboot: CPU 3 is now offline
[   73.876867] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   74.049868] smpboot: CPU 2 is now offline
[   74.060513] smpboot: CPU 3 is now offline
[   74.070874] smpboot: CPU 4 is now offline
[   74.078697] smpboot: CPU 5 is now offline
[   74.287819] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   74.305856] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   74.325865] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   74.345857] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   74.667306] smpboot: CPU 3 is now offline
[   74.781834] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   74.958954] smpboot: CPU 2 is now offline
[   74.970769] smpboot: CPU 3 is now offline
[   74.982875] smpboot: CPU 4 is now offline
[   74.990735] smpboot: CPU 5 is now offline
[   75.201830] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   75.218818] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   75.245821] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   75.270862] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   75.598361] smpboot: CPU 4 is now offline
[   75.711826] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   75.914277] smpboot: CPU 3 is now offline
[   76.027828] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   76.204317] smpboot: CPU 3 is now offline
[   76.319826] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   76.493906] smpboot: CPU 2 is now offline
[   76.504349] smpboot: CPU 3 is now offline
[   76.517270] smpboot: CPU 4 is now offline
[   76.527265] smpboot: CPU 5 is now offline
[   76.735828] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   76.755857] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   76.779750] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   76.797816] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   77.120370] smpboot: CPU 3 is now offline
[   77.236816] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   77.409811] smpboot: CPU 2 is now offline
[   77.419736] smpboot: CPU 3 is now offline
[   77.431753] smpboot: CPU 4 is now offline
[   77.448647] smpboot: CPU 5 is now offline
[   77.657820] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   77.679756] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   77.702824] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   77.723859] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   78.049262] smpboot: CPU 4 is now offline
[   78.162804] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   78.339350] smpboot: CPU 4 is now offline
[   78.455820] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   78.631200] smpboot: CPU 5 is now offline
[   78.746869] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   78.918871] smpboot: CPU 2 is now offline
[   79.031865] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   79.209256] smpboot: CPU 2 is now offline
[   79.219905] smpboot: CPU 3 is now offline
[   79.231796] smpboot: CPU 4 is now offline
[   79.238754] smpboot: CPU 5 is now offline
[   79.448798] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   79.470814] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   79.490813] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   79.511779] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   79.834271] smpboot: CPU 3 is now offline
[   79.949841] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   80.123269] smpboot: CPU 5 is now offline
[   80.242836] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   80.415318] smpboot: CPU 2 is now offline
[   80.426712] smpboot: CPU 3 is now offline
[   80.437711] smpboot: CPU 4 is now offline
[   80.445736] smpboot: CPU 5 is now offline
[   80.656785] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   80.675855] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   80.697781] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   80.720807] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   81.071922] smpboot: CPU 4 is now offline
[   81.185786] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   81.361826] smpboot: CPU 4 is now offline
[   81.475788] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   81.652274] smpboot: CPU 4 is now offline
[   81.766786] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   81.938907] smpboot: CPU 2 is now offline
[   82.055869] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   82.225781] smpboot: CPU 2 is now offline
[   82.237695] smpboot: CPU 3 is now offline
[   82.256635] smpboot: CPU 4 is now offline
[   82.264468] smpboot: CPU 5 is now offline
[   82.473855] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   82.488870] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   82.505867] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   82.523792] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   82.848287] smpboot: CPU 2 is now offline
[   82.961869] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   83.132305] smpboot: CPU 5 is now offline
[   83.249788] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   83.425263] smpboot: CPU 2 is now offline
[   83.541817] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   83.710726] smpboot: CPU 2 is now offline
[   83.728837] smpboot: CPU 3 is now offline
[   83.741692] smpboot: CPU 4 is now offline
[   83.751673] smpboot: CPU 5 is now offline
[   83.959754] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   83.977850] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   83.997759] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   84.015757] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   84.334325] smpboot: CPU 4 is now offline
[   84.449765] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   84.617719] smpboot: CPU 2 is now offline
[   84.628618] smpboot: CPU 3 is now offline
[   84.638681] smpboot: CPU 4 is now offline
[   84.646701] smpboot: CPU 5 is now offline
[   84.857818] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   84.879823] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   84.901789] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   84.919818] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   85.240240] smpboot: CPU 5 is now offline
[   85.359865] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   85.530849] smpboot: CPU 2 is now offline
[   85.542739] smpboot: CPU 3 is now offline
[   85.553728] smpboot: CPU 4 is now offline
[   85.560596] smpboot: CPU 5 is now offline
[   85.770805] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   85.792818] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   85.815884] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   85.836857] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   86.165286] smpboot: CPU 3 is now offline
[   86.282819] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   86.453863] smpboot: CPU 5 is now offline
[   86.579808] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   86.749676] smpboot: CPU 2 is now offline
[   86.764833] smpboot: CPU 3 is now offline
[   86.779717] smpboot: CPU 4 is now offline
[   86.788714] smpboot: CPU 5 is now offline
[   86.999853] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   87.018865] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   87.035874] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   87.055785] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   87.375770] smpboot: CPU 2 is now offline
[   87.497834] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   87.671250] smpboot: CPU 4 is now offline
[   87.786760] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   87.957234] smpboot: CPU 2 is now offline
[   87.969198] smpboot: CPU 3 is now offline
[   87.979639] smpboot: CPU 4 is now offline
[   87.987744] smpboot: CPU 5 is now offline
[   88.198820] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   88.214807] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   88.235857] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   88.255812] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   88.578210] smpboot: CPU 5 is now offline
[   88.691817] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   88.864208] smpboot: CPU 5 is now offline
[   88.982803] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   89.151889] smpboot: CPU 4 is now offline
[   89.265767] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   89.435896] smpboot: CPU 4 is now offline
[   89.549826] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   89.722250] smpboot: CPU 2 is now offline
[   89.734265] smpboot: CPU 3 is now offline
[   89.747232] smpboot: CPU 4 is now offline
[   89.756208] smpboot: CPU 5 is now offline
[   89.966804] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   89.982764] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   90.005849] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   90.026795] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   90.351857] smpboot: CPU 5 is now offline
[   90.471867] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   90.644254] smpboot: CPU 2 is now offline
[   90.656217] smpboot: CPU 3 is now offline
[   90.669195] smpboot: CPU 4 is now offline
[   90.678225] smpboot: CPU 5 is now offline
[   90.887774] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   90.905821] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   90.924818] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   90.946821] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   91.273232] smpboot: CPU 4 is now offline
[   91.393867] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   91.565786] smpboot: CPU 2 is now offline
[   91.680760] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   91.856834] smpboot: CPU 2 is now offline
[   91.970793] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   92.141753] smpboot: CPU 4 is now offline
[   92.260818] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   92.434864] smpboot: CPU 2 is now offline
[   92.551966] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   92.723204] smpboot: CPU 2 is now offline
[   92.741680] smpboot: CPU 3 is now offline
[   92.752731] smpboot: CPU 4 is now offline
[   92.759664] smpboot: CPU 5 is now offline
[   92.968785] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   92.988775] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   93.009763] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   93.027850] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   93.349282] smpboot: CPU 5 is now offline
[   93.462867] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   93.632803] smpboot: CPU 3 is now offline
[   93.745859] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   93.949789] smpboot: CPU 2 is now offline
[   94.062814] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   94.236258] smpboot: CPU 2 is now offline
[   94.247796] smpboot: CPU 3 is now offline
[   94.259645] smpboot: CPU 4 is now offline
[   94.266627] smpboot: CPU 5 is now offline
[   94.475820] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   94.494852] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   94.514795] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   94.536783] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   94.862823] smpboot: CPU 5 is now offline
[   94.982847] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   95.159893] smpboot: CPU 2 is now offline
[   95.172731] smpboot: CPU 3 is now offline
[   95.186861] smpboot: CPU 4 is now offline
[   95.193512] smpboot: CPU 5 is now offline
[   95.402851] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   95.417792] smpboot: Booting Node 0 Processor 3 APIC 0x3
[   95.435863] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   95.453844] smpboot: Booting Node 0 Processor 5 APIC 0x5
[   99.021741] smpboot: CPU 2 is now offline
[   99.168822] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   99.346658] smpboot: CPU 4 is now offline
[   99.460801] smpboot: Booting Node 0 Processor 4 APIC 0x4
[   99.636728] smpboot: CPU 2 is now offline
[   99.752828] smpboot: Booting Node 0 Processor 2 APIC 0x2
[   99.927962] smpboot: CPU 2 is now offline
[   99.940633] smpboot: CPU 3 is now offline
[   99.951888] smpboot: CPU 4 is now offline
[   99.958385] smpboot: CPU 5 is now offline
[  100.167816] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  100.186856] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  100.204807] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  100.222827] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  100.543756] smpboot: CPU 5 is now offline
[  100.660817] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  100.830713] smpboot: CPU 2 is now offline
[  100.950776] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  101.123662] smpboot: CPU 5 is now offline
[  101.238746] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  101.413688] smpboot: CPU 3 is now offline
[  101.533833] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  101.713825] smpboot: CPU 2 is now offline
[  101.834839] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  102.008699] smpboot: CPU 2 is now offline
[  102.019611] smpboot: CPU 3 is now offline
[  102.029664] smpboot: CPU 4 is now offline
[  102.037759] smpboot: CPU 5 is now offline
[  102.246799] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  102.266759] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  102.287849] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  102.308800] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  102.632895] smpboot: CPU 5 is now offline
[  102.750840] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  102.922773] smpboot: CPU 2 is now offline
[  102.935678] smpboot: CPU 3 is now offline
[  102.945670] smpboot: CPU 4 is now offline
[  102.951567] smpboot: CPU 5 is now offline
[  103.160813] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  103.178836] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  103.195817] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  103.214809] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  103.535128] smpboot: CPU 2 is now offline
[  103.653826] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  103.822835] smpboot: CPU 2 is now offline
[  103.938799] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  104.111809] smpboot: CPU 4 is now offline
[  104.262794] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  104.438191] smpboot: CPU 2 is now offline
[  104.448810] smpboot: CPU 3 is now offline
[  104.462169] smpboot: CPU 4 is now offline
[  104.473158] smpboot: CPU 5 is now offline
[  104.683827] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  104.706812] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  104.726833] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  104.742793] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  105.064160] smpboot: CPU 5 is now offline
[  105.180807] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  105.351849] smpboot: CPU 2 is now offline
[  105.468807] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  105.639755] smpboot: CPU 2 is now offline
[  105.752787] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  105.925154] smpboot: CPU 5 is now offline
[  106.042798] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  106.215148] smpboot: CPU 2 is now offline
[  106.334793] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  106.511173] smpboot: CPU 2 is now offline
[  106.532713] smpboot: CPU 3 is now offline
[  106.545734] smpboot: CPU 4 is now offline
[  106.552527] smpboot: CPU 5 is now offline
[  106.761755] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  106.779864] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  106.796802] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  106.814810] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  107.138112] smpboot: CPU 2 is now offline
[  107.256861] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  107.431137] smpboot: CPU 5 is now offline
[  107.565837] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  107.741124] smpboot: CPU 4 is now offline
[  107.856821] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  108.032180] smpboot: CPU 2 is now offline
[  108.044551] smpboot: CPU 3 is now offline
[  108.054833] smpboot: CPU 4 is now offline
[  108.063206] smpboot: CPU 5 is now offline
[  108.272786] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  108.291756] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  108.310812] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  108.328821] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  108.653720] smpboot: CPU 3 is now offline
[  108.771762] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  108.945744] smpboot: CPU 2 is now offline
[  108.960106] smpboot: CPU 3 is now offline
[  108.974108] smpboot: CPU 4 is now offline
[  108.983092] smpboot: CPU 5 is now offline
[  109.193780] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  109.251856] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  109.274793] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  109.295818] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  109.623161] smpboot: CPU 3 is now offline
[  109.736757] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  109.914623] smpboot: CPU 4 is now offline
[  110.028818] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  110.207128] smpboot: CPU 2 is now offline
[  110.222891] smpboot: CPU 3 is now offline
[  110.234874] smpboot: CPU 4 is now offline
[  110.242653] smpboot: CPU 5 is now offline
[  110.453819] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  110.468740] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  110.494769] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  110.516803] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  110.846862] smpboot: CPU 5 is now offline
[  110.965784] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  111.141593] smpboot: CPU 2 is now offline
[  111.153672] smpboot: CPU 3 is now offline
[  111.164502] smpboot: CPU 4 is now offline
[  111.171596] smpboot: CPU 5 is now offline
[  111.380821] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  111.401824] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  111.419788] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  111.437821] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  111.764188] smpboot: CPU 5 is now offline
[  111.881820] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  112.052113] smpboot: CPU 3 is now offline
[  112.167823] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  112.336802] smpboot: CPU 3 is now offline
[  112.457819] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  112.630119] smpboot: CPU 4 is now offline
[  112.744866] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  112.923183] smpboot: CPU 4 is now offline
[  113.044826] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  113.223115] smpboot: CPU 5 is now offline
[  113.339811] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  113.514168] smpboot: CPU 4 is now offline
[  113.633802] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  113.802735] smpboot: CPU 2 is now offline
[  113.814712] smpboot: CPU 3 is now offline
[  113.826624] smpboot: CPU 4 is now offline
[  113.842512] smpboot: CPU 5 is now offline
[  114.052831] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  114.070859] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  114.090859] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  114.108812] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  114.429404] smpboot: CPU 5 is now offline
[  114.544827] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  114.713851] smpboot: CPU 4 is now offline
[  114.832826] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  115.008085] smpboot: CPU 3 is now offline
[  115.125761] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  115.311150] smpboot: CPU 4 is now offline
[  115.432769] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  115.604079] smpboot: CPU 3 is now offline
[  115.719809] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  115.893108] smpboot: CPU 3 is now offline
[  116.006786] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  116.181026] smpboot: CPU 3 is now offline
[  116.299792] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  116.476769] smpboot: CPU 3 is now offline
[  116.598825] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  116.769815] smpboot: CPU 2 is now offline
[  116.786722] smpboot: CPU 3 is now offline
[  116.798707] smpboot: CPU 4 is now offline
[  116.806624] smpboot: CPU 5 is now offline
[  117.014762] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  117.033745] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  117.054747] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  117.071834] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  117.393718] smpboot: CPU 3 is now offline
[  117.507774] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  117.680769] smpboot: CPU 2 is now offline
[  117.692712] smpboot: CPU 3 is now offline
[  117.703853] smpboot: CPU 4 is now offline
[  117.711464] smpboot: CPU 5 is now offline
[  117.920872] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  117.941830] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  117.959828] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  117.981764] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  118.306744] smpboot: CPU 4 is now offline
[  118.420818] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  118.597866] smpboot: CPU 4 is now offline
[  118.717804] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  118.890862] smpboot: CPU 3 is now offline
[  119.006823] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  119.184145] smpboot: CPU 4 is now offline
[  119.303835] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  119.474105] smpboot: CPU 2 is now offline
[  119.485099] smpboot: CPU 3 is now offline
[  119.505111] smpboot: CPU 4 is now offline
[  119.516039] smpboot: CPU 5 is now offline
[  119.724830] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  119.741819] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  119.760860] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  119.778866] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  120.099083] smpboot: CPU 3 is now offline
[  120.213758] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  120.384189] smpboot: CPU 5 is now offline
[  120.497799] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  120.673787] smpboot: CPU 2 is now offline
[  120.685637] smpboot: CPU 3 is now offline
[  120.696080] smpboot: CPU 4 is now offline
[  120.704556] smpboot: CPU 5 is now offline
[  120.913816] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  120.934848] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  120.953830] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  120.973847] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  121.297077] smpboot: CPU 2 is now offline
[  121.410832] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  121.592261] smpboot: CPU 2 is now offline
[  121.740825] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  121.909946] smpboot: CPU 2 is now offline
[  121.920635] smpboot: CPU 3 is now offline
[  121.930811] smpboot: CPU 4 is now offline
[  121.938713] smpboot: CPU 5 is now offline
[  122.147787] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  122.169792] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  122.187890] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  122.208824] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  122.532698] smpboot: CPU 5 is now offline
[  122.652803] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  122.823185] smpboot: CPU 2 is now offline
[  122.937834] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  123.115065] smpboot: CPU 2 is now offline
[  123.128074] smpboot: CPU 3 is now offline
[  123.140109] smpboot: CPU 4 is now offline
[  123.146548] smpboot: CPU 5 is now offline
[  123.357824] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  123.374757] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  123.393797] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  123.414826] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  123.741045] smpboot: CPU 4 is now offline
[  123.855096] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  124.029102] smpboot: CPU 2 is now offline
[  124.142869] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  124.319124] smpboot: CPU 2 is now offline
[  124.435843] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  124.605057] smpboot: CPU 2 is now offline
[  124.618505] smpboot: CPU 3 is now offline
[  124.628752] smpboot: CPU 4 is now offline
[  124.637690] smpboot: CPU 5 is now offline
[  124.848830] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  124.875840] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  124.894818] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  124.914756] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  125.233887] smpboot: CPU 5 is now offline
[  125.349786] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  125.519814] smpboot: CPU 2 is now offline
[  125.638868] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  125.817039] smpboot: CPU 2 is now offline
[  125.827727] smpboot: CPU 3 is now offline
[  125.841010] smpboot: CPU 4 is now offline
[  125.847785] smpboot: CPU 5 is now offline
[  126.058826] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  126.077783] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  126.104809] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  126.124812] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  126.444093] smpboot: CPU 4 is now offline
[  126.559823] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  126.734080] smpboot: CPU 4 is now offline
[  126.885768] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  127.061055] smpboot: CPU 5 is now offline
[  127.176792] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  127.346825] smpboot: CPU 4 is now offline
[  127.466789] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  127.635866] smpboot: CPU 5 is now offline
[  127.748798] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  127.922048] smpboot: CPU 2 is now offline
[  127.933821] smpboot: CPU 3 is now offline
[  127.945071] smpboot: CPU 4 is now offline
[  127.951946] smpboot: CPU 5 is now offline
[  128.165860] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  128.183824] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  128.203838] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  128.223854] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  128.542924] smpboot: CPU 3 is now offline
[  128.656817] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  128.829141] smpboot: CPU 2 is now offline
[  128.951843] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  129.135724] smpboot: CPU 2 is now offline
[  129.147859] smpboot: CPU 3 is now offline
[  129.159941] smpboot: CPU 4 is now offline
[  129.166608] smpboot: CPU 5 is now offline
[  129.374833] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  129.393867] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  129.413835] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  129.437834] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  129.764735] smpboot: CPU 3 is now offline
[  129.884834] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  130.057966] smpboot: CPU 2 is now offline
[  130.175836] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  130.346727] smpboot: CPU 4 is now offline
[  130.459785] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  130.637781] smpboot: CPU 2 is now offline
[  130.651726] smpboot: CPU 3 is now offline
[  130.662745] smpboot: CPU 4 is now offline
[  130.669558] smpboot: CPU 5 is now offline
[  130.878821] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  130.897806] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  130.917812] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  130.938801] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  131.264073] smpboot: CPU 4 is now offline
[  131.378828] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  131.556866] smpboot: CPU 5 is now offline
[  131.677866] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  131.851713] smpboot: CPU 5 is now offline
[  131.965834] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  132.136852] smpboot: CPU 5 is now offline
[  132.263839] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  132.431934] smpboot: CPU 3 is now offline
[  132.545797] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  132.720024] smpboot: CPU 2 is now offline
[  132.730765] smpboot: CPU 3 is now offline
[  132.742867] smpboot: CPU 4 is now offline
[  132.750570] smpboot: CPU 5 is now offline
[  132.959895] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  132.977820] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  132.996749] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  133.018854] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  133.347031] smpboot: CPU 4 is now offline
[  133.462784] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  133.637957] smpboot: CPU 4 is now offline
[  133.758828] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  133.931052] smpboot: CPU 3 is now offline
[  134.045787] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  134.223003] smpboot: CPU 5 is now offline
[  134.336829] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  134.506992] smpboot: CPU 5 is now offline
[  134.620793] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  134.792915] smpboot: CPU 2 is now offline
[  134.805688] smpboot: CPU 3 is now offline
[  134.817990] smpboot: CPU 4 is now offline
[  134.824734] smpboot: CPU 5 is now offline
[  135.033809] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  135.052925] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  135.078886] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  135.098886] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  135.423994] smpboot: CPU 3 is now offline
[  135.540887] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  135.715006] smpboot: CPU 3 is now offline
[  135.830823] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  136.009017] smpboot: CPU 3 is now offline
[  136.127798] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  136.305988] smpboot: CPU 2 is now offline
[  136.318974] smpboot: CPU 3 is now offline
[  136.328753] smpboot: CPU 4 is now offline
[  136.335774] smpboot: CPU 5 is now offline
[  136.546831] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  136.567879] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  136.586878] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  136.610881] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  136.932987] smpboot: CPU 5 is now offline
[  137.048824] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  137.227044] smpboot: CPU 2 is now offline
[  137.340867] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  137.515983] smpboot: CPU 2 is now offline
[  137.527948] smpboot: CPU 3 is now offline
[  137.539654] smpboot: CPU 4 is now offline
[  137.547732] smpboot: CPU 5 is now offline
[  137.757815] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  137.774866] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  137.793761] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  137.814837] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  138.142985] smpboot: CPU 2 is now offline
[  138.261753] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  138.436823] smpboot: CPU 2 is now offline
[  138.451015] smpboot: CPU 3 is now offline
[  138.464913] smpboot: CPU 4 is now offline
[  138.473966] smpboot: CPU 5 is now offline
[  138.682753] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  138.704817] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  138.730815] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  138.751867] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  139.077715] smpboot: CPU 2 is now offline
[  139.194825] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  139.365789] smpboot: CPU 2 is now offline
[  139.377839] smpboot: CPU 3 is now offline
[  139.398075] smpboot: CPU 4 is now offline
[  139.404698] smpboot: CPU 5 is now offline
[  139.615794] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  139.636792] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  139.658791] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  139.678815] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  139.999787] smpboot: CPU 5 is now offline
[  140.113915] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  140.283974] smpboot: CPU 3 is now offline
[  140.397863] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  140.572824] smpboot: CPU 5 is now offline
[  140.686803] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  140.862682] smpboot: CPU 2 is now offline
[  140.875923] smpboot: CPU 3 is now offline
[  140.887818] smpboot: CPU 4 is now offline
[  140.895859] smpboot: CPU 5 is now offline
[  141.104858] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  141.122836] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  141.150788] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  141.169818] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  141.493943] smpboot: CPU 2 is now offline
[  141.612822] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  141.782992] smpboot: CPU 5 is now offline
[  141.900867] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  142.071970] smpboot: CPU 2 is now offline
[  142.083096] smpboot: CPU 3 is now offline
[  142.127827] smpboot: CPU 4 is now offline
[  142.134813] smpboot: CPU 5 is now offline
[  142.343944] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  142.361861] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  142.381830] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  142.401858] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  142.726981] smpboot: CPU 4 is now offline
[  142.842850] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  143.013848] smpboot: CPU 4 is now offline
[  143.126866] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  143.297803] smpboot: CPU 2 is now offline
[  143.310726] smpboot: CPU 3 is now offline
[  143.321542] smpboot: CPU 4 is now offline
[  143.328774] smpboot: CPU 5 is now offline
[  143.539766] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  143.557833] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  143.581821] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  143.601860] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  146.883048] smpboot: CPU 4 is now offline
[  147.000863] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  147.179940] smpboot: CPU 5 is now offline
[  147.295803] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  147.465963] smpboot: CPU 3 is now offline
[  147.582844] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  147.752727] smpboot: CPU 2 is now offline
[  147.764781] smpboot: CPU 3 is now offline
[  147.777954] smpboot: CPU 4 is now offline
[  147.787937] smpboot: CPU 5 is now offline
[  147.996860] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  148.018789] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  148.037876] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  148.057865] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  148.375846] smpboot: CPU 2 is now offline
[  148.494875] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  148.663936] smpboot: CPU 2 is now offline
[  148.675968] smpboot: CPU 3 is now offline
[  148.687997] smpboot: CPU 4 is now offline
[  148.697932] smpboot: CPU 5 is now offline
[  148.906911] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  148.924850] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  148.981834] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  149.003860] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  149.325912] smpboot: CPU 2 is now offline
[  149.445857] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  149.622927] smpboot: CPU 5 is now offline
[  149.741914] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  149.913938] smpboot: CPU 4 is now offline
[  150.032841] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  150.209296] smpboot: CPU 2 is now offline
[  150.222784] smpboot: CPU 3 is now offline
[  150.233953] smpboot: CPU 4 is now offline
[  150.240923] smpboot: CPU 5 is now offline
[  150.451803] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  150.470804] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  150.492877] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  150.516810] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  150.840990] smpboot: CPU 4 is now offline
[  150.956783] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  151.134949] smpboot: CPU 5 is now offline
[  151.257770] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  151.427917] smpboot: CPU 5 is now offline
[  151.547817] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  151.718872] smpboot: CPU 2 is now offline
[  151.832862] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  152.009907] smpboot: CPU 5 is now offline
[  152.130863] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  152.303729] smpboot: CPU 5 is now offline
[  152.418851] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  152.588676] smpboot: CPU 3 is now offline
[  152.707834] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  152.879900] smpboot: CPU 3 is now offline
[  152.994997] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  153.165833] smpboot: CPU 2 is now offline
[  153.177723] smpboot: CPU 3 is now offline
[  153.188794] smpboot: CPU 4 is now offline
[  153.195608] smpboot: CPU 5 is now offline
[  153.405848] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  153.424845] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  153.445846] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  153.466830] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  153.791725] smpboot: CPU 3 is now offline
[  153.910862] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  154.087922] smpboot: CPU 3 is now offline
[  154.209807] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  154.380818] smpboot: CPU 4 is now offline
[  154.497845] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  154.666925] smpboot: CPU 2 is now offline
[  154.679939] smpboot: CPU 3 is now offline
[  154.691840] smpboot: CPU 4 is now offline
[  154.699820] smpboot: CPU 5 is now offline
[  154.910856] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  154.928871] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  154.948980] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  154.968865] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  155.290993] smpboot: CPU 2 is now offline
[  155.414831] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  155.583723] smpboot: CPU 2 is now offline
[  155.594808] smpboot: CPU 3 is now offline
[  155.607849] smpboot: CPU 4 is now offline
[  155.614668] smpboot: CPU 5 is now offline
[  155.825858] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  155.846858] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  155.865798] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  155.883824] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  156.211353] smpboot: CPU 5 is now offline
[  156.324858] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  156.495888] smpboot: CPU 2 is now offline
[  156.507853] smpboot: CPU 3 is now offline
[  156.519806] smpboot: CPU 4 is now offline
[  156.526745] smpboot: CPU 5 is now offline
[  156.735802] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  156.755853] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  156.773848] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  156.794842] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  157.115830] smpboot: CPU 3 is now offline
[  157.231806] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  157.404800] smpboot: CPU 2 is now offline
[  157.523927] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  157.692730] smpboot: CPU 2 is now offline
[  157.813804] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  157.982843] smpboot: CPU 2 is now offline
[  157.993568] smpboot: CPU 3 is now offline
[  158.003600] smpboot: CPU 4 is now offline
[  158.011678] smpboot: CPU 5 is now offline
[  158.220797] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  158.243805] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  158.263811] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  158.282807] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  158.604909] smpboot: CPU 5 is now offline
[  158.718869] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  158.893745] smpboot: CPU 2 is now offline
[  159.006793] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  159.181719] smpboot: CPU 4 is now offline
[  159.300956] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  159.470010] smpboot: CPU 2 is now offline
[  159.583770] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  159.757909] smpboot: CPU 2 is now offline
[  159.770797] smpboot: CPU 3 is now offline
[  159.781613] smpboot: CPU 4 is now offline
[  159.790524] smpboot: CPU 5 is now offline
[  160.001811] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  160.021873] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  160.043852] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  160.064824] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  160.384932] smpboot: CPU 5 is now offline
[  160.499801] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  160.677856] smpboot: CPU 2 is now offline
[  160.692870] smpboot: CPU 3 is now offline
[  160.703887] smpboot: CPU 4 is now offline
[  160.711753] smpboot: CPU 5 is now offline
[  160.922837] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  160.942783] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  160.962792] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  160.981825] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  161.302972] smpboot: CPU 3 is now offline
[  161.417788] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  161.587918] smpboot: CPU 2 is now offline
[  161.600879] smpboot: CPU 3 is now offline
[  161.615925] smpboot: CPU 4 is now offline
[  161.622777] smpboot: CPU 5 is now offline
[  161.833770] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  161.852818] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  161.870771] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  161.892892] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  162.214946] smpboot: CPU 3 is now offline
[  162.330787] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  162.500931] smpboot: CPU 2 is now offline
[  162.511993] smpboot: CPU 3 is now offline
[  162.533869] smpboot: CPU 4 is now offline
[  162.544881] smpboot: CPU 5 is now offline
[  162.754769] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  162.776781] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  162.797825] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  162.817778] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  163.137866] smpboot: CPU 4 is now offline
[  163.256832] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  163.427843] smpboot: CPU 3 is now offline
[  163.546838] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  163.724866] smpboot: CPU 2 is now offline
[  163.737826] smpboot: CPU 3 is now offline
[  163.750860] smpboot: CPU 4 is now offline
[  163.760811] smpboot: CPU 5 is now offline
[  163.971769] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  163.993800] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  164.013771] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  164.032756] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  164.355946] smpboot: CPU 4 is now offline
[  164.508746] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  164.678867] smpboot: CPU 2 is now offline
[  164.691836] smpboot: CPU 3 is now offline
[  164.704735] smpboot: CPU 4 is now offline
[  164.712589] smpboot: CPU 5 is now offline
[  164.922837] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  164.937816] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  164.955813] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  164.973779] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  165.298860] smpboot: CPU 3 is now offline
[  165.417752] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  165.592941] smpboot: CPU 2 is now offline
[  165.712837] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  165.887855] smpboot: CPU 2 is now offline
[  166.001818] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  166.172841] smpboot: CPU 2 is now offline
[  166.290812] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  166.459869] smpboot: CPU 4 is now offline
[  166.573822] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  166.747890] smpboot: CPU 2 is now offline
[  166.862771] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  167.037856] smpboot: CPU 2 is now offline
[  167.050878] smpboot: CPU 3 is now offline
[  167.062728] smpboot: CPU 4 is now offline
[  167.070628] smpboot: CPU 5 is now offline
[  167.279792] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  167.295771] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  167.320820] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  167.343768] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  167.665718] smpboot: CPU 4 is now offline
[  167.786812] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  167.960893] smpboot: CPU 5 is now offline
[  168.075768] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  168.249867] smpboot: CPU 5 is now offline
[  168.366776] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  168.538839] smpboot: CPU 3 is now offline
[  168.657751] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  168.826829] smpboot: CPU 3 is now offline
[  168.946802] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  169.118843] smpboot: CPU 5 is now offline
[  169.243763] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  169.420724] smpboot: CPU 2 is now offline
[  169.429785] smpboot: CPU 3 is now offline
[  169.441734] smpboot: CPU 4 is now offline
[  169.448561] smpboot: CPU 5 is now offline
[  169.656751] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  169.677809] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  169.696808] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  169.713797] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  170.044813] smpboot: CPU 4 is now offline
[  170.160760] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  170.329680] smpboot: CPU 5 is now offline
[  170.451785] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  170.621852] smpboot: CPU 4 is now offline
[  170.741817] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  170.921859] smpboot: CPU 4 is now offline
[  171.040796] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  171.209642] smpboot: CPU 5 is now offline
[  171.322751] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  171.504001] smpboot: CPU 5 is now offline
[  171.623809] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  171.802795] smpboot: CPU 2 is now offline
[  171.921795] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  172.094855] smpboot: CPU 2 is now offline
[  172.106692] smpboot: CPU 3 is now offline
[  172.128713] smpboot: CPU 4 is now offline
[  172.136657] smpboot: CPU 5 is now offline
[  172.346758] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  172.366799] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  172.387785] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  172.408781] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  172.736002] smpboot: CPU 3 is now offline
[  172.849754] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  173.023815] smpboot: CPU 4 is now offline
[  173.142801] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  173.319829] smpboot: CPU 4 is now offline
[  173.438809] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  173.613618] smpboot: CPU 2 is now offline
[  173.733761] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  173.904751] smpboot: CPU 5 is now offline
[  174.020856] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  174.190797] smpboot: CPU 5 is now offline
[  174.309803] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  174.479799] smpboot: CPU 2 is now offline
[  174.595762] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  174.770814] smpboot: CPU 5 is now offline
[  174.888754] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  175.066947] smpboot: CPU 2 is now offline
[  175.182752] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  175.357733] smpboot: CPU 3 is now offline
[  175.474767] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  175.655654] smpboot: CPU 2 is now offline
[  175.667795] smpboot: CPU 3 is now offline
[  175.678519] smpboot: CPU 4 is now offline
[  175.695378] smpboot: CPU 5 is now offline
[  175.904743] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  175.924764] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  175.941788] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  175.963804] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  176.282990] smpboot: CPU 4 is now offline
[  176.396753] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  176.572807] smpboot: CPU 3 is now offline
[  176.691812] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  176.868847] smpboot: CPU 2 is now offline
[  176.881785] smpboot: CPU 3 is now offline
[  176.893677] smpboot: CPU 4 is now offline
[  176.900478] smpboot: CPU 5 is now offline
[  177.109754] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  177.127798] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  177.147797] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  177.168007] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  177.490753] smpboot: CPU 4 is now offline
[  177.603801] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  177.785652] smpboot: CPU 4 is now offline
[  177.901842] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  178.073848] smpboot: CPU 5 is now offline
[  178.195776] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  178.364846] smpboot: CPU 4 is now offline
[  178.481752] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  178.658848] smpboot: CPU 2 is now offline
[  178.777750] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  178.956785] smpboot: CPU 2 is now offline
[  178.970551] smpboot: CPU 3 is now offline
[  178.983743] smpboot: CPU 4 is now offline
[  178.991687] smpboot: CPU 5 is now offline
[  179.201751] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  179.219797] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  179.241795] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  179.264793] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  179.592777] smpboot: CPU 2 is now offline
[  179.707802] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  179.882831] smpboot: CPU 4 is now offline
[  179.998794] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  180.169846] smpboot: CPU 2 is now offline
[  180.181770] smpboot: CPU 3 is now offline
[  180.193755] smpboot: CPU 4 is now offline
[  180.201606] smpboot: CPU 5 is now offline
[  180.409806] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  180.428749] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  180.446756] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  180.465741] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  180.784753] smpboot: CPU 5 is now offline
[  180.907959] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  181.077870] smpboot: CPU 2 is now offline
[  181.089746] smpboot: CPU 3 is now offline
[  181.102801] smpboot: CPU 4 is now offline
[  181.111767] smpboot: CPU 5 is now offline
[  181.321786] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  181.343764] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  181.360757] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  181.379791] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  181.698771] smpboot: CPU 5 is now offline
[  181.822792] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  181.991657] smpboot: CPU 4 is now offline
[  182.110753] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  182.283802] smpboot: CPU 2 is now offline
[  182.398749] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  182.568829] smpboot: CPU 2 is now offline
[  182.581783] smpboot: CPU 3 is now offline
[  182.600765] smpboot: CPU 4 is now offline
[  182.609861] smpboot: CPU 5 is now offline
[  182.819862] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  182.841788] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  182.862811] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  182.882799] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  183.202792] smpboot: CPU 5 is now offline
[  183.321796] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  183.490824] smpboot: CPU 2 is now offline
[  183.501633] smpboot: CPU 3 is now offline
[  183.511781] smpboot: CPU 4 is now offline
[  183.518644] smpboot: CPU 5 is now offline
[  183.728757] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  183.778798] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  183.798763] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  183.816748] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  184.138764] smpboot: CPU 4 is now offline
[  184.261775] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  184.430850] smpboot: CPU 3 is now offline
[  184.547770] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  184.725664] smpboot: CPU 4 is now offline
[  184.844782] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  185.016993] smpboot: CPU 2 is now offline
[  185.133821] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  185.318801] smpboot: CPU 5 is now offline
[  185.434773] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  185.611861] smpboot: CPU 2 is now offline
[  185.622726] smpboot: CPU 3 is now offline
[  185.635670] smpboot: CPU 4 is now offline
[  185.643908] smpboot: CPU 5 is now offline
[  185.854753] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  185.871825] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  185.890799] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  185.908762] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  186.236747] smpboot: CPU 4 is now offline
[  186.355763] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  186.524907] smpboot: CPU 2 is now offline
[  186.539750] smpboot: CPU 3 is now offline
[  186.551791] smpboot: CPU 4 is now offline
[  186.559755] smpboot: CPU 5 is now offline
[  186.769775] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  186.786793] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  186.809748] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  186.829743] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  187.148772] smpboot: CPU 3 is now offline
[  187.262837] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  187.441735] smpboot: CPU 2 is now offline
[  187.555755] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  187.735758] smpboot: CPU 4 is now offline
[  187.854751] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  188.036744] smpboot: CPU 2 is now offline
[  188.149755] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  188.321712] smpboot: CPU 2 is now offline
[  188.445800] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  188.618201] smpboot: CPU 2 is now offline
[  188.628553] smpboot: CPU 3 is now offline
[  188.638480] smpboot: CPU 4 is now offline
[  188.645593] smpboot: CPU 5 is now offline
[  188.856778] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  188.910753] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  188.931823] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  188.952792] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  189.271720] smpboot: CPU 5 is now offline
[  189.386863] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  189.558829] smpboot: CPU 5 is now offline
[  189.677807] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  189.854512] smpboot: CPU 2 is now offline
[  189.864709] smpboot: CPU 3 is now offline
[  189.875633] smpboot: CPU 4 is now offline
[  189.883586] smpboot: CPU 5 is now offline
[  190.092746] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  190.118782] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  190.136754] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  190.162769] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  190.490770] smpboot: CPU 4 is now offline
[  190.609800] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  190.777813] smpboot: CPU 2 is now offline
[  190.791866] smpboot: CPU 3 is now offline
[  190.809058] smpboot: CPU 4 is now offline
[  190.816673] smpboot: CPU 5 is now offline
[  191.026800] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  191.044756] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  191.063749] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  191.082797] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  194.734882] smpboot: CPU 2 is now offline
[  194.854795] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  195.024721] smpboot: CPU 2 is now offline
[  195.038734] smpboot: CPU 3 is now offline
[  195.052734] smpboot: CPU 4 is now offline
[  195.060743] smpboot: CPU 5 is now offline
[  195.270753] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  195.289793] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  195.307747] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  195.331818] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  195.656687] smpboot: CPU 3 is now offline
[  195.771796] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  195.944806] smpboot: CPU 4 is now offline
[  196.062762] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  196.231728] smpboot: CPU 2 is now offline
[  196.347762] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  196.521723] smpboot: CPU 2 is now offline
[  196.533765] smpboot: CPU 3 is now offline
[  196.547967] smpboot: CPU 4 is now offline
[  196.554761] smpboot: CPU 5 is now offline
[  196.764779] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  196.790846] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  196.813768] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  196.836807] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  197.156799] smpboot: CPU 4 is now offline
[  197.276765] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  197.452925] smpboot: CPU 3 is now offline
[  197.566767] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  197.735565] smpboot: CPU 2 is now offline
[  197.747590] smpboot: CPU 3 is now offline
[  197.759681] smpboot: CPU 4 is now offline
[  197.766616] smpboot: CPU 5 is now offline
[  197.976780] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  197.995751] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  198.012800] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  198.030765] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  198.349791] smpboot: CPU 5 is now offline
[  198.465771] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  198.640658] smpboot: CPU 3 is now offline
[  198.753751] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  198.928674] smpboot: CPU 2 is now offline
[  198.939696] smpboot: CPU 3 is now offline
[  198.950653] smpboot: CPU 4 is now offline
[  198.960667] smpboot: CPU 5 is now offline
[  199.169748] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  199.190754] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  199.212801] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  199.229795] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  199.552728] smpboot: CPU 5 is now offline
[  199.666802] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  199.840686] smpboot: CPU 2 is now offline
[  199.963765] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  200.134772] smpboot: CPU 2 is now offline
[  200.154651] smpboot: CPU 3 is now offline
[  200.164678] smpboot: CPU 4 is now offline
[  200.174693] smpboot: CPU 5 is now offline
[  200.384753] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  200.405803] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  200.422796] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  200.445792] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  200.772693] smpboot: CPU 3 is now offline
[  200.887758] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  201.057698] smpboot: CPU 4 is now offline
[  201.171802] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  201.339779] smpboot: CPU 3 is now offline
[  201.452791] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  201.627669] smpboot: CPU 3 is now offline
[  201.746752] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  201.918657] smpboot: CPU 4 is now offline
[  202.036763] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  202.205660] smpboot: CPU 2 is now offline
[  202.216627] smpboot: CPU 3 is now offline
[  202.227602] smpboot: CPU 4 is now offline
[  202.245692] smpboot: CPU 5 is now offline
[  202.454797] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  202.473792] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  202.492801] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  202.511741] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  202.830610] smpboot: CPU 4 is now offline
[  202.945751] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  203.116718] smpboot: CPU 2 is now offline
[  203.128750] smpboot: CPU 3 is now offline
[  203.139684] smpboot: CPU 4 is now offline
[  203.149754] smpboot: CPU 5 is now offline
[  203.359754] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  203.378789] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  203.398788] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  203.417747] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  203.737647] smpboot: CPU 5 is now offline
[  203.853751] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  204.029654] smpboot: CPU 2 is now offline
[  204.040727] smpboot: CPU 3 is now offline
[  204.053667] smpboot: CPU 4 is now offline
[  204.062750] smpboot: CPU 5 is now offline
[  204.273748] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  204.292845] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  204.315818] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  204.335767] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  204.659735] smpboot: CPU 3 is now offline
[  204.779792] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  204.957863] smpboot: CPU 5 is now offline
[  205.105789] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  205.284656] smpboot: CPU 2 is now offline
[  205.296677] smpboot: CPU 3 is now offline
[  205.307634] smpboot: CPU 4 is now offline
[  205.315661] smpboot: CPU 5 is now offline
[  205.524810] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  205.542749] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  205.573797] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  205.592781] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  205.917737] smpboot: CPU 2 is now offline
[  206.041755] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  206.219620] smpboot: CPU 5 is now offline
[  206.340855] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  206.514786] smpboot: CPU 3 is now offline
[  206.633839] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  206.809645] smpboot: CPU 3 is now offline
[  206.928852] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  207.102710] smpboot: CPU 2 is now offline
[  207.114647] smpboot: CPU 3 is now offline
[  207.124650] smpboot: CPU 4 is now offline
[  207.134662] smpboot: CPU 5 is now offline
[  207.343765] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  207.365773] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  207.383817] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  207.399774] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  207.718847] smpboot: CPU 5 is now offline
[  207.832785] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  208.005810] smpboot: CPU 2 is now offline
[  208.124844] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  208.297874] smpboot: CPU 3 is now offline
[  208.413797] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  208.582822] smpboot: CPU 4 is now offline
[  208.707868] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  208.880884] smpboot: CPU 3 is now offline
[  208.994780] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  209.174052] smpboot: CPU 4 is now offline
[  209.287835] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  209.459730] smpboot: CPU 5 is now offline
[  209.584792] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  209.754695] smpboot: CPU 5 is now offline
[  209.868779] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  210.043613] smpboot: CPU 2 is now offline
[  210.056680] smpboot: CPU 3 is now offline
[  210.070748] smpboot: CPU 4 is now offline
[  210.079957] smpboot: CPU 5 is now offline
[  210.288750] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  210.307860] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  210.324787] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  210.344854] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  210.663767] smpboot: CPU 2 is now offline
[  210.783816] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  210.952935] smpboot: CPU 4 is now offline
[  211.103786] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  211.274864] smpboot: CPU 4 is now offline
[  211.393827] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  211.564693] smpboot: CPU 3 is now offline
[  211.677855] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  211.846757] smpboot: CPU 4 is now offline
[  211.965851] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  212.136692] smpboot: CPU 2 is now offline
[  212.254792] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  212.433722] smpboot: CPU 2 is now offline
[  212.444595] smpboot: CPU 3 is now offline
[  212.454629] smpboot: CPU 4 is now offline
[  212.462587] smpboot: CPU 5 is now offline
[  212.673859] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  212.695810] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  212.719814] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  212.737807] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  213.059308] smpboot: CPU 5 is now offline
[  213.171777] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  213.344899] smpboot: CPU 2 is now offline
[  213.356666] smpboot: CPU 3 is now offline
[  213.367653] smpboot: CPU 4 is now offline
[  213.377570] smpboot: CPU 5 is now offline
[  213.586806] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  213.606851] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  213.629852] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  213.651774] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  213.974590] smpboot: CPU 2 is now offline
[  214.089795] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  214.258781] smpboot: CPU 5 is now offline
[  214.376814] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  214.548869] smpboot: CPU 2 is now offline
[  214.558660] smpboot: CPU 3 is now offline
[  214.572641] smpboot: CPU 4 is now offline
[  214.579614] smpboot: CPU 5 is now offline
[  214.787815] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  214.810852] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  214.839866] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  214.858803] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  215.177712] smpboot: CPU 4 is now offline
[  215.298808] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  215.467816] smpboot: CPU 3 is now offline
[  215.581854] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  215.754797] smpboot: CPU 2 is now offline
[  215.766632] smpboot: CPU 3 is now offline
[  215.775740] smpboot: CPU 4 is now offline
[  215.783594] smpboot: CPU 5 is now offline
[  215.992808] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  216.010852] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  216.052883] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  216.074797] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  216.395644] smpboot: CPU 2 is now offline
[  216.508753] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  216.684879] smpboot: CPU 2 is now offline
[  216.801810] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  216.978586] smpboot: CPU 3 is now offline
[  217.098792] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  217.272950] smpboot: CPU 2 is now offline
[  217.283662] smpboot: CPU 3 is now offline
[  217.295589] smpboot: CPU 4 is now offline
[  217.313609] smpboot: CPU 5 is now offline
[  217.523808] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  217.541799] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  217.564811] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  217.586741] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  217.907595] smpboot: CPU 4 is now offline
[  218.021816] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  218.190873] smpboot: CPU 3 is now offline
[  218.309854] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  218.483617] smpboot: CPU 2 is now offline
[  218.495586] smpboot: CPU 3 is now offline
[  218.506634] smpboot: CPU 4 is now offline
[  218.517581] smpboot: CPU 5 is now offline
[  218.728801] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  218.746780] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  218.772910] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  218.793817] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  219.117613] smpboot: CPU 5 is now offline
[  219.232796] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  219.415977] smpboot: CPU 5 is now offline
[  219.534856] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  219.705700] smpboot: CPU 5 is now offline
[  219.824858] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  220.000856] smpboot: CPU 5 is now offline
[  220.116852] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  220.293417] smpboot: CPU 5 is now offline
[  220.406776] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  220.580737] smpboot: CPU 2 is now offline
[  220.592729] smpboot: CPU 3 is now offline
[  220.601767] smpboot: CPU 4 is now offline
[  220.610656] smpboot: CPU 5 is now offline
[  220.819787] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  220.836899] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  220.855775] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  220.877782] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  221.205907] smpboot: CPU 3 is now offline
[  221.352838] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  221.523726] smpboot: CPU 4 is now offline
[  221.636794] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  221.810669] smpboot: CPU 2 is now offline
[  221.821648] smpboot: CPU 3 is now offline
[  221.831585] smpboot: CPU 4 is now offline
[  221.839651] smpboot: CPU 5 is now offline
[  222.047810] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  222.069772] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  222.088765] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  222.106859] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  222.432252] smpboot: CPU 2 is now offline
[  222.547864] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  222.724790] smpboot: CPU 2 is now offline
[  222.844815] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  223.020736] smpboot: CPU 2 is now offline
[  223.033738] smpboot: CPU 3 is now offline
[  223.046711] smpboot: CPU 4 is now offline
[  223.053729] smpboot: CPU 5 is now offline
[  223.262829] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  223.281849] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  223.306786] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  223.326809] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  223.646800] smpboot: CPU 4 is now offline
[  223.766859] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  223.943668] smpboot: CPU 5 is now offline
[  224.062811] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  224.236594] smpboot: CPU 5 is now offline
[  224.351813] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  224.522615] smpboot: CPU 4 is now offline
[  224.645913] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  224.814774] smpboot: CPU 2 is now offline
[  224.826851] smpboot: CPU 3 is now offline
[  224.838878] smpboot: CPU 4 is now offline
[  224.846727] smpboot: CPU 5 is now offline
[  225.057829] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  225.075834] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  225.093779] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  225.112813] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  225.433633] smpboot: CPU 3 is now offline
[  225.555814] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  225.724882] smpboot: CPU 3 is now offline
[  225.839796] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  226.010751] smpboot: CPU 2 is now offline
[  226.022646] smpboot: CPU 3 is now offline
[  226.032676] smpboot: CPU 4 is now offline
[  226.040530] smpboot: CPU 5 is now offline
[  226.247866] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  226.298804] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  226.326767] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  226.353825] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  226.674994] smpboot: CPU 4 is now offline
[  226.791819] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  226.966843] smpboot: CPU 2 is now offline
[  227.085862] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  227.256813] smpboot: CPU 4 is now offline
[  227.374811] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  227.547532] smpboot: CPU 2 is now offline
[  227.557774] smpboot: CPU 3 is now offline
[  227.568837] smpboot: CPU 4 is now offline
[  227.586661] smpboot: CPU 5 is now offline
[  227.794870] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  227.813786] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  227.834799] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  227.854857] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  228.179624] smpboot: CPU 3 is now offline
[  228.296816] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  228.468538] smpboot: CPU 2 is now offline
[  228.478595] smpboot: CPU 3 is now offline
[  228.490827] smpboot: CPU 4 is now offline
[  228.498630] smpboot: CPU 5 is now offline
[  228.707864] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  228.723771] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  228.745854] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  228.765776] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  229.092563] smpboot: CPU 5 is now offline
[  229.211866] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  229.386596] smpboot: CPU 2 is now offline
[  229.499865] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  229.670822] smpboot: CPU 5 is now offline
[  229.784762] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  229.955881] smpboot: CPU 5 is now offline
[  230.068822] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  230.241695] smpboot: CPU 2 is now offline
[  230.252652] smpboot: CPU 3 is now offline
[  230.266754] smpboot: CPU 4 is now offline
[  230.274830] smpboot: CPU 5 is now offline
[  230.485825] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  230.503816] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  230.524838] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  230.545853] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  230.870863] smpboot: CPU 3 is now offline
[  230.990866] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  231.169856] smpboot: CPU 2 is now offline
[  231.181827] smpboot: CPU 3 is now offline
[  231.193530] smpboot: CPU 4 is now offline
[  231.201509] smpboot: CPU 5 is now offline
[  231.410823] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  231.470809] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  231.491800] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  231.510806] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  231.835610] smpboot: CPU 3 is now offline
[  231.958788] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  232.129882] smpboot: CPU 4 is now offline
[  232.243820] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  232.414839] smpboot: CPU 5 is now offline
[  232.528793] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  232.700215] smpboot: CPU 2 is now offline
[  232.819844] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  232.994816] smpboot: CPU 5 is now offline
[  233.109821] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  233.284789] smpboot: CPU 3 is now offline
[  233.397863] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  233.570768] smpboot: CPU 2 is now offline
[  233.582746] smpboot: CPU 3 is now offline
[  233.594730] smpboot: CPU 4 is now offline
[  233.602460] smpboot: CPU 5 is now offline
[  233.811810] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  233.828856] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  233.853847] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  233.880857] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  234.202940] smpboot: CPU 2 is now offline
[  234.322823] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  234.501474] smpboot: CPU 2 is now offline
[  234.512826] smpboot: CPU 3 is now offline
[  234.526785] smpboot: CPU 4 is now offline
[  234.534561] smpboot: CPU 5 is now offline
[  234.743871] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  234.759925] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  234.784026] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  234.803831] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  235.129921] smpboot: CPU 4 is now offline
[  235.245810] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  235.416922] smpboot: CPU 3 is now offline
[  235.538898] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  235.714786] smpboot: CPU 5 is now offline
[  235.831779] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  236.007824] smpboot: CPU 3 is now offline
[  236.132747] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  236.301895] smpboot: CPU 2 is now offline
[  236.419818] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  236.622962] smpboot: CPU 2 is now offline
[  236.634798] smpboot: CPU 3 is now offline
[  236.646689] smpboot: CPU 4 is now offline
[  236.654524] smpboot: CPU 5 is now offline
[  236.864792] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  236.884808] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  236.905758] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  236.929816] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  237.255492] smpboot: CPU 2 is now offline
[  237.369820] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  237.545504] smpboot: CPU 2 is now offline
[  237.663869] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  237.833879] smpboot: CPU 3 is now offline
[  237.956860] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  238.130505] smpboot: CPU 2 is now offline
[  238.140713] smpboot: CPU 3 is now offline
[  238.152569] smpboot: CPU 4 is now offline
[  238.160530] smpboot: CPU 5 is now offline
[  238.369812] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  238.385847] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  238.405860] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  238.425756] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  238.753494] smpboot: CPU 5 is now offline
[  238.869813] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  239.044556] smpboot: CPU 2 is now offline
[  239.159867] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  242.602333] smpboot: CPU 2 is now offline
[  242.718816] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  242.893623] smpboot: CPU 5 is now offline
[  243.012782] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  243.181779] smpboot: CPU 3 is now offline
[  243.296793] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  243.467471] smpboot: CPU 5 is now offline
[  243.580798] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  243.752480] smpboot: CPU 2 is now offline
[  243.763836] smpboot: CPU 3 is now offline
[  243.776906] smpboot: CPU 4 is now offline
[  243.785002] smpboot: CPU 5 is now offline
[  243.995837] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  244.015821] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  244.035818] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  244.054793] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  244.378860] smpboot: CPU 5 is now offline
[  244.525850] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  244.699749] smpboot: CPU 3 is now offline
[  244.812820] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  244.982775] smpboot: CPU 2 is now offline
[  244.997812] smpboot: CPU 3 is now offline
[  245.008496] smpboot: CPU 4 is now offline
[  245.015493] smpboot: CPU 5 is now offline
[  245.223760] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  245.241780] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  245.261835] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  245.281836] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  245.605185] smpboot: CPU 4 is now offline
[  245.723866] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  245.898492] smpboot: CPU 2 is now offline
[  245.918489] smpboot: CPU 3 is now offline
[  245.929692] smpboot: CPU 4 is now offline
[  245.937653] smpboot: CPU 5 is now offline
[  246.145811] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  246.165858] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  246.183812] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  246.202754] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  246.308396] ------------[ cut here ]------------
[  246.309254] WARNING: CPU: 0 PID: 15116 at kernel/cgroup/cpuset.c:2195 update_parent_effective_cpumask+0x71b/0x9d0
[  246.310932] Modules linked in: crct10dif_pclmul(E) crc32_pclmul(E) crc32c_intel(E) ghash_clmulni_intel(E) sr_mod(E) cdrom(E) sha512_ssse3(E) serio_raw(E)
[  246.313129] CPU: 0 PID: 15116 Comm: bash Kdump: loaded Tainted: G            E       6.6.0+ #1
[  246.314559] Hardware name: QEMU Standard PC (i440FX + PIIX, 1996), BIOS rel-1.16.0-0-gd239552ce722-prebuilt.qemu.org 04/01/2014
[  246.316399] RIP: 0010:update_parent_effective_cpumask+0x71b/0x9d0
[  246.317442] Code: 01 00 00 00 f7 db e9 8e fb ff ff 85 c0 0f 88 c0 00 00 00 83 e8 01 44 89 f3 45 31 ff 83 f8 01 0f 87 7c fb ff ff e9 37 fc ff ff <0f> 0b e9 a9 fb ff ff 48 8b 95 68 01 00 00 49 8b 7d 08 8b 0d 1d 50
[  246.320359] RSP: 0018:ffffd11f42c2bcf0 EFLAGS: 00010086
[  246.321273] RAX: 0000000000000001 RBX: 0000000000000001 RCX: 0000000000000001
[  246.322498] RDX: 000000000000003f RSI: ffff8afdd8f8a8a8 RDI: 0000000000000010
[  246.323831] RBP: ffff8afdd3c43000 R08: ffff8afdd8f8a8a8 R09: 0000000000000001
[  246.325138] R10: 0000000000000000 R11: 0000000000000000 R12: ffff8afdc1772c00
[  246.326384] R13: ffffd11f42c2bd58 R14: 0000000000000001 R15: 00000000ffffffff
[  246.327615] FS:  00007f17b9d9c740(0000) GS:ffff8afdfba00000(0000) knlGS:0000000000000000
[  246.328997] CS:  0010 DS: 0000 ES: 0000 CR0: 0000000080050033
[  246.330035] CR2: 000055652b5f1978 CR3: 0000000102122006 CR4: 00000000003706f0
[  246.331281] Call Trace:
[  246.331839]  <TASK>
[  246.332305]  ? update_flag+0xd0/0x180
[  246.332991]  update_prstate+0x33a/0x390
[  246.333711]  sched_partition_write+0xb7/0x180
[  246.334712]  kernfs_fop_write_iter+0x12e/0x210
[  246.335879]  new_sync_write+0xcb/0x170
[  246.336838]  vfs_write+0x1d6/0x260
[  246.337801]  ksys_write+0x63/0xe0
[  246.338646]  do_syscall_64+0x55/0x100
[  246.339562]  entry_SYSCALL_64_after_hwframe+0x78/0xe2
[  246.340699] RIP: 0033:0x7f17b9e95704
[  246.341668] Code: c7 00 16 00 00 00 b8 ff ff ff ff c3 66 2e 0f 1f 84 00 00 00 00 00 f3 0f 1e fa 80 3d 85 ac 0d 00 00 74 13 b8 01 00 00 00 0f 05 <48> 3d 00 f0 ff ff 77 54 c3 0f 1f 00 48 83 ec 28 48 89 54 24 18 48
[  246.345731] RSP: 002b:00007ffdd04ab018 EFLAGS: 00000202 ORIG_RAX: 0000000000000001
[  246.347085] RAX: ffffffffffffffda RBX: 0000000000000007 RCX: 00007f17b9e95704
[  246.348375] RDX: 0000000000000007 RSI: 000055652b5de590 RDI: 0000000000000001
[  246.349614] RBP: 000055652b5de590 R08: 0000000000000073 R09: 0000000000000001
[  246.350852] R10: 0000000000000000 R11: 0000000000000202 R12: 0000000000000007
[  246.352089] R13: 00007f17b9f695c0 R14: 00007f17b9f66f40 R15: 00005565055a9790
[  246.353366]  </TASK>
[  246.353834] ---[ end trace 0000000000000000 ]---
[  246.528514] smpboot: CPU 2 is now offline
[  247.645794] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  256.704448] smpboot: CPU 4 is now offline
[  256.817741] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  256.988588] smpboot: CPU 5 is now offline
[  257.114815] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  257.283812] smpboot: CPU 5 is now offline
[  257.408889] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  257.577824] smpboot: CPU 3 is now offline
[  257.691785] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  257.861896] smpboot: CPU 2 is now offline
[  257.872919] smpboot: CPU 3 is now offline
[  257.885605] smpboot: CPU 4 is now offline
[  257.893578] smpboot: CPU 5 is now offline
[  258.104875] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  258.124866] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  258.144870] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  258.162856] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  258.485673] smpboot: CPU 3 is now offline
[  258.598816] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  258.770749] smpboot: CPU 2 is now offline
[  258.884819] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  259.055828] smpboot: CPU 2 is now offline
[  259.067747] smpboot: CPU 3 is now offline
[  259.079536] smpboot: CPU 4 is now offline
[  259.086494] smpboot: CPU 5 is now offline
[  259.295866] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  259.315775] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  259.340789] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  259.358865] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  259.680750] smpboot: CPU 3 is now offline
[  259.799823] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  259.969002] smpboot: CPU 3 is now offline
[  260.082822] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  260.254670] smpboot: CPU 3 is now offline
[  260.367799] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  260.537797] smpboot: CPU 2 is now offline
[  260.549746] smpboot: CPU 3 is now offline
[  260.560665] smpboot: CPU 4 is now offline
[  260.568698] smpboot: CPU 5 is now offline
[  260.778864] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  260.797801] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  260.816866] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  260.837795] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  261.163386] smpboot: CPU 2 is now offline
[  261.276870] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  261.488372] smpboot: CPU 4 is now offline
[  261.601861] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  261.775765] smpboot: CPU 3 is now offline
[  261.892818] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  262.066848] smpboot: CPU 2 is now offline
[  262.181863] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  262.357366] smpboot: CPU 4 is now offline
[  262.474830] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  262.644491] smpboot: CPU 5 is now offline
[  262.766874] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  262.938309] smpboot: CPU 3 is now offline
[  263.051780] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  263.224826] smpboot: CPU 2 is now offline
[  263.234656] smpboot: CPU 3 is now offline
[  263.244730] smpboot: CPU 4 is now offline
[  263.252651] smpboot: CPU 5 is now offline
[  263.463818] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  263.480811] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  263.499777] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  263.522815] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  263.853339] smpboot: CPU 5 is now offline
[  263.972824] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  264.146489] smpboot: CPU 2 is now offline
[  264.259822] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  264.435354] smpboot: CPU 3 is now offline
[  264.550798] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  264.729384] smpboot: CPU 3 is now offline
[  264.842818] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  265.012360] smpboot: CPU 2 is now offline
[  265.033353] smpboot: CPU 3 is now offline
[  265.045375] smpboot: CPU 4 is now offline
[  265.051623] smpboot: CPU 5 is now offline
[  265.259790] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  265.281822] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  265.302880] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  265.322892] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  265.640670] smpboot: CPU 3 is now offline
[  265.761864] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  265.930698] smpboot: CPU 3 is now offline
[  266.047834] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  266.223366] smpboot: CPU 2 is now offline
[  266.234547] smpboot: CPU 3 is now offline
[  266.245541] smpboot: CPU 4 is now offline
[  266.254581] smpboot: CPU 5 is now offline
[  266.464812] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  266.515822] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  266.533815] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  266.551830] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  266.878358] smpboot: CPU 5 is now offline
[  266.993806] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  267.169371] smpboot: CPU 4 is now offline
[  267.283845] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  267.459378] smpboot: CPU 3 is now offline
[  267.578774] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  267.754796] smpboot: CPU 5 is now offline
[  267.868848] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  268.048352] smpboot: CPU 3 is now offline
[  268.167823] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  268.347344] smpboot: CPU 3 is now offline
[  268.460822] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  268.637355] smpboot: CPU 4 is now offline
[  268.753782] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  268.927561] smpboot: CPU 2 is now offline
[  268.940339] smpboot: CPU 3 is now offline
[  268.954383] smpboot: CPU 4 is now offline
[  268.960679] smpboot: CPU 5 is now offline
[  269.169817] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  269.187857] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  269.207861] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  269.230866] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  269.553358] smpboot: CPU 5 is now offline
[  269.668782] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  269.836858] smpboot: CPU 2 is now offline
[  269.848572] smpboot: CPU 3 is now offline
[  269.867735] smpboot: CPU 4 is now offline
[  269.875527] smpboot: CPU 5 is now offline
[  270.083869] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  270.107823] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  270.126768] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  270.145819] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  270.469784] smpboot: CPU 4 is now offline
[  270.585862] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  270.754873] smpboot: CPU 4 is now offline
[  270.874758] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  271.044798] smpboot: CPU 2 is now offline
[  271.056645] smpboot: CPU 3 is now offline
[  271.066796] smpboot: CPU 4 is now offline
[  271.074613] smpboot: CPU 5 is now offline
[  271.282780] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  271.302869] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  271.325862] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  271.345862] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  271.671877] smpboot: CPU 2 is now offline
[  271.788801] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  271.962659] smpboot: CPU 5 is now offline
[  272.077817] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  272.253833] smpboot: CPU 4 is now offline
[  272.371846] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  272.540765] smpboot: CPU 5 is now offline
[  272.686782] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  272.857729] smpboot: CPU 3 is now offline
[  272.971876] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  273.142824] smpboot: CPU 3 is now offline
[  273.262866] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  273.432745] smpboot: CPU 2 is now offline
[  273.444534] smpboot: CPU 3 is now offline
[  273.454801] smpboot: CPU 4 is now offline
[  273.462679] smpboot: CPU 5 is now offline
[  273.670815] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  273.690833] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  273.712824] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  273.730814] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  274.059063] smpboot: CPU 2 is now offline
[  274.172817] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  274.342917] smpboot: CPU 2 is now offline
[  274.353673] smpboot: CPU 3 is now offline
[  274.364711] smpboot: CPU 4 is now offline
[  274.373526] smpboot: CPU 5 is now offline
[  274.581831] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  274.601870] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  274.627868] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  274.645840] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  274.966883] smpboot: CPU 2 is now offline
[  275.080796] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  275.251775] smpboot: CPU 2 is now offline
[  275.263472] smpboot: CPU 3 is now offline
[  275.273670] smpboot: CPU 4 is now offline
[  275.284362] smpboot: CPU 5 is now offline
[  275.493819] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  275.517858] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  275.539799] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  275.558874] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  275.885810] smpboot: CPU 3 is now offline
[  275.999798] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  276.171965] smpboot: CPU 2 is now offline
[  276.183840] smpboot: CPU 3 is now offline
[  276.194698] smpboot: CPU 4 is now offline
[  276.202698] smpboot: CPU 5 is now offline
[  276.410815] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  276.430967] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  276.449838] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  276.467761] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  276.790023] smpboot: CPU 2 is now offline
[  276.904801] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  277.073865] smpboot: CPU 2 is now offline
[  277.193830] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  277.368839] smpboot: CPU 5 is now offline
[  277.484865] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  277.655840] smpboot: CPU 2 is now offline
[  277.807833] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  277.985379] smpboot: CPU 2 is now offline
[  277.997839] smpboot: CPU 3 is now offline
[  278.009682] smpboot: CPU 4 is now offline
[  278.029872] smpboot: CPU 5 is now offline
[  278.239846] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  278.265793] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  278.284791] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  278.304828] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  278.626351] smpboot: CPU 3 is now offline
[  278.749793] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  278.925849] smpboot: CPU 3 is now offline
[  279.039808] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  279.216301] smpboot: CPU 4 is now offline
[  279.329791] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  279.505873] smpboot: CPU 4 is now offline
[  279.623769] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  279.799289] smpboot: CPU 2 is now offline
[  279.918837] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  280.091791] smpboot: CPU 3 is now offline
[  280.210797] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  280.385863] smpboot: CPU 3 is now offline
[  280.504838] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  280.676041] smpboot: CPU 3 is now offline
[  280.796863] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  280.971688] smpboot: CPU 2 is now offline
[  280.981519] smpboot: CPU 3 is now offline
[  280.992798] smpboot: CPU 4 is now offline
[  281.000480] smpboot: CPU 5 is now offline
[  281.208871] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  281.224814] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  281.242811] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  281.261754] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  281.590261] smpboot: CPU 5 is now offline
[  281.708871] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  281.876908] smpboot: CPU 2 is now offline
[  281.996796] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  282.166857] smpboot: CPU 5 is now offline
[  282.280822] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  282.449905] smpboot: CPU 2 is now offline
[  282.460812] smpboot: CPU 3 is now offline
[  282.471797] smpboot: CPU 4 is now offline
[  282.478573] smpboot: CPU 5 is now offline
[  282.688828] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  282.740816] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  282.761809] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  282.780863] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  283.103804] smpboot: CPU 2 is now offline
[  283.222858] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  283.391749] smpboot: CPU 2 is now offline
[  283.403745] smpboot: CPU 3 is now offline
[  283.416536] smpboot: CPU 4 is now offline
[  283.422722] smpboot: CPU 5 is now offline
[  283.632787] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  283.654855] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  283.680762] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  283.698861] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  284.018712] smpboot: CPU 4 is now offline
[  284.139836] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  284.315010] smpboot: CPU 5 is now offline
[  284.428794] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  284.597565] smpboot: CPU 5 is now offline
[  284.717861] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  284.886870] smpboot: CPU 5 is now offline
[  285.000790] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  285.176271] smpboot: CPU 4 is now offline
[  285.289835] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  285.467429] smpboot: CPU 4 is now offline
[  285.588816] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  285.770249] smpboot: CPU 2 is now offline
[  285.784266] smpboot: CPU 3 is now offline
[  285.796262] smpboot: CPU 4 is now offline
[  285.804532] smpboot: CPU 5 is now offline
[  286.012816] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  286.031866] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  286.050871] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  286.068816] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  286.391847] smpboot: CPU 5 is now offline
[  286.512821] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  286.681862] smpboot: CPU 2 is now offline
[  286.694686] smpboot: CPU 3 is now offline
[  286.705844] smpboot: CPU 4 is now offline
[  286.712663] smpboot: CPU 5 is now offline
[  286.921863] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  286.937816] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  286.956818] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  286.975865] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  287.296274] smpboot: CPU 4 is now offline
[  287.416833] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  287.592273] smpboot: CPU 2 is now offline
[  287.706853] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  287.914823] smpboot: CPU 5 is now offline
[  288.034759] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  288.212251] smpboot: CPU 4 is now offline
[  288.327819] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  288.500230] smpboot: CPU 2 is now offline
[  288.512270] smpboot: CPU 3 is now offline
[  288.526734] smpboot: CPU 4 is now offline
[  288.534728] smpboot: CPU 5 is now offline
[  288.744797] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  288.763868] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  288.782859] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  288.803870] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  289.129336] smpboot: CPU 5 is now offline
[  289.245212] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  289.417854] smpboot: CPU 5 is now offline
[  289.541826] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  289.713227] smpboot: CPU 2 is now offline
[  289.826767] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  290.000257] smpboot: CPU 2 is now offline
[  290.013937] smpboot: CPU 3 is now offline
[  290.024785] smpboot: CPU 4 is now offline
[  290.032931] smpboot: CPU 5 is now offline
[  290.242788] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  290.260845] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  290.280841] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  290.302793] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  290.627288] smpboot: CPU 4 is now offline
[  290.740777] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  290.915713] smpboot: CPU 2 is now offline
[  290.926800] smpboot: CPU 3 is now offline
[  290.936757] smpboot: CPU 4 is now offline
[  290.943662] smpboot: CPU 5 is now offline
[  291.155806] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  291.173799] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  291.196789] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  291.216786] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  291.537762] smpboot: CPU 3 is now offline
[  291.651753] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  291.830281] smpboot: CPU 2 is now offline
[  291.945802] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  292.114820] smpboot: CPU 4 is now offline
[  292.228769] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  292.406226] smpboot: CPU 2 is now offline
[  292.419228] smpboot: CPU 3 is now offline
[  292.430783] smpboot: CPU 4 is now offline
[  292.437652] smpboot: CPU 5 is now offline
[  292.645826] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  292.668753] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  292.690886] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  292.708811] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  293.062316] smpboot: CPU 4 is now offline
[  293.175843] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  293.344853] smpboot: CPU 4 is now offline
[  293.459875] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  293.632713] smpboot: CPU 4 is now offline
[  293.745746] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  293.919718] smpboot: CPU 2 is now offline
[  293.937733] smpboot: CPU 3 is now offline
[  293.952185] smpboot: CPU 4 is now offline
[  293.959740] smpboot: CPU 5 is now offline
[  294.169814] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  294.192785] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  294.211808] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  294.231812] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  294.552889] smpboot: CPU 5 is now offline
[  294.665873] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  294.840727] smpboot: CPU 4 is now offline
[  294.959826] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  295.135194] smpboot: CPU 5 is now offline
[  295.248789] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  295.422291] smpboot: CPU 2 is now offline
[  295.541823] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  295.722210] smpboot: CPU 5 is now offline
[  295.837816] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  296.012260] smpboot: CPU 5 is now offline
[  296.131813] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  296.302180] smpboot: CPU 5 is now offline
[  296.415870] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  296.589276] smpboot: CPU 5 is now offline
[  296.702817] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  296.876234] smpboot: CPU 2 is now offline
[  296.887784] smpboot: CPU 3 is now offline
[  296.899793] smpboot: CPU 4 is now offline
[  296.906830] smpboot: CPU 5 is now offline
[  297.117784] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  297.139808] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  297.157806] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  297.181806] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  297.508776] smpboot: CPU 3 is now offline
[  297.625823] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  297.800286] smpboot: CPU 4 is now offline
[  297.948815] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  298.121815] smpboot: CPU 3 is now offline
[  298.235807] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  298.414201] smpboot: CPU 5 is now offline
[  298.527811] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  298.701197] smpboot: CPU 2 is now offline
[  298.713834] smpboot: CPU 3 is now offline
[  298.727191] smpboot: CPU 4 is now offline
[  298.736170] smpboot: CPU 5 is now offline
[  298.946827] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  298.969814] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  298.990827] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  299.007809] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  299.333261] smpboot: CPU 5 is now offline
[  299.446819] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  299.618846] smpboot: CPU 3 is now offline
[  299.737818] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  299.911194] smpboot: CPU 4 is now offline
[  300.032859] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  300.206184] smpboot: CPU 2 is now offline
[  300.319818] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  300.495193] smpboot: CPU 2 is now offline
[  300.508187] smpboot: CPU 3 is now offline
[  300.520197] smpboot: CPU 4 is now offline
[  300.527717] smpboot: CPU 5 is now offline
[  300.737817] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  300.759756] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  300.779830] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  300.799845] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  301.124234] smpboot: CPU 2 is now offline
[  301.241817] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  301.409899] smpboot: CPU 2 is now offline
[  301.420799] smpboot: CPU 3 is now offline
[  301.434180] smpboot: CPU 4 is now offline
[  301.442177] smpboot: CPU 5 is now offline
[  301.652854] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  301.671764] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  301.692812] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  301.712807] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  304.570771] smpboot: CPU 3 is now offline
[  304.686823] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  304.856814] smpboot: CPU 4 is now offline
[  304.987838] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  305.159728] smpboot: CPU 4 is now offline
[  305.280822] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  305.449716] smpboot: CPU 2 is now offline
[  305.578873] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  305.749361] smpboot: CPU 2 is now offline
[  305.869010] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  306.039818] smpboot: CPU 3 is now offline
[  306.158817] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  306.335159] smpboot: CPU 2 is now offline
[  306.348182] smpboot: CPU 3 is now offline
[  306.360198] smpboot: CPU 4 is now offline
[  306.367444] smpboot: CPU 5 is now offline
[  306.576813] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  306.598804] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  306.622851] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  306.642830] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  306.963215] smpboot: CPU 4 is now offline
[  307.076814] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  307.260142] smpboot: CPU 2 is now offline
[  307.275156] smpboot: CPU 3 is now offline
[  307.287662] smpboot: CPU 4 is now offline
[  307.295594] smpboot: CPU 5 is now offline
[  307.505752] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  307.523760] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  307.545801] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  307.563783] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  307.890171] smpboot: CPU 4 is now offline
[  308.005814] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  308.181256] smpboot: CPU 5 is now offline
[  308.301826] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  308.473135] smpboot: CPU 5 is now offline
[  308.590758] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  308.763135] smpboot: CPU 2 is now offline
[  308.876807] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  309.053136] smpboot: CPU 4 is now offline
[  309.166801] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  309.346311] smpboot: CPU 4 is now offline
[  309.461800] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  309.634137] smpboot: CPU 2 is now offline
[  309.644775] smpboot: CPU 3 is now offline
[  309.655809] smpboot: CPU 4 is now offline
[  309.662849] smpboot: CPU 5 is now offline
[  309.872790] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  309.926811] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  309.959775] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  309.977803] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  310.296690] smpboot: CPU 3 is now offline
[  310.415822] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  310.592219] smpboot: CPU 5 is now offline
[  310.705811] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  310.884117] smpboot: CPU 4 is now offline
[  310.998778] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  311.179135] smpboot: CPU 2 is now offline
[  311.189592] smpboot: CPU 3 is now offline
[  311.197667] smpboot: CPU 4 is now offline
[  311.204497] smpboot: CPU 5 is now offline
[  311.412744] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  311.434795] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  311.454839] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  311.475756] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  311.799923] smpboot: CPU 3 is now offline
[  311.918805] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  312.089118] smpboot: CPU 5 is now offline
[  312.204795] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  312.376412] smpboot: CPU 3 is now offline
[  312.497819] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  312.673133] smpboot: CPU 2 is now offline
[  312.694922] smpboot: CPU 3 is now offline
[  312.707121] smpboot: CPU 4 is now offline
[  312.715135] smpboot: CPU 5 is now offline
[  312.924764] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  312.941830] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  312.963740] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  312.980861] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  313.305148] smpboot: CPU 5 is now offline
[  313.418821] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  313.594681] smpboot: CPU 2 is now offline
[  313.605770] smpboot: CPU 3 is now offline
[  313.617488] smpboot: CPU 4 is now offline
[  313.626160] smpboot: CPU 5 is now offline
[  313.834786] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  313.852822] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  313.882814] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  313.901753] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  314.223367] smpboot: CPU 2 is now offline
[  314.336773] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  314.511756] smpboot: CPU 3 is now offline
[  314.630803] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  314.806111] smpboot: CPU 2 is now offline
[  314.817104] smpboot: CPU 3 is now offline
[  314.830135] smpboot: CPU 4 is now offline
[  314.838097] smpboot: CPU 5 is now offline
[  315.047792] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  315.097789] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  315.117786] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  315.136802] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  315.462182] smpboot: CPU 2 is now offline
[  315.581795] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  315.759114] smpboot: CPU 3 is now offline
[  315.871808] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  316.046128] smpboot: CPU 2 is now offline
[  316.167783] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  316.341095] smpboot: CPU 4 is now offline
[  316.458803] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  316.633124] smpboot: CPU 2 is now offline
[  316.647145] smpboot: CPU 3 is now offline
[  316.659159] smpboot: CPU 4 is now offline
[  316.676583] smpboot: CPU 5 is now offline
[  316.886751] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  316.901827] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  316.921860] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  316.941860] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  317.260202] smpboot: CPU 5 is now offline
[  317.373826] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  317.542640] smpboot: CPU 5 is now offline
[  317.655808] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  317.831029] smpboot: CPU 5 is now offline
[  317.950760] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  318.120783] smpboot: CPU 2 is now offline
[  318.241821] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  318.414722] smpboot: CPU 4 is now offline
[  318.535836] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  318.707097] smpboot: CPU 4 is now offline
[  318.819821] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  318.997121] smpboot: CPU 2 is now offline
[  319.011130] smpboot: CPU 3 is now offline
[  319.024118] smpboot: CPU 4 is now offline
[  319.033494] smpboot: CPU 5 is now offline
[  319.242823] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  319.260839] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  319.277823] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  319.297816] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  319.620942] smpboot: CPU 5 is now offline
[  319.738815] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  319.907929] smpboot: CPU 2 is now offline
[  320.024831] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  320.194959] smpboot: CPU 3 is now offline
[  320.313825] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  320.490187] smpboot: CPU 2 is now offline
[  320.503100] smpboot: CPU 3 is now offline
[  320.513112] smpboot: CPU 4 is now offline
[  320.521099] smpboot: CPU 5 is now offline
[  320.730794] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  320.748829] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  320.768822] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  320.786826] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  321.110069] smpboot: CPU 3 is now offline
[  321.223816] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  321.402150] smpboot: CPU 2 is now offline
[  321.522827] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  321.696005] smpboot: CPU 2 is now offline
[  321.815814] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  321.989934] smpboot: CPU 2 is now offline
[  322.001678] smpboot: CPU 3 is now offline
[  322.009519] smpboot: CPU 4 is now offline
[  322.016663] smpboot: CPU 5 is now offline
[  322.227857] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  322.245760] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  322.263801] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  322.284820] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  322.607716] smpboot: CPU 4 is now offline
[  322.725841] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  322.900136] smpboot: CPU 2 is now offline
[  322.912064] smpboot: CPU 3 is now offline
[  322.922686] smpboot: CPU 4 is now offline
[  322.929529] smpboot: CPU 5 is now offline
[  323.139777] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  323.162821] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  323.182810] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  323.202869] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  323.524090] smpboot: CPU 5 is now offline
[  323.639795] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  323.816070] smpboot: CPU 2 is now offline
[  323.828071] smpboot: CPU 3 is now offline
[  323.839753] smpboot: CPU 4 is now offline
[  323.847537] smpboot: CPU 5 is now offline
[  324.056821] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  324.076757] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  324.096826] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  324.116861] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  324.439156] smpboot: CPU 2 is now offline
[  324.552864] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  324.726079] smpboot: CPU 2 is now offline
[  324.736851] smpboot: CPU 3 is now offline
[  324.749087] smpboot: CPU 4 is now offline
[  324.758059] smpboot: CPU 5 is now offline
[  324.967787] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  324.985833] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  325.013823] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  325.038776] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  325.357889] smpboot: CPU 3 is now offline
[  325.476791] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  325.654170] smpboot: CPU 2 is now offline
[  325.769811] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  325.937823] smpboot: CPU 3 is now offline
[  326.056805] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  326.230804] smpboot: CPU 2 is now offline
[  326.242594] smpboot: CPU 3 is now offline
[  326.252682] smpboot: CPU 4 is now offline
[  326.261690] smpboot: CPU 5 is now offline
[  326.474844] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  326.492818] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  326.512749] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  326.534828] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  326.855128] smpboot: CPU 4 is now offline
[  326.968879] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  327.144833] smpboot: CPU 5 is now offline
[  327.259836] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  327.430744] smpboot: CPU 4 is now offline
[  327.548820] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  327.717823] smpboot: CPU 3 is now offline
[  327.834828] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  328.009810] smpboot: CPU 3 is now offline
[  328.130768] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  328.302892] smpboot: CPU 3 is now offline
[  328.423870] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  328.599724] smpboot: CPU 5 is now offline
[  328.714836] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  328.883727] smpboot: CPU 2 is now offline
[  328.895896] smpboot: CPU 3 is now offline
[  328.906541] smpboot: CPU 4 is now offline
[  328.915663] smpboot: CPU 5 is now offline
[  329.124825] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  329.145819] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  329.163865] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  329.181764] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  329.501771] smpboot: CPU 4 is now offline
[  329.618872] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  329.787770] smpboot: CPU 5 is now offline
[  329.907868] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  330.081726] smpboot: CPU 2 is now offline
[  330.199794] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  330.373068] smpboot: CPU 2 is now offline
[  330.384734] smpboot: CPU 3 is now offline
[  330.396548] smpboot: CPU 4 is now offline
[  330.402533] smpboot: CPU 5 is now offline
[  330.611819] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  330.631822] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  330.665821] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  330.687865] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  331.008794] smpboot: CPU 2 is now offline
[  331.127822] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  331.303832] smpboot: CPU 2 is now offline
[  331.318716] smpboot: CPU 3 is now offline
[  331.330819] smpboot: CPU 4 is now offline
[  331.337740] smpboot: CPU 5 is now offline
[  331.548818] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  331.570838] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  331.588778] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  331.608840] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  331.933853] smpboot: CPU 4 is now offline
[  332.051850] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  332.219744] smpboot: CPU 4 is now offline
[  332.336840] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  332.505854] smpboot: CPU 2 is now offline
[  332.518861] smpboot: CPU 3 is now offline
[  332.530826] smpboot: CPU 4 is now offline
[  332.538681] smpboot: CPU 5 is now offline
[  332.749873] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  332.772843] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  332.793857] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  332.813779] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  333.132841] smpboot: CPU 4 is now offline
[  333.251850] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  333.421878] smpboot: CPU 5 is now offline
[  333.540765] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  333.712765] smpboot: CPU 5 is now offline
[  333.835840] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  334.008730] smpboot: CPU 2 is now offline
[  334.031866] smpboot: CPU 3 is now offline
[  334.042881] smpboot: CPU 4 is now offline
[  334.050747] smpboot: CPU 5 is now offline
[  334.260837] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  334.277954] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  334.295816] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  334.312863] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  334.632874] smpboot: CPU 3 is now offline
[  334.747836] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  334.920697] smpboot: CPU 2 is now offline
[  334.931532] smpboot: CPU 3 is now offline
[  334.941564] smpboot: CPU 4 is now offline
[  334.948602] smpboot: CPU 5 is now offline
[  335.157746] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  335.177854] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  335.201796] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  335.218860] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  335.543182] smpboot: CPU 4 is now offline
[  335.657862] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  335.832999] smpboot: CPU 5 is now offline
[  335.946824] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  336.119024] smpboot: CPU 4 is now offline
[  336.233787] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  336.403915] smpboot: CPU 3 is now offline
[  336.523796] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  336.701262] smpboot: CPU 3 is now offline
[  336.818773] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  336.989874] smpboot: CPU 2 is now offline
[  337.111802] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  337.281022] smpboot: CPU 3 is now offline
[  337.400777] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  337.574859] smpboot: CPU 3 is now offline
[  337.693791] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  337.866051] smpboot: CPU 3 is now offline
[  337.979892] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  338.151999] smpboot: CPU 2 is now offline
[  338.162786] smpboot: CPU 3 is now offline
[  338.192787] smpboot: CPU 4 is now offline
[  338.200686] smpboot: CPU 5 is now offline
[  338.411790] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  338.433873] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  338.453861] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  338.471869] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  338.792997] smpboot: CPU 2 is now offline
[  338.906822] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  339.084168] smpboot: CPU 2 is now offline
[  339.098012] smpboot: CPU 3 is now offline
[  339.110992] smpboot: CPU 4 is now offline
[  339.117715] smpboot: CPU 5 is now offline
[  339.326823] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  339.347842] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  339.365838] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  339.387785] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  339.710993] smpboot: CPU 4 is now offline
[  339.830785] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  339.999812] smpboot: CPU 2 is now offline
[  340.010819] smpboot: CPU 3 is now offline
[  340.021774] smpboot: CPU 4 is now offline
[  340.028744] smpboot: CPU 5 is now offline
[  340.238871] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  340.257886] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  340.277881] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  340.297860] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  340.619723] smpboot: CPU 2 is now offline
[  340.737827] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  340.906825] smpboot: CPU 3 is now offline
[  341.026881] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  341.195849] smpboot: CPU 2 is now offline
[  341.308794] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  341.484713] smpboot: CPU 2 is now offline
[  341.496772] smpboot: CPU 3 is now offline
[  341.508766] smpboot: CPU 4 is now offline
[  341.516661] smpboot: CPU 5 is now offline
[  341.724823] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  341.742870] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  341.761819] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  341.783777] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  342.106237] smpboot: CPU 4 is now offline
[  342.226876] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  342.400964] smpboot: CPU 5 is now offline
[  342.513796] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  342.683686] smpboot: CPU 2 is now offline
[  342.806831] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  342.977768] smpboot: CPU 2 is now offline
[  342.989859] smpboot: CPU 3 is now offline
[  343.003836] smpboot: CPU 4 is now offline
[  343.011712] smpboot: CPU 5 is now offline
[  343.222842] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  343.246837] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  343.278853] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  343.300856] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  343.628005] smpboot: CPU 5 is now offline
[  343.741848] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  343.916844] smpboot: CPU 2 is now offline
[  343.930807] smpboot: CPU 3 is now offline
[  343.941718] smpboot: CPU 4 is now offline
[  343.949653] smpboot: CPU 5 is now offline
[  344.157823] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  344.176804] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  344.197768] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  344.221783] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  344.546062] smpboot: CPU 5 is now offline
[  344.659814] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  344.831822] smpboot: CPU 2 is now offline
[  344.842589] smpboot: CPU 3 is now offline
[  344.852662] smpboot: CPU 4 is now offline
[  344.860694] smpboot: CPU 5 is now offline
[  345.071867] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  345.088791] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  345.107874] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  345.128842] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  345.450950] smpboot: CPU 5 is now offline
[  345.573820] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  345.745938] smpboot: CPU 2 is now offline
[  345.862752] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  346.034895] smpboot: CPU 2 is now offline
[  346.046886] smpboot: CPU 3 is now offline
[  346.058712] smpboot: CPU 4 is now offline
[  346.065652] smpboot: CPU 5 is now offline
[  346.274873] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  346.289868] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  346.307857] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  346.325750] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  346.647722] smpboot: CPU 4 is now offline
[  346.761872] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  346.937723] smpboot: CPU 2 is now offline
[  347.059863] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  347.236889] smpboot: CPU 4 is now offline
[  347.357880] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  347.529929] smpboot: CPU 4 is now offline
[  347.648873] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  347.818875] smpboot: CPU 5 is now offline
[  347.936847] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  348.106890] smpboot: CPU 2 is now offline
[  348.118971] smpboot: CPU 3 is now offline
[  348.131884] smpboot: CPU 4 is now offline
[  348.138715] smpboot: CPU 5 is now offline
[  348.349849] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  348.401822] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  348.419850] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  348.437797] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  348.765982] smpboot: CPU 4 is now offline
[  348.885870] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  349.054824] smpboot: CPU 5 is now offline
[  349.171865] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  349.344916] smpboot: CPU 2 is now offline
[  349.355767] smpboot: CPU 3 is now offline
[  349.367884] smpboot: CPU 4 is now offline
[  349.375665] smpboot: CPU 5 is now offline
[  349.584796] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  349.601795] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  349.620821] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  349.638863] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  352.426555] smpboot: CPU 3 is now offline
[  352.542869] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  352.714946] smpboot: CPU 2 is now offline
[  352.728841] smpboot: CPU 3 is now offline
[  352.740616] smpboot: CPU 4 is now offline
[  352.748680] smpboot: CPU 5 is now offline
[  352.958843] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  352.978851] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  352.998821] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  353.016863] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  353.337852] smpboot: CPU 3 is now offline
[  353.452814] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  353.656081] smpboot: CPU 2 is now offline
[  353.667935] smpboot: CPU 3 is now offline
[  353.679945] smpboot: CPU 4 is now offline
[  353.687963] smpboot: CPU 5 is now offline
[  353.897823] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  353.917826] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  353.941826] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  353.960787] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  354.280820] smpboot: CPU 4 is now offline
[  354.398838] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  354.568013] smpboot: CPU 2 is now offline
[  354.578827] smpboot: CPU 3 is now offline
[  354.590868] smpboot: CPU 4 is now offline
[  354.597802] smpboot: CPU 5 is now offline
[  354.809884] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  354.826873] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  354.850835] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  354.868850] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  355.189776] smpboot: CPU 3 is now offline
[  355.305845] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  355.475234] smpboot: CPU 4 is now offline
[  355.589779] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  355.763658] smpboot: CPU 2 is now offline
[  355.772846] smpboot: CPU 3 is now offline
[  355.784754] smpboot: CPU 4 is now offline
[  355.791675] smpboot: CPU 5 is now offline
[  356.000817] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  356.018865] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  356.035866] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  356.056910] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  356.382914] smpboot: CPU 3 is now offline
[  356.499894] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  356.678774] smpboot: CPU 2 is now offline
[  356.690744] smpboot: CPU 3 is now offline
[  356.704658] smpboot: CPU 4 is now offline
[  356.712669] smpboot: CPU 5 is now offline
[  356.920784] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  356.938876] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  356.958854] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  356.977829] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  357.302876] smpboot: CPU 3 is now offline
[  357.422862] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  357.596036] smpboot: CPU 5 is now offline
[  357.715786] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  357.889664] smpboot: CPU 2 is now offline
[  358.011930] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  358.185919] smpboot: CPU 2 is now offline
[  358.199908] smpboot: CPU 3 is now offline
[  358.210668] smpboot: CPU 4 is now offline
[  358.218786] smpboot: CPU 5 is now offline
[  358.428849] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  358.451859] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  358.472833] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  358.528841] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  358.849005] smpboot: CPU 2 is now offline
[  358.968826] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  359.140773] smpboot: CPU 5 is now offline
[  359.259820] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  359.437638] smpboot: CPU 4 is now offline
[  359.550866] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  359.725932] smpboot: CPU 2 is now offline
[  359.738929] smpboot: CPU 3 is now offline
[  359.749865] smpboot: CPU 4 is now offline
[  359.757829] smpboot: CPU 5 is now offline
[  359.967796] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  359.985815] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  360.005820] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  360.025803] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  360.352963] smpboot: CPU 4 is now offline
[  360.475842] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  360.649910] smpboot: CPU 3 is now offline
[  360.768833] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  360.940976] smpboot: CPU 2 is now offline
[  360.952909] smpboot: CPU 3 is now offline
[  360.971876] smpboot: CPU 4 is now offline
[  360.982953] smpboot: CPU 5 is now offline
[  361.192817] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  361.211857] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  361.229853] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  361.247827] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  361.570648] smpboot: CPU 2 is now offline
[  361.685802] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  361.856895] smpboot: CPU 2 is now offline
[  361.866606] smpboot: CPU 3 is now offline
[  361.877451] smpboot: CPU 4 is now offline
[  361.884694] smpboot: CPU 5 is now offline
[  362.094859] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  362.117827] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  362.135852] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  362.152818] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  362.476058] smpboot: CPU 4 is now offline
[  362.597753] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  362.766954] smpboot: CPU 5 is now offline
[  362.887848] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  363.057789] smpboot: CPU 2 is now offline
[  363.077720] smpboot: CPU 3 is now offline
[  363.089763] smpboot: CPU 4 is now offline
[  363.098628] smpboot: CPU 5 is now offline
[  363.306757] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  363.324851] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  363.342847] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  363.360843] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  363.682960] smpboot: CPU 5 is now offline
[  363.799852] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  363.974937] smpboot: CPU 2 is now offline
[  363.985782] smpboot: CPU 3 is now offline
[  363.997778] smpboot: CPU 4 is now offline
[  364.005804] smpboot: CPU 5 is now offline
[  364.215836] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  364.233769] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  364.258796] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  364.276856] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  364.601633] smpboot: CPU 2 is now offline
[  364.722754] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  364.891819] smpboot: CPU 3 is now offline
[  365.011835] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  365.185851] smpboot: CPU 5 is now offline
[  365.306837] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  365.481922] smpboot: CPU 2 is now offline
[  365.494594] smpboot: CPU 3 is now offline
[  365.502719] smpboot: CPU 4 is now offline
[  365.510724] smpboot: CPU 5 is now offline
[  365.721803] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  365.745818] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  365.765779] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  365.787812] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  366.107972] smpboot: CPU 4 is now offline
[  366.228793] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  366.398864] smpboot: CPU 3 is now offline
[  366.518768] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  366.688852] smpboot: CPU 2 is now offline
[  366.807784] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  366.981886] smpboot: CPU 4 is now offline
[  367.095801] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  367.271902] smpboot: CPU 2 is now offline
[  367.283589] smpboot: CPU 3 is now offline
[  367.293783] smpboot: CPU 4 is now offline
[  367.301579] smpboot: CPU 5 is now offline
[  367.512849] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  367.527834] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  367.549825] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  367.570825] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  367.898234] smpboot: CPU 4 is now offline
[  368.016808] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  368.185715] smpboot: CPU 5 is now offline
[  368.305804] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  368.478832] smpboot: CPU 5 is now offline
[  368.592831] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  368.767675] smpboot: CPU 2 is now offline
[  368.882816] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  369.056845] smpboot: CPU 3 is now offline
[  369.177768] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  369.347769] smpboot: CPU 2 is now offline
[  369.371631] smpboot: CPU 3 is now offline
[  369.383755] smpboot: CPU 4 is now offline
[  369.391761] smpboot: CPU 5 is now offline
[  369.600770] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  369.615814] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  369.633766] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  369.653777] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  369.972882] smpboot: CPU 3 is now offline
[  370.092790] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  370.262689] smpboot: CPU 3 is now offline
[  370.381876] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  370.554768] smpboot: CPU 4 is now offline
[  370.668755] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  370.843792] smpboot: CPU 4 is now offline
[  370.959830] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  371.129855] smpboot: CPU 4 is now offline
[  371.248771] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  371.424911] smpboot: CPU 2 is now offline
[  371.436292] smpboot: CPU 3 is now offline
[  371.448754] smpboot: CPU 4 is now offline
[  371.468056] smpboot: CPU 5 is now offline
[  371.677763] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  371.699828] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  371.719804] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  371.738815] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  372.058818] smpboot: CPU 2 is now offline
[  372.177847] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  372.354832] smpboot: CPU 2 is now offline
[  372.367722] smpboot: CPU 3 is now offline
[  372.380760] smpboot: CPU 4 is now offline
[  372.387713] smpboot: CPU 5 is now offline
[  372.597755] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  372.619765] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  372.640803] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  372.658800] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  372.978669] smpboot: CPU 3 is now offline
[  373.097860] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  373.273993] smpboot: CPU 2 is now offline
[  373.287460] smpboot: CPU 3 is now offline
[  373.297622] smpboot: CPU 4 is now offline
[  373.306485] smpboot: CPU 5 is now offline
[  373.515756] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  373.539783] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  373.558802] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  373.576812] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  373.899798] smpboot: CPU 2 is now offline
[  374.018752] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  374.190832] smpboot: CPU 4 is now offline
[  374.311768] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  374.480856] smpboot: CPU 2 is now offline
[  374.600856] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  374.769714] smpboot: CPU 4 is now offline
[  374.883803] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  375.056719] smpboot: CPU 3 is now offline
[  375.173749] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  375.348614] smpboot: CPU 5 is now offline
[  375.467824] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  375.649876] smpboot: CPU 2 is now offline
[  375.664810] smpboot: CPU 3 is now offline
[  375.678835] smpboot: CPU 4 is now offline
[  375.687588] smpboot: CPU 5 is now offline
[  375.895756] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  375.913796] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  375.931748] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  375.951788] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  376.275818] smpboot: CPU 5 is now offline
[  376.395778] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  376.565024] smpboot: CPU 5 is now offline
[  376.683785] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  376.853846] smpboot: CPU 2 is now offline
[  376.972756] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  377.153842] smpboot: CPU 2 is now offline
[  377.168834] smpboot: CPU 3 is now offline
[  377.182541] smpboot: CPU 4 is now offline
[  377.189729] smpboot: CPU 5 is now offline
[  377.399751] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  377.418793] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  377.437744] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  377.457771] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  377.778793] smpboot: CPU 5 is now offline
[  377.897844] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  378.067933] smpboot: CPU 2 is now offline
[  378.186759] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  378.359838] smpboot: CPU 2 is now offline
[  378.477748] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  378.650841] smpboot: CPU 2 is now offline
[  378.662856] smpboot: CPU 3 is now offline
[  378.677805] smpboot: CPU 4 is now offline
[  378.689804] smpboot: CPU 5 is now offline
[  378.900802] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  378.918803] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  378.938751] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  378.963752] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  379.287382] smpboot: CPU 4 is now offline
[  379.400755] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  379.571772] smpboot: CPU 4 is now offline
[  379.691804] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  379.867798] smpboot: CPU 4 is now offline
[  379.989751] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  380.164289] smpboot: CPU 2 is now offline
[  380.179887] smpboot: CPU 3 is now offline
[  380.190818] smpboot: CPU 4 is now offline
[  380.199814] smpboot: CPU 5 is now offline
[  380.410754] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  380.428864] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  380.457778] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  380.476799] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  380.828623] smpboot: CPU 2 is now offline
[  380.950804] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  381.119657] smpboot: CPU 2 is now offline
[  381.129684] smpboot: CPU 3 is now offline
[  381.140525] smpboot: CPU 4 is now offline
[  381.151807] smpboot: CPU 5 is now offline
[  381.360749] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  381.379749] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  381.397781] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  381.414799] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  381.733007] smpboot: CPU 2 is now offline
[  381.846824] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  382.015734] smpboot: CPU 2 is now offline
[  382.026582] smpboot: CPU 3 is now offline
[  382.036712] smpboot: CPU 4 is now offline
[  382.044404] smpboot: CPU 5 is now offline
[  382.253747] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  382.272758] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  382.292798] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  382.312789] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  382.633805] smpboot: CPU 4 is now offline
[  382.756763] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  382.927826] smpboot: CPU 3 is now offline
[  383.042760] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  383.220835] smpboot: CPU 4 is now offline
[  383.334807] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  383.504051] smpboot: CPU 3 is now offline
[  383.620784] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  383.794856] smpboot: CPU 3 is now offline
[  383.908759] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  384.078881] smpboot: CPU 2 is now offline
[  384.092787] smpboot: CPU 3 is now offline
[  384.107778] smpboot: CPU 4 is now offline
[  384.114621] smpboot: CPU 5 is now offline
[  384.325758] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  384.350753] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  384.372752] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  384.393830] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  384.714797] smpboot: CPU 4 is now offline
[  384.830761] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  385.008784] smpboot: CPU 3 is now offline
[  385.126809] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  385.301722] smpboot: CPU 3 is now offline
[  385.426755] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  385.598767] smpboot: CPU 2 is now offline
[  385.610724] smpboot: CPU 3 is now offline
[  385.639716] smpboot: CPU 4 is now offline
[  385.647598] smpboot: CPU 5 is now offline
[  385.856752] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  385.874746] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  385.898761] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  385.918793] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  386.252806] smpboot: CPU 5 is now offline
[  386.374802] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  386.550918] smpboot: CPU 4 is now offline
[  386.669751] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  386.840757] smpboot: CPU 5 is now offline
[  386.957855] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  387.132817] smpboot: CPU 2 is now offline
[  387.143716] smpboot: CPU 3 is now offline
[  387.154697] smpboot: CPU 4 is now offline
[  387.170524] smpboot: CPU 5 is now offline
[  387.380748] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  387.399790] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  387.418800] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  387.437793] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  387.756806] smpboot: CPU 5 is now offline
[  387.875799] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  388.049785] smpboot: CPU 2 is now offline
[  388.062690] smpboot: CPU 3 is now offline
[  388.074652] smpboot: CPU 4 is now offline
[  388.083680] smpboot: CPU 5 is now offline
[  388.294746] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  388.315749] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  388.333791] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  388.352747] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  388.671745] smpboot: CPU 2 is now offline
[  388.784746] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  388.956784] smpboot: CPU 2 is now offline
[  389.069749] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  389.238917] smpboot: CPU 3 is now offline
[  389.352755] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  389.526744] smpboot: CPU 4 is now offline
[  389.645797] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  389.816681] smpboot: CPU 2 is now offline
[  389.826684] smpboot: CPU 3 is now offline
[  389.836664] smpboot: CPU 4 is now offline
[  389.843648] smpboot: CPU 5 is now offline
[  390.052792] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  390.069795] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  390.090815] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  390.111749] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  390.433764] smpboot: CPU 2 is now offline
[  390.548751] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  390.722736] smpboot: CPU 4 is now offline
[  390.843745] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  391.012808] smpboot: CPU 2 is now offline
[  391.139833] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  391.308833] smpboot: CPU 2 is now offline
[  391.422806] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  391.593731] smpboot: CPU 2 is now offline
[  391.603745] smpboot: CPU 3 is now offline
[  391.616587] smpboot: CPU 4 is now offline
[  391.622682] smpboot: CPU 5 is now offline
[  391.833751] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  391.853796] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  391.874788] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  391.894800] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  392.215778] smpboot: CPU 4 is now offline
[  392.334798] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  392.503908] smpboot: CPU 2 is now offline
[  392.516739] smpboot: CPU 3 is now offline
[  392.528670] smpboot: CPU 4 is now offline
[  392.536681] smpboot: CPU 5 is now offline
[  392.744797] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  392.760783] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  392.778747] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  392.796749] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  393.115743] smpboot: CPU 2 is now offline
[  393.228763] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  393.402646] smpboot: CPU 4 is now offline
[  393.515754] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  393.687775] smpboot: CPU 3 is now offline
[  393.806763] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  393.977869] smpboot: CPU 5 is now offline
[  394.096799] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  394.270865] smpboot: CPU 2 is now offline
[  394.282519] smpboot: CPU 3 is now offline
[  394.298723] smpboot: CPU 4 is now offline
[  394.306674] smpboot: CPU 5 is now offline
[  394.516755] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  394.536754] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  394.559762] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  394.582792] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  394.901750] smpboot: CPU 5 is now offline
[  395.015805] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  395.194814] smpboot: CPU 5 is now offline
[  395.312759] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  395.485753] smpboot: CPU 2 is now offline
[  395.498921] smpboot: CPU 3 is now offline
[  395.512742] smpboot: CPU 4 is now offline
[  395.521695] smpboot: CPU 5 is now offline
[  395.732776] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  395.753785] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  395.773782] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  395.794793] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  396.114736] smpboot: CPU 5 is now offline
[  396.227755] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  396.402802] smpboot: CPU 2 is now offline
[  396.517747] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  396.696727] smpboot: CPU 5 is now offline
[  396.816794] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  396.989794] smpboot: CPU 2 is now offline
[  397.105798] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  397.274804] smpboot: CPU 3 is now offline
[  397.398751] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  400.278183] smpboot: CPU 2 is now offline
[  400.396796] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  400.565738] smpboot: CPU 4 is now offline
[  400.682771] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  400.852715] smpboot: CPU 2 is now offline
[  400.866059] smpboot: CPU 3 is now offline
[  400.876659] smpboot: CPU 4 is now offline
[  400.885699] smpboot: CPU 5 is now offline
[  401.094762] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  401.112756] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  401.131790] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  401.149795] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  401.468778] smpboot: CPU 4 is now offline
[  401.584048] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  401.753808] smpboot: CPU 2 is now offline
[  401.873754] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  402.046677] smpboot: CPU 4 is now offline
[  402.162759] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  402.336688] smpboot: CPU 2 is now offline
[  402.347709] smpboot: CPU 3 is now offline
[  402.360701] smpboot: CPU 4 is now offline
[  402.368666] smpboot: CPU 5 is now offline
[  402.578748] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  402.597793] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  402.617806] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  402.636789] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  402.962734] smpboot: CPU 2 is now offline
[  403.078750] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  403.247824] smpboot: CPU 2 is now offline
[  403.258682] smpboot: CPU 3 is now offline
[  403.268642] smpboot: CPU 4 is now offline
[  403.275599] smpboot: CPU 5 is now offline
[  403.484773] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  403.502849] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  403.525745] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  403.544786] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  403.868962] smpboot: CPU 2 is now offline
[  403.986761] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  404.160728] smpboot: CPU 2 is now offline
[  404.205675] smpboot: CPU 3 is now offline
[  404.225658] smpboot: CPU 4 is now offline
[  404.234631] smpboot: CPU 5 is now offline
[  404.443745] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  404.464798] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  404.484792] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  404.502786] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  404.823674] smpboot: CPU 4 is now offline
[  404.937799] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  405.108801] smpboot: CPU 3 is now offline
[  405.227797] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  405.402663] smpboot: CPU 2 is now offline
[  405.414700] smpboot: CPU 3 is now offline
[  405.425659] smpboot: CPU 4 is now offline
[  405.436626] smpboot: CPU 5 is now offline
[  405.644762] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  405.660769] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  405.679767] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  405.703811] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  406.027730] smpboot: CPU 2 is now offline
[  406.140747] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  406.311737] smpboot: CPU 2 is now offline
[  406.322829] smpboot: CPU 3 is now offline
[  406.338962] smpboot: CPU 4 is now offline
[  406.345607] smpboot: CPU 5 is now offline
[  406.553776] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  406.575770] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  406.593765] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  406.612766] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  406.936890] smpboot: CPU 3 is now offline
[  407.052785] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  407.222811] smpboot: CPU 4 is now offline
[  407.347864] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  407.516726] smpboot: CPU 3 is now offline
[  407.635821] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  407.810657] smpboot: CPU 5 is now offline
[  407.922815] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  408.102758] smpboot: CPU 4 is now offline
[  408.230750] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  408.405546] smpboot: CPU 3 is now offline
[  408.519791] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  408.695688] smpboot: CPU 2 is now offline
[  408.708680] smpboot: CPU 3 is now offline
[  408.718742] smpboot: CPU 4 is now offline
[  408.726816] smpboot: CPU 5 is now offline
[  408.936794] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  408.952845] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  408.971824] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  408.993858] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  409.312744] smpboot: CPU 4 is now offline
[  409.462823] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  409.633733] smpboot: CPU 5 is now offline
[  409.746784] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  409.918752] smpboot: CPU 2 is now offline
[  410.033749] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  410.206989] smpboot: CPU 4 is now offline
[  410.321803] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  410.496805] smpboot: CPU 3 is now offline
[  410.612839] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  410.783683] smpboot: CPU 2 is now offline
[  410.793655] smpboot: CPU 3 is now offline
[  410.807617] smpboot: CPU 4 is now offline
[  410.815549] smpboot: CPU 5 is now offline
[  411.025773] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  411.044854] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  411.064848] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  411.083860] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  411.402952] smpboot: CPU 2 is now offline
[  411.521787] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  411.695520] smpboot: CPU 5 is now offline
[  411.808809] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  411.987659] smpboot: CPU 3 is now offline
[  412.106777] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  412.277854] smpboot: CPU 2 is now offline
[  412.288679] smpboot: CPU 3 is now offline
[  412.301892] smpboot: CPU 4 is now offline
[  412.309675] smpboot: CPU 5 is now offline
[  412.522808] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  412.544831] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  412.562809] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  412.584806] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  412.906809] smpboot: CPU 3 is now offline
[  413.027855] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  413.199821] smpboot: CPU 3 is now offline
[  413.319860] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  413.491699] smpboot: CPU 2 is now offline
[  413.605766] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  413.785730] smpboot: CPU 2 is now offline
[  413.798669] smpboot: CPU 3 is now offline
[  413.808676] smpboot: CPU 4 is now offline
[  413.816645] smpboot: CPU 5 is now offline
[  414.025811] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  414.047869] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  414.069809] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  414.087799] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  414.409656] smpboot: CPU 2 is now offline
[  414.556842] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  414.725684] smpboot: CPU 4 is now offline
[  414.845824] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  415.018650] smpboot: CPU 2 is now offline
[  415.028647] smpboot: CPU 3 is now offline
[  415.041618] smpboot: CPU 4 is now offline
[  415.048629] smpboot: CPU 5 is now offline
[  415.256807] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  415.275847] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  415.297837] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  415.318849] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  415.646367] smpboot: CPU 5 is now offline
[  415.761807] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  415.935729] smpboot: CPU 3 is now offline
[  416.055857] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  416.224813] smpboot: CPU 3 is now offline
[  416.342824] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  416.512041] smpboot: CPU 2 is now offline
[  416.522776] smpboot: CPU 3 is now offline
[  416.534850] smpboot: CPU 4 is now offline
[  416.541610] smpboot: CPU 5 is now offline
[  416.752792] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  416.770754] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  416.791812] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  416.811818] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  417.131677] smpboot: CPU 4 is now offline
[  417.251790] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  417.424641] smpboot: CPU 5 is now offline
[  417.537811] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  417.709835] smpboot: CPU 4 is now offline
[  417.831826] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  418.010665] smpboot: CPU 4 is now offline
[  418.123805] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  418.294903] smpboot: CPU 2 is now offline
[  418.414867] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  418.591718] smpboot: CPU 4 is now offline
[  418.711863] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  418.886866] smpboot: CPU 2 is now offline
[  418.900610] smpboot: CPU 3 is now offline
[  418.911675] smpboot: CPU 4 is now offline
[  418.918651] smpboot: CPU 5 is now offline
[  419.126782] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  419.147815] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  419.167829] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  419.188770] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  419.513602] smpboot: CPU 2 is now offline
[  419.630842] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  419.806585] smpboot: CPU 4 is now offline
[  419.933872] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  420.102837] smpboot: CPU 2 is now offline
[  420.115113] smpboot: CPU 3 is now offline
[  420.134860] smpboot: CPU 4 is now offline
[  420.142810] smpboot: CPU 5 is now offline
[  420.352822] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  420.370842] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  420.390843] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  420.410844] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  420.731612] smpboot: CPU 5 is now offline
[  420.846863] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  421.017805] smpboot: CPU 2 is now offline
[  421.027632] smpboot: CPU 3 is now offline
[  421.037621] smpboot: CPU 4 is now offline
[  421.045582] smpboot: CPU 5 is now offline
[  421.254753] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  421.276827] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  421.295856] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  421.313803] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  421.634721] smpboot: CPU 5 is now offline
[  421.754797] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  421.927630] smpboot: CPU 5 is now offline
[  422.041808] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  422.213872] smpboot: CPU 2 is now offline
[  422.238642] smpboot: CPU 3 is now offline
[  422.249667] smpboot: CPU 4 is now offline
[  422.258626] smpboot: CPU 5 is now offline
[  422.467857] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  422.486853] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  422.505797] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  422.524811] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  422.843727] smpboot: CPU 3 is now offline
[  422.963806] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  423.136642] smpboot: CPU 2 is now offline
[  423.148591] smpboot: CPU 3 is now offline
[  423.163565] smpboot: CPU 4 is now offline
[  423.172659] smpboot: CPU 5 is now offline
[  423.382757] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  423.400829] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  423.418769] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  423.437770] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  423.761897] smpboot: CPU 4 is now offline
[  423.875808] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  424.047022] smpboot: CPU 4 is now offline
[  424.165806] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  424.344946] smpboot: CPU 5 is now offline
[  424.458808] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  424.632846] smpboot: CPU 3 is now offline
[  424.780799] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  424.956762] smpboot: CPU 2 is now offline
[  425.073748] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  425.242767] smpboot: CPU 2 is now offline
[  425.254630] smpboot: CPU 3 is now offline
[  425.266581] smpboot: CPU 4 is now offline
[  425.273586] smpboot: CPU 5 is now offline
[  425.481815] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  425.505862] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  425.522861] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  425.541872] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  425.861806] smpboot: CPU 4 is now offline
[  425.977859] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  426.146932] smpboot: CPU 2 is now offline
[  426.265776] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  426.438637] smpboot: CPU 3 is now offline
[  426.552809] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  426.727919] smpboot: CPU 2 is now offline
[  426.847856] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  427.029767] smpboot: CPU 5 is now offline
[  427.145769] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  427.318586] smpboot: CPU 4 is now offline
[  427.438806] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  427.610577] smpboot: CPU 2 is now offline
[  427.622638] smpboot: CPU 3 is now offline
[  427.635573] smpboot: CPU 4 is now offline
[  427.650794] smpboot: CPU 5 is now offline
[  427.859756] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  427.877826] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  427.899779] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  427.918810] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  428.242611] smpboot: CPU 2 is now offline
[  428.357808] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  428.528563] smpboot: CPU 5 is now offline
[  428.644826] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  428.818641] smpboot: CPU 2 is now offline
[  428.831787] smpboot: CPU 3 is now offline
[  428.844655] smpboot: CPU 4 is now offline
[  428.852768] smpboot: CPU 5 is now offline
[  429.062817] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  429.079809] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  429.102869] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  429.125809] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  429.450849] smpboot: CPU 2 is now offline
[  429.569799] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  429.744552] smpboot: CPU 2 is now offline
[  429.865811] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  430.040816] smpboot: CPU 3 is now offline
[  430.157791] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  430.331583] smpboot: CPU 2 is now offline
[  430.343597] smpboot: CPU 3 is now offline
[  430.353800] smpboot: CPU 4 is now offline
[  430.371700] smpboot: CPU 5 is now offline
[  430.579768] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  430.597817] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  430.615817] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  430.636813] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  430.962283] smpboot: CPU 2 is now offline
[  431.081757] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  431.252920] smpboot: CPU 2 is now offline
[  431.374860] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  431.549563] smpboot: CPU 3 is now offline
[  431.664816] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  431.835826] smpboot: CPU 4 is now offline
[  431.952872] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  432.126759] smpboot: CPU 5 is now offline
[  432.244838] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  432.419790] smpboot: CPU 4 is now offline
[  432.533825] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  432.707554] smpboot: CPU 2 is now offline
[  432.828815] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  433.001548] smpboot: CPU 2 is now offline
[  433.121867] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  433.293522] smpboot: CPU 5 is now offline
[  433.413830] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  433.588550] smpboot: CPU 2 is now offline
[  433.596673] smpboot: CPU 3 is now offline
[  433.612734] smpboot: CPU 4 is now offline
[  433.621625] smpboot: CPU 5 is now offline
[  433.832760] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  433.852782] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  433.872853] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  433.890815] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  434.214692] smpboot: CPU 5 is now offline
[  434.329755] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  434.498790] smpboot: CPU 2 is now offline
[  434.610850] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  434.781732] smpboot: CPU 5 is now offline
[  434.898804] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  435.068064] smpboot: CPU 2 is now offline
[  435.079662] smpboot: CPU 3 is now offline
[  435.088729] smpboot: CPU 4 is now offline
[  435.096520] smpboot: CPU 5 is now offline
[  435.305820] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  435.322780] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  435.340843] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  435.359773] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  435.683858] smpboot: CPU 3 is now offline
[  435.800866] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  435.975787] smpboot: CPU 3 is now offline
[  436.088865] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  436.265600] smpboot: CPU 3 is now offline
[  436.380813] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  436.551986] smpboot: CPU 2 is now offline
[  436.564635] smpboot: CPU 3 is now offline
[  436.574668] smpboot: CPU 4 is now offline
[  436.582498] smpboot: CPU 5 is now offline
[  436.792866] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  436.808863] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  436.832793] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  436.863832] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  437.186539] smpboot: CPU 4 is now offline
[  437.301851] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  437.474944] smpboot: CPU 2 is now offline
[  437.486750] smpboot: CPU 3 is now offline
[  437.506757] smpboot: CPU 4 is now offline
[  437.514755] smpboot: CPU 5 is now offline
[  437.725820] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  437.780848] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  437.800862] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  437.819852] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  438.144589] smpboot: CPU 3 is now offline
[  438.259812] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  438.430394] smpboot: CPU 2 is now offline
[  438.443506] smpboot: CPU 3 is now offline
[  438.454619] smpboot: CPU 4 is now offline
[  438.462711] smpboot: CPU 5 is now offline
[  438.671816] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  438.689909] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  438.709875] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  438.729861] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  439.049790] smpboot: CPU 3 is now offline
[  439.172832] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  439.349595] smpboot: CPU 4 is now offline
[  439.463815] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  439.636507] smpboot: CPU 4 is now offline
[  439.751839] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  439.929514] smpboot: CPU 2 is now offline
[  439.940732] smpboot: CPU 3 is now offline
[  439.951561] smpboot: CPU 4 is now offline
[  439.957491] smpboot: CPU 5 is now offline
[  440.166814] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  440.184831] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  440.202848] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  440.223810] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  440.543342] smpboot: CPU 2 is now offline
[  440.657793] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  440.834604] smpboot: CPU 5 is now offline
[  440.947771] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  441.116810] smpboot: CPU 2 is now offline
[  441.125694] smpboot: CPU 3 is now offline
[  441.134874] smpboot: CPU 4 is now offline
[  441.142543] smpboot: CPU 5 is now offline
[  441.354787] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  441.371806] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  441.392791] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  441.412841] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  441.733782] smpboot: CPU 4 is now offline
[  441.852789] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  442.028799] smpboot: CPU 4 is now offline
[  442.144801] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  442.316748] smpboot: CPU 2 is now offline
[  442.329870] smpboot: CPU 3 is now offline
[  442.342757] smpboot: CPU 4 is now offline
[  442.351688] smpboot: CPU 5 is now offline
[  442.562797] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  442.579839] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  442.600775] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  442.621817] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  442.943859] smpboot: CPU 4 is now offline
[  443.098776] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  443.267854] smpboot: CPU 5 is now offline
[  443.389864] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  443.568520] smpboot: CPU 2 is now offline
[  443.581526] smpboot: CPU 3 is now offline
[  443.591593] smpboot: CPU 4 is now offline
[  443.599721] smpboot: CPU 5 is now offline
[  443.808869] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  443.824813] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  443.844816] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  443.863799] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  444.197554] smpboot: CPU 5 is now offline
[  444.312834] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  446.122547] smpboot: CPU 4 is now offline
[  446.239797] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  446.417840] smpboot: CPU 2 is now offline
[  446.534804] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  446.705473] smpboot: CPU 2 is now offline
[  446.719494] smpboot: CPU 3 is now offline
[  446.729730] smpboot: CPU 4 is now offline
[  446.737718] smpboot: CPU 5 is now offline
[  446.946771] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  446.964775] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  446.983803] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  447.002819] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  447.322830] smpboot: CPU 3 is now offline
[  447.443761] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  447.613747] smpboot: CPU 4 is now offline
[  447.727810] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  447.901797] smpboot: CPU 2 is now offline
[  448.014872] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  448.227817] smpboot: CPU 5 is now offline
[  448.343855] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  448.516902] smpboot: CPU 2 is now offline
[  448.531786] smpboot: CPU 3 is now offline
[  448.543536] smpboot: CPU 4 is now offline
[  448.549463] smpboot: CPU 5 is now offline
[  448.758818] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  448.776872] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  448.797839] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  448.819867] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  449.144737] smpboot: CPU 3 is now offline
[  449.262777] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  449.437726] smpboot: CPU 5 is now offline
[  449.552861] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  449.722445] smpboot: CPU 4 is now offline
[  449.835759] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  450.007988] smpboot: CPU 2 is now offline
[  450.018808] smpboot: CPU 3 is now offline
[  450.030561] smpboot: CPU 4 is now offline
[  450.037639] smpboot: CPU 5 is now offline
[  450.246808] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  450.270888] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  450.292777] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  450.313813] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  450.636816] smpboot: CPU 2 is now offline
[  450.749818] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  450.919814] smpboot: CPU 2 is now offline
[  450.931617] smpboot: CPU 3 is now offline
[  450.940579] smpboot: CPU 4 is now offline
[  450.947666] smpboot: CPU 5 is now offline
[  451.158817] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  451.177863] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  451.202866] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  451.221864] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  451.542791] smpboot: CPU 4 is now offline
[  451.662863] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  451.834768] smpboot: CPU 4 is now offline
[  451.947833] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  452.120789] smpboot: CPU 3 is now offline
[  452.240868] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  452.412745] smpboot: CPU 2 is now offline
[  452.423727] smpboot: CPU 3 is now offline
[  452.435671] smpboot: CPU 4 is now offline
[  452.443623] smpboot: CPU 5 is now offline
[  452.653817] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  452.673866] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  452.691852] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  452.714851] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  453.035550] smpboot: CPU 4 is now offline
[  453.181824] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  453.353362] smpboot: CPU 2 is now offline
[  453.470801] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  453.644463] smpboot: CPU 3 is now offline
[  453.757790] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  453.934520] smpboot: CPU 2 is now offline
[  454.054799] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  454.226464] smpboot: CPU 2 is now offline
[  454.238429] smpboot: CPU 3 is now offline
[  454.250486] smpboot: CPU 4 is now offline
[  454.256681] smpboot: CPU 5 is now offline
[  454.465814] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  454.485863] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  454.504878] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  454.521867] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  454.852458] smpboot: CPU 2 is now offline
[  454.976766] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  455.150489] smpboot: CPU 4 is now offline
[  455.268817] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  455.440420] smpboot: CPU 4 is now offline
[  455.555871] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  455.731423] smpboot: CPU 4 is now offline
[  455.848799] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  456.021884] smpboot: CPU 2 is now offline
[  456.033686] smpboot: CPU 3 is now offline
[  456.046552] smpboot: CPU 4 is now offline
[  456.052454] smpboot: CPU 5 is now offline
[  456.260850] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  456.285812] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  456.306827] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  456.323819] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  456.646461] smpboot: CPU 5 is now offline
[  456.762761] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  456.948748] smpboot: CPU 2 is now offline
[  457.061821] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  457.234404] smpboot: CPU 4 is now offline
[  457.347764] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  457.523725] smpboot: CPU 2 is now offline
[  457.536700] smpboot: CPU 3 is now offline
[  457.546660] smpboot: CPU 4 is now offline
[  457.555654] smpboot: CPU 5 is now offline
[  457.764817] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  457.783781] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  457.808765] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  457.831789] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  458.160426] smpboot: CPU 4 is now offline
[  458.274814] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  458.452834] smpboot: CPU 2 is now offline
[  458.466610] smpboot: CPU 3 is now offline
[  458.477617] smpboot: CPU 4 is now offline
[  458.484492] smpboot: CPU 5 is now offline
[  458.694869] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  458.710820] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  458.728816] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  458.746811] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  459.072611] smpboot: CPU 3 is now offline
[  459.193843] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  459.366757] smpboot: CPU 3 is now offline
[  459.484815] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  459.657845] smpboot: CPU 2 is now offline
[  459.677745] smpboot: CPU 3 is now offline
[  459.690709] smpboot: CPU 4 is now offline
[  459.699642] smpboot: CPU 5 is now offline
[  459.908829] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  459.927801] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  459.946814] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  459.966817] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  460.285748] smpboot: CPU 5 is now offline
[  460.398853] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  460.567873] smpboot: CPU 2 is now offline
[  460.578599] smpboot: CPU 3 is now offline
[  460.589653] smpboot: CPU 4 is now offline
[  460.597525] smpboot: CPU 5 is now offline
[  460.806833] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  460.857869] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  460.877785] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  460.899812] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  461.221439] smpboot: CPU 5 is now offline
[  461.343854] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  461.515400] smpboot: CPU 2 is now offline
[  461.525814] smpboot: CPU 3 is now offline
[  461.538626] smpboot: CPU 4 is now offline
[  461.545620] smpboot: CPU 5 is now offline
[  461.755862] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  461.777841] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  461.797773] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  461.817859] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  462.143176] smpboot: CPU 2 is now offline
[  462.258916] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  462.427825] smpboot: CPU 5 is now offline
[  462.547819] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  462.720413] smpboot: CPU 2 is now offline
[  462.731634] smpboot: CPU 3 is now offline
[  462.743665] smpboot: CPU 4 is now offline
[  462.751658] smpboot: CPU 5 is now offline
[  462.959821] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  462.982863] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  463.004874] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  463.025804] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  463.352683] smpboot: CPU 3 is now offline
[  463.472842] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  463.651742] smpboot: CPU 4 is now offline
[  463.769816] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  463.940728] smpboot: CPU 2 is now offline
[  463.949591] smpboot: CPU 3 is now offline
[  463.960670] smpboot: CPU 4 is now offline
[  463.967474] smpboot: CPU 5 is now offline
[  464.175777] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  464.193763] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  464.215811] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  464.234802] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  464.553752] smpboot: CPU 2 is now offline
[  464.666801] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  464.838465] smpboot: CPU 2 is now offline
[  464.951804] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  465.126481] smpboot: CPU 3 is now offline
[  465.241803] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  465.417387] smpboot: CPU 3 is now offline
[  465.533807] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  465.705777] smpboot: CPU 5 is now offline
[  465.822801] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  466.024954] smpboot: CPU 5 is now offline
[  466.150830] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  466.328698] smpboot: CPU 3 is now offline
[  466.444820] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  466.619834] smpboot: CPU 4 is now offline
[  466.738751] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  466.913832] smpboot: CPU 4 is now offline
[  467.029790] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  467.207827] smpboot: CPU 5 is now offline
[  467.323820] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  467.492713] smpboot: CPU 2 is now offline
[  467.505735] smpboot: CPU 3 is now offline
[  467.518674] smpboot: CPU 4 is now offline
[  467.526688] smpboot: CPU 5 is now offline
[  467.735824] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  467.755869] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  467.773873] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  467.792794] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  468.113810] smpboot: CPU 3 is now offline
[  468.234762] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  468.404358] smpboot: CPU 5 is now offline
[  468.519860] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  468.698686] smpboot: CPU 3 is now offline
[  468.816812] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  468.989808] smpboot: CPU 2 is now offline
[  469.001716] smpboot: CPU 3 is now offline
[  469.012585] smpboot: CPU 4 is now offline
[  469.020717] smpboot: CPU 5 is now offline
[  469.229837] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  469.247784] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  469.265815] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  469.286834] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  469.614894] smpboot: CPU 3 is now offline
[  469.734818] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  469.908680] smpboot: CPU 5 is now offline
[  470.026824] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  470.196763] smpboot: CPU 4 is now offline
[  470.312831] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  470.486740] smpboot: CPU 4 is now offline
[  470.600819] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  470.775738] smpboot: CPU 5 is now offline
[  470.895873] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  471.098860] smpboot: CPU 2 is now offline
[  471.111623] smpboot: CPU 3 is now offline
[  471.121532] smpboot: CPU 4 is now offline
[  471.128442] smpboot: CPU 5 is now offline
[  471.336819] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  471.355896] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  471.384835] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  471.408860] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  471.729715] smpboot: CPU 4 is now offline
[  471.845815] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  472.031005] smpboot: CPU 2 is now offline
[  472.146830] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  472.321368] smpboot: CPU 2 is now offline
[  472.438908] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  472.616395] smpboot: CPU 5 is now offline
[  472.729816] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  472.905393] smpboot: CPU 2 is now offline
[  472.914646] smpboot: CPU 3 is now offline
[  472.925395] smpboot: CPU 4 is now offline
[  472.931552] smpboot: CPU 5 is now offline
[  473.142836] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  473.160756] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  473.177778] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  473.195820] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  473.521914] smpboot: CPU 5 is now offline
[  473.641822] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  473.820339] smpboot: CPU 4 is now offline
[  473.935815] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  474.121911] smpboot: CPU 4 is now offline
[  474.238808] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  474.415488] smpboot: CPU 2 is now offline
[  474.427390] smpboot: CPU 3 is now offline
[  474.437537] smpboot: CPU 4 is now offline
[  474.447321] smpboot: CPU 5 is now offline
[  474.656813] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  474.674815] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  474.696801] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  474.718819] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  475.046446] smpboot: CPU 5 is now offline
[  475.168867] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  475.346352] smpboot: CPU 2 is now offline
[  475.360424] smpboot: CPU 3 is now offline
[  475.374486] smpboot: CPU 4 is now offline
[  475.392376] smpboot: CPU 5 is now offline
[  475.601053] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  475.623832] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  475.641854] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  475.659860] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  475.983499] smpboot: CPU 3 is now offline
[  476.133839] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  476.306337] smpboot: CPU 5 is now offline
[  476.419813] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  476.592849] smpboot: CPU 2 is now offline
[  476.604861] smpboot: CPU 3 is now offline
[  476.617330] smpboot: CPU 4 is now offline
[  476.627338] smpboot: CPU 5 is now offline
[  476.835788] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  476.861935] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  476.882768] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  476.903822] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  477.228843] smpboot: CPU 5 is now offline
[  477.344793] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  477.521326] smpboot: CPU 5 is now offline
[  477.636804] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  477.809319] smpboot: CPU 3 is now offline
[  477.927818] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  478.096865] smpboot: CPU 2 is now offline
[  478.108734] smpboot: CPU 3 is now offline
[  478.118527] smpboot: CPU 4 is now offline
[  478.134607] smpboot: CPU 5 is now offline
[  478.344823] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  478.366814] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  478.385814] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  478.406790] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  478.731339] smpboot: CPU 5 is now offline
[  478.844791] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  479.016171] smpboot: CPU 5 is now offline
[  479.132818] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  479.310340] smpboot: CPU 2 is now offline
[  479.425818] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  479.600754] smpboot: CPU 2 is now offline
[  479.613053] smpboot: CPU 3 is now offline
[  479.624800] smpboot: CPU 4 is now offline
[  479.632563] smpboot: CPU 5 is now offline
[  479.842821] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  479.860819] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  479.882789] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  479.903856] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  480.227839] smpboot: CPU 4 is now offline
[  480.352782] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  480.524023] smpboot: CPU 4 is now offline
[  480.649820] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  480.824333] smpboot: CPU 2 is now offline
[  480.937867] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  481.109352] smpboot: CPU 2 is now offline
[  481.222820] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  481.396971] smpboot: CPU 2 is now offline
[  481.514821] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  481.688920] smpboot: CPU 2 is now offline
[  481.700802] smpboot: CPU 3 is now offline
[  481.711575] smpboot: CPU 4 is now offline
[  481.719617] smpboot: CPU 5 is now offline
[  481.930820] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  481.949828] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  481.967877] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  481.983865] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  482.311310] smpboot: CPU 5 is now offline
[  482.428863] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  482.598841] smpboot: CPU 2 is now offline
[  482.719831] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  482.892829] smpboot: CPU 2 is now offline
[  482.904566] smpboot: CPU 3 is now offline
[  482.914741] smpboot: CPU 4 is now offline
[  482.922657] smpboot: CPU 5 is now offline
[  483.134821] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  483.155874] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  483.180813] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  483.199814] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  483.518977] smpboot: CPU 3 is now offline
[  483.632801] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  483.804743] smpboot: CPU 5 is now offline
[  483.925824] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  484.101761] smpboot: CPU 2 is now offline
[  484.114558] smpboot: CPU 3 is now offline
[  484.124502] smpboot: CPU 4 is now offline
[  484.131580] smpboot: CPU 5 is now offline
[  484.340817] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  484.355806] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  484.373825] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  484.397836] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  484.723302] smpboot: CPU 3 is now offline
[  484.842802] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  485.022284] smpboot: CPU 4 is now offline
[  485.135738] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  485.312304] smpboot: CPU 3 is now offline
[  485.425811] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  485.597407] smpboot: CPU 5 is now offline
[  485.718831] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  485.900270] smpboot: CPU 2 is now offline
[  485.913267] smpboot: CPU 3 is now offline
[  485.923560] smpboot: CPU 4 is now offline
[  485.930613] smpboot: CPU 5 is now offline
[  486.140820] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  486.161759] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  486.181879] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  486.201819] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  486.526300] smpboot: CPU 2 is now offline
[  486.645795] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  486.818354] smpboot: CPU 2 is now offline
[  486.831357] smpboot: CPU 3 is now offline
[  486.844270] smpboot: CPU 4 is now offline
[  486.854268] smpboot: CPU 5 is now offline
[  487.064865] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  487.083823] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  487.102812] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  487.124858] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  487.448290] smpboot: CPU 4 is now offline
[  487.563865] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  487.734287] smpboot: CPU 3 is now offline
[  487.852791] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  488.029302] smpboot: CPU 2 is now offline
[  488.038879] smpboot: CPU 3 is now offline
[  488.051866] smpboot: CPU 4 is now offline
[  488.058626] smpboot: CPU 5 is now offline
[  488.269839] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  488.292766] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  488.313809] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  488.334798] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  488.664647] smpboot: CPU 5 is now offline
[  488.783779] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  488.956348] smpboot: CPU 2 is now offline
[  489.070757] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  489.241779] smpboot: CPU 5 is now offline
[  489.362862] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  489.541270] smpboot: CPU 5 is now offline
[  489.656887] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  489.830280] smpboot: CPU 2 is now offline
[  489.844247] smpboot: CPU 3 is now offline
[  489.863626] smpboot: CPU 4 is now offline
[  489.871818] smpboot: CPU 5 is now offline
[  490.082809] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  490.098810] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  490.124818] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  490.144850] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  493.982414] smpboot: CPU 2 is now offline
[  494.098863] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  494.273818] smpboot: CPU 3 is now offline
[  494.392892] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  494.563223] smpboot: CPU 3 is now offline
[  494.680758] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  494.852230] smpboot: CPU 3 is now offline
[  494.965823] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  495.140280] smpboot: CPU 4 is now offline
[  495.253818] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  495.430245] smpboot: CPU 2 is now offline
[  495.543821] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  495.718244] smpboot: CPU 2 is now offline
[  495.731236] smpboot: CPU 3 is now offline
[  495.742282] smpboot: CPU 4 is now offline
[  495.751243] smpboot: CPU 5 is now offline
[  495.961800] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  495.979765] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  496.003824] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  496.028873] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  496.347888] smpboot: CPU 3 is now offline
[  496.466813] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  496.636691] smpboot: CPU 5 is now offline
[  496.749867] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  496.929214] smpboot: CPU 2 is now offline
[  496.943213] smpboot: CPU 3 is now offline
[  496.957213] smpboot: CPU 4 is now offline
[  496.966207] smpboot: CPU 5 is now offline
[  497.175869] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  497.198857] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  497.218867] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  497.238844] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  497.559297] smpboot: CPU 2 is now offline
[  497.672870] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  497.846245] smpboot: CPU 3 is now offline
[  497.961798] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  498.139225] smpboot: CPU 4 is now offline
[  498.258868] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  498.435244] smpboot: CPU 4 is now offline
[  498.551821] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  498.720820] smpboot: CPU 2 is now offline
[  498.733573] smpboot: CPU 3 is now offline
[  498.754732] smpboot: CPU 4 is now offline
[  498.762468] smpboot: CPU 5 is now offline
[  498.971822] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  498.991868] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  499.010862] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  499.029770] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  499.352693] smpboot: CPU 5 is now offline
[  499.465804] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  499.636693] smpboot: CPU 2 is now offline
[  499.754778] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  499.932268] smpboot: CPU 2 is now offline
[  499.945290] smpboot: CPU 3 is now offline
[  499.956872] smpboot: CPU 4 is now offline
[  499.964221] smpboot: CPU 5 is now offline
[  500.174773] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  500.193835] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  500.216791] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  500.238039] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  500.559745] smpboot: CPU 4 is now offline
[  500.682876] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  500.859196] smpboot: CPU 2 is now offline
[  500.870817] smpboot: CPU 3 is now offline
[  500.881689] smpboot: CPU 4 is now offline
[  500.890987] smpboot: CPU 5 is now offline
[  501.100873] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  501.118815] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  501.138811] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  501.158833] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  501.484968] smpboot: CPU 4 is now offline
[  501.607758] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  501.780749] smpboot: CPU 2 is now offline
[  501.791709] smpboot: CPU 3 is now offline
[  501.803807] smpboot: CPU 4 is now offline
[  501.812854] smpboot: CPU 5 is now offline
[  502.021868] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  502.036750] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  502.055864] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  502.082899] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  502.405264] smpboot: CPU 3 is now offline
[  502.530824] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  502.703889] smpboot: CPU 2 is now offline
[  502.825758] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  502.998195] smpboot: CPU 5 is now offline
[  503.111831] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  503.280674] smpboot: CPU 2 is now offline
[  503.292760] smpboot: CPU 3 is now offline
[  503.304608] smpboot: CPU 4 is now offline
[  503.312573] smpboot: CPU 5 is now offline
[  503.520903] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  503.540837] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  503.561828] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  503.576806] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  503.898793] smpboot: CPU 5 is now offline
[  504.019865] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  504.230217] smpboot: CPU 2 is now offline
[  504.344751] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  504.517872] smpboot: CPU 4 is now offline
[  504.631775] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  504.814185] smpboot: CPU 5 is now offline
[  504.930829] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  505.105249] smpboot: CPU 5 is now offline
[  505.220821] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  505.391911] smpboot: CPU 4 is now offline
[  505.507820] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  505.686217] smpboot: CPU 2 is now offline
[  505.700176] smpboot: CPU 3 is now offline
[  505.712624] smpboot: CPU 4 is now offline
[  505.720646] smpboot: CPU 5 is now offline
[  505.931817] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  505.951823] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  505.973818] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  505.996858] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  506.319235] smpboot: CPU 4 is now offline
[  506.434862] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  506.613199] smpboot: CPU 3 is now offline
[  506.726868] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  506.904175] smpboot: CPU 2 is now offline
[  506.917181] smpboot: CPU 3 is now offline
[  506.926641] smpboot: CPU 4 is now offline
[  506.934693] smpboot: CPU 5 is now offline
[  507.143813] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  507.163853] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  507.184859] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  507.206840] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  507.528921] smpboot: CPU 4 is now offline
[  507.646825] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  507.818685] smpboot: CPU 4 is now offline
[  507.937842] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  508.110793] smpboot: CPU 3 is now offline
[  508.231810] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  508.401780] smpboot: CPU 5 is now offline
[  508.516863] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  508.694441] smpboot: CPU 2 is now offline
[  508.812806] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  508.980835] smpboot: CPU 3 is now offline
[  509.095751] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  509.300638] smpboot: CPU 2 is now offline
[  509.419802] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  509.589724] smpboot: CPU 4 is now offline
[  509.709813] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  509.879892] smpboot: CPU 2 is now offline
[  509.891674] smpboot: CPU 3 is now offline
[  509.900623] smpboot: CPU 4 is now offline
[  509.908691] smpboot: CPU 5 is now offline
[  510.119811] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  510.138823] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  510.158790] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  510.177838] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  510.500827] smpboot: CPU 4 is now offline
[  510.620811] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  510.796830] smpboot: CPU 5 is now offline
[  510.917807] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  511.087186] smpboot: CPU 3 is now offline
[  511.207805] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  511.385225] smpboot: CPU 2 is now offline
[  511.397431] smpboot: CPU 3 is now offline
[  511.407747] smpboot: CPU 4 is now offline
[  511.415618] smpboot: CPU 5 is now offline
[  511.626834] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  511.645796] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  511.668831] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  511.687808] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  512.009726] smpboot: CPU 3 is now offline
[  512.129786] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  512.307214] smpboot: CPU 2 is now offline
[  512.320163] smpboot: CPU 3 is now offline
[  512.328787] smpboot: CPU 4 is now offline
[  512.346639] smpboot: CPU 5 is now offline
[  512.557795] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  512.581803] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  512.600803] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  512.619819] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  512.942905] smpboot: CPU 2 is now offline
[  513.061798] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  513.230683] smpboot: CPU 5 is now offline
[  513.344761] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  513.524133] smpboot: CPU 2 is now offline
[  513.642822] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  513.819658] smpboot: CPU 3 is now offline
[  513.936812] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  514.110836] smpboot: CPU 3 is now offline
[  514.259793] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  514.432133] smpboot: CPU 2 is now offline
[  514.545837] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  514.716784] smpboot: CPU 3 is now offline
[  514.830770] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  515.003687] smpboot: CPU 3 is now offline
[  515.119743] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  515.295796] smpboot: CPU 2 is now offline
[  515.308630] smpboot: CPU 3 is now offline
[  515.320610] smpboot: CPU 4 is now offline
[  515.328509] smpboot: CPU 5 is now offline
[  515.537814] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  515.556827] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  515.574791] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  515.596766] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  515.917638] smpboot: CPU 5 is now offline
[  516.037803] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  516.208996] smpboot: CPU 3 is now offline
[  516.326832] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  516.499684] smpboot: CPU 3 is now offline
[  516.620840] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  516.791563] smpboot: CPU 2 is now offline
[  516.803757] smpboot: CPU 3 is now offline
[  516.815643] smpboot: CPU 4 is now offline
[  516.825515] smpboot: CPU 5 is now offline
[  517.035820] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  517.056815] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  517.074805] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  517.093845] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  517.415738] smpboot: CPU 5 is now offline
[  517.534811] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  517.712297] smpboot: CPU 3 is now offline
[  517.825823] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  518.006123] smpboot: CPU 4 is now offline
[  518.119822] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  518.292897] smpboot: CPU 4 is now offline
[  518.412831] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  518.587750] smpboot: CPU 2 is now offline
[  518.597729] smpboot: CPU 3 is now offline
[  518.609728] smpboot: CPU 4 is now offline
[  518.617558] smpboot: CPU 5 is now offline
[  518.826760] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  518.843807] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  518.863802] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  518.883805] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  519.204726] smpboot: CPU 2 is now offline
[  519.324825] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  519.494733] smpboot: CPU 3 is now offline
[  519.609817] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  519.785709] smpboot: CPU 2 is now offline
[  519.900742] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  520.073805] smpboot: CPU 2 is now offline
[  520.188774] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  520.359596] smpboot: CPU 2 is now offline
[  520.480761] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  520.654111] smpboot: CPU 2 is now offline
[  520.665272] smpboot: CPU 3 is now offline
[  520.675578] smpboot: CPU 4 is now offline
[  520.685112] smpboot: CPU 5 is now offline
[  520.896797] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  520.918805] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  520.972739] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  520.995777] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  521.317812] smpboot: CPU 3 is now offline
[  521.438772] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  521.609262] smpboot: CPU 2 is now offline
[  521.620465] smpboot: CPU 3 is now offline
[  521.632577] smpboot: CPU 4 is now offline
[  521.639508] smpboot: CPU 5 is now offline
[  521.847796] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  521.866831] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  521.891822] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  521.910854] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  522.235096] smpboot: CPU 5 is now offline
[  522.351814] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  522.522159] smpboot: CPU 3 is now offline
[  522.638805] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  522.820184] smpboot: CPU 3 is now offline
[  522.933800] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  523.105982] smpboot: CPU 3 is now offline
[  523.229815] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  523.404161] smpboot: CPU 5 is now offline
[  523.525777] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  523.698175] smpboot: CPU 4 is now offline
[  523.813792] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  523.981741] smpboot: CPU 3 is now offline
[  524.095770] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  524.270735] smpboot: CPU 5 is now offline
[  524.384828] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  524.556830] smpboot: CPU 2 is now offline
[  524.565727] smpboot: CPU 3 is now offline
[  524.577780] smpboot: CPU 4 is now offline
[  524.584657] smpboot: CPU 5 is now offline
[  524.795813] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  524.811831] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  524.836743] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  524.856765] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  525.177988] smpboot: CPU 4 is now offline
[  525.291802] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  525.463857] smpboot: CPU 5 is now offline
[  525.584795] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  525.761202] smpboot: CPU 3 is now offline
[  525.876798] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  526.050715] smpboot: CPU 5 is now offline
[  526.197794] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  526.378902] smpboot: CPU 2 is now offline
[  526.390731] smpboot: CPU 3 is now offline
[  526.400730] smpboot: CPU 4 is now offline
[  526.408652] smpboot: CPU 5 is now offline
[  526.616816] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  526.633861] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  526.654810] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  526.673810] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  527.002955] smpboot: CPU 3 is now offline
[  527.119835] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  527.297848] smpboot: CPU 5 is now offline
[  527.416838] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  527.585731] smpboot: CPU 2 is now offline
[  527.596814] smpboot: CPU 3 is now offline
[  527.607622] smpboot: CPU 4 is now offline
[  527.614662] smpboot: CPU 5 is now offline
[  527.825832] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  527.847817] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  527.868814] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  527.887818] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  528.207730] smpboot: CPU 4 is now offline
[  528.328743] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  528.499840] smpboot: CPU 5 is now offline
[  528.619832] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  528.794734] smpboot: CPU 2 is now offline
[  528.803508] smpboot: CPU 3 is now offline
[  528.814628] smpboot: CPU 4 is now offline
[  528.822692] smpboot: CPU 5 is now offline
[  529.030816] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  529.050785] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  529.073830] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  529.095842] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  529.416073] smpboot: CPU 3 is now offline
[  529.531814] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  529.704076] smpboot: CPU 4 is now offline
[  529.818813] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  529.993728] smpboot: CPU 2 is now offline
[  530.105820] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  530.278720] smpboot: CPU 4 is now offline
[  530.394823] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  530.567943] smpboot: CPU 2 is now offline
[  530.579685] smpboot: CPU 3 is now offline
[  530.589736] smpboot: CPU 4 is now offline
[  530.598779] smpboot: CPU 5 is now offline
[  530.808894] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  530.823813] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  530.843811] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  530.862787] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  531.184840] smpboot: CPU 3 is now offline
[  531.304836] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  531.475183] smpboot: CPU 4 is now offline
[  531.592846] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  531.765124] smpboot: CPU 5 is now offline
[  531.879769] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  532.052082] smpboot: CPU 3 is now offline
[  532.165816] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  532.340044] smpboot: CPU 2 is now offline
[  532.458817] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  532.630994] smpboot: CPU 2 is now offline
[  532.753833] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  532.924820] smpboot: CPU 2 is now offline
[  533.047786] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  533.219099] smpboot: CPU 2 is now offline
[  533.231069] smpboot: CPU 3 is now offline
[  533.244085] smpboot: CPU 4 is now offline
[  533.250659] smpboot: CPU 5 is now offline
[  533.461880] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  533.481821] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  533.502871] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  533.520814] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  533.841885] smpboot: CPU 4 is now offline
[  533.963820] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  534.138037] smpboot: CPU 3 is now offline
[  534.258824] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  534.433077] smpboot: CPU 3 is now offline
[  534.548786] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  534.719092] smpboot: CPU 2 is now offline
[  534.729982] smpboot: CPU 3 is now offline
[  534.750799] smpboot: CPU 4 is now offline
[  534.759861] smpboot: CPU 5 is now offline
[  534.970779] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  534.988796] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  535.005790] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  535.027809] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  535.347723] smpboot: CPU 2 is now offline
[  535.466815] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  535.644941] smpboot: CPU 4 is now offline
[  535.765799] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  535.936079] smpboot: CPU 3 is now offline
[  536.052818] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  536.228772] smpboot: CPU 2 is now offline
[  536.240573] smpboot: CPU 3 is now offline
[  536.252518] smpboot: CPU 4 is now offline
[  536.259690] smpboot: CPU 5 is now offline
[  536.470824] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  536.488852] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  536.522840] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  536.542841] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  536.866044] smpboot: CPU 4 is now offline
[  536.982821] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  537.156020] smpboot: CPU 2 is now offline
[  537.167784] smpboot: CPU 3 is now offline
[  537.179587] smpboot: CPU 4 is now offline
[  537.187733] smpboot: CPU 5 is now offline
[  537.397745] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  537.415801] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  537.434838] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  537.458839] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  537.779072] smpboot: CPU 4 is now offline
[  537.895817] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  538.071023] smpboot: CPU 2 is now offline
[  538.184816] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  538.361060] smpboot: CPU 2 is now offline
[  538.371735] smpboot: CPU 3 is now offline
[  538.385051] smpboot: CPU 4 is now offline
[  538.394095] smpboot: CPU 5 is now offline
[  538.603833] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  538.622904] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  538.642850] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  538.666867] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  541.841190] smpboot: CPU 5 is now offline
[  541.987830] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  542.166119] smpboot: CPU 2 is now offline
[  542.180011] smpboot: CPU 3 is now offline
[  542.191789] smpboot: CPU 4 is now offline
[  542.201014] smpboot: CPU 5 is now offline
[  542.410799] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  542.430815] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  542.450778] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  542.470847] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  542.793857] smpboot: CPU 4 is now offline
[  542.908825] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  543.083136] smpboot: CPU 5 is now offline
[  543.199781] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  543.372775] smpboot: CPU 4 is now offline
[  543.486819] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  543.661694] smpboot: CPU 2 is now offline
[  543.782831] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  543.951925] smpboot: CPU 2 is now offline
[  543.966697] smpboot: CPU 3 is now offline
[  543.977688] smpboot: CPU 4 is now offline
[  543.985729] smpboot: CPU 5 is now offline
[  544.195832] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  544.214884] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  544.232883] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  544.252886] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  544.577991] smpboot: CPU 4 is now offline
[  544.696824] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  544.869341] smpboot: CPU 2 is now offline
[  544.879882] smpboot: CPU 3 is now offline
[  544.894023] smpboot: CPU 4 is now offline
[  544.901688] smpboot: CPU 5 is now offline
[  545.110800] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  545.126828] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  545.148835] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  545.166830] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  545.487672] smpboot: CPU 5 is now offline
[  545.606877] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  545.779048] smpboot: CPU 2 is now offline
[  545.800969] smpboot: CPU 3 is now offline
[  545.813007] smpboot: CPU 4 is now offline
[  545.819655] smpboot: CPU 5 is now offline
[  546.030877] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  546.048782] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  546.068790] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  546.087771] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  546.411861] smpboot: CPU 5 is now offline
[  546.527818] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  546.703009] smpboot: CPU 4 is now offline
[  546.819789] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  546.996031] smpboot: CPU 3 is now offline
[  547.147825] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  547.317849] smpboot: CPU 2 is now offline
[  547.431790] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  547.605861] smpboot: CPU 2 is now offline
[  547.618748] smpboot: CPU 3 is now offline
[  547.628697] smpboot: CPU 4 is now offline
[  547.635803] smpboot: CPU 5 is now offline
[  547.846799] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  547.864875] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  547.885927] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  547.908907] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  548.234040] smpboot: CPU 5 is now offline
[  548.352824] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  548.529970] smpboot: CPU 2 is now offline
[  548.542979] smpboot: CPU 3 is now offline
[  548.555995] smpboot: CPU 4 is now offline
[  548.566991] smpboot: CPU 5 is now offline
[  548.776825] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  548.794842] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  548.812820] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  548.833840] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  549.158714] smpboot: CPU 4 is now offline
[  549.276861] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  549.446111] smpboot: CPU 4 is now offline
[  549.563864] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  549.735806] smpboot: CPU 3 is now offline
[  549.854869] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  550.027729] smpboot: CPU 2 is now offline
[  550.140826] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  550.310782] smpboot: CPU 4 is now offline
[  550.428819] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  550.601868] smpboot: CPU 5 is now offline
[  550.717795] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  550.893290] smpboot: CPU 2 is now offline
[  551.016869] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  551.187895] smpboot: CPU 3 is now offline
[  551.308884] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  551.481936] smpboot: CPU 4 is now offline
[  551.595825] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  551.764869] smpboot: CPU 2 is now offline
[  551.880798] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  552.049766] smpboot: CPU 4 is now offline
[  552.168801] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  552.342960] smpboot: CPU 5 is now offline
[  552.458829] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  552.631730] smpboot: CPU 2 is now offline
[  552.643738] smpboot: CPU 3 is now offline
[  552.654789] smpboot: CPU 4 is now offline
[  552.661602] smpboot: CPU 5 is now offline
[  552.873873] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  552.891799] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  552.918888] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  552.939867] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  553.261659] smpboot: CPU 2 is now offline
[  553.414869] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  553.587957] smpboot: CPU 2 is now offline
[  553.701864] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  553.873828] smpboot: CPU 3 is now offline
[  553.988830] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  554.165718] smpboot: CPU 5 is now offline
[  554.284857] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  554.461726] smpboot: CPU 4 is now offline
[  554.576878] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  554.749889] smpboot: CPU 2 is now offline
[  554.760671] smpboot: CPU 3 is now offline
[  554.770721] smpboot: CPU 4 is now offline
[  554.778826] smpboot: CPU 5 is now offline
[  554.989869] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  555.011823] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  555.034822] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  555.059820] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  555.385877] smpboot: CPU 5 is now offline
[  555.505861] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  555.679942] smpboot: CPU 2 is now offline
[  555.796879] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  555.969849] smpboot: CPU 4 is now offline
[  556.088824] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  556.260710] smpboot: CPU 2 is now offline
[  556.380874] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  556.549667] smpboot: CPU 3 is now offline
[  556.665783] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  556.836921] smpboot: CPU 4 is now offline
[  556.955776] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  557.128790] smpboot: CPU 2 is now offline
[  557.139709] smpboot: CPU 3 is now offline
[  557.149693] smpboot: CPU 4 is now offline
[  557.157850] smpboot: CPU 5 is now offline
[  557.369811] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  557.395863] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  557.422857] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  557.444826] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  557.765309] smpboot: CPU 3 is now offline
[  557.880809] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  558.057952] smpboot: CPU 2 is now offline
[  558.069004] smpboot: CPU 3 is now offline
[  558.081487] smpboot: CPU 4 is now offline
[  558.089837] smpboot: CPU 5 is now offline
[  558.299819] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  558.355852] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  558.373781] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  558.395802] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  558.725006] smpboot: CPU 3 is now offline
[  558.844838] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  559.020750] smpboot: CPU 2 is now offline
[  559.030819] smpboot: CPU 3 is now offline
[  559.041753] smpboot: CPU 4 is now offline
[  559.049677] smpboot: CPU 5 is now offline
[  559.260872] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  559.276858] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  559.296820] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  559.320808] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  559.641930] smpboot: CPU 3 is now offline
[  559.761884] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  559.936041] smpboot: CPU 2 is now offline
[  560.056915] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  560.236926] smpboot: CPU 5 is now offline
[  560.358916] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  560.534805] smpboot: CPU 4 is now offline
[  560.653870] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  560.825947] smpboot: CPU 4 is now offline
[  560.944814] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  561.115832] smpboot: CPU 2 is now offline
[  561.125741] smpboot: CPU 3 is now offline
[  561.139581] smpboot: CPU 4 is now offline
[  561.147815] smpboot: CPU 5 is now offline
[  561.358826] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  561.382808] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  561.403946] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  561.421868] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  561.745679] smpboot: CPU 2 is now offline
[  561.864911] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  562.035765] smpboot: CPU 2 is now offline
[  562.047822] smpboot: CPU 3 is now offline
[  562.058598] smpboot: CPU 4 is now offline
[  562.066910] smpboot: CPU 5 is now offline
[  562.276938] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  562.294834] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  562.318894] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  562.336880] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  562.662032] smpboot: CPU 5 is now offline
[  562.783873] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  562.955904] smpboot: CPU 2 is now offline
[  563.072948] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  563.244898] smpboot: CPU 5 is now offline
[  563.363833] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  563.566865] smpboot: CPU 2 is now offline
[  563.587817] smpboot: CPU 3 is now offline
[  563.600756] smpboot: CPU 4 is now offline
[  563.608516] smpboot: CPU 5 is now offline
[  563.816834] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  563.836813] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  563.860837] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  563.884877] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  564.213721] smpboot: CPU 4 is now offline
[  564.334753] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  564.504784] smpboot: CPU 2 is now offline
[  564.620832] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  564.791597] smpboot: CPU 3 is now offline
[  564.906823] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  565.084978] smpboot: CPU 4 is now offline
[  565.203867] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  565.373909] smpboot: CPU 5 is now offline
[  565.490861] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  565.660869] smpboot: CPU 2 is now offline
[  565.778784] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  565.953857] smpboot: CPU 2 is now offline
[  565.964784] smpboot: CPU 3 is now offline
[  565.975626] smpboot: CPU 4 is now offline
[  565.982778] smpboot: CPU 5 is now offline
[  566.193813] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  566.215804] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  566.234865] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  566.254798] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  566.574785] smpboot: CPU 4 is now offline
[  566.694460] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  566.866877] smpboot: CPU 3 is now offline
[  566.980806] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  567.156920] smpboot: CPU 5 is now offline
[  567.278851] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  567.452048] smpboot: CPU 3 is now offline
[  567.577808] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  567.748895] smpboot: CPU 5 is now offline
[  567.862808] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  568.035784] smpboot: CPU 2 is now offline
[  568.048882] smpboot: CPU 3 is now offline
[  568.062881] smpboot: CPU 4 is now offline
[  568.070651] smpboot: CPU 5 is now offline
[  568.280826] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  568.298878] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  568.316824] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  568.339810] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  568.661869] smpboot: CPU 5 is now offline
[  568.775855] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  568.952857] smpboot: CPU 4 is now offline
[  569.073762] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  569.243729] smpboot: CPU 5 is now offline
[  569.364857] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  569.534966] smpboot: CPU 4 is now offline
[  569.651781] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  569.821959] smpboot: CPU 2 is now offline
[  569.935795] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  570.108904] smpboot: CPU 2 is now offline
[  570.121891] smpboot: CPU 3 is now offline
[  570.130681] smpboot: CPU 4 is now offline
[  570.138802] smpboot: CPU 5 is now offline
[  570.349824] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  570.364817] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  570.387783] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  570.407803] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  570.733989] smpboot: CPU 5 is now offline
[  570.847771] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  571.021941] smpboot: CPU 2 is now offline
[  571.139842] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  571.308856] smpboot: CPU 2 is now offline
[  571.320587] smpboot: CPU 3 is now offline
[  571.340826] smpboot: CPU 4 is now offline
[  571.347741] smpboot: CPU 5 is now offline
[  571.558777] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  571.583936] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  571.602800] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  571.624805] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  571.943826] smpboot: CPU 3 is now offline
[  572.062833] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  572.235955] smpboot: CPU 2 is now offline
[  572.355772] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  572.524711] smpboot: CPU 3 is now offline
[  572.640834] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  572.812854] smpboot: CPU 2 is now offline
[  572.821643] smpboot: CPU 3 is now offline
[  572.833774] smpboot: CPU 4 is now offline
[  572.841721] smpboot: CPU 5 is now offline
[  573.050752] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  573.068815] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  573.089772] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  573.109894] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  573.437999] smpboot: CPU 5 is now offline
[  573.553770] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  573.723885] smpboot: CPU 3 is now offline
[  573.843795] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  574.050808] smpboot: CPU 3 is now offline
[  574.169822] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  574.340871] smpboot: CPU 5 is now offline
[  574.459820] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  574.632910] smpboot: CPU 2 is now offline
[  574.751774] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  574.924849] smpboot: CPU 4 is now offline
[  575.040885] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  575.215805] smpboot: CPU 2 is now offline
[  575.336770] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  575.507835] smpboot: CPU 2 is now offline
[  575.626915] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  575.797844] smpboot: CPU 5 is now offline
[  575.923895] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  576.105869] smpboot: CPU 4 is now offline
[  576.219771] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  576.391851] smpboot: CPU 2 is now offline
[  576.404878] smpboot: CPU 3 is now offline
[  576.417938] smpboot: CPU 4 is now offline
[  576.426862] smpboot: CPU 5 is now offline
[  576.638845] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  576.656830] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  576.676822] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  576.693829] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  577.015943] smpboot: CPU 2 is now offline
[  577.135810] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  577.311850] smpboot: CPU 3 is now offline
[  577.430757] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  577.601911] smpboot: CPU 3 is now offline
[  577.720774] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  577.894810] smpboot: CPU 3 is now offline
[  578.013769] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  578.183906] smpboot: CPU 3 is now offline
[  578.302752] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  578.477841] smpboot: CPU 5 is now offline
[  578.592764] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  578.769823] smpboot: CPU 2 is now offline
[  578.781853] smpboot: CPU 3 is now offline
[  578.793798] smpboot: CPU 4 is now offline
[  578.800518] smpboot: CPU 5 is now offline
[  579.010745] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  579.068764] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  579.092750] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  579.112765] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  579.439938] smpboot: CPU 4 is now offline
[  579.553814] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  579.727810] smpboot: CPU 2 is now offline
[  579.842798] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  580.015678] smpboot: CPU 2 is now offline
[  580.132819] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  580.305742] smpboot: CPU 2 is now offline
[  580.316730] smpboot: CPU 3 is now offline
[  580.329522] smpboot: CPU 4 is now offline
[  580.335434] smpboot: CPU 5 is now offline
[  580.545751] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  580.562755] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  580.582785] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  580.600805] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  580.921859] smpboot: CPU 4 is now offline
[  581.043810] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  581.218862] smpboot: CPU 2 is now offline
[  581.230929] smpboot: CPU 3 is now offline
[  581.242817] smpboot: CPU 4 is now offline
[  581.251797] smpboot: CPU 5 is now offline
[  581.461758] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  581.483809] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  581.504774] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  581.525781] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  581.845646] smpboot: CPU 4 is now offline
[  581.959814] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  582.134889] smpboot: CPU 4 is now offline
[  582.248800] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  582.417798] smpboot: CPU 5 is now offline
[  582.531751] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  582.705671] smpboot: CPU 5 is now offline
[  582.818758] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  582.989814] smpboot: CPU 2 is now offline
[  583.003774] smpboot: CPU 3 is now offline
[  583.016665] smpboot: CPU 4 is now offline
[  583.023535] smpboot: CPU 5 is now offline
[  583.232752] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  583.251769] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  583.274781] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  583.293957] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  583.624026] smpboot: CPU 3 is now offline
[  583.737806] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  583.910856] smpboot: CPU 5 is now offline
[  584.026807] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  584.195819] smpboot: CPU 2 is now offline
[  584.206771] smpboot: CPU 3 is now offline
[  584.217722] smpboot: CPU 4 is now offline
[  584.225669] smpboot: CPU 5 is now offline
[  584.435745] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  584.454740] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  584.473778] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  584.493816] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  584.812771] smpboot: CPU 2 is now offline
[  584.931765] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  585.105827] smpboot: CPU 5 is now offline
[  585.224796] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  585.402639] smpboot: CPU 2 is now offline
[  585.517792] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  585.688914] smpboot: CPU 2 is now offline
[  585.804772] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  585.978749] smpboot: CPU 2 is now offline
[  585.989635] smpboot: CPU 3 is now offline
[  586.008723] smpboot: CPU 4 is now offline
[  586.015484] smpboot: CPU 5 is now offline
[  586.222770] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  586.241749] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  586.259801] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  586.277800] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  589.711970] smpboot: CPU 3 is now offline
[  589.825755] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  589.995751] smpboot: CPU 4 is now offline
[  590.116751] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  590.289713] smpboot: CPU 2 is now offline
[  590.302662] smpboot: CPU 3 is now offline
[  590.313628] smpboot: CPU 4 is now offline
[  590.321521] smpboot: CPU 5 is now offline
[  590.528798] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  590.547805] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  590.566788] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  590.585788] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  590.904848] smpboot: CPU 2 is now offline
[  591.023762] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  591.192750] smpboot: CPU 2 is now offline
[  591.203717] smpboot: CPU 3 is now offline
[  591.214477] smpboot: CPU 4 is now offline
[  591.221685] smpboot: CPU 5 is now offline
[  591.430747] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  591.452799] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  591.473780] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  591.492796] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  591.811761] smpboot: CPU 4 is now offline
[  591.930817] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  592.102811] smpboot: CPU 3 is now offline
[  592.221752] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  592.394696] smpboot: CPU 2 is now offline
[  592.405502] smpboot: CPU 3 is now offline
[  592.417747] smpboot: CPU 4 is now offline
[  592.425491] smpboot: CPU 5 is now offline
[  592.634800] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  592.650791] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  592.669790] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  592.692809] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  593.018781] smpboot: CPU 3 is now offline
[  593.139809] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  593.317757] smpboot: CPU 4 is now offline
[  593.435782] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  593.608805] smpboot: CPU 3 is now offline
[  593.724819] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  593.893848] smpboot: CPU 4 is now offline
[  594.012757] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  594.188025] smpboot: CPU 3 is now offline
[  594.301754] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  594.473698] smpboot: CPU 2 is now offline
[  594.484869] smpboot: CPU 3 is now offline
[  594.495744] smpboot: CPU 4 is now offline
[  594.503866] smpboot: CPU 5 is now offline
[  594.713803] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  594.729809] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  594.749755] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  594.769751] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  595.092777] smpboot: CPU 2 is now offline
[  595.205753] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  595.380682] smpboot: CPU 4 is now offline
[  595.495769] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  595.666776] smpboot: CPU 2 is now offline
[  595.680767] smpboot: CPU 3 is now offline
[  595.693805] smpboot: CPU 4 is now offline
[  595.703046] smpboot: CPU 5 is now offline
[  595.913919] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  595.936759] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  595.956748] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  595.977773] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  596.301761] smpboot: CPU 3 is now offline
[  596.417800] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  596.590732] smpboot: CPU 3 is now offline
[  596.705810] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  596.874733] smpboot: CPU 2 is now offline
[  596.887782] smpboot: CPU 3 is now offline
[  596.900866] smpboot: CPU 4 is now offline
[  596.908572] smpboot: CPU 5 is now offline
[  597.117774] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  597.136785] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  597.155798] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  597.174788] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  597.493698] smpboot: CPU 2 is now offline
[  597.610752] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  597.781726] smpboot: CPU 2 is now offline
[  597.792729] smpboot: CPU 3 is now offline
[  597.809466] smpboot: CPU 4 is now offline
[  597.817653] smpboot: CPU 5 is now offline
[  598.026803] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  598.044750] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  598.062800] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  598.080788] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  598.399807] smpboot: CPU 4 is now offline
[  598.513797] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  598.684728] smpboot: CPU 3 is now offline
[  598.801755] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  598.972732] smpboot: CPU 2 is now offline
[  599.088792] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  599.264687] smpboot: CPU 3 is now offline
[  599.386792] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  599.556751] smpboot: CPU 3 is now offline
[  599.674775] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  599.847752] smpboot: CPU 2 is now offline
[  599.966803] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  600.146731] smpboot: CPU 2 is now offline
[  600.158731] smpboot: CPU 3 is now offline
[  600.170698] smpboot: CPU 4 is now offline
[  600.181724] smpboot: CPU 5 is now offline
[  600.392799] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  600.415763] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  600.433782] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  600.453798] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  600.776815] smpboot: CPU 2 is now offline
[  600.895748] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  601.067730] smpboot: CPU 2 is now offline
[  601.186768] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  601.362724] smpboot: CPU 2 is now offline
[  601.482807] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  601.651797] smpboot: CPU 2 is now offline
[  601.771797] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  601.946842] smpboot: CPU 2 is now offline
[  601.958719] smpboot: CPU 3 is now offline
[  601.968809] smpboot: CPU 4 is now offline
[  601.987735] smpboot: CPU 5 is now offline
[  602.197762] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  602.214816] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  602.232760] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  602.251742] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  602.575803] smpboot: CPU 5 is now offline
[  602.696797] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  602.867691] smpboot: CPU 2 is now offline
[  602.878713] smpboot: CPU 3 is now offline
[  602.890812] smpboot: CPU 4 is now offline
[  602.898651] smpboot: CPU 5 is now offline
[  603.109751] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  603.133754] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  603.151745] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  603.168791] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  603.487722] smpboot: CPU 2 is now offline
[  603.606821] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  603.778699] smpboot: CPU 2 is now offline
[  603.789730] smpboot: CPU 3 is now offline
[  603.801586] smpboot: CPU 4 is now offline
[  603.809661] smpboot: CPU 5 is now offline
[  604.017753] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  604.032748] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  604.057754] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  604.080776] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  604.408849] smpboot: CPU 5 is now offline
[  604.527838] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  604.700737] smpboot: CPU 2 is now offline
[  604.711754] smpboot: CPU 3 is now offline
[  604.723687] smpboot: CPU 4 is now offline
[  604.731572] smpboot: CPU 5 is now offline
[  604.941801] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  604.960774] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  604.981758] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  605.002761] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  605.328123] smpboot: CPU 5 is now offline
[  605.443762] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  605.616145] smpboot: CPU 2 is now offline
[  605.734988] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  605.903660] smpboot: CPU 2 is now offline
[  605.913804] smpboot: CPU 3 is now offline
[  605.926673] smpboot: CPU 4 is now offline
[  605.934594] smpboot: CPU 5 is now offline
[  606.141794] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  606.159749] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  606.177745] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  606.196752] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  606.521717] smpboot: CPU 4 is now offline
[  606.635807] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  606.808641] smpboot: CPU 2 is now offline
[  606.818588] smpboot: CPU 3 is now offline
[  606.830586] smpboot: CPU 4 is now offline
[  606.838672] smpboot: CPU 5 is now offline
[  607.049747] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  607.065763] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  607.086766] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  607.105758] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  607.426763] smpboot: CPU 3 is now offline
[  607.544812] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  607.712796] smpboot: CPU 2 is now offline
[  607.723773] smpboot: CPU 3 is now offline
[  607.735592] smpboot: CPU 4 is now offline
[  607.744601] smpboot: CPU 5 is now offline
[  607.955930] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  607.973746] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  607.992794] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  608.012824] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  608.332673] smpboot: CPU 2 is now offline
[  608.447757] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  608.619764] smpboot: CPU 2 is now offline
[  608.733753] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  608.905715] smpboot: CPU 3 is now offline
[  609.024782] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  609.195978] smpboot: CPU 2 is now offline
[  609.313762] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  609.486764] smpboot: CPU 2 is now offline
[  609.505651] smpboot: CPU 3 is now offline
[  609.518682] smpboot: CPU 4 is now offline
[  609.526487] smpboot: CPU 5 is now offline
[  609.736746] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  609.755857] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  609.775795] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  609.795807] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  610.117775] smpboot: CPU 3 is now offline
[  610.237755] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  610.409647] smpboot: CPU 3 is now offline
[  610.524756] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  610.695713] smpboot: CPU 4 is now offline
[  610.810798] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  610.981696] smpboot: CPU 2 is now offline
[  610.995677] smpboot: CPU 3 is now offline
[  611.007688] smpboot: CPU 4 is now offline
[  611.018659] smpboot: CPU 5 is now offline
[  611.227751] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  611.246799] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  611.266801] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  611.286790] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  611.611727] smpboot: CPU 3 is now offline
[  611.732797] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  611.908874] smpboot: CPU 2 is now offline
[  611.922736] smpboot: CPU 3 is now offline
[  611.935680] smpboot: CPU 4 is now offline
[  611.943772] smpboot: CPU 5 is now offline
[  612.153775] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  612.168800] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  612.186799] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  612.211815] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  612.532893] smpboot: CPU 3 is now offline
[  612.647795] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  612.821789] smpboot: CPU 5 is now offline
[  612.942775] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  613.112665] smpboot: CPU 2 is now offline
[  613.123623] smpboot: CPU 3 is now offline
[  613.137778] smpboot: CPU 4 is now offline
[  613.146559] smpboot: CPU 5 is now offline
[  613.355855] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  613.372803] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  613.391798] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  613.410751] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  613.735150] smpboot: CPU 2 is now offline
[  613.851809] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  614.020748] smpboot: CPU 2 is now offline
[  614.030921] smpboot: CPU 3 is now offline
[  614.041921] smpboot: CPU 4 is now offline
[  614.050651] smpboot: CPU 5 is now offline
[  614.259811] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  614.280839] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  614.304814] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  614.320820] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  614.643654] smpboot: CPU 4 is now offline
[  614.763796] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  614.940732] smpboot: CPU 2 is now offline
[  614.951726] smpboot: CPU 3 is now offline
[  614.964745] smpboot: CPU 4 is now offline
[  614.972650] smpboot: CPU 5 is now offline
[  615.181856] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  615.199805] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  615.215814] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  615.234801] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  615.558790] smpboot: CPU 4 is now offline
[  615.677848] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  615.848680] smpboot: CPU 2 is now offline
[  615.859793] smpboot: CPU 3 is now offline
[  615.868637] smpboot: CPU 4 is now offline
[  615.874574] smpboot: CPU 5 is now offline
[  616.083796] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  616.133795] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  616.153822] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  616.178795] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  616.506251] smpboot: CPU 5 is now offline
[  616.627780] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  616.802749] smpboot: CPU 2 is now offline
[  616.921843] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  617.095728] smpboot: CPU 2 is now offline
[  617.112722] smpboot: CPU 3 is now offline
[  617.126745] smpboot: CPU 4 is now offline
[  617.134733] smpboot: CPU 5 is now offline
[  617.344799] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  617.360811] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  617.380796] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  617.400793] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  617.720674] smpboot: CPU 3 is now offline
[  617.837754] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  618.018632] smpboot: CPU 5 is now offline
[  618.131753] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  618.302630] smpboot: CPU 5 is now offline
[  618.421828] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  618.592678] smpboot: CPU 5 is now offline
[  618.712816] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  618.886824] smpboot: CPU 5 is now offline
[  618.999855] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  619.173639] smpboot: CPU 2 is now offline
[  619.184649] smpboot: CPU 3 is now offline
[  619.199636] smpboot: CPU 4 is now offline
[  619.207660] smpboot: CPU 5 is now offline
[  619.417761] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  619.433867] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  619.451743] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  619.477808] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  619.799729] smpboot: CPU 5 is now offline
[  619.912810] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  620.086677] smpboot: CPU 4 is now offline
[  620.207808] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  620.381679] smpboot: CPU 4 is now offline
[  620.498827] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  620.666648] smpboot: CPU 4 is now offline
[  620.781946] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  620.957656] smpboot: CPU 3 is now offline
[  621.071859] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  621.246628] smpboot: CPU 5 is now offline
[  621.361807] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  621.540640] smpboot: CPU 5 is now offline
[  621.656780] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  621.828728] smpboot: CPU 2 is now offline
[  621.950835] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  622.121607] smpboot: CPU 3 is now offline
[  622.237885] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  622.411673] smpboot: CPU 5 is now offline
[  622.525855] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  622.696611] smpboot: CPU 2 is now offline
[  622.706677] smpboot: CPU 3 is now offline
[  622.717634] smpboot: CPU 4 is now offline
[  622.725752] smpboot: CPU 5 is now offline
[  622.936842] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  622.950836] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  622.975808] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  622.998842] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  623.326767] smpboot: CPU 5 is now offline
[  623.446811] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  623.620829] smpboot: CPU 4 is now offline
[  623.737865] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  623.906747] smpboot: CPU 2 is now offline
[  623.926890] smpboot: CPU 3 is now offline
[  623.940627] smpboot: CPU 4 is now offline
[  623.949597] smpboot: CPU 5 is now offline
[  624.160810] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  624.184828] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  624.203825] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  624.222871] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  624.548789] smpboot: CPU 2 is now offline
[  624.664806] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  624.837816] smpboot: CPU 3 is now offline
[  624.958996] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  625.127690] smpboot: CPU 2 is now offline
[  625.138717] smpboot: CPU 3 is now offline
[  625.150655] smpboot: CPU 4 is now offline
[  625.158618] smpboot: CPU 5 is now offline
[  625.368832] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  625.390795] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  625.408795] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  625.426792] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  625.746759] smpboot: CPU 4 is now offline
[  625.860810] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  626.032878] smpboot: CPU 2 is now offline
[  626.044656] smpboot: CPU 3 is now offline
[  626.054763] smpboot: CPU 4 is now offline
[  626.062626] smpboot: CPU 5 is now offline
[  626.271789] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  626.291854] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  626.319817] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  626.337849] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  626.659693] smpboot: CPU 5 is now offline
[  626.805854] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  626.981614] smpboot: CPU 2 is now offline
[  627.095784] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  627.274735] smpboot: CPU 3 is now offline
[  627.391852] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  627.564732] smpboot: CPU 2 is now offline
[  627.576883] smpboot: CPU 3 is now offline
[  627.588757] smpboot: CPU 4 is now offline
[  627.596503] smpboot: CPU 5 is now offline
[  627.806777] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  627.824832] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  627.842779] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  627.863758] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  628.185739] smpboot: CPU 3 is now offline
[  628.304784] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  628.478726] smpboot: CPU 4 is now offline
[  628.597838] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  628.768614] smpboot: CPU 3 is now offline
[  628.885759] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  629.060611] smpboot: CPU 4 is now offline
[  629.174862] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  629.348743] smpboot: CPU 4 is now offline
[  629.468864] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  629.643649] smpboot: CPU 2 is now offline
[  629.655612] smpboot: CPU 3 is now offline
[  629.668579] smpboot: CPU 4 is now offline
[  629.676571] smpboot: CPU 5 is now offline
[  629.887834] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  629.906809] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  629.926816] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  629.946789] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  630.269565] smpboot: CPU 3 is now offline
[  630.385779] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  630.554829] smpboot: CPU 3 is now offline
[  630.673858] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  630.850570] smpboot: CPU 2 is now offline
[  630.963777] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  631.134723] smpboot: CPU 4 is now offline
[  631.250861] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  631.422680] smpboot: CPU 2 is now offline
[  631.537821] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  631.711624] smpboot: CPU 2 is now offline
[  631.754587] smpboot: CPU 3 is now offline
[  631.769730] smpboot: CPU 4 is now offline
[  631.778758] smpboot: CPU 5 is now offline
[  631.988855] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  632.004782] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  632.024813] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  632.043858] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  632.363876] smpboot: CPU 2 is now offline
[  632.477763] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  632.646802] smpboot: CPU 2 is now offline
[  632.760821] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  632.933891] smpboot: CPU 2 is now offline
[  633.050816] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  633.219716] smpboot: CPU 3 is now offline
[  633.337773] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  633.516727] smpboot: CPU 3 is now offline
[  633.629808] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  633.806825] smpboot: CPU 3 is now offline
[  633.926822] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  634.100694] smpboot: CPU 2 is now offline
[  634.112796] smpboot: CPU 3 is now offline
[  634.123733] smpboot: CPU 4 is now offline
[  634.131435] smpboot: CPU 5 is now offline
[  634.340815] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  634.359842] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  634.383853] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  634.402806] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  637.573760] smpboot: CPU 5 is now offline
[  637.694842] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  637.867558] smpboot: CPU 4 is now offline
[  637.988816] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  638.159548] smpboot: CPU 2 is now offline
[  638.169545] smpboot: CPU 3 is now offline
[  638.182543] smpboot: CPU 4 is now offline
[  638.189656] smpboot: CPU 5 is now offline
[  638.398813] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  638.417785] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  638.436802] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  638.455804] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  638.782641] smpboot: CPU 2 is now offline
[  638.899819] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  639.072578] smpboot: CPU 4 is now offline
[  639.187773] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  639.362713] smpboot: CPU 2 is now offline
[  639.372631] smpboot: CPU 3 is now offline
[  639.383745] smpboot: CPU 4 is now offline
[  639.391630] smpboot: CPU 5 is now offline
[  639.599781] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  639.622817] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  639.646834] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  639.667824] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  639.990350] smpboot: CPU 3 is now offline
[  640.104787] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  640.282532] smpboot: CPU 5 is now offline
[  640.395798] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  640.571668] smpboot: CPU 2 is now offline
[  640.581815] smpboot: CPU 3 is now offline
[  640.593781] smpboot: CPU 4 is now offline
[  640.600738] smpboot: CPU 5 is now offline
[  640.809788] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  640.829853] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  640.848841] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  640.874884] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  641.195058] smpboot: CPU 4 is now offline
[  641.323803] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  641.493531] smpboot: CPU 2 is now offline
[  641.506543] smpboot: CPU 3 is now offline
[  641.524737] smpboot: CPU 4 is now offline
[  641.532495] smpboot: CPU 5 is now offline
[  641.742853] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  641.760850] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  641.780852] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  641.800856] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  642.119801] smpboot: CPU 4 is now offline
[  642.234854] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  642.409832] smpboot: CPU 2 is now offline
[  642.422694] smpboot: CPU 3 is now offline
[  642.432548] smpboot: CPU 4 is now offline
[  642.440571] smpboot: CPU 5 is now offline
[  642.649826] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  642.702861] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  642.722868] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  642.742867] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  643.069692] smpboot: CPU 2 is now offline
[  643.189835] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  643.364544] smpboot: CPU 4 is now offline
[  643.479804] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  643.649364] smpboot: CPU 5 is now offline
[  643.770806] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  643.941962] smpboot: CPU 3 is now offline
[  644.055809] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  644.232559] smpboot: CPU 5 is now offline
[  644.352823] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  644.528528] smpboot: CPU 4 is now offline
[  644.643834] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  644.814510] smpboot: CPU 2 is now offline
[  644.826508] smpboot: CPU 3 is now offline
[  644.838512] smpboot: CPU 4 is now offline
[  644.846678] smpboot: CPU 5 is now offline
[  645.055813] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  645.074057] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  645.093774] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  645.113875] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  645.434904] smpboot: CPU 4 is now offline
[  645.553821] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  645.722751] smpboot: CPU 2 is now offline
[  645.733762] smpboot: CPU 3 is now offline
[  645.746595] smpboot: CPU 4 is now offline
[  645.752491] smpboot: CPU 5 is now offline
[  645.962820] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  645.983849] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  646.003791] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  646.024862] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  646.354489] smpboot: CPU 2 is now offline
[  646.468872] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  646.640557] smpboot: CPU 2 is now offline
[  646.651738] smpboot: CPU 3 is now offline
[  646.662766] smpboot: CPU 4 is now offline
[  646.669662] smpboot: CPU 5 is now offline
[  646.880809] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  646.898836] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  646.924769] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  646.951850] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  647.272531] smpboot: CPU 2 is now offline
[  647.385762] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  647.561478] smpboot: CPU 2 is now offline
[  647.573513] smpboot: CPU 3 is now offline
[  647.592780] smpboot: CPU 4 is now offline
[  647.600679] smpboot: CPU 5 is now offline
[  647.810791] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  647.834814] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  647.853855] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  647.871861] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  648.190839] smpboot: CPU 4 is now offline
[  648.305868] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  648.483496] smpboot: CPU 2 is now offline
[  648.597885] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  648.772840] smpboot: CPU 4 is now offline
[  648.888864] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  649.060631] smpboot: CPU 2 is now offline
[  649.177820] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  649.349845] smpboot: CPU 2 is now offline
[  649.361601] smpboot: CPU 3 is now offline
[  649.373730] smpboot: CPU 4 is now offline
[  649.381724] smpboot: CPU 5 is now offline
[  649.589746] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  649.610858] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  649.630860] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  649.649832] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  649.968803] smpboot: CPU 3 is now offline
[  650.093841] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  650.265934] smpboot: CPU 2 is now offline
[  650.277894] smpboot: CPU 3 is now offline
[  650.291695] smpboot: CPU 4 is now offline
[  650.302744] smpboot: CPU 5 is now offline
[  650.511850] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  650.537868] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  650.557863] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  650.578778] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  650.897829] smpboot: CPU 3 is now offline
[  651.013795] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  651.186857] smpboot: CPU 3 is now offline
[  651.302777] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  651.475800] smpboot: CPU 2 is now offline
[  651.484938] smpboot: CPU 3 is now offline
[  651.497059] smpboot: CPU 4 is now offline
[  651.504815] smpboot: CPU 5 is now offline
[  651.714851] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  651.729792] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  651.747794] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  651.768782] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  652.094737] smpboot: CPU 3 is now offline
[  652.210849] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  652.384906] smpboot: CPU 3 is now offline
[  652.500868] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  652.672761] smpboot: CPU 5 is now offline
[  652.793865] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  652.968800] smpboot: CPU 4 is now offline
[  653.083861] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  653.260769] smpboot: CPU 2 is now offline
[  653.272756] smpboot: CPU 3 is now offline
[  653.283808] smpboot: CPU 4 is now offline
[  653.291593] smpboot: CPU 5 is now offline
[  653.500782] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  653.518866] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  653.536809] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  653.554861] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  653.881466] smpboot: CPU 4 is now offline
[  653.998874] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  654.172472] smpboot: CPU 2 is now offline
[  654.184457] smpboot: CPU 3 is now offline
[  654.195553] smpboot: CPU 4 is now offline
[  654.202617] smpboot: CPU 5 is now offline
[  654.412820] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  654.433818] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  654.451868] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  654.478852] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  654.801923] smpboot: CPU 2 is now offline
[  654.922794] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  655.097758] smpboot: CPU 2 is now offline
[  655.210795] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  655.383731] smpboot: CPU 3 is now offline
[  655.504792] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  655.679265] smpboot: CPU 3 is now offline
[  655.794799] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  655.971713] smpboot: CPU 2 is now offline
[  656.084777] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  656.256818] smpboot: CPU 3 is now offline
[  656.373864] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  656.547750] smpboot: CPU 2 is now offline
[  656.559613] smpboot: CPU 3 is now offline
[  656.577918] smpboot: CPU 4 is now offline
[  656.585663] smpboot: CPU 5 is now offline
[  656.794828] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  656.813854] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  656.836814] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  656.855862] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  657.178503] smpboot: CPU 2 is now offline
[  657.291860] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  657.462438] smpboot: CPU 5 is now offline
[  657.577821] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  657.757426] smpboot: CPU 5 is now offline
[  657.870819] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  658.044813] smpboot: CPU 2 is now offline
[  658.059466] smpboot: CPU 3 is now offline
[  658.073435] smpboot: CPU 4 is now offline
[  658.080566] smpboot: CPU 5 is now offline
[  658.289825] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  658.307844] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  658.326816] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  658.349797] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  658.675460] smpboot: CPU 4 is now offline
[  658.790770] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  658.969443] smpboot: CPU 5 is now offline
[  659.084788] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  659.258420] smpboot: CPU 4 is now offline
[  659.373831] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  659.549491] smpboot: CPU 2 is now offline
[  659.562499] smpboot: CPU 3 is now offline
[  659.576426] smpboot: CPU 4 is now offline
[  659.585497] smpboot: CPU 5 is now offline
[  659.795868] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  659.814810] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  659.836833] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  659.858817] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  660.182422] smpboot: CPU 4 is now offline
[  660.300866] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  660.477427] smpboot: CPU 2 is now offline
[  660.489423] smpboot: CPU 3 is now offline
[  660.502448] smpboot: CPU 4 is now offline
[  660.514447] smpboot: CPU 5 is now offline
[  660.722842] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  660.743800] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  660.761786] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  660.783867] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  661.108491] smpboot: CPU 4 is now offline
[  661.222823] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  661.394785] smpboot: CPU 2 is now offline
[  661.406786] smpboot: CPU 3 is now offline
[  661.418645] smpboot: CPU 4 is now offline
[  661.426603] smpboot: CPU 5 is now offline
[  661.635817] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  661.653821] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  661.671869] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  661.690778] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  662.022713] smpboot: CPU 5 is now offline
[  662.144815] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  662.320783] smpboot: CPU 3 is now offline
[  662.437873] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  662.608615] smpboot: CPU 4 is now offline
[  662.724795] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  662.900427] smpboot: CPU 2 is now offline
[  662.909878] smpboot: CPU 3 is now offline
[  662.917792] smpboot: CPU 4 is now offline
[  662.925192] smpboot: CPU 5 is now offline
[  663.135779] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  663.150786] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  663.175807] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  663.196810] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  663.519224] smpboot: CPU 4 is now offline
[  663.634762] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  663.811879] smpboot: CPU 4 is now offline
[  663.924781] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  664.104804] smpboot: CPU 2 is now offline
[  664.114880] smpboot: CPU 3 is now offline
[  664.128391] smpboot: CPU 4 is now offline
[  664.136385] smpboot: CPU 5 is now offline
[  664.344860] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  664.366862] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  664.390864] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  664.409760] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  664.735472] smpboot: CPU 2 is now offline
[  664.851895] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  665.024290] smpboot: CPU 4 is now offline
[  665.143865] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  665.316815] smpboot: CPU 2 is now offline
[  665.329576] smpboot: CPU 3 is now offline
[  665.339651] smpboot: CPU 4 is now offline
[  665.346553] smpboot: CPU 5 is now offline
[  665.556873] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  665.582822] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  665.603780] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  665.621868] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  665.945818] smpboot: CPU 4 is now offline
[  666.059863] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  666.233825] smpboot: CPU 2 is now offline
[  666.243645] smpboot: CPU 3 is now offline
[  666.254632] smpboot: CPU 4 is now offline
[  666.262515] smpboot: CPU 5 is now offline
[  666.470756] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  666.490843] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  666.517864] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  666.535815] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  666.856761] smpboot: CPU 4 is now offline
[  666.975752] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  667.153856] smpboot: CPU 2 is now offline
[  667.166579] smpboot: CPU 3 is now offline
[  667.175610] smpboot: CPU 4 is now offline
[  667.184600] smpboot: CPU 5 is now offline
[  667.392867] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  667.414810] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  667.438845] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  667.463869] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  667.786721] smpboot: CPU 4 is now offline
[  667.909866] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  668.081358] smpboot: CPU 5 is now offline
[  668.197867] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  668.366815] smpboot: CPU 3 is now offline
[  668.485896] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  668.655760] smpboot: CPU 3 is now offline
[  668.776821] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  668.955781] smpboot: CPU 4 is now offline
[  669.074801] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  669.251793] smpboot: CPU 2 is now offline
[  669.262666] smpboot: CPU 3 is now offline
[  669.273468] smpboot: CPU 4 is now offline
[  669.281442] smpboot: CPU 5 is now offline
[  669.490762] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  669.508850] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  669.528862] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  669.549782] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  669.871727] smpboot: CPU 3 is now offline
[  669.991863] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  670.167660] smpboot: CPU 4 is now offline
[  670.287821] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  670.462381] smpboot: CPU 5 is now offline
[  670.585871] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  670.758834] smpboot: CPU 3 is now offline
[  670.878877] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  671.054363] smpboot: CPU 3 is now offline
[  671.167836] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  671.339762] smpboot: CPU 2 is now offline
[  671.462865] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  671.636860] smpboot: CPU 2 is now offline
[  671.647647] smpboot: CPU 3 is now offline
[  671.657771] smpboot: CPU 4 is now offline
[  671.665480] smpboot: CPU 5 is now offline
[  671.874822] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  671.893868] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  671.913865] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  671.938868] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  672.260724] smpboot: CPU 2 is now offline
[  672.379785] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  672.551733] smpboot: CPU 2 is now offline
[  672.674805] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  672.845783] smpboot: CPU 2 is now offline
[  672.960798] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  673.134786] smpboot: CPU 5 is now offline
[  673.247864] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  673.421809] smpboot: CPU 2 is now offline
[  673.433543] smpboot: CPU 3 is now offline
[  673.445593] smpboot: CPU 4 is now offline
[  673.452665] smpboot: CPU 5 is now offline
[  673.661821] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  673.683822] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  673.707797] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  673.730858] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  674.056975] smpboot: CPU 5 is now offline
[  674.170824] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  674.346376] smpboot: CPU 2 is now offline
[  674.462799] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  674.634353] smpboot: CPU 2 is now offline
[  674.644373] smpboot: CPU 3 is now offline
[  674.656367] smpboot: CPU 4 is now offline
[  674.665420] smpboot: CPU 5 is now offline
[  674.875767] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  674.901786] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  674.920806] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  674.943831] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  675.264439] smpboot: CPU 2 is now offline
[  675.385772] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  675.555371] smpboot: CPU 3 is now offline
[  675.668820] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  675.839806] smpboot: CPU 2 is now offline
[  675.850915] smpboot: CPU 3 is now offline
[  675.861710] smpboot: CPU 4 is now offline
[  675.869651] smpboot: CPU 5 is now offline
[  676.080825] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  676.101748] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  676.122886] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  676.141866] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  676.463829] smpboot: CPU 5 is now offline
[  676.577866] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  676.754369] smpboot: CPU 4 is now offline
[  676.868817] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  677.044547] smpboot: CPU 2 is now offline
[  677.057368] smpboot: CPU 3 is now offline
[  677.069595] smpboot: CPU 4 is now offline
[  677.076796] smpboot: CPU 5 is now offline
[  677.286820] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  677.304867] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  677.325866] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  677.344778] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  677.675391] smpboot: CPU 3 is now offline
[  677.795787] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  678.005365] smpboot: CPU 5 is now offline
[  678.118867] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  678.297376] smpboot: CPU 2 is now offline
[  678.310349] smpboot: CPU 3 is now offline
[  678.321540] smpboot: CPU 4 is now offline
[  678.329680] smpboot: CPU 5 is now offline
[  678.537762] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  678.561820] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  678.581822] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  678.600785] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  678.923413] smpboot: CPU 2 is now offline
[  679.036865] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  679.207320] smpboot: CPU 2 is now offline
[  679.326850] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  679.502318] smpboot: CPU 2 is now offline
[  679.514345] smpboot: CPU 3 is now offline
[  679.524719] smpboot: CPU 4 is now offline
[  679.534769] smpboot: CPU 5 is now offline
[  679.744869] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  679.769862] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  679.791807] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  679.811853] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  680.130939] smpboot: CPU 5 is now offline
[  680.246821] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  680.423302] smpboot: CPU 5 is now offline
[  680.538868] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  680.710857] smpboot: CPU 4 is now offline
[  680.826888] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  681.000871] smpboot: CPU 4 is now offline
[  681.113826] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  681.289437] smpboot: CPU 3 is now offline
[  681.404825] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  681.577733] smpboot: CPU 4 is now offline
[  681.697833] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  681.872331] smpboot: CPU 2 is now offline
[  681.991823] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  682.163689] smpboot: CPU 4 is now offline
[  682.281874] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  682.461494] smpboot: CPU 2 is now offline
[  682.473349] smpboot: CPU 3 is now offline
[  682.484585] smpboot: CPU 4 is now offline
[  682.492548] smpboot: CPU 5 is now offline
[  682.701823] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  682.721872] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  682.739829] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  682.758867] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  685.429923] smpboot: CPU 4 is now offline
[  685.547862] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  685.719793] smpboot: CPU 3 is now offline
[  685.844837] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  686.015019] smpboot: CPU 2 is now offline
[  686.128810] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  686.304926] smpboot: CPU 5 is now offline
[  686.418818] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  686.591767] smpboot: CPU 3 is now offline
[  686.709825] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  686.880788] smpboot: CPU 2 is now offline
[  686.894338] smpboot: CPU 3 is now offline
[  686.904819] smpboot: CPU 4 is now offline
[  686.914332] smpboot: CPU 5 is now offline
[  687.122759] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  687.143816] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  687.161764] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  687.179793] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  687.502298] smpboot: CPU 3 is now offline
[  687.620822] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  687.797414] smpboot: CPU 2 is now offline
[  687.812269] smpboot: CPU 3 is now offline
[  687.824257] smpboot: CPU 4 is now offline
[  687.832292] smpboot: CPU 5 is now offline
[  688.040865] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  688.064868] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  688.083816] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  688.106804] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  688.429295] smpboot: CPU 2 is now offline
[  688.546759] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  688.714844] smpboot: CPU 2 is now offline
[  688.727862] smpboot: CPU 3 is now offline
[  688.747806] smpboot: CPU 4 is now offline
[  688.755638] smpboot: CPU 5 is now offline
[  688.964876] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  688.979860] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  688.996868] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  689.014834] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  689.336833] smpboot: CPU 2 is now offline
[  689.484806] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  689.656792] smpboot: CPU 5 is now offline
[  689.775842] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  689.945844] smpboot: CPU 3 is now offline
[  690.066831] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  690.237778] smpboot: CPU 2 is now offline
[  690.249620] smpboot: CPU 3 is now offline
[  690.262964] smpboot: CPU 4 is now offline
[  690.273608] smpboot: CPU 5 is now offline
[  690.484828] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  690.499834] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  690.519862] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  690.539825] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  690.864689] smpboot: CPU 3 is now offline
[  690.983817] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  691.161280] smpboot: CPU 2 is now offline
[  691.174324] smpboot: CPU 3 is now offline
[  691.184745] smpboot: CPU 4 is now offline
[  691.192668] smpboot: CPU 5 is now offline
[  691.401877] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  691.421766] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  691.442825] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  691.462818] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  691.783748] smpboot: CPU 4 is now offline
[  691.903902] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  692.075256] smpboot: CPU 2 is now offline
[  692.087306] smpboot: CPU 3 is now offline
[  692.105860] smpboot: CPU 4 is now offline
[  692.114741] smpboot: CPU 5 is now offline
[  692.328859] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  692.347832] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  692.366857] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  692.386855] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  692.705870] smpboot: CPU 4 is now offline
[  692.822824] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  692.991877] smpboot: CPU 3 is now offline
[  693.112872] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  693.284257] smpboot: CPU 2 is now offline
[  693.293523] smpboot: CPU 3 is now offline
[  693.307636] smpboot: CPU 4 is now offline
[  693.314598] smpboot: CPU 5 is now offline
[  693.523863] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  693.538794] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  693.559813] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  693.579814] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  693.898755] smpboot: CPU 4 is now offline
[  694.014845] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  694.184339] smpboot: CPU 4 is now offline
[  694.297865] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  694.468286] smpboot: CPU 2 is now offline
[  694.511859] smpboot: CPU 3 is now offline
[  694.523808] smpboot: CPU 4 is now offline
[  694.530664] smpboot: CPU 5 is now offline
[  694.740833] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  694.756809] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  694.775814] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  694.794806] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  695.119815] smpboot: CPU 5 is now offline
[  695.239751] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  695.416309] smpboot: CPU 2 is now offline
[  695.430250] smpboot: CPU 3 is now offline
[  695.442324] smpboot: CPU 4 is now offline
[  695.461248] smpboot: CPU 5 is now offline
[  695.670823] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  695.689794] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  695.708820] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  695.727832] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  696.047251] smpboot: CPU 3 is now offline
[  696.162865] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  696.332769] smpboot: CPU 5 is now offline
[  696.452830] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  696.621971] smpboot: CPU 3 is now offline
[  696.736828] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  696.910413] smpboot: CPU 5 is now offline
[  697.023768] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  697.197729] smpboot: CPU 5 is now offline
[  697.313814] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  697.484789] smpboot: CPU 5 is now offline
[  697.605843] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  697.778928] smpboot: CPU 2 is now offline
[  697.790980] smpboot: CPU 3 is now offline
[  697.802094] smpboot: CPU 4 is now offline
[  697.811855] smpboot: CPU 5 is now offline
[  698.020788] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  698.038860] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  698.058794] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  698.078809] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  698.401255] smpboot: CPU 4 is now offline
[  698.522772] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  698.694781] smpboot: CPU 4 is now offline
[  698.811827] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  698.988236] smpboot: CPU 5 is now offline
[  699.102869] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  699.271846] smpboot: CPU 2 is now offline
[  699.283733] smpboot: CPU 3 is now offline
[  699.294739] smpboot: CPU 4 is now offline
[  699.302676] smpboot: CPU 5 is now offline
[  699.513796] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  699.565826] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  699.584829] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  699.606756] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  699.930854] smpboot: CPU 2 is now offline
[  700.053840] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  700.226657] smpboot: CPU 2 is now offline
[  700.344820] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  700.516199] smpboot: CPU 5 is now offline
[  700.633760] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  700.807935] smpboot: CPU 2 is now offline
[  700.817750] smpboot: CPU 3 is now offline
[  700.831817] smpboot: CPU 4 is now offline
[  700.839700] smpboot: CPU 5 is now offline
[  701.049867] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  701.068865] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  701.096802] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  701.113825] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  701.439050] smpboot: CPU 5 is now offline
[  701.559811] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  701.734816] smpboot: CPU 2 is now offline
[  701.855828] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  702.024784] smpboot: CPU 2 is now offline
[  702.143848] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  702.312755] smpboot: CPU 3 is now offline
[  702.431753] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  702.606986] smpboot: CPU 4 is now offline
[  702.720821] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  702.888746] smpboot: CPU 2 is now offline
[  702.901774] smpboot: CPU 3 is now offline
[  702.914786] smpboot: CPU 4 is now offline
[  702.924463] smpboot: CPU 5 is now offline
[  703.133868] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  703.154812] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  703.173786] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  703.193842] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  703.519865] smpboot: CPU 5 is now offline
[  703.638839] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  703.811243] smpboot: CPU 5 is now offline
[  703.924814] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  704.098236] smpboot: CPU 3 is now offline
[  704.211849] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  704.381877] smpboot: CPU 3 is now offline
[  704.501817] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  704.674349] smpboot: CPU 2 is now offline
[  704.821873] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  704.995887] smpboot: CPU 4 is now offline
[  705.113856] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  705.297833] smpboot: CPU 3 is now offline
[  705.414810] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  705.583996] smpboot: CPU 4 is now offline
[  705.695827] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  705.865831] smpboot: CPU 5 is now offline
[  705.979821] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  706.155894] smpboot: CPU 3 is now offline
[  706.269868] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  706.451180] smpboot: CPU 5 is now offline
[  706.566856] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  706.744194] smpboot: CPU 3 is now offline
[  706.857801] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  707.030285] smpboot: CPU 2 is now offline
[  707.040748] smpboot: CPU 3 is now offline
[  707.049919] smpboot: CPU 4 is now offline
[  707.057851] smpboot: CPU 5 is now offline
[  707.267774] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  707.285824] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  707.302820] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  707.322762] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  707.648797] smpboot: CPU 3 is now offline
[  707.769854] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  707.944837] smpboot: CPU 4 is now offline
[  708.063778] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  708.241888] smpboot: CPU 4 is now offline
[  708.357837] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  708.526924] smpboot: CPU 2 is now offline
[  708.539725] smpboot: CPU 3 is now offline
[  708.552799] smpboot: CPU 4 is now offline
[  708.561571] smpboot: CPU 5 is now offline
[  708.769799] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  708.785844] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  708.802815] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  708.821862] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  709.144889] smpboot: CPU 2 is now offline
[  709.265801] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  709.442216] smpboot: CPU 4 is now offline
[  709.561809] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  709.735100] smpboot: CPU 4 is now offline
[  709.848798] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  710.024913] smpboot: CPU 2 is now offline
[  710.037831] smpboot: CPU 3 is now offline
[  710.048735] smpboot: CPU 4 is now offline
[  710.056590] smpboot: CPU 5 is now offline
[  710.266812] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  710.288842] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  710.307769] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  710.328792] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  710.653160] smpboot: CPU 4 is now offline
[  710.770853] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  710.942088] smpboot: CPU 2 is now offline
[  710.954639] smpboot: CPU 3 is now offline
[  710.975748] smpboot: CPU 4 is now offline
[  710.982701] smpboot: CPU 5 is now offline
[  711.191779] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  711.205821] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  711.225822] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  711.245811] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  711.564993] smpboot: CPU 5 is now offline
[  711.678819] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  711.879852] smpboot: CPU 5 is now offline
[  711.994871] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  712.163691] smpboot: CPU 2 is now offline
[  712.174665] smpboot: CPU 3 is now offline
[  712.184797] smpboot: CPU 4 is now offline
[  712.191583] smpboot: CPU 5 is now offline
[  712.400810] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  712.423830] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  712.443815] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  712.463866] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  712.791277] smpboot: CPU 2 is now offline
[  712.906827] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  713.077768] smpboot: CPU 5 is now offline
[  713.197806] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  713.372640] smpboot: CPU 4 is now offline
[  713.490829] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  713.663649] smpboot: CPU 5 is now offline
[  713.778838] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  713.949902] smpboot: CPU 3 is now offline
[  714.065823] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  714.238837] smpboot: CPU 2 is now offline
[  714.250687] smpboot: CPU 3 is now offline
[  714.260506] smpboot: CPU 4 is now offline
[  714.268647] smpboot: CPU 5 is now offline
[  714.477849] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  714.495845] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  714.515843] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  714.539803] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  714.863184] smpboot: CPU 4 is now offline
[  714.978816] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  715.155306] smpboot: CPU 3 is now offline
[  715.272803] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  715.445174] smpboot: CPU 3 is now offline
[  715.564818] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  715.734721] smpboot: CPU 2 is now offline
[  715.747170] smpboot: CPU 3 is now offline
[  715.760164] smpboot: CPU 4 is now offline
[  715.776861] smpboot: CPU 5 is now offline
[  715.986749] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  716.004763] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  716.026790] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  716.045799] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  716.371176] smpboot: CPU 2 is now offline
[  716.490808] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  716.665141] smpboot: CPU 4 is now offline
[  716.781807] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  716.990756] smpboot: CPU 5 is now offline
[  717.104844] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  717.282123] smpboot: CPU 2 is now offline
[  717.292159] smpboot: CPU 3 is now offline
[  717.306165] smpboot: CPU 4 is now offline
[  717.314165] smpboot: CPU 5 is now offline
[  717.524746] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  717.543792] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  717.563811] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  717.584809] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  717.911138] smpboot: CPU 4 is now offline
[  718.026761] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  718.197129] smpboot: CPU 5 is now offline
[  718.316745] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  718.489154] smpboot: CPU 5 is now offline
[  718.602806] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  718.775147] smpboot: CPU 2 is now offline
[  718.788108] smpboot: CPU 3 is now offline
[  718.799125] smpboot: CPU 4 is now offline
[  718.808162] smpboot: CPU 5 is now offline
[  719.017821] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  719.039815] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  719.059864] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  719.077808] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  719.401147] smpboot: CPU 2 is now offline
[  719.514803] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  719.692762] smpboot: CPU 2 is now offline
[  719.705780] smpboot: CPU 3 is now offline
[  719.716651] smpboot: CPU 4 is now offline
[  719.723525] smpboot: CPU 5 is now offline
[  719.933742] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  719.951896] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  719.971789] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  719.991810] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  720.314645] smpboot: CPU 3 is now offline
[  720.434796] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  720.610104] smpboot: CPU 2 is now offline
[  720.621457] smpboot: CPU 3 is now offline
[  720.631870] smpboot: CPU 4 is now offline
[  720.639813] smpboot: CPU 5 is now offline
[  720.849808] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  720.869817] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  720.890841] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  720.910786] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  721.239189] smpboot: CPU 2 is now offline
[  721.357801] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  721.527787] smpboot: CPU 4 is now offline
[  721.647762] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  721.818139] smpboot: CPU 4 is now offline
[  721.934798] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  722.110134] smpboot: CPU 4 is now offline
[  722.224837] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  722.396946] smpboot: CPU 2 is now offline
[  722.515790] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  722.687718] smpboot: CPU 5 is now offline
[  722.808790] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  722.981839] smpboot: CPU 3 is now offline
[  723.100797] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  723.271143] smpboot: CPU 2 is now offline
[  723.386749] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  723.560694] smpboot: CPU 2 is now offline
[  723.569675] smpboot: CPU 3 is now offline
[  723.582602] smpboot: CPU 4 is now offline
[  723.589600] smpboot: CPU 5 is now offline
[  723.798824] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  723.817850] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  723.837789] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  723.858824] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  724.187618] smpboot: CPU 5 is now offline
[  724.301809] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  724.472120] smpboot: CPU 2 is now offline
[  724.484104] smpboot: CPU 3 is now offline
[  724.496135] smpboot: CPU 4 is now offline
[  724.503615] smpboot: CPU 5 is now offline
[  724.712217] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  724.731842] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  724.749806] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  724.767808] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  725.088218] smpboot: CPU 4 is now offline
[  725.203803] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  725.372770] smpboot: CPU 2 is now offline
[  725.384726] smpboot: CPU 3 is now offline
[  725.396670] smpboot: CPU 4 is now offline
[  725.404573] smpboot: CPU 5 is now offline
[  725.614837] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  725.633823] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  725.656746] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  725.675784] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  725.998837] smpboot: CPU 5 is now offline
[  726.112783] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  726.286001] smpboot: CPU 2 is now offline
[  726.402791] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  726.575814] smpboot: CPU 3 is now offline
[  726.691769] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  726.861702] smpboot: CPU 2 is now offline
[  726.878757] smpboot: CPU 3 is now offline
[  726.891713] smpboot: CPU 4 is now offline
[  726.900677] smpboot: CPU 5 is now offline
[  727.109742] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  727.130857] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  727.154749] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  727.172766] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  727.506152] smpboot: CPU 2 is now offline
[  727.621831] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  727.792112] smpboot: CPU 2 is now offline
[  727.804095] smpboot: CPU 3 is now offline
[  727.816175] smpboot: CPU 4 is now offline
[  727.824100] smpboot: CPU 5 is now offline
[  728.033753] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  728.053756] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  728.072827] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  728.091828] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  728.413227] smpboot: CPU 4 is now offline
[  728.530834] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  728.704156] smpboot: CPU 3 is now offline
[  728.817831] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  728.990089] smpboot: CPU 5 is now offline
[  729.109815] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  729.281715] smpboot: CPU 2 is now offline
[  729.293444] smpboot: CPU 3 is now offline
[  729.304733] smpboot: CPU 4 is now offline
[  729.312717] smpboot: CPU 5 is now offline
[  729.522741] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  729.541854] smpboot: Booting Node 0 Processor 3 APIC 0x3
[  729.560760] smpboot: Booting Node 0 Processor 4 APIC 0x4
[  729.581821] smpboot: Booting Node 0 Processor 5 APIC 0x5
[  729.907914] smpboot: CPU 2 is now offline
[  730.029830] smpboot: Booting Node 0 Processor 2 APIC 0x2
[  730.203730] smpboot: CPU 2 is now offline
[  730.317817] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1003.637811] smpboot: CPU 4 is now offline
[ 1003.701759] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1003.820736] smpboot: CPU 2 is now offline
[ 1003.831737] smpboot: CPU 3 is now offline
[ 1003.843843] smpboot: CPU 4 is now offline
[ 1003.850635] smpboot: CPU 5 is now offline
[ 1003.959770] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1003.977791] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1003.999793] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1004.020748] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1004.241765] smpboot: CPU 5 is now offline
[ 1004.310752] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1004.431756] smpboot: CPU 2 is now offline
[ 1004.443752] smpboot: CPU 3 is now offline
[ 1004.456738] smpboot: CPU 4 is now offline
[ 1004.463731] smpboot: CPU 5 is now offline
[ 1004.572749] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1004.590741] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1004.612746] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1004.633738] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1004.855822] smpboot: CPU 3 is now offline
[ 1004.927833] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1005.052770] smpboot: CPU 2 is now offline
[ 1005.065764] smpboot: CPU 3 is now offline
[ 1005.078759] smpboot: CPU 4 is now offline
[ 1005.086765] smpboot: CPU 5 is now offline
[ 1005.195748] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1005.213794] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1005.238746] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1005.257791] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1005.480793] smpboot: CPU 5 is now offline
[ 1005.549744] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1005.670732] smpboot: CPU 2 is now offline
[ 1005.686821] smpboot: CPU 3 is now offline
[ 1005.697698] smpboot: CPU 4 is now offline
[ 1005.706744] smpboot: CPU 5 is now offline
[ 1005.816750] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1005.836791] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1005.860790] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1005.877793] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1006.097881] smpboot: CPU 5 is now offline
[ 1006.168793] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1006.296724] smpboot: CPU 2 is now offline
[ 1006.307782] smpboot: CPU 3 is now offline
[ 1006.321830] smpboot: CPU 4 is now offline
[ 1006.328511] smpboot: CPU 5 is now offline
[ 1006.437809] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1006.455741] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1006.476745] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1006.506751] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1006.727752] smpboot: CPU 5 is now offline
[ 1006.793747] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1006.913013] smpboot: CPU 4 is now offline
[ 1006.976749] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1007.101880] smpboot: CPU 2 is now offline
[ 1007.164761] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1007.286825] smpboot: CPU 5 is now offline
[ 1007.355752] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1007.474752] smpboot: CPU 4 is now offline
[ 1007.538762] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1007.662764] smpboot: CPU 2 is now offline
[ 1007.674723] smpboot: CPU 3 is now offline
[ 1007.685467] smpboot: CPU 4 is now offline
[ 1007.692486] smpboot: CPU 5 is now offline
[ 1007.801751] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1007.820758] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1007.839755] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1007.859769] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1008.085742] smpboot: CPU 4 is now offline
[ 1008.149763] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1008.270720] smpboot: CPU 5 is now offline
[ 1008.343751] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1008.462821] smpboot: CPU 5 is now offline
[ 1008.534799] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1008.658825] smpboot: CPU 2 is now offline
[ 1008.669785] smpboot: CPU 3 is now offline
[ 1008.681749] smpboot: CPU 4 is now offline
[ 1008.688460] smpboot: CPU 5 is now offline
[ 1008.798759] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1008.818758] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1008.839755] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1008.858756] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1009.077793] smpboot: CPU 4 is now offline
[ 1009.147750] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1009.270985] smpboot: CPU 4 is now offline
[ 1009.334754] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1009.460712] smpboot: CPU 2 is now offline
[ 1009.471733] smpboot: CPU 3 is now offline
[ 1009.484747] smpboot: CPU 4 is now offline
[ 1009.492816] smpboot: CPU 5 is now offline
[ 1009.601763] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1009.620794] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1009.638752] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1009.663799] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1009.887738] smpboot: CPU 5 is now offline
[ 1009.951765] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1010.076742] smpboot: CPU 2 is now offline
[ 1010.088678] smpboot: CPU 3 is now offline
[ 1010.098655] smpboot: CPU 4 is now offline
[ 1010.107601] smpboot: CPU 5 is now offline
[ 1010.215754] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1010.232757] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1010.250746] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1010.268794] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1010.494763] smpboot: CPU 4 is now offline
[ 1010.566799] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1010.692286] smpboot: CPU 2 is now offline
[ 1010.704673] smpboot: CPU 3 is now offline
[ 1010.717734] smpboot: CPU 4 is now offline
[ 1010.724739] smpboot: CPU 5 is now offline
[ 1010.833783] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1010.851792] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1010.869789] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1010.891759] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1011.116727] smpboot: CPU 2 is now offline
[ 1011.185809] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1011.314716] smpboot: CPU 2 is now offline
[ 1011.325654] smpboot: CPU 3 is now offline
[ 1011.336619] smpboot: CPU 4 is now offline
[ 1011.343735] smpboot: CPU 5 is now offline
[ 1011.452796] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1011.472795] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1011.492746] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1011.513745] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1011.734963] smpboot: CPU 4 is now offline
[ 1011.798810] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1011.921879] smpboot: CPU 2 is now offline
[ 1011.934833] smpboot: CPU 3 is now offline
[ 1011.946731] smpboot: CPU 4 is now offline
[ 1011.953754] smpboot: CPU 5 is now offline
[ 1012.063792] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1012.083805] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1012.105755] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1012.128758] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1012.349778] smpboot: CPU 4 is now offline
[ 1012.414783] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1012.538754] smpboot: CPU 2 is now offline
[ 1012.549700] smpboot: CPU 3 is now offline
[ 1012.560737] smpboot: CPU 4 is now offline
[ 1012.568743] smpboot: CPU 5 is now offline
[ 1012.680848] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1012.695806] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1012.712803] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1012.735803] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1012.957972] smpboot: CPU 3 is now offline
[ 1013.021803] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1013.141729] smpboot: CPU 4 is now offline
[ 1013.211744] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1013.329756] smpboot: CPU 4 is now offline
[ 1013.398975] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1013.527670] smpboot: CPU 2 is now offline
[ 1013.539691] smpboot: CPU 3 is now offline
[ 1013.550596] smpboot: CPU 4 is now offline
[ 1013.559674] smpboot: CPU 5 is now offline
[ 1013.669796] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1013.688798] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1013.709799] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1013.729794] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1013.957689] smpboot: CPU 5 is now offline
[ 1014.022831] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1014.147750] smpboot: CPU 2 is now offline
[ 1014.160674] smpboot: CPU 3 is now offline
[ 1014.171764] smpboot: CPU 4 is now offline
[ 1014.179564] smpboot: CPU 5 is now offline
[ 1014.290792] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1014.309789] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1014.328797] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1014.349743] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1014.573751] smpboot: CPU 5 is now offline
[ 1014.636773] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1014.762778] smpboot: CPU 2 is now offline
[ 1014.775711] smpboot: CPU 3 is now offline
[ 1014.785829] smpboot: CPU 4 is now offline
[ 1014.795720] smpboot: CPU 5 is now offline
[ 1014.903797] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1014.923766] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1014.942746] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1014.962745] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1015.183732] smpboot: CPU 4 is now offline
[ 1015.248795] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1015.372975] smpboot: CPU 5 is now offline
[ 1015.438749] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1015.558102] smpboot: CPU 2 is now offline
[ 1015.631747] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1015.753696] smpboot: CPU 2 is now offline
[ 1015.765781] smpboot: CPU 3 is now offline
[ 1015.776733] smpboot: CPU 4 is now offline
[ 1015.784569] smpboot: CPU 5 is now offline
[ 1015.893798] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1015.917794] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1015.940750] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1015.959749] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1016.179008] smpboot: CPU 2 is now offline
[ 1016.248766] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1016.371737] smpboot: CPU 4 is now offline
[ 1016.441761] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1016.564977] smpboot: CPU 4 is now offline
[ 1016.637749] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1016.759800] smpboot: CPU 2 is now offline
[ 1016.771737] smpboot: CPU 3 is now offline
[ 1016.782603] smpboot: CPU 4 is now offline
[ 1016.789369] smpboot: CPU 5 is now offline
[ 1016.898810] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1016.917744] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1016.935876] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1016.956832] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1017.177796] smpboot: CPU 2 is now offline
[ 1017.241753] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1017.360808] smpboot: CPU 2 is now offline
[ 1017.373739] smpboot: CPU 3 is now offline
[ 1017.385651] smpboot: CPU 4 is now offline
[ 1017.392820] smpboot: CPU 5 is now offline
[ 1017.502751] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1017.525864] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1017.546793] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1017.566819] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1017.792752] smpboot: CPU 3 is now offline
[ 1017.855801] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1017.974942] smpboot: CPU 2 is now offline
[ 1017.985745] smpboot: CPU 3 is now offline
[ 1017.997931] smpboot: CPU 4 is now offline
[ 1018.005468] smpboot: CPU 5 is now offline
[ 1018.115801] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1018.133859] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1018.153800] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1018.174745] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1018.396649] smpboot: CPU 5 is now offline
[ 1018.471755] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1018.594900] smpboot: CPU 2 is now offline
[ 1018.663760] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1018.783668] smpboot: CPU 4 is now offline
[ 1018.852749] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1018.978822] smpboot: CPU 2 is now offline
[ 1018.991687] smpboot: CPU 3 is now offline
[ 1019.000796] smpboot: CPU 4 is now offline
[ 1019.007610] smpboot: CPU 5 is now offline
[ 1019.116796] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1019.134795] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1019.155748] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1019.181759] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1019.400720] smpboot: CPU 4 is now offline
[ 1019.466751] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1019.588793] smpboot: CPU 2 is now offline
[ 1019.598723] smpboot: CPU 3 is now offline
[ 1019.611722] smpboot: CPU 4 is now offline
[ 1019.618512] smpboot: CPU 5 is now offline
[ 1019.727013] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1019.746741] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1019.767744] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1019.792805] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1020.016696] smpboot: CPU 4 is now offline
[ 1020.085827] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1020.210693] smpboot: CPU 2 is now offline
[ 1020.281806] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1020.403747] smpboot: CPU 3 is now offline
[ 1020.473745] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1020.592707] smpboot: CPU 2 is now offline
[ 1020.602637] smpboot: CPU 3 is now offline
[ 1020.611712] smpboot: CPU 4 is now offline
[ 1020.619558] smpboot: CPU 5 is now offline
[ 1020.729797] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1020.747783] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1020.767860] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1020.787787] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1021.011791] smpboot: CPU 2 is now offline
[ 1021.076798] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1021.198791] smpboot: CPU 2 is now offline
[ 1021.209656] smpboot: CPU 3 is now offline
[ 1021.220575] smpboot: CPU 4 is now offline
[ 1021.228612] smpboot: CPU 5 is now offline
[ 1021.338794] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1021.356795] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1021.374916] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1021.397798] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1021.620784] smpboot: CPU 2 is now offline
[ 1021.683803] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1021.809672] smpboot: CPU 2 is now offline
[ 1021.819607] smpboot: CPU 3 is now offline
[ 1021.829711] smpboot: CPU 4 is now offline
[ 1021.837647] smpboot: CPU 5 is now offline
[ 1021.948798] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1021.967745] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1021.985835] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1022.005750] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1022.226735] smpboot: CPU 2 is now offline
[ 1022.290805] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1022.411709] smpboot: CPU 2 is now offline
[ 1022.423636] smpboot: CPU 3 is now offline
[ 1022.434655] smpboot: CPU 4 is now offline
[ 1022.442531] smpboot: CPU 5 is now offline
[ 1022.550746] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1022.570830] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1022.589843] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1022.608755] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1022.830765] smpboot: CPU 4 is now offline
[ 1022.899802] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1023.020632] smpboot: CPU 3 is now offline
[ 1023.090772] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1023.212689] smpboot: CPU 2 is now offline
[ 1023.277967] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1023.401855] smpboot: CPU 2 is now offline
[ 1023.416836] smpboot: CPU 3 is now offline
[ 1023.426683] smpboot: CPU 4 is now offline
[ 1023.434831] smpboot: CPU 5 is now offline
[ 1023.545770] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1023.562778] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1023.581827] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1023.606796] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1023.831778] smpboot: CPU 3 is now offline
[ 1023.894789] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1024.014916] smpboot: CPU 2 is now offline
[ 1024.083759] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1024.209045] smpboot: CPU 2 is now offline
[ 1024.222113] smpboot: CPU 3 is now offline
[ 1024.232664] smpboot: CPU 4 is now offline
[ 1024.240542] smpboot: CPU 5 is now offline
[ 1024.351776] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1024.372789] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1024.390801] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1024.407836] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1024.630628] smpboot: CPU 5 is now offline
[ 1024.699782] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1024.818853] smpboot: CPU 2 is now offline
[ 1024.829804] smpboot: CPU 3 is now offline
[ 1024.837682] smpboot: CPU 4 is now offline
[ 1024.845580] smpboot: CPU 5 is now offline
[ 1024.955806] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1024.974851] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1024.995853] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1025.013847] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1025.233885] smpboot: CPU 5 is now offline
[ 1025.299958] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1025.421670] smpboot: CPU 5 is now offline
[ 1025.490806] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1025.612571] smpboot: CPU 5 is now offline
[ 1025.679776] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1025.799789] smpboot: CPU 5 is now offline
[ 1025.869853] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1025.989787] smpboot: CPU 5 is now offline
[ 1026.057833] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1026.185933] smpboot: CPU 5 is now offline
[ 1026.249773] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1026.369369] smpboot: CPU 3 is now offline
[ 1026.436808] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1026.559944] smpboot: CPU 3 is now offline
[ 1026.625893] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1026.751725] smpboot: CPU 2 is now offline
[ 1026.762622] smpboot: CPU 3 is now offline
[ 1026.774555] smpboot: CPU 4 is now offline
[ 1026.781569] smpboot: CPU 5 is now offline
[ 1026.892819] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1026.910848] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1026.928750] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1026.948801] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1027.173795] smpboot: CPU 4 is now offline
[ 1027.242943] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1027.366809] smpboot: CPU 2 is now offline
[ 1027.379661] smpboot: CPU 3 is now offline
[ 1027.391646] smpboot: CPU 4 is now offline
[ 1027.398546] smpboot: CPU 5 is now offline
[ 1027.509849] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1027.527853] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1027.548843] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1027.571803] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1027.796625] smpboot: CPU 3 is now offline
[ 1027.865836] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1027.989679] smpboot: CPU 4 is now offline
[ 1028.054746] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1028.178863] smpboot: CPU 2 is now offline
[ 1028.191803] smpboot: CPU 3 is now offline
[ 1028.201762] smpboot: CPU 4 is now offline
[ 1028.209524] smpboot: CPU 5 is now offline
[ 1028.319068] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1028.336802] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1028.353799] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1028.372814] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1028.601605] smpboot: CPU 3 is now offline
[ 1028.670809] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1028.791623] smpboot: CPU 2 is now offline
[ 1028.802671] smpboot: CPU 3 is now offline
[ 1028.813615] smpboot: CPU 4 is now offline
[ 1028.822508] smpboot: CPU 5 is now offline
[ 1028.931769] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1028.949854] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1028.967851] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1028.986850] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1029.212629] smpboot: CPU 3 is now offline
[ 1029.283807] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1029.407649] smpboot: CPU 4 is now offline
[ 1029.474804] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1029.596874] smpboot: CPU 2 is now offline
[ 1029.665789] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1029.789777] smpboot: CPU 5 is now offline
[ 1029.858860] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1029.985690] smpboot: CPU 2 is now offline
[ 1029.998826] smpboot: CPU 3 is now offline
[ 1030.007660] smpboot: CPU 4 is now offline
[ 1030.014611] smpboot: CPU 5 is now offline
[ 1030.123782] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1030.141815] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1030.162750] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1030.185738] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1030.408959] smpboot: CPU 2 is now offline
[ 1030.472812] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1030.596837] smpboot: CPU 5 is now offline
[ 1030.659854] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1030.777693] smpboot: CPU 5 is now offline
[ 1030.847801] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1030.966661] smpboot: CPU 2 is now offline
[ 1030.977663] smpboot: CPU 3 is now offline
[ 1030.987715] smpboot: CPU 4 is now offline
[ 1030.998499] smpboot: CPU 5 is now offline
[ 1031.107854] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1031.126802] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1031.144817] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1031.164846] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1031.388911] smpboot: CPU 2 is now offline
[ 1031.457863] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1031.582720] smpboot: CPU 2 is now offline
[ 1031.594656] smpboot: CPU 3 is now offline
[ 1031.605745] smpboot: CPU 4 is now offline
[ 1031.614611] smpboot: CPU 5 is now offline
[ 1031.728800] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1031.746850] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1031.764854] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1031.785852] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1032.004896] smpboot: CPU 4 is now offline
[ 1032.068854] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1032.195856] smpboot: CPU 2 is now offline
[ 1032.204604] smpboot: CPU 3 is now offline
[ 1032.216861] smpboot: CPU 4 is now offline
[ 1032.224549] smpboot: CPU 5 is now offline
[ 1032.335851] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1032.353849] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1032.372848] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1032.392858] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1032.620599] smpboot: CPU 5 is now offline
[ 1032.690398] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1032.816617] smpboot: CPU 2 is now offline
[ 1032.879855] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1033.004597] smpboot: CPU 2 is now offline
[ 1033.018617] smpboot: CPU 3 is now offline
[ 1033.030655] smpboot: CPU 4 is now offline
[ 1033.038796] smpboot: CPU 5 is now offline
[ 1033.149805] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1033.170851] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1033.188804] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1033.212846] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1033.440635] smpboot: CPU 5 is now offline
[ 1033.503805] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1033.632617] smpboot: CPU 3 is now offline
[ 1033.695783] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1033.820670] smpboot: CPU 5 is now offline
[ 1033.896804] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1034.018664] smpboot: CPU 2 is now offline
[ 1034.082811] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1034.206589] smpboot: CPU 2 is now offline
[ 1034.220592] smpboot: CPU 3 is now offline
[ 1034.232589] smpboot: CPU 4 is now offline
[ 1034.240779] smpboot: CPU 5 is now offline
[ 1034.350856] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1034.368808] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1034.387924] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1034.412793] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1034.632687] smpboot: CPU 4 is now offline
[ 1034.701815] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1034.825627] smpboot: CPU 3 is now offline
[ 1034.895804] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1035.016658] smpboot: CPU 3 is now offline
[ 1035.086813] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1035.209981] smpboot: CPU 2 is now offline
[ 1035.222709] smpboot: CPU 3 is now offline
[ 1035.233986] smpboot: CPU 4 is now offline
[ 1035.240794] smpboot: CPU 5 is now offline
[ 1035.351797] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1035.369821] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1035.389798] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1035.409799] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1035.631825] smpboot: CPU 4 is now offline
[ 1035.698837] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1035.817810] smpboot: CPU 4 is now offline
[ 1035.886821] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1036.011122] smpboot: CPU 2 is now offline
[ 1036.022714] smpboot: CPU 3 is now offline
[ 1036.032904] smpboot: CPU 4 is now offline
[ 1036.042045] smpboot: CPU 5 is now offline
[ 1036.151788] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1036.167782] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1036.184788] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1036.209793] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1036.433716] smpboot: CPU 4 is now offline
[ 1036.503760] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1036.624667] smpboot: CPU 5 is now offline
[ 1036.690443] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1036.817670] smpboot: CPU 2 is now offline
[ 1036.831249] smpboot: CPU 3 is now offline
[ 1036.841884] smpboot: CPU 4 is now offline
[ 1036.848633] smpboot: CPU 5 is now offline
[ 1036.957799] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1036.976809] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1036.994816] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1037.015815] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1037.240334] smpboot: CPU 4 is now offline
[ 1037.303813] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1037.422785] smpboot: CPU 2 is now offline
[ 1037.433866] smpboot: CPU 3 is now offline
[ 1037.445838] smpboot: CPU 4 is now offline
[ 1037.453593] smpboot: CPU 5 is now offline
[ 1037.562791] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1037.582809] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1037.602846] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1037.622849] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1037.843817] smpboot: CPU 5 is now offline
[ 1037.911810] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1038.034680] smpboot: CPU 5 is now offline
[ 1038.100854] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1038.223789] smpboot: CPU 5 is now offline
[ 1038.295854] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1038.418942] smpboot: CPU 4 is now offline
[ 1038.482858] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1038.606863] smpboot: CPU 2 is now offline
[ 1038.626561] smpboot: CPU 3 is now offline
[ 1038.638606] smpboot: CPU 4 is now offline
[ 1038.648656] smpboot: CPU 5 is now offline
[ 1038.759864] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1038.777868] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1038.798807] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1038.817848] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1039.046575] smpboot: CPU 4 is now offline
[ 1039.115855] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1039.237588] smpboot: CPU 2 is now offline
[ 1039.306818] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1039.427854] smpboot: CPU 3 is now offline
[ 1039.497771] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1039.621883] smpboot: CPU 2 is now offline
[ 1039.633744] smpboot: CPU 3 is now offline
[ 1039.644668] smpboot: CPU 4 is now offline
[ 1039.652562] smpboot: CPU 5 is now offline
[ 1039.761829] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1039.780812] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1039.805821] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1039.824858] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1040.049733] smpboot: CPU 2 is now offline
[ 1040.119865] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1040.238892] smpboot: CPU 2 is now offline
[ 1040.249550] smpboot: CPU 3 is now offline
[ 1040.263536] smpboot: CPU 4 is now offline
[ 1040.271814] smpboot: CPU 5 is now offline
[ 1040.380769] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1040.400770] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1040.420860] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1040.440856] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1040.662583] smpboot: CPU 4 is now offline
[ 1040.725834] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1040.850550] smpboot: CPU 2 is now offline
[ 1040.864560] smpboot: CPU 3 is now offline
[ 1040.876606] smpboot: CPU 4 is now offline
[ 1040.884555] smpboot: CPU 5 is now offline
[ 1040.999848] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1041.017832] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1041.036775] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1041.056799] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1041.277635] smpboot: CPU 3 is now offline
[ 1041.342815] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1041.469555] smpboot: CPU 2 is now offline
[ 1041.482560] smpboot: CPU 3 is now offline
[ 1041.501582] smpboot: CPU 4 is now offline
[ 1041.509716] smpboot: CPU 5 is now offline
[ 1041.623804] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1041.644850] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1041.667859] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1041.692856] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1041.911145] smpboot: CPU 5 is now offline
[ 1041.981853] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1042.100829] smpboot: CPU 3 is now offline
[ 1042.164866] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1042.286924] smpboot: CPU 2 is now offline
[ 1042.352858] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1042.471991] smpboot: CPU 2 is now offline
[ 1042.482665] smpboot: CPU 3 is now offline
[ 1042.494802] smpboot: CPU 4 is now offline
[ 1042.502623] smpboot: CPU 5 is now offline
[ 1042.611861] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1042.630795] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1042.652806] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1042.670807] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1042.889791] smpboot: CPU 3 is now offline
[ 1042.958854] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1043.077688] smpboot: CPU 3 is now offline
[ 1043.141817] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1043.263342] smpboot: CPU 2 is now offline
[ 1043.275843] smpboot: CPU 3 is now offline
[ 1043.288609] smpboot: CPU 4 is now offline
[ 1043.296579] smpboot: CPU 5 is now offline
[ 1043.406809] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1043.424805] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1043.445824] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1043.470853] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1043.692619] smpboot: CPU 2 is now offline
[ 1043.755783] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1043.878855] smpboot: CPU 2 is now offline
[ 1043.890796] smpboot: CPU 3 is now offline
[ 1043.901816] smpboot: CPU 4 is now offline
[ 1043.908778] smpboot: CPU 5 is now offline
[ 1044.019829] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1044.035811] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1044.054814] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1044.074876] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1044.297617] smpboot: CPU 3 is now offline
[ 1044.361818] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1044.487572] smpboot: CPU 2 is now offline
[ 1044.501576] smpboot: CPU 3 is now offline
[ 1044.513737] smpboot: CPU 4 is now offline
[ 1044.522485] smpboot: CPU 5 is now offline
[ 1044.631862] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1044.649817] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1044.670813] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1044.690587] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1044.919657] smpboot: CPU 2 is now offline
[ 1044.982809] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1045.103697] smpboot: CPU 2 is now offline
[ 1045.117580] smpboot: CPU 3 is now offline
[ 1045.127596] smpboot: CPU 4 is now offline
[ 1045.134761] smpboot: CPU 5 is now offline
[ 1045.245846] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1045.269769] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1045.290812] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1045.310806] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1045.533564] smpboot: CPU 3 is now offline
[ 1045.598816] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1045.719589] smpboot: CPU 5 is now offline
[ 1045.788863] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1045.910558] smpboot: CPU 2 is now offline
[ 1045.923598] smpboot: CPU 3 is now offline
[ 1045.934716] smpboot: CPU 4 is now offline
[ 1045.942743] smpboot: CPU 5 is now offline
[ 1046.051808] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1046.069861] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1046.091805] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1046.111859] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1046.333599] smpboot: CPU 2 is now offline
[ 1046.400870] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1046.528571] smpboot: CPU 2 is now offline
[ 1046.591806] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1046.718542] smpboot: CPU 2 is now offline
[ 1046.732552] smpboot: CPU 3 is now offline
[ 1046.742824] smpboot: CPU 4 is now offline
[ 1046.750972] smpboot: CPU 5 is now offline
[ 1046.859782] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1046.878790] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1046.896869] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1046.920794] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1047.145868] smpboot: CPU 4 is now offline
[ 1047.212784] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1047.336599] smpboot: CPU 2 is now offline
[ 1047.345851] smpboot: CPU 3 is now offline
[ 1047.354924] smpboot: CPU 4 is now offline
[ 1047.364812] smpboot: CPU 5 is now offline
[ 1047.475765] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1047.492784] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1047.512818] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1047.535787] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1047.759943] smpboot: CPU 4 is now offline
[ 1047.829812] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1047.953796] smpboot: CPU 2 is now offline
[ 1047.965571] smpboot: CPU 3 is now offline
[ 1047.974967] smpboot: CPU 4 is now offline
[ 1047.984834] smpboot: CPU 5 is now offline
[ 1048.093758] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1048.109773] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1048.126795] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1048.146831] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1051.721927] smpboot: CPU 4 is now offline
[ 1051.787766] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1051.907949] smpboot: CPU 5 is now offline
[ 1051.973814] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1052.093918] smpboot: CPU 3 is now offline
[ 1052.163789] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1052.288798] smpboot: CPU 2 is now offline
[ 1052.300735] smpboot: CPU 3 is now offline
[ 1052.311809] smpboot: CPU 4 is now offline
[ 1052.319528] smpboot: CPU 5 is now offline
[ 1052.428863] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1052.446878] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1052.464859] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1052.485830] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1052.707798] smpboot: CPU 5 is now offline
[ 1052.770870] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1052.893888] smpboot: CPU 3 is now offline
[ 1052.962870] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1053.080838] smpboot: CPU 2 is now offline
[ 1053.088748] smpboot: CPU 3 is now offline
[ 1053.100687] smpboot: CPU 4 is now offline
[ 1053.109722] smpboot: CPU 5 is now offline
[ 1053.218872] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1053.236792] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1053.256859] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1053.276843] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1053.496834] smpboot: CPU 5 is now offline
[ 1053.566873] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1053.688841] smpboot: CPU 2 is now offline
[ 1053.698728] smpboot: CPU 3 is now offline
[ 1053.709806] smpboot: CPU 4 is now offline
[ 1053.717613] smpboot: CPU 5 is now offline
[ 1053.827809] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1053.846873] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1053.865811] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1053.888826] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1054.107997] smpboot: CPU 2 is now offline
[ 1054.171822] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1054.294917] smpboot: CPU 4 is now offline
[ 1054.363816] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1054.482960] smpboot: CPU 3 is now offline
[ 1054.557790] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1054.676930] smpboot: CPU 2 is now offline
[ 1054.686599] smpboot: CPU 3 is now offline
[ 1054.697795] smpboot: CPU 4 is now offline
[ 1054.706600] smpboot: CPU 5 is now offline
[ 1054.819851] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1054.839851] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1054.862929] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1054.881784] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1055.100937] smpboot: CPU 2 is now offline
[ 1055.168847] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1055.289871] smpboot: CPU 4 is now offline
[ 1055.358821] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1055.485490] smpboot: CPU 2 is now offline
[ 1055.497786] smpboot: CPU 3 is now offline
[ 1055.510650] smpboot: CPU 4 is now offline
[ 1055.517987] smpboot: CPU 5 is now offline
[ 1055.627853] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1055.646786] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1055.664823] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1055.690658] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1055.910893] smpboot: CPU 5 is now offline
[ 1055.973796] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1056.096811] smpboot: CPU 5 is now offline
[ 1056.164863] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1056.286645] smpboot: CPU 2 is now offline
[ 1056.298739] smpboot: CPU 3 is now offline
[ 1056.309685] smpboot: CPU 4 is now offline
[ 1056.316717] smpboot: CPU 5 is now offline
[ 1056.424813] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1056.443863] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1056.463851] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1056.482873] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1056.702264] smpboot: CPU 5 is now offline
[ 1056.776825] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1056.895846] smpboot: CPU 2 is now offline
[ 1056.907804] smpboot: CPU 3 is now offline
[ 1056.918837] smpboot: CPU 4 is now offline
[ 1056.926682] smpboot: CPU 5 is now offline
[ 1057.034823] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1057.052861] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1057.074823] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1057.092815] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1057.316560] smpboot: CPU 4 is now offline
[ 1057.385850] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1057.506535] smpboot: CPU 4 is now offline
[ 1057.571867] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1057.692792] smpboot: CPU 2 is now offline
[ 1057.704782] smpboot: CPU 3 is now offline
[ 1057.715695] smpboot: CPU 4 is now offline
[ 1057.723534] smpboot: CPU 5 is now offline
[ 1057.832004] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1057.851810] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1057.869835] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1057.891821] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1058.117787] smpboot: CPU 2 is now offline
[ 1058.183822] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1058.304832] smpboot: CPU 2 is now offline
[ 1058.316737] smpboot: CPU 3 is now offline
[ 1058.327750] smpboot: CPU 4 is now offline
[ 1058.334761] smpboot: CPU 5 is now offline
[ 1058.445822] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1058.463806] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1058.486799] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1058.507805] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1058.732921] smpboot: CPU 4 is now offline
[ 1058.797759] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1058.920490] smpboot: CPU 2 is now offline
[ 1058.931664] smpboot: CPU 3 is now offline
[ 1058.942993] smpboot: CPU 4 is now offline
[ 1058.949785] smpboot: CPU 5 is now offline
[ 1059.060809] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1059.075344] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1059.094820] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1059.112803] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1059.336504] smpboot: CPU 4 is now offline
[ 1059.406806] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1059.531890] smpboot: CPU 2 is now offline
[ 1059.545479] smpboot: CPU 3 is now offline
[ 1059.554745] smpboot: CPU 4 is now offline
[ 1059.562751] smpboot: CPU 5 is now offline
[ 1059.672798] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1059.688786] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1059.710798] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1059.741796] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1059.962896] smpboot: CPU 4 is now offline
[ 1060.032820] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1060.154804] smpboot: CPU 2 is now offline
[ 1060.165710] smpboot: CPU 3 is now offline
[ 1060.174689] smpboot: CPU 4 is now offline
[ 1060.183581] smpboot: CPU 5 is now offline
[ 1060.292864] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1060.310864] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1060.328778] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1060.354820] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1060.580980] smpboot: CPU 2 is now offline
[ 1060.649848] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1060.772902] smpboot: CPU 2 is now offline
[ 1060.784795] smpboot: CPU 3 is now offline
[ 1060.795875] smpboot: CPU 4 is now offline
[ 1060.804718] smpboot: CPU 5 is now offline
[ 1060.915808] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1060.934810] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1060.956877] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1060.980809] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1061.199999] smpboot: CPU 5 is now offline
[ 1061.265805] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1061.389818] smpboot: CPU 4 is now offline
[ 1061.453867] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1061.578489] smpboot: CPU 2 is now offline
[ 1061.590476] smpboot: CPU 3 is now offline
[ 1061.601497] smpboot: CPU 4 is now offline
[ 1061.610560] smpboot: CPU 5 is now offline
[ 1061.718822] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1061.744868] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1061.763857] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1061.789883] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1062.008784] smpboot: CPU 4 is now offline
[ 1062.072805] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1062.196732] smpboot: CPU 2 is now offline
[ 1062.209554] smpboot: CPU 3 is now offline
[ 1062.220604] smpboot: CPU 4 is now offline
[ 1062.227478] smpboot: CPU 5 is now offline
[ 1062.336875] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1062.352810] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1062.370863] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1062.396891] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1062.618795] smpboot: CPU 4 is now offline
[ 1062.687794] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1062.812768] smpboot: CPU 5 is now offline
[ 1062.882756] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1063.002838] smpboot: CPU 4 is now offline
[ 1063.079831] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1063.204857] smpboot: CPU 2 is now offline
[ 1063.216729] smpboot: CPU 3 is now offline
[ 1063.229624] smpboot: CPU 4 is now offline
[ 1063.235567] smpboot: CPU 5 is now offline
[ 1063.343850] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1063.361854] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1063.385862] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1063.404856] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1063.623826] smpboot: CPU 4 is now offline
[ 1063.691820] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1063.818735] smpboot: CPU 2 is now offline
[ 1063.829570] smpboot: CPU 3 is now offline
[ 1063.840681] smpboot: CPU 4 is now offline
[ 1063.848563] smpboot: CPU 5 is now offline
[ 1063.961825] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1063.980828] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1064.001787] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1064.020820] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1064.239981] smpboot: CPU 3 is now offline
[ 1064.313850] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1064.432874] smpboot: CPU 4 is now offline
[ 1064.498815] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1064.625846] smpboot: CPU 2 is now offline
[ 1064.637760] smpboot: CPU 3 is now offline
[ 1064.650831] smpboot: CPU 4 is now offline
[ 1064.657678] smpboot: CPU 5 is now offline
[ 1064.768863] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1064.786814] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1064.804792] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1064.825862] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1065.045818] smpboot: CPU 4 is now offline
[ 1065.116748] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1065.240895] smpboot: CPU 4 is now offline
[ 1065.304816] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1065.423901] smpboot: CPU 2 is now offline
[ 1065.435951] smpboot: CPU 3 is now offline
[ 1065.449780] smpboot: CPU 4 is now offline
[ 1065.456716] smpboot: CPU 5 is now offline
[ 1065.564865] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1065.583869] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1065.602851] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1065.620817] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1065.840777] smpboot: CPU 2 is now offline
[ 1065.910810] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1066.029868] smpboot: CPU 2 is now offline
[ 1066.038762] smpboot: CPU 3 is now offline
[ 1066.048806] smpboot: CPU 4 is now offline
[ 1066.057717] smpboot: CPU 5 is now offline
[ 1066.167869] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1066.187817] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1066.206859] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1066.228801] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1066.448797] smpboot: CPU 3 is now offline
[ 1066.519867] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1066.640810] smpboot: CPU 2 is now offline
[ 1066.710818] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1066.833732] smpboot: CPU 2 is now offline
[ 1066.903759] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1067.022966] smpboot: CPU 4 is now offline
[ 1067.093864] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1067.212807] smpboot: CPU 2 is now offline
[ 1067.223799] smpboot: CPU 3 is now offline
[ 1067.235664] smpboot: CPU 4 is now offline
[ 1067.242695] smpboot: CPU 5 is now offline
[ 1067.352862] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1067.370815] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1067.389820] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1067.407867] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1067.628779] smpboot: CPU 4 is now offline
[ 1067.693819] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1067.816435] smpboot: CPU 2 is now offline
[ 1067.885813] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1068.007443] smpboot: CPU 3 is now offline
[ 1068.073820] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1068.198488] smpboot: CPU 4 is now offline
[ 1068.264036] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1068.390464] smpboot: CPU 2 is now offline
[ 1068.401768] smpboot: CPU 3 is now offline
[ 1068.415444] smpboot: CPU 4 is now offline
[ 1068.425441] smpboot: CPU 5 is now offline
[ 1068.534819] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1068.552854] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1068.571861] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1068.594824] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1068.823443] smpboot: CPU 4 is now offline
[ 1068.888819] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1069.016418] smpboot: CPU 2 is now offline
[ 1069.028486] smpboot: CPU 3 is now offline
[ 1069.039738] smpboot: CPU 4 is now offline
[ 1069.049492] smpboot: CPU 5 is now offline
[ 1069.158818] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1069.176860] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1069.199795] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1069.219858] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1069.439814] smpboot: CPU 4 is now offline
[ 1069.506831] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1069.627822] smpboot: CPU 2 is now offline
[ 1069.639786] smpboot: CPU 3 is now offline
[ 1069.649796] smpboot: CPU 4 is now offline
[ 1069.658625] smpboot: CPU 5 is now offline
[ 1069.767815] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1069.785876] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1069.805864] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1069.825876] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1070.045588] smpboot: CPU 2 is now offline
[ 1070.108776] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1070.231778] smpboot: CPU 5 is now offline
[ 1070.297808] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1070.422735] smpboot: CPU 2 is now offline
[ 1070.436430] smpboot: CPU 3 is now offline
[ 1070.447800] smpboot: CPU 4 is now offline
[ 1070.455680] smpboot: CPU 5 is now offline
[ 1070.566795] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1070.590785] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1070.608816] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1070.630790] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1070.855855] smpboot: CPU 4 is now offline
[ 1070.924807] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1071.049428] smpboot: CPU 5 is now offline
[ 1071.119849] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1071.239876] smpboot: CPU 5 is now offline
[ 1071.308797] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1071.433440] smpboot: CPU 5 is now offline
[ 1071.497838] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1071.617779] smpboot: CPU 2 is now offline
[ 1071.630408] smpboot: CPU 3 is now offline
[ 1071.642393] smpboot: CPU 4 is now offline
[ 1071.648604] smpboot: CPU 5 is now offline
[ 1071.757815] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1071.775813] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1071.793823] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1071.814861] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1072.039410] smpboot: CPU 3 is now offline
[ 1072.110816] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1072.236421] smpboot: CPU 2 is now offline
[ 1072.249416] smpboot: CPU 3 is now offline
[ 1072.285383] smpboot: CPU 4 is now offline
[ 1072.293589] smpboot: CPU 5 is now offline
[ 1072.402817] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1072.419791] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1072.438868] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1072.456860] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1072.682511] smpboot: CPU 2 is now offline
[ 1072.747830] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1072.871624] smpboot: CPU 2 is now offline
[ 1072.882839] smpboot: CPU 3 is now offline
[ 1072.893710] smpboot: CPU 4 is now offline
[ 1072.902685] smpboot: CPU 5 is now offline
[ 1073.012813] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1073.031848] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1073.051859] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1073.076816] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1073.296855] smpboot: CPU 5 is now offline
[ 1073.363820] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1073.487809] smpboot: CPU 4 is now offline
[ 1073.551866] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1073.674685] smpboot: CPU 4 is now offline
[ 1073.745820] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1073.865854] smpboot: CPU 2 is now offline
[ 1073.877925] smpboot: CPU 3 is now offline
[ 1073.890733] smpboot: CPU 4 is now offline
[ 1073.898719] smpboot: CPU 5 is now offline
[ 1074.008820] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1074.029834] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1074.051814] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1074.070796] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1074.294956] smpboot: CPU 3 is now offline
[ 1074.364817] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1074.484940] smpboot: CPU 5 is now offline
[ 1074.554858] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1074.683814] smpboot: CPU 2 is now offline
[ 1074.695707] smpboot: CPU 3 is now offline
[ 1074.706787] smpboot: CPU 4 is now offline
[ 1074.714577] smpboot: CPU 5 is now offline
[ 1074.823825] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1074.842809] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1074.865864] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1074.884823] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1075.104000] smpboot: CPU 5 is now offline
[ 1075.169819] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1075.292866] smpboot: CPU 5 is now offline
[ 1075.356817] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1075.477941] smpboot: CPU 2 is now offline
[ 1075.491741] smpboot: CPU 3 is now offline
[ 1075.502682] smpboot: CPU 4 is now offline
[ 1075.510670] smpboot: CPU 5 is now offline
[ 1075.618820] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1075.640826] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1075.658872] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1075.680866] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1075.906898] smpboot: CPU 2 is now offline
[ 1075.975847] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1076.098810] smpboot: CPU 2 is now offline
[ 1076.110599] smpboot: CPU 3 is now offline
[ 1076.120663] smpboot: CPU 4 is now offline
[ 1076.128630] smpboot: CPU 5 is now offline
[ 1076.238858] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1076.257789] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1076.277824] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1076.301861] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1076.527743] smpboot: CPU 4 is now offline
[ 1076.598874] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1076.719858] smpboot: CPU 3 is now offline
[ 1076.787848] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1076.910766] smpboot: CPU 5 is now offline
[ 1076.980818] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1077.102788] smpboot: CPU 2 is now offline
[ 1077.114638] smpboot: CPU 3 is now offline
[ 1077.125542] smpboot: CPU 4 is now offline
[ 1077.132474] smpboot: CPU 5 is now offline
[ 1077.241864] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1077.260867] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1077.310872] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1077.330852] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1077.551866] smpboot: CPU 3 is now offline
[ 1077.620844] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1077.746755] smpboot: CPU 2 is now offline
[ 1077.757693] smpboot: CPU 3 is now offline
[ 1077.767621] smpboot: CPU 4 is now offline
[ 1077.775615] smpboot: CPU 5 is now offline
[ 1077.887868] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1077.905852] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1077.932837] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1077.951806] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1078.171928] smpboot: CPU 4 is now offline
[ 1078.242821] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1078.361712] smpboot: CPU 3 is now offline
[ 1078.426861] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1078.550748] smpboot: CPU 3 is now offline
[ 1078.622863] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1078.742803] smpboot: CPU 5 is now offline
[ 1078.814873] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1078.937835] smpboot: CPU 5 is now offline
[ 1079.002866] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1079.126323] smpboot: CPU 5 is now offline
[ 1079.189837] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1079.310812] smpboot: CPU 2 is now offline
[ 1079.322665] smpboot: CPU 3 is now offline
[ 1079.333660] smpboot: CPU 4 is now offline
[ 1079.339754] smpboot: CPU 5 is now offline
[ 1079.452864] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1079.474886] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1079.494846] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1079.513858] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1079.736384] smpboot: CPU 3 is now offline
[ 1079.803860] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1079.924787] smpboot: CPU 4 is now offline
[ 1079.990827] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1080.113820] smpboot: CPU 2 is now offline
[ 1080.124899] smpboot: CPU 3 is now offline
[ 1080.136579] smpboot: CPU 4 is now offline
[ 1080.144721] smpboot: CPU 5 is now offline
[ 1080.255866] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1080.273820] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1080.292812] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1080.313808] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1080.532848] smpboot: CPU 3 is now offline
[ 1080.596968] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1080.717826] smpboot: CPU 2 is now offline
[ 1080.729545] smpboot: CPU 3 is now offline
[ 1080.740509] smpboot: CPU 4 is now offline
[ 1080.747683] smpboot: CPU 5 is now offline
[ 1080.855972] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1080.873848] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1080.892851] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1080.912814] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1081.135362] smpboot: CPU 5 is now offline
[ 1081.198819] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1081.319385] smpboot: CPU 2 is now offline
[ 1081.330766] smpboot: CPU 3 is now offline
[ 1081.344399] smpboot: CPU 4 is now offline
[ 1081.350573] smpboot: CPU 5 is now offline
[ 1081.459818] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1081.476817] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1081.496790] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1081.514757] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1081.739780] smpboot: CPU 3 is now offline
[ 1081.808868] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1081.933482] smpboot: CPU 2 is now offline
[ 1081.943893] smpboot: CPU 3 is now offline
[ 1081.952779] smpboot: CPU 4 is now offline
[ 1081.960746] smpboot: CPU 5 is now offline
[ 1082.070807] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1082.090787] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1082.112786] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1082.131808] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1082.357808] smpboot: CPU 3 is now offline
[ 1082.454786] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1082.577830] smpboot: CPU 2 is now offline
[ 1082.647797] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1082.773772] smpboot: CPU 2 is now offline
[ 1082.786823] smpboot: CPU 3 is now offline
[ 1082.798891] smpboot: CPU 4 is now offline
[ 1082.807030] smpboot: CPU 5 is now offline
[ 1082.916825] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1082.934810] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1082.954803] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1082.974785] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1083.200922] smpboot: CPU 4 is now offline
[ 1083.264787] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1083.389734] smpboot: CPU 2 is now offline
[ 1083.402782] smpboot: CPU 3 is now offline
[ 1083.413745] smpboot: CPU 4 is now offline
[ 1083.421684] smpboot: CPU 5 is now offline
[ 1083.530868] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1083.549852] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1083.569864] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1083.589860] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1083.820424] smpboot: CPU 5 is now offline
[ 1083.885825] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1084.012837] smpboot: CPU 3 is now offline
[ 1084.077778] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1084.204350] smpboot: CPU 2 is now offline
[ 1084.218328] smpboot: CPU 3 is now offline
[ 1084.230426] smpboot: CPU 4 is now offline
[ 1084.240326] smpboot: CPU 5 is now offline
[ 1084.349862] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1084.362813] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1084.381792] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1084.401857] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1084.626366] smpboot: CPU 3 is now offline
[ 1084.691861] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1084.818351] smpboot: CPU 3 is now offline
[ 1084.888862] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1085.010447] smpboot: CPU 4 is now offline
[ 1085.080778] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1085.209362] smpboot: CPU 4 is now offline
[ 1085.275861] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1085.403863] smpboot: CPU 2 is now offline
[ 1085.415949] smpboot: CPU 3 is now offline
[ 1085.429364] smpboot: CPU 4 is now offline
[ 1085.441388] smpboot: CPU 5 is now offline
[ 1085.550866] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1085.569814] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1085.588868] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1085.607788] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1085.830338] smpboot: CPU 5 is now offline
[ 1085.901882] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1086.024732] smpboot: CPU 2 is now offline
[ 1086.089816] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1086.211809] smpboot: CPU 2 is now offline
[ 1086.223694] smpboot: CPU 3 is now offline
[ 1086.234625] smpboot: CPU 4 is now offline
[ 1086.242681] smpboot: CPU 5 is now offline
[ 1086.353839] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1086.368811] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1086.387816] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1086.408883] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1086.636327] smpboot: CPU 3 is now offline
[ 1086.699865] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1086.833337] smpboot: CPU 2 is now offline
[ 1086.846339] smpboot: CPU 3 is now offline
[ 1086.859412] smpboot: CPU 4 is now offline
[ 1086.869356] smpboot: CPU 5 is now offline
[ 1086.978861] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1086.996848] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1087.016821] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1087.037814] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1087.257955] smpboot: CPU 4 is now offline
[ 1087.323819] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1087.450381] smpboot: CPU 2 is now offline
[ 1087.551862] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1087.672365] smpboot: CPU 2 is now offline
[ 1087.684332] smpboot: CPU 3 is now offline
[ 1087.697355] smpboot: CPU 4 is now offline
[ 1087.707369] smpboot: CPU 5 is now offline
[ 1087.818857] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1087.836859] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1087.854857] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1087.874828] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1088.095324] smpboot: CPU 2 is now offline
[ 1088.158749] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1088.281697] smpboot: CPU 2 is now offline
[ 1088.294636] smpboot: CPU 3 is now offline
[ 1088.306362] smpboot: CPU 4 is now offline
[ 1088.316415] smpboot: CPU 5 is now offline
[ 1088.427836] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1088.442868] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1088.461870] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1088.484813] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1088.709388] smpboot: CPU 5 is now offline
[ 1088.770792] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1088.895334] smpboot: CPU 5 is now offline
[ 1088.959864] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1089.082314] smpboot: CPU 2 is now offline
[ 1089.096366] smpboot: CPU 3 is now offline
[ 1089.109364] smpboot: CPU 4 is now offline
[ 1089.118321] smpboot: CPU 5 is now offline
[ 1089.227866] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1089.248813] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1089.268793] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1089.290818] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1089.517326] smpboot: CPU 4 is now offline
[ 1089.586853] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1089.710314] smpboot: CPU 2 is now offline
[ 1089.723430] smpboot: CPU 3 is now offline
[ 1089.736327] smpboot: CPU 4 is now offline
[ 1089.745396] smpboot: CPU 5 is now offline
[ 1089.855829] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1089.873805] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1089.894864] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1089.915865] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1090.134995] smpboot: CPU 2 is now offline
[ 1090.204825] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1090.331361] smpboot: CPU 3 is now offline
[ 1090.396867] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1090.523783] smpboot: CPU 5 is now offline
[ 1090.587821] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1090.708748] smpboot: CPU 4 is now offline
[ 1090.774862] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1090.898351] smpboot: CPU 2 is now offline
[ 1090.963868] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1091.092715] smpboot: CPU 2 is now offline
[ 1091.162836] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1091.285579] smpboot: CPU 2 is now offline
[ 1091.296873] smpboot: CPU 3 is now offline
[ 1091.308805] smpboot: CPU 4 is now offline
[ 1091.317677] smpboot: CPU 5 is now offline
[ 1091.433856] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1091.448745] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1091.466814] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1091.489810] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1091.708946] smpboot: CPU 2 is now offline
[ 1091.777828] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1091.902784] smpboot: CPU 2 is now offline
[ 1091.913869] smpboot: CPU 3 is now offline
[ 1091.925294] smpboot: CPU 4 is now offline
[ 1091.933739] smpboot: CPU 5 is now offline
[ 1092.043761] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1092.061848] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1092.083819] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1092.104805] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1092.328948] smpboot: CPU 2 is now offline
[ 1092.396827] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1092.519912] smpboot: CPU 5 is now offline
[ 1092.628868] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1092.752306] smpboot: CPU 2 is now offline
[ 1092.764338] smpboot: CPU 3 is now offline
[ 1092.774858] smpboot: CPU 4 is now offline
[ 1092.781789] smpboot: CPU 5 is now offline
[ 1092.892884] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1092.907814] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1092.932864] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1092.951816] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1093.173353] smpboot: CPU 3 is now offline
[ 1093.240816] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1093.362738] smpboot: CPU 2 is now offline
[ 1093.374915] smpboot: CPU 3 is now offline
[ 1093.392345] smpboot: CPU 4 is now offline
[ 1093.400572] smpboot: CPU 5 is now offline
[ 1093.510772] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1093.530786] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1093.548814] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1093.570775] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1093.790879] smpboot: CPU 3 is now offline
[ 1093.859798] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1093.984323] smpboot: CPU 5 is now offline
[ 1094.047785] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1094.178342] smpboot: CPU 2 is now offline
[ 1094.190326] smpboot: CPU 3 is now offline
[ 1094.202377] smpboot: CPU 4 is now offline
[ 1094.208613] smpboot: CPU 5 is now offline
[ 1094.318800] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1094.336792] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1094.354799] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1094.375835] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1094.598312] smpboot: CPU 3 is now offline
[ 1094.666796] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1094.795316] smpboot: CPU 2 is now offline
[ 1094.809344] smpboot: CPU 3 is now offline
[ 1094.819830] smpboot: CPU 4 is now offline
[ 1094.827716] smpboot: CPU 5 is now offline
[ 1094.937819] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1094.952863] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1094.970860] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1094.994872] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1095.217925] smpboot: CPU 4 is now offline
[ 1095.283822] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1095.406016] smpboot: CPU 2 is now offline
[ 1095.415895] smpboot: CPU 3 is now offline
[ 1095.428778] smpboot: CPU 4 is now offline
[ 1095.435787] smpboot: CPU 5 is now offline
[ 1095.548861] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1095.562853] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1095.582852] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1095.605831] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1095.829275] smpboot: CPU 3 is now offline
[ 1095.892798] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1096.016277] smpboot: CPU 2 is now offline
[ 1096.030302] smpboot: CPU 3 is now offline
[ 1096.040686] smpboot: CPU 4 is now offline
[ 1096.048525] smpboot: CPU 5 is now offline
[ 1096.158816] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1096.176867] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1096.194801] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1096.217830] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1099.835340] smpboot: CPU 2 is now offline
[ 1099.904782] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1100.024277] smpboot: CPU 2 is now offline
[ 1100.037303] smpboot: CPU 3 is now offline
[ 1100.047686] smpboot: CPU 4 is now offline
[ 1100.055373] smpboot: CPU 5 is now offline
[ 1100.164825] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1100.187884] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1100.204812] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1100.224813] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1100.447258] smpboot: CPU 5 is now offline
[ 1100.512817] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1100.638340] smpboot: CPU 2 is now offline
[ 1100.711820] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1100.832270] smpboot: CPU 3 is now offline
[ 1100.895754] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1101.021405] smpboot: CPU 2 is now offline
[ 1101.036236] smpboot: CPU 3 is now offline
[ 1101.048583] smpboot: CPU 4 is now offline
[ 1101.059021] smpboot: CPU 5 is now offline
[ 1101.175824] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1101.194783] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1101.215813] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1101.233777] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1101.457284] smpboot: CPU 2 is now offline
[ 1101.522817] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1101.651281] smpboot: CPU 2 is now offline
[ 1101.716863] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1101.842262] smpboot: CPU 3 is now offline
[ 1101.906804] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1102.028313] smpboot: CPU 3 is now offline
[ 1102.095777] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1102.219254] smpboot: CPU 2 is now offline
[ 1102.282837] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1102.407251] smpboot: CPU 3 is now offline
[ 1102.474819] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1102.595822] smpboot: CPU 4 is now offline
[ 1102.665868] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1102.788737] smpboot: CPU 5 is now offline
[ 1102.858833] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1102.983876] smpboot: CPU 2 is now offline
[ 1103.047816] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1103.169684] smpboot: CPU 2 is now offline
[ 1103.181785] smpboot: CPU 3 is now offline
[ 1103.192507] smpboot: CPU 4 is now offline
[ 1103.198449] smpboot: CPU 5 is now offline
[ 1103.307826] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1103.325871] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1103.346816] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1103.363742] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1103.586880] smpboot: CPU 4 is now offline
[ 1103.655869] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1103.775913] smpboot: CPU 2 is now offline
[ 1103.788820] smpboot: CPU 3 is now offline
[ 1103.800772] smpboot: CPU 4 is now offline
[ 1103.809752] smpboot: CPU 5 is now offline
[ 1103.919864] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1103.938820] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1103.957812] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1103.976864] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1104.197865] smpboot: CPU 3 is now offline
[ 1104.261792] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1104.386968] smpboot: CPU 2 is now offline
[ 1104.398667] smpboot: CPU 3 is now offline
[ 1104.409602] smpboot: CPU 4 is now offline
[ 1104.417831] smpboot: CPU 5 is now offline
[ 1104.527817] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1104.546803] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1104.567814] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1104.592861] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1104.812880] smpboot: CPU 5 is now offline
[ 1104.884817] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1105.010303] smpboot: CPU 2 is now offline
[ 1105.019347] smpboot: CPU 3 is now offline
[ 1105.031824] smpboot: CPU 4 is now offline
[ 1105.039880] smpboot: CPU 5 is now offline
[ 1105.148844] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1105.167774] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1105.189772] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1105.207782] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1105.434803] smpboot: CPU 4 is now offline
[ 1105.505809] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1105.631008] smpboot: CPU 2 is now offline
[ 1105.641934] smpboot: CPU 3 is now offline
[ 1105.653847] smpboot: CPU 4 is now offline
[ 1105.661641] smpboot: CPU 5 is now offline
[ 1105.771807] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1105.788803] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1105.810801] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1105.831903] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1106.058032] smpboot: CPU 5 is now offline
[ 1106.127818] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1106.252250] smpboot: CPU 3 is now offline
[ 1106.318187] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1106.440812] smpboot: CPU 4 is now offline
[ 1106.508828] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1106.629771] smpboot: CPU 5 is now offline
[ 1106.699830] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1106.824945] smpboot: CPU 4 is now offline
[ 1106.888818] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1107.015696] smpboot: CPU 4 is now offline
[ 1107.085819] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1107.208231] smpboot: CPU 5 is now offline
[ 1107.273817] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1107.394250] smpboot: CPU 2 is now offline
[ 1107.405328] smpboot: CPU 3 is now offline
[ 1107.418713] smpboot: CPU 4 is now offline
[ 1107.427712] smpboot: CPU 5 is now offline
[ 1107.546845] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1107.568762] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1107.587854] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1107.605813] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1107.828269] smpboot: CPU 2 is now offline
[ 1107.896860] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1108.017440] smpboot: CPU 2 is now offline
[ 1108.092867] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1108.211763] smpboot: CPU 2 is now offline
[ 1108.222850] smpboot: CPU 3 is now offline
[ 1108.237614] smpboot: CPU 4 is now offline
[ 1108.244741] smpboot: CPU 5 is now offline
[ 1108.363857] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1108.386869] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1108.404859] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1108.423808] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1108.653230] smpboot: CPU 4 is now offline
[ 1108.716831] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1108.843275] smpboot: CPU 3 is now offline
[ 1108.917819] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1109.040277] smpboot: CPU 3 is now offline
[ 1109.104819] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1109.236486] smpboot: CPU 3 is now offline
[ 1109.299820] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1109.423758] smpboot: CPU 2 is now offline
[ 1109.435716] smpboot: CPU 3 is now offline
[ 1109.445738] smpboot: CPU 4 is now offline
[ 1109.452629] smpboot: CPU 5 is now offline
[ 1109.563845] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1109.579847] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1109.598790] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1109.621827] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1109.847995] smpboot: CPU 5 is now offline
[ 1109.911814] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1110.034844] smpboot: CPU 2 is now offline
[ 1110.110767] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1110.233695] smpboot: CPU 2 is now offline
[ 1110.244742] smpboot: CPU 3 is now offline
[ 1110.255678] smpboot: CPU 4 is now offline
[ 1110.263631] smpboot: CPU 5 is now offline
[ 1110.372830] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1110.390773] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1110.411789] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1110.429812] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1110.650246] smpboot: CPU 5 is now offline
[ 1110.723869] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1110.847205] smpboot: CPU 2 is now offline
[ 1110.859191] smpboot: CPU 3 is now offline
[ 1110.872210] smpboot: CPU 4 is now offline
[ 1110.881207] smpboot: CPU 5 is now offline
[ 1110.992823] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1111.010814] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1111.034812] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1111.052780] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1111.273260] smpboot: CPU 4 is now offline
[ 1111.342816] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1111.465231] smpboot: CPU 2 is now offline
[ 1111.531037] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1111.656203] smpboot: CPU 2 is now offline
[ 1111.668233] smpboot: CPU 3 is now offline
[ 1111.680285] smpboot: CPU 4 is now offline
[ 1111.689466] smpboot: CPU 5 is now offline
[ 1111.799828] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1111.816813] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1111.834827] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1111.856761] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1112.083227] smpboot: CPU 2 is now offline
[ 1112.147814] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1112.273975] smpboot: CPU 2 is now offline
[ 1112.284695] smpboot: CPU 3 is now offline
[ 1112.296715] smpboot: CPU 4 is now offline
[ 1112.305732] smpboot: CPU 5 is now offline
[ 1112.415771] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1112.433868] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1112.452859] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1112.474865] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1112.699990] smpboot: CPU 2 is now offline
[ 1112.763770] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1112.888767] smpboot: CPU 5 is now offline
[ 1112.961865] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1113.083244] smpboot: CPU 2 is now offline
[ 1113.093850] smpboot: CPU 3 is now offline
[ 1113.105712] smpboot: CPU 4 is now offline
[ 1113.113696] smpboot: CPU 5 is now offline
[ 1113.222788] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1113.241816] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1113.262819] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1113.281858] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1113.502851] smpboot: CPU 2 is now offline
[ 1113.572868] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1113.695902] smpboot: CPU 2 is now offline
[ 1113.706830] smpboot: CPU 3 is now offline
[ 1113.718611] smpboot: CPU 4 is now offline
[ 1113.726621] smpboot: CPU 5 is now offline
[ 1113.834822] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1113.853861] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1113.875815] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1113.896845] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1114.118872] smpboot: CPU 3 is now offline
[ 1114.189820] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1114.311915] smpboot: CPU 5 is now offline
[ 1114.377817] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1114.502863] smpboot: CPU 4 is now offline
[ 1114.573819] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1114.695865] smpboot: CPU 5 is now offline
[ 1114.761866] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1114.880874] smpboot: CPU 2 is now offline
[ 1114.890837] smpboot: CPU 3 is now offline
[ 1114.901775] smpboot: CPU 4 is now offline
[ 1114.909582] smpboot: CPU 5 is now offline
[ 1115.019819] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1115.043864] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1115.067861] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1115.087815] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1115.315206] smpboot: CPU 4 is now offline
[ 1115.388818] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1115.512222] smpboot: CPU 2 is now offline
[ 1115.577868] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1115.702223] smpboot: CPU 2 is now offline
[ 1115.716189] smpboot: CPU 3 is now offline
[ 1115.731184] smpboot: CPU 4 is now offline
[ 1115.739715] smpboot: CPU 5 is now offline
[ 1115.849873] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1115.872819] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1115.896818] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1115.920812] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1116.148377] smpboot: CPU 2 is now offline
[ 1116.218859] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1116.342178] smpboot: CPU 2 is now offline
[ 1116.355305] smpboot: CPU 3 is now offline
[ 1116.368221] smpboot: CPU 4 is now offline
[ 1116.376605] smpboot: CPU 5 is now offline
[ 1116.484819] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1116.501856] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1116.522791] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1116.545818] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1116.765919] smpboot: CPU 3 is now offline
[ 1116.832798] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1116.957798] smpboot: CPU 5 is now offline
[ 1117.021805] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1117.144245] smpboot: CPU 2 is now offline
[ 1117.157230] smpboot: CPU 3 is now offline
[ 1117.168251] smpboot: CPU 4 is now offline
[ 1117.177220] smpboot: CPU 5 is now offline
[ 1117.286783] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1117.302766] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1117.318811] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1117.336770] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1117.562231] smpboot: CPU 3 is now offline
[ 1117.633782] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1117.760766] smpboot: CPU 2 is now offline
[ 1117.773729] smpboot: CPU 3 is now offline
[ 1117.785793] smpboot: CPU 4 is now offline
[ 1117.792796] smpboot: CPU 5 is now offline
[ 1117.900764] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1117.918754] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1117.939765] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1117.960764] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1118.179850] smpboot: CPU 4 is now offline
[ 1118.248863] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1118.369845] smpboot: CPU 2 is now offline
[ 1118.381806] smpboot: CPU 3 is now offline
[ 1118.392747] smpboot: CPU 4 is now offline
[ 1118.401739] smpboot: CPU 5 is now offline
[ 1118.510813] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1118.530820] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1118.551819] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1118.578822] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1118.798836] smpboot: CPU 3 is now offline
[ 1118.865325] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1118.990728] smpboot: CPU 3 is now offline
[ 1119.059857] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1119.184901] smpboot: CPU 2 is now offline
[ 1119.195671] smpboot: CPU 3 is now offline
[ 1119.206776] smpboot: CPU 4 is now offline
[ 1119.214560] smpboot: CPU 5 is now offline
[ 1119.324822] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1119.341816] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1119.362806] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1119.388814] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1119.614828] smpboot: CPU 2 is now offline
[ 1119.679169] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1119.804724] smpboot: CPU 2 is now offline
[ 1119.816691] smpboot: CPU 3 is now offline
[ 1119.826663] smpboot: CPU 4 is now offline
[ 1119.834680] smpboot: CPU 5 is now offline
[ 1119.947867] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1119.972849] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1119.991824] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1120.011762] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1120.239166] smpboot: CPU 4 is now offline
[ 1120.304822] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1120.430833] smpboot: CPU 2 is now offline
[ 1120.443814] smpboot: CPU 3 is now offline
[ 1120.456638] smpboot: CPU 4 is now offline
[ 1120.465687] smpboot: CPU 5 is now offline
[ 1120.575785] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1120.594854] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1120.614816] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1120.632810] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1120.859800] smpboot: CPU 4 is now offline
[ 1120.925845] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1121.051961] smpboot: CPU 2 is now offline
[ 1121.063937] smpboot: CPU 3 is now offline
[ 1121.079153] smpboot: CPU 4 is now offline
[ 1121.089171] smpboot: CPU 5 is now offline
[ 1121.207851] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1121.227812] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1121.249816] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1121.269860] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1121.489160] smpboot: CPU 5 is now offline
[ 1121.556845] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1121.677173] smpboot: CPU 3 is now offline
[ 1121.742811] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1121.866160] smpboot: CPU 5 is now offline
[ 1121.934811] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1122.057922] smpboot: CPU 2 is now offline
[ 1122.072808] smpboot: CPU 3 is now offline
[ 1122.085709] smpboot: CPU 4 is now offline
[ 1122.092653] smpboot: CPU 5 is now offline
[ 1122.200803] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1122.222817] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1122.242855] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1122.261858] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1122.486816] smpboot: CPU 4 is now offline
[ 1122.559853] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1122.681020] smpboot: CPU 4 is now offline
[ 1122.754819] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1122.876876] smpboot: CPU 2 is now offline
[ 1122.949748] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1123.072838] smpboot: CPU 2 is now offline
[ 1123.143749] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1123.269167] smpboot: CPU 2 is now offline
[ 1123.281166] smpboot: CPU 3 is now offline
[ 1123.293182] smpboot: CPU 4 is now offline
[ 1123.301190] smpboot: CPU 5 is now offline
[ 1123.412786] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1123.431803] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1123.448831] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1123.470838] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1123.690468] smpboot: CPU 5 is now offline
[ 1123.755801] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1123.879720] smpboot: CPU 2 is now offline
[ 1123.891021] smpboot: CPU 3 is now offline
[ 1123.903742] smpboot: CPU 4 is now offline
[ 1123.911779] smpboot: CPU 5 is now offline
[ 1124.021808] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1124.040845] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1124.059829] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1124.084839] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1124.307874] smpboot: CPU 5 is now offline
[ 1124.371832] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1124.493713] smpboot: CPU 5 is now offline
[ 1124.559834] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1124.682767] smpboot: CPU 4 is now offline
[ 1124.757804] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1124.877749] smpboot: CPU 4 is now offline
[ 1124.940821] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1125.063714] smpboot: CPU 2 is now offline
[ 1125.073772] smpboot: CPU 3 is now offline
[ 1125.084670] smpboot: CPU 4 is now offline
[ 1125.092938] smpboot: CPU 5 is now offline
[ 1125.203764] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1125.222773] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1125.242788] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1125.264802] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1125.483889] smpboot: CPU 3 is now offline
[ 1125.552819] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1125.673813] smpboot: CPU 2 is now offline
[ 1125.685680] smpboot: CPU 3 is now offline
[ 1125.694735] smpboot: CPU 4 is now offline
[ 1125.702505] smpboot: CPU 5 is now offline
[ 1125.813756] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1125.832789] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1125.850796] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1125.873836] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1126.096582] smpboot: CPU 5 is now offline
[ 1126.164817] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1126.286699] smpboot: CPU 3 is now offline
[ 1126.350798] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1126.469684] smpboot: CPU 4 is now offline
[ 1126.530787] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1126.654725] smpboot: CPU 5 is now offline
[ 1126.721787] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1126.843731] smpboot: CPU 4 is now offline
[ 1126.914766] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1127.035659] smpboot: CPU 2 is now offline
[ 1127.100815] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1127.223617] smpboot: CPU 5 is now offline
[ 1127.288832] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1127.410645] smpboot: CPU 2 is now offline
[ 1127.421730] smpboot: CPU 3 is now offline
[ 1127.433495] smpboot: CPU 4 is now offline
[ 1127.440853] smpboot: CPU 5 is now offline
[ 1127.550818] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1127.568824] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1127.588784] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1127.608798] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1127.833738] smpboot: CPU 4 is now offline
[ 1127.903795] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1128.024890] smpboot: CPU 3 is now offline
[ 1128.093802] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1128.215227] smpboot: CPU 2 is now offline
[ 1128.228155] smpboot: CPU 3 is now offline
[ 1128.241158] smpboot: CPU 4 is now offline
[ 1128.249826] smpboot: CPU 5 is now offline
[ 1128.360768] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1128.381809] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1128.404790] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1128.424775] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1128.649954] smpboot: CPU 5 is now offline
[ 1128.723792] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1128.845872] smpboot: CPU 5 is now offline
[ 1128.909773] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1129.031751] smpboot: CPU 2 is now offline
[ 1129.044746] smpboot: CPU 3 is now offline
[ 1129.057787] smpboot: CPU 4 is now offline
[ 1129.064877] smpboot: CPU 5 is now offline
[ 1129.172818] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1129.187844] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1129.209795] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1129.229796] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1129.455580] smpboot: CPU 2 is now offline
[ 1129.522782] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1129.651132] smpboot: CPU 2 is now offline
[ 1129.664148] smpboot: CPU 3 is now offline
[ 1129.679161] smpboot: CPU 4 is now offline
[ 1129.690686] smpboot: CPU 5 is now offline
[ 1129.800819] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1129.820813] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1129.842798] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1129.864799] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1130.087209] smpboot: CPU 4 is now offline
[ 1130.154823] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1130.284787] smpboot: CPU 5 is now offline
[ 1130.353799] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1130.483148] smpboot: CPU 4 is now offline
[ 1130.549810] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1130.677154] smpboot: CPU 4 is now offline
[ 1130.745089] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1130.867202] smpboot: CPU 4 is now offline
[ 1130.933853] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1131.059599] smpboot: CPU 2 is now offline
[ 1131.075726] smpboot: CPU 3 is now offline
[ 1131.087613] smpboot: CPU 4 is now offline
[ 1131.095569] smpboot: CPU 5 is now offline
[ 1131.203746] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1131.225820] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1131.243829] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1131.263739] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1131.485253] smpboot: CPU 3 is now offline
[ 1131.585800] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1131.709118] smpboot: CPU 2 is now offline
[ 1131.772794] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1131.894822] smpboot: CPU 5 is now offline
[ 1131.964791] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1132.086819] smpboot: CPU 2 is now offline
[ 1132.098682] smpboot: CPU 3 is now offline
[ 1132.109862] smpboot: CPU 4 is now offline
[ 1132.117711] smpboot: CPU 5 is now offline
[ 1132.228811] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1132.250821] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1132.271855] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1132.289825] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1132.511748] smpboot: CPU 3 is now offline
[ 1132.576758] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1132.694893] smpboot: CPU 5 is now offline
[ 1132.758749] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1132.883807] smpboot: CPU 2 is now offline
[ 1132.894964] smpboot: CPU 3 is now offline
[ 1132.904632] smpboot: CPU 4 is now offline
[ 1132.912543] smpboot: CPU 5 is now offline
[ 1133.022822] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1133.040866] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1133.058754] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1133.079801] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1133.300744] smpboot: CPU 5 is now offline
[ 1133.363752] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1133.485677] smpboot: CPU 4 is now offline
[ 1133.553828] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1133.674831] smpboot: CPU 2 is now offline
[ 1133.745819] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1133.869011] smpboot: CPU 2 is now offline
[ 1133.879698] smpboot: CPU 3 is now offline
[ 1133.890747] smpboot: CPU 4 is now offline
[ 1133.897698] smpboot: CPU 5 is now offline
[ 1134.006753] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1134.023818] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1134.042810] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1134.063857] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1134.287717] smpboot: CPU 3 is now offline
[ 1134.357818] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1134.481836] smpboot: CPU 3 is now offline
[ 1134.550807] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1134.674719] smpboot: CPU 2 is now offline
[ 1134.685585] smpboot: CPU 3 is now offline
[ 1134.695656] smpboot: CPU 4 is now offline
[ 1134.703562] smpboot: CPU 5 is now offline
[ 1134.812747] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1134.833782] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1134.852047] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1134.873746] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1135.099724] smpboot: CPU 4 is now offline
[ 1135.168987] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1135.293676] smpboot: CPU 2 is now offline
[ 1135.304632] smpboot: CPU 3 is now offline
[ 1135.314676] smpboot: CPU 4 is now offline
[ 1135.322457] smpboot: CPU 5 is now offline
[ 1135.431781] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1135.449765] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1135.467817] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1135.488783] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1135.717083] smpboot: CPU 4 is now offline
[ 1135.782916] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1135.909728] smpboot: CPU 2 is now offline
[ 1135.920645] smpboot: CPU 3 is now offline
[ 1135.934712] smpboot: CPU 4 is now offline
[ 1135.942592] smpboot: CPU 5 is now offline
[ 1136.051829] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1136.073806] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1136.097835] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1136.117737] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1136.340835] smpboot: CPU 5 is now offline
[ 1136.407798] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1136.532798] smpboot: CPU 2 is now offline
[ 1136.602808] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1136.727251] smpboot: CPU 2 is now offline
[ 1136.738766] smpboot: CPU 3 is now offline
[ 1136.750748] smpboot: CPU 4 is now offline
[ 1136.757654] smpboot: CPU 5 is now offline
[ 1136.868863] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1136.887863] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1136.906825] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1136.927818] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1137.150109] smpboot: CPU 3 is now offline
[ 1137.214746] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1137.338085] smpboot: CPU 2 is now offline
[ 1137.352246] smpboot: CPU 3 is now offline
[ 1137.362875] smpboot: CPU 4 is now offline
[ 1137.369706] smpboot: CPU 5 is now offline
[ 1137.479815] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1137.499761] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1137.518753] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1137.539827] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1137.763091] smpboot: CPU 3 is now offline
[ 1137.826829] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1137.951103] smpboot: CPU 3 is now offline
[ 1138.023820] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1138.143972] smpboot: CPU 2 is now offline
[ 1138.157753] smpboot: CPU 3 is now offline
[ 1138.169697] smpboot: CPU 4 is now offline
[ 1138.177576] smpboot: CPU 5 is now offline
[ 1138.286814] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1138.309852] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1138.328809] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1138.345821] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1138.571016] smpboot: CPU 4 is now offline
[ 1138.639834] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1138.760669] smpboot: CPU 4 is now offline
[ 1138.834742] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1138.953911] smpboot: CPU 2 is now offline
[ 1138.965622] smpboot: CPU 3 is now offline
[ 1138.975610] smpboot: CPU 4 is now offline
[ 1138.983658] smpboot: CPU 5 is now offline
[ 1139.092785] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1139.107861] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1139.125836] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1139.150806] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1139.373769] smpboot: CPU 5 is now offline
[ 1139.439762] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1139.562696] smpboot: CPU 2 is now offline
[ 1139.627816] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1139.750185] smpboot: CPU 2 is now offline
[ 1139.762345] smpboot: CPU 3 is now offline
[ 1139.773835] smpboot: CPU 4 is now offline
[ 1139.782575] smpboot: CPU 5 is now offline
[ 1139.892791] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1139.912824] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1139.930758] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1139.951786] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1140.174560] smpboot: CPU 3 is now offline
[ 1140.241815] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1140.365965] smpboot: CPU 4 is now offline
[ 1140.433797] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1140.560025] smpboot: CPU 2 is now offline
[ 1140.571863] smpboot: CPU 3 is now offline
[ 1140.584339] smpboot: CPU 4 is now offline
[ 1140.593030] smpboot: CPU 5 is now offline
[ 1140.703767] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1140.727785] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1140.749818] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1140.771835] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1140.992999] smpboot: CPU 5 is now offline
[ 1141.063798] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1141.187082] smpboot: CPU 2 is now offline
[ 1141.199138] smpboot: CPU 3 is now offline
[ 1141.208701] smpboot: CPU 4 is now offline
[ 1141.216871] smpboot: CPU 5 is now offline
[ 1141.327292] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1141.343760] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1141.364767] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1141.386821] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1141.612085] smpboot: CPU 4 is now offline
[ 1141.675869] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1141.798098] smpboot: CPU 4 is now offline
[ 1141.867863] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1141.986846] smpboot: CPU 3 is now offline
[ 1142.056827] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1142.182218] smpboot: CPU 4 is now offline
[ 1142.245827] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1142.374057] smpboot: CPU 2 is now offline
[ 1142.387103] smpboot: CPU 3 is now offline
[ 1142.401100] smpboot: CPU 4 is now offline
[ 1142.412199] smpboot: CPU 5 is now offline
[ 1142.520802] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1142.538814] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1142.556812] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1142.577823] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1142.804236] smpboot: CPU 5 is now offline
[ 1142.869827] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1142.991758] smpboot: CPU 2 is now offline
[ 1143.005087] smpboot: CPU 3 is now offline
[ 1143.018057] smpboot: CPU 4 is now offline
[ 1143.028118] smpboot: CPU 5 is now offline
[ 1143.137829] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1143.155850] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1143.175830] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1143.202830] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1143.423160] smpboot: CPU 3 is now offline
[ 1143.488828] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1143.611063] smpboot: CPU 2 is now offline
[ 1143.674758] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1143.798093] smpboot: CPU 2 is now offline
[ 1143.811098] smpboot: CPU 3 is now offline
[ 1143.821804] smpboot: CPU 4 is now offline
[ 1143.828745] smpboot: CPU 5 is now offline
[ 1143.938797] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1143.961827] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1143.979818] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1144.003754] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1144.225137] smpboot: CPU 4 is now offline
[ 1144.290834] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1389.090125] smpboot: CPU 5 is now offline
[ 1389.123873] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1389.172929] smpboot: CPU 4 is now offline
[ 1389.207930] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1389.261856] smpboot: CPU 4 is now offline
[ 1389.298793] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1389.352850] smpboot: CPU 3 is now offline
[ 1389.395835] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1389.449873] smpboot: CPU 2 is now offline
[ 1389.459606] smpboot: CPU 3 is now offline
[ 1389.465742] smpboot: CPU 4 is now offline
[ 1389.472604] smpboot: CPU 5 is now offline
[ 1389.580749] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1389.592786] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1389.608850] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1389.626873] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1389.749812] smpboot: CPU 3 is now offline
[ 1389.792768] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1389.847589] smpboot: CPU 4 is now offline
[ 1389.884794] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1389.937878] smpboot: CPU 3 is now offline
[ 1389.974762] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1390.029804] smpboot: CPU 2 is now offline
[ 1390.066764] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1390.123809] smpboot: CPU 5 is now offline
[ 1390.160761] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1390.217712] smpboot: CPU 2 is now offline
[ 1390.225744] smpboot: CPU 3 is now offline
[ 1390.237774] smpboot: CPU 4 is now offline
[ 1390.245863] smpboot: CPU 5 is now offline
[ 1390.357755] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1390.370765] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1390.391740] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1390.417760] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1390.542824] smpboot: CPU 2 is now offline
[ 1390.581820] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1390.634717] smpboot: CPU 2 is now offline
[ 1390.653596] smpboot: CPU 3 is now offline
[ 1390.665713] smpboot: CPU 4 is now offline
[ 1390.679626] smpboot: CPU 5 is now offline
[ 1390.789845] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1390.801799] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1390.822818] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1390.843809] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1390.966852] smpboot: CPU 5 is now offline
[ 1391.005765] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1391.057606] smpboot: CPU 2 is now offline
[ 1391.096756] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1391.155680] smpboot: CPU 4 is now offline
[ 1391.192879] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1391.245817] smpboot: CPU 2 is now offline
[ 1391.261835] smpboot: CPU 3 is now offline
[ 1391.279754] smpboot: CPU 4 is now offline
[ 1391.299860] smpboot: CPU 5 is now offline
[ 1391.409760] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1391.424794] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1391.442756] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1391.461745] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1391.576720] smpboot: CPU 3 is now offline
[ 1391.605770] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1391.660841] smpboot: CPU 2 is now offline
[ 1391.673621] smpboot: CPU 3 is now offline
[ 1391.686796] smpboot: CPU 4 is now offline
[ 1391.704786] smpboot: CPU 5 is now offline
[ 1391.815762] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1391.829759] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1391.850795] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1391.872770] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1391.998805] smpboot: CPU 5 is now offline
[ 1392.036804] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1392.097739] smpboot: CPU 5 is now offline
[ 1392.136799] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1392.199857] smpboot: CPU 2 is now offline
[ 1392.236765] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1392.292835] smpboot: CPU 2 is now offline
[ 1392.304685] smpboot: CPU 3 is now offline
[ 1392.312514] smpboot: CPU 4 is now offline
[ 1392.329736] smpboot: CPU 5 is now offline
[ 1392.440755] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1392.453779] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1392.478775] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1392.503800] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1392.627786] smpboot: CPU 3 is now offline
[ 1392.659798] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1392.717691] smpboot: CPU 2 is now offline
[ 1392.733585] smpboot: CPU 3 is now offline
[ 1392.745498] smpboot: CPU 4 is now offline
[ 1392.758667] smpboot: CPU 5 is now offline
[ 1392.867769] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1392.892826] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1392.915811] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1392.939800] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1393.069820] smpboot: CPU 3 is now offline
[ 1393.109771] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1393.161761] smpboot: CPU 2 is now offline
[ 1393.174440] smpboot: CPU 3 is now offline
[ 1393.192857] smpboot: CPU 4 is now offline
[ 1393.200745] smpboot: CPU 5 is now offline
[ 1393.311760] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1393.330778] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1393.350751] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1393.370765] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1393.492575] smpboot: CPU 2 is now offline
[ 1393.531774] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1393.592741] smpboot: CPU 2 is now offline
[ 1393.631794] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1393.689724] smpboot: CPU 5 is now offline
[ 1393.727771] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1393.782657] smpboot: CPU 2 is now offline
[ 1393.799613] smpboot: CPU 3 is now offline
[ 1393.813782] smpboot: CPU 4 is now offline
[ 1393.830459] smpboot: CPU 5 is now offline
[ 1393.941754] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1393.960768] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1393.980751] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1394.000751] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1394.127785] smpboot: CPU 5 is now offline
[ 1394.165757] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1394.219872] smpboot: CPU 2 is now offline
[ 1394.227617] smpboot: CPU 3 is now offline
[ 1394.239777] smpboot: CPU 4 is now offline
[ 1394.252611] smpboot: CPU 5 is now offline
[ 1394.364754] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1394.386764] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1394.408753] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1394.428761] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1394.551782] smpboot: CPU 4 is now offline
[ 1394.589748] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1394.645771] smpboot: CPU 2 is now offline
[ 1394.656528] smpboot: CPU 3 is now offline
[ 1394.668603] smpboot: CPU 4 is now offline
[ 1394.681598] smpboot: CPU 5 is now offline
[ 1394.790757] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1394.812743] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1394.837744] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1394.858793] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1394.980606] smpboot: CPU 3 is now offline
[ 1395.018764] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1395.068553] smpboot: CPU 2 is now offline
[ 1395.087854] smpboot: CPU 3 is now offline
[ 1395.107095] smpboot: CPU 4 is now offline
[ 1395.123553] smpboot: CPU 5 is now offline
[ 1395.232802] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1395.250768] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1395.270752] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1395.290788] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1395.412574] smpboot: CPU 5 is now offline
[ 1395.453772] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1395.508724] smpboot: CPU 2 is now offline
[ 1395.518711] smpboot: CPU 3 is now offline
[ 1395.535980] smpboot: CPU 4 is now offline
[ 1395.553579] smpboot: CPU 5 is now offline
[ 1395.664794] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1395.682746] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1395.702749] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1395.730807] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1395.853607] smpboot: CPU 3 is now offline
[ 1395.891790] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1395.949724] smpboot: CPU 2 is now offline
[ 1395.967582] smpboot: CPU 3 is now offline
[ 1395.982795] smpboot: CPU 4 is now offline
[ 1396.000819] smpboot: CPU 5 is now offline
[ 1396.109806] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1396.128779] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1396.149827] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1396.173756] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1396.305830] smpboot: CPU 5 is now offline
[ 1396.344808] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1396.399868] smpboot: CPU 2 is now offline
[ 1396.414202] smpboot: CPU 3 is now offline
[ 1396.433800] smpboot: CPU 4 is now offline
[ 1396.450607] smpboot: CPU 5 is now offline
[ 1396.561773] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1396.583762] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1396.607776] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1396.627771] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1396.751875] smpboot: CPU 2 is now offline
[ 1396.790771] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1396.846878] smpboot: CPU 2 is now offline
[ 1396.870848] smpboot: CPU 3 is now offline
[ 1396.896866] smpboot: CPU 4 is now offline
[ 1396.917830] smpboot: CPU 5 is now offline
[ 1397.027761] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1397.045754] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1397.066816] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1397.087772] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1397.214719] smpboot: CPU 3 is now offline
[ 1397.252781] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1397.303733] smpboot: CPU 3 is now offline
[ 1397.345751] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1397.407742] smpboot: CPU 2 is now offline
[ 1397.418714] smpboot: CPU 3 is now offline
[ 1397.430514] smpboot: CPU 4 is now offline
[ 1397.447721] smpboot: CPU 5 is now offline
[ 1397.557803] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1397.575792] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1397.595760] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1397.617755] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1397.739813] smpboot: CPU 5 is now offline
[ 1397.777758] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1397.831740] smpboot: CPU 4 is now offline
[ 1397.866766] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1397.927797] smpboot: CPU 3 is now offline
[ 1397.963771] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1398.020802] smpboot: CPU 2 is now offline
[ 1398.058762] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1398.110202] smpboot: CPU 2 is now offline
[ 1398.120654] smpboot: CPU 3 is now offline
[ 1398.142826] smpboot: CPU 4 is now offline
[ 1398.158805] smpboot: CPU 5 is now offline
[ 1398.267749] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1398.289756] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1398.309759] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1398.329753] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1398.451675] smpboot: CPU 2 is now offline
[ 1398.489773] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1398.547816] smpboot: CPU 2 is now offline
[ 1398.589757] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1398.646804] smpboot: CPU 2 is now offline
[ 1398.670735] smpboot: CPU 3 is now offline
[ 1398.689876] smpboot: CPU 4 is now offline
[ 1398.706721] smpboot: CPU 5 is now offline
[ 1398.818748] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1398.840763] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1398.860760] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1398.880775] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1399.002848] smpboot: CPU 3 is now offline
[ 1399.037757] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1399.094831] smpboot: CPU 2 is now offline
[ 1399.131774] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1399.187673] smpboot: CPU 3 is now offline
[ 1399.225802] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1399.285884] smpboot: CPU 4 is now offline
[ 1399.325754] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1399.380872] smpboot: CPU 4 is now offline
[ 1399.418770] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1399.471818] smpboot: CPU 2 is now offline
[ 1399.514771] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1399.576803] smpboot: CPU 3 is now offline
[ 1399.613756] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1399.669849] smpboot: CPU 4 is now offline
[ 1399.705775] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1399.759830] smpboot: CPU 2 is now offline
[ 1399.773809] smpboot: CPU 3 is now offline
[ 1399.791766] smpboot: CPU 4 is now offline
[ 1399.810911] smpboot: CPU 5 is now offline
[ 1399.922755] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1399.938761] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1399.963744] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1399.989743] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1400.019677] ------------[ cut here ]------------
[ 1400.020530] list_add double add: new=ffff8afdc0ac2248, prev=ffffffffbb95b7b0, next=ffff8afdc0ac2248.
[ 1400.022034] WARNING: CPU: 3 PID: 65655 at lib/list_debug.c:35 __list_add_valid_or_report+0x98/0xa0
[ 1400.023479] Modules linked in: crct10dif_pclmul(E) crc32_pclmul(E) crc32c_intel(E) ghash_clmulni_intel(E) sr_mod(E) cdrom(E) sha512_ssse3(E) serio_raw(E)
[ 1400.025655] CPU: 3 PID: 65655 Comm: bash Kdump: loaded Tainted: G        W   E       6.6.0+ #1
[ 1400.027147] Hardware name: QEMU Standard PC (i440FX + PIIX, 1996), BIOS rel-1.16.0-0-gd239552ce722-prebuilt.qemu.org 04/01/2014
[ 1400.028979] RIP: 0010:__list_add_valid_or_report+0x98/0xa0
[ 1400.030010] Code: 89 c6 4c 89 c2 48 c7 c7 50 45 68 ba e8 d1 ed 88 ff 0f 0b eb bd 48 89 f2 48 89 c1 48 89 fe 48 c7 c7 a0 45 68 ba e8 b8 ed 88 ff <0f> 0b eb a4 0f 1f 40 00 90 90 90 90 90 90 90 90 90 90 90 90 90 90
[ 1400.033072] RSP: 0018:ffffd11f44cdbd20 EFLAGS: 00010082
[ 1400.034039] RAX: 0000000000000000 RBX: ffffd11f44cdbd58 RCX: 0000000000000027
[ 1400.035288] RDX: ffff8afdfbba1688 RSI: 0000000000000001 RDI: ffff8afdfbba1680
[ 1400.036569] RBP: ffff8afdc0ac2000 R08: 0000000000000000 R09: ffffd11f44cdbba8
[ 1400.037854] R10: 0000000000000003 R11: ffffffffbabe2808 R12: ffff8afdc0ac2248
[ 1400.039086] R13: ffff8afdc0ac2248 R14: ffffd11f44cdbd58 R15: ffffffffbb95b7a8
[ 1400.040319] FS:  00007fa880157740(0000) GS:ffff8afdfbb80000(0000) knlGS:0000000000000000
[ 1400.041742] CS:  0010 DS: 0000 ES: 0000 CR0: 0000000080050033
[ 1400.042776] CR2: 000056033e8f01c0 CR3: 0000000112934003 CR4: 00000000003706e0
[ 1400.044026] Call Trace:
[ 1400.044526]  <TASK>
[ 1400.045030]  remote_partition_enable+0x104/0x170
[ 1400.045921]  update_prstate+0x31f/0x390
[ 1400.046632]  sched_partition_write+0xb7/0x180
[ 1400.047416]  kernfs_fop_write_iter+0x12e/0x210
[ 1400.048218]  new_sync_write+0xcb/0x170
[ 1400.048921]  vfs_write+0x1d6/0x260
[ 1400.049558]  ksys_write+0x63/0xe0
[ 1400.050191]  do_syscall_64+0x55/0x100
[ 1400.050884]  entry_SYSCALL_64_after_hwframe+0x78/0xe2
[ 1400.051985] RIP: 0033:0x7fa880250704
[ 1400.052855] Code: c7 00 16 00 00 00 b8 ff ff ff ff c3 66 2e 0f 1f 84 00 00 00 00 00 f3 0f 1e fa 80 3d 85 ac 0d 00 00 74 13 b8 01 00 00 00 0f 05 <48> 3d 00 f0 ff ff 77 54 c3 0f 1f 00 48 83 ec 28 48 89 54 24 18 48
[ 1400.055920] RSP: 002b:00007ffcad677c48 EFLAGS: 00000202 ORIG_RAX: 0000000000000001
[ 1400.057219] RAX: ffffffffffffffda RBX: 0000000000000005 RCX: 00007fa880250704
[ 1400.058458] RDX: 0000000000000005 RSI: 000056033e8f01c0 RDI: 0000000000000001
[ 1400.059659] RBP: 000056033e8f01c0 R08: 0000000000000073 R09: 0000000000000001
[ 1400.060857] R10: 0000000000000000 R11: 0000000000000202 R12: 0000000000000005
[ 1400.062403] R13: 00007fa8803245c0 R14: 00007fa880321f40 R15: 000056031042e790
[ 1400.063651]  </TASK>
[ 1400.064133] ---[ end trace 0000000000000000 ]---
[ 1400.111876] smpboot: CPU 5 is now offline
[ 1400.147755] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1400.203799] smpboot: CPU 2 is now offline
[ 1400.238755] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1400.293786] smpboot: CPU 2 is now offline
[ 1400.309805] smpboot: CPU 3 is now offline
[ 1400.327779] smpboot: CPU 4 is now offline
[ 1400.345807] smpboot: CPU 5 is now offline
[ 1400.456754] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1400.474750] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1400.498750] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1400.530775] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1400.652779] smpboot: CPU 2 is now offline
[ 1400.691796] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1400.746829] smpboot: CPU 2 is now offline
[ 1400.783753] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1400.837814] smpboot: CPU 3 is now offline
[ 1400.875750] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1400.931790] smpboot: CPU 5 is now offline
[ 1400.973753] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1401.030749] smpboot: CPU 4 is now offline
[ 1401.065796] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1402.884876] smpboot: CPU 3 is now offline
[ 1402.921123] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1402.975788] smpboot: CPU 2 is now offline
[ 1403.008808] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1403.058226] smpboot: CPU 5 is now offline
[ 1403.097750] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1403.152768] smpboot: CPU 4 is now offline
[ 1403.191769] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1403.243774] smpboot: CPU 2 is now offline
[ 1403.276757] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1403.326964] smpboot: CPU 4 is now offline
[ 1403.363806] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1403.412479] smpboot: CPU 2 is now offline
[ 1403.447798] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1403.503819] smpboot: CPU 5 is now offline
[ 1403.539762] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1403.592732] smpboot: CPU 2 is now offline
[ 1403.629867] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1403.684768] smpboot: CPU 2 is now offline
[ 1403.722805] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1403.778729] smpboot: CPU 2 is now offline
[ 1403.786709] smpboot: CPU 3 is now offline
[ 1403.799790] smpboot: CPU 4 is now offline
[ 1403.812505] smpboot: CPU 5 is now offline
[ 1403.922806] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1403.968754] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1403.990809] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1404.014759] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1404.140822] smpboot: CPU 3 is now offline
[ 1404.181772] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1404.238824] smpboot: CPU 2 is now offline
[ 1404.262745] smpboot: CPU 3 is now offline
[ 1404.280620] smpboot: CPU 4 is now offline
[ 1404.297630] smpboot: CPU 5 is now offline
[ 1404.405757] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1404.420763] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1404.438788] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1404.461798] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1404.588863] smpboot: CPU 5 is now offline
[ 1404.623760] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1404.678666] smpboot: CPU 5 is now offline
[ 1404.715748] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1404.767739] smpboot: CPU 2 is now offline
[ 1404.811765] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1404.880770] smpboot: CPU 3 is now offline
[ 1404.918808] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1404.973790] smpboot: CPU 3 is now offline
[ 1405.004767] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1405.065918] smpboot: CPU 5 is now offline
[ 1405.102782] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1405.161680] smpboot: CPU 2 is now offline
[ 1405.189717] smpboot: CPU 3 is now offline
[ 1405.202633] smpboot: CPU 4 is now offline
[ 1405.212643] smpboot: CPU 5 is now offline
[ 1405.320760] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1405.332743] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1405.350746] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1405.372793] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1405.497763] smpboot: CPU 3 is now offline
[ 1405.535759] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1405.588772] smpboot: CPU 3 is now offline
[ 1405.627758] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1405.682719] smpboot: CPU 2 is now offline
[ 1405.699613] smpboot: CPU 3 is now offline
[ 1405.722764] smpboot: CPU 4 is now offline
[ 1405.739774] smpboot: CPU 5 is now offline
[ 1405.851753] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1405.872752] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1405.892795] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1405.913800] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1406.035807] smpboot: CPU 4 is now offline
[ 1406.077822] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1406.129772] smpboot: CPU 5 is now offline
[ 1406.167771] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1406.224766] smpboot: CPU 4 is now offline
[ 1406.262803] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1406.324809] smpboot: CPU 4 is now offline
[ 1406.360777] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1406.414831] smpboot: CPU 2 is now offline
[ 1406.427814] smpboot: CPU 3 is now offline
[ 1406.446798] smpboot: CPU 4 is now offline
[ 1406.456714] smpboot: CPU 5 is now offline
[ 1406.565760] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1406.576761] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1406.592758] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1406.608773] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1406.731769] smpboot: CPU 2 is now offline
[ 1406.768749] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1406.824766] smpboot: CPU 5 is now offline
[ 1406.870799] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1406.928659] smpboot: CPU 2 is now offline
[ 1406.949752] smpboot: CPU 3 is now offline
[ 1406.957613] smpboot: CPU 4 is now offline
[ 1406.970715] smpboot: CPU 5 is now offline
[ 1407.081756] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1407.095760] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1407.112797] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1407.133798] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1407.264850] smpboot: CPU 3 is now offline
[ 1407.302812] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1407.354789] smpboot: CPU 5 is now offline
[ 1407.393802] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1407.452783] smpboot: CPU 5 is now offline
[ 1407.500764] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1407.558784] smpboot: CPU 5 is now offline
[ 1407.596810] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1407.622175] ------------[ cut here ]------------
[ 1407.623213] WARNING: CPU: 4 PID: 66636 at kernel/cgroup/cpuset.c:1753 remote_partition_disable+0x12f/0x140
[ 1407.624989] Modules linked in: crct10dif_pclmul(E) crc32_pclmul(E) crc32c_intel(E) ghash_clmulni_intel(E) sr_mod(E) cdrom(E) sha512_ssse3(E) serio_raw(E)
[ 1407.627421] CPU: 4 PID: 66636 Comm: bash Kdump: loaded Tainted: G        W   E       6.6.0+ #1
[ 1407.629031] Hardware name: QEMU Standard PC (i440FX + PIIX, 1996), BIOS rel-1.16.0-0-gd239552ce722-prebuilt.qemu.org 04/01/2014
[ 1407.631092] RIP: 0010:remote_partition_disable+0x12f/0x140
[ 1407.632181] Code: 75 10 48 c7 c7 20 94 c4 ba e8 4d bb ff ff 48 89 ea 5b 31 f6 5d 48 c7 c7 20 94 c4 ba 41 5c e9 48 ed ff ff 0f 0b e9 00 ff ff ff <0f> 0b e9 17 ff ff ff 66 2e 0f 1f 84 00 00 00 00 00 90 90 90 90 90
[ 1407.635559] RSP: 0018:ffffd11f447f3d30 EFLAGS: 00010246
[ 1407.636658] RAX: 0000000000000000 RBX: ffff8afdd8f9f400 RCX: 00000000fffffffa
[ 1407.638030] RDX: fffffffffffffffb RSI: 0000000000000000 RDI: ffff8afdc004fb10
[ 1407.639492] RBP: ffffd11f447f3d58 R08: ffff8afdc087be80 R09: ffff8afdfbb441a8
[ 1407.640880] R10: 0000000000000000 R11: 0000000000000000 R12: ffff8afdd8f9f648
[ 1407.642233] R13: 0000000000000000 R14: ffffd11f447f3d58 R15: ffffffffbb95b7a8
[ 1407.643608] FS:  00007f7b80fe8740(0000) GS:ffff8afdfbc00000(0000) knlGS:0000000000000000
[ 1407.645149] CS:  0010 DS: 0000 ES: 0000 CR0: 0000000080050033
[ 1407.646300] CR2: 000055614d2d01c2 CR3: 000000010dda4003 CR4: 00000000003706e0
[ 1407.647752] Call Trace:
[ 1407.648468]  <TASK>
[ 1407.649060]  update_prstate+0x24b/0x390
[ 1407.649988]  sched_partition_write+0xb7/0x180
[ 1407.651137]  kernfs_fop_write_iter+0x12e/0x210
[ 1407.652104]  new_sync_write+0xcb/0x170
[ 1407.652957]  vfs_write+0x1d6/0x260
[ 1407.653748]  ksys_write+0x63/0xe0
[ 1407.654463]  do_syscall_64+0x55/0x100
[ 1407.655288]  entry_SYSCALL_64_after_hwframe+0x78/0xe2
[ 1407.656365] RIP: 0033:0x7f7b810e1704
[ 1407.657167] Code: c7 00 16 00 00 00 b8 ff ff ff ff c3 66 2e 0f 1f 84 00 00 00 00 00 f3 0f 1e fa 80 3d 85 ac 0d 00 00 74 13 b8 01 00 00 00 0f 05 <48> 3d 00 f0 ff ff 77 54 c3 0f 1f 00 48 83 ec 28 48 89 54 24 18 48
[ 1407.660607] RSP: 002b:00007ffe44bc9898 EFLAGS: 00000202 ORIG_RAX: 0000000000000001
[ 1407.662415] RAX: ffffffffffffffda RBX: 0000000000000007 RCX: 00007f7b810e1704
[ 1407.664090] RDX: 0000000000000007 RSI: 000055614d2d01c0 RDI: 0000000000000001
[ 1407.665408] RBP: 000055614d2d01c0 R08: 0000000000000073 R09: 0000000000000001
[ 1407.666978] R10: 0000000000000000 R11: 0000000000000202 R12: 0000000000000007
[ 1407.668358] R13: 00007f7b811b55c0 R14: 00007f7b811b2f40 R15: 00005561291f2790
[ 1407.669731]  </TASK>
[ 1407.670237] ---[ end trace 0000000000000000 ]---
[ 1407.690282] smpboot: CPU 2 is now offline
[ 1407.724783] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1407.776862] smpboot: CPU 4 is now offline
[ 1407.812774] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1407.866654] smpboot: CPU 2 is now offline
[ 1407.888757] smpboot: CPU 3 is now offline
[ 1407.903187] smpboot: CPU 4 is now offline
[ 1407.915780] smpboot: CPU 5 is now offline
[ 1408.027759] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1408.050773] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1408.069837] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1408.091776] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1408.219901] smpboot: CPU 4 is now offline
[ 1408.258775] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1408.314903] smpboot: CPU 5 is now offline
[ 1408.354802] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1408.408619] smpboot: CPU 2 is now offline
[ 1408.446779] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1408.502775] smpboot: CPU 2 is now offline
[ 1408.540816] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1408.593124] smpboot: CPU 2 is now offline
[ 1408.610786] smpboot: CPU 3 is now offline
[ 1408.626959] smpboot: CPU 4 is now offline
[ 1408.639672] smpboot: CPU 5 is now offline
[ 1408.751760] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1408.771762] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1408.795762] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1408.815805] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1410.672607] smpboot: CPU 2 is now offline
[ 1410.707795] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1410.756813] smpboot: CPU 2 is now offline
[ 1410.768776] smpboot: CPU 3 is now offline
[ 1410.781643] smpboot: CPU 4 is now offline
[ 1410.789517] smpboot: CPU 5 is now offline
[ 1410.898751] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1410.913801] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1410.928810] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1410.947778] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1411.067767] smpboot: CPU 2 is now offline
[ 1411.101808] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1411.155807] smpboot: CPU 2 is now offline
[ 1411.169726] smpboot: CPU 3 is now offline
[ 1411.181713] smpboot: CPU 4 is now offline
[ 1411.188460] smpboot: CPU 5 is now offline
[ 1411.298755] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1411.317763] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1411.339752] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1411.360795] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1411.485750] smpboot: CPU 5 is now offline
[ 1411.521794] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1411.572713] smpboot: CPU 2 is now offline
[ 1411.589662] smpboot: CPU 3 is now offline
[ 1411.608726] smpboot: CPU 4 is now offline
[ 1411.627759] smpboot: CPU 5 is now offline
[ 1411.737797] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1411.755747] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1411.775795] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1411.797757] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1411.923731] smpboot: CPU 2 is now offline
[ 1411.962804] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1412.018765] smpboot: CPU 2 is now offline
[ 1412.032755] smpboot: CPU 3 is now offline
[ 1412.053727] smpboot: CPU 4 is now offline
[ 1412.069608] smpboot: CPU 5 is now offline
[ 1412.178749] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1412.191792] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1412.206746] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1412.221800] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1412.346736] smpboot: CPU 5 is now offline
[ 1412.384762] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1412.438857] smpboot: CPU 2 is now offline
[ 1412.474794] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1412.524688] smpboot: CPU 2 is now offline
[ 1412.559797] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1412.616825] smpboot: CPU 3 is now offline
[ 1412.653793] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1412.704657] smpboot: CPU 4 is now offline
[ 1412.737748] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1412.788640] smpboot: CPU 2 is now offline
[ 1412.824757] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1412.878881] smpboot: CPU 2 is now offline
[ 1412.888490] smpboot: CPU 3 is now offline
[ 1412.901571] smpboot: CPU 4 is now offline
[ 1412.915522] smpboot: CPU 5 is now offline
[ 1413.025757] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1413.038758] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1413.053759] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1413.072864] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1413.193755] smpboot: CPU 2 is now offline
[ 1413.239796] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1413.298818] smpboot: CPU 3 is now offline
[ 1413.352804] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1413.404625] smpboot: CPU 2 is now offline
[ 1413.423647] smpboot: CPU 3 is now offline
[ 1413.436773] smpboot: CPU 4 is now offline
[ 1413.454778] smpboot: CPU 5 is now offline
[ 1413.563763] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1413.577762] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1413.592836] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1413.611756] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1413.744241] smpboot: CPU 2 is now offline
[ 1413.783776] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1413.848762] smpboot: CPU 2 is now offline
[ 1413.861689] smpboot: CPU 3 is now offline
[ 1413.870525] smpboot: CPU 4 is now offline
[ 1413.881618] smpboot: CPU 5 is now offline
[ 1413.991763] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1414.005792] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1414.026762] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1414.046780] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1414.171806] smpboot: CPU 2 is now offline
[ 1414.210799] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1414.261832] smpboot: CPU 3 is now offline
[ 1414.306759] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1414.361720] smpboot: CPU 2 is now offline
[ 1414.368677] smpboot: CPU 3 is now offline
[ 1414.382668] smpboot: CPU 4 is now offline
[ 1414.394510] smpboot: CPU 5 is now offline
[ 1414.504748] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1414.529803] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1414.549797] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1414.577748] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1414.703624] smpboot: CPU 2 is now offline
[ 1414.741105] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1414.795711] smpboot: CPU 4 is now offline
[ 1414.831804] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1414.883678] smpboot: CPU 5 is now offline
[ 1414.922799] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1414.978735] smpboot: CPU 5 is now offline
[ 1415.017804] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1415.070768] smpboot: CPU 3 is now offline
[ 1415.107757] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1415.164744] smpboot: CPU 4 is now offline
[ 1415.203749] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1415.258906] smpboot: CPU 5 is now offline
[ 1415.294809] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1415.351655] smpboot: CPU 2 is now offline
[ 1415.369573] smpboot: CPU 3 is now offline
[ 1415.388725] smpboot: CPU 4 is now offline
[ 1415.404658] smpboot: CPU 5 is now offline
[ 1415.516748] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1415.537746] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1415.565791] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1415.589801] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1415.712662] smpboot: CPU 5 is now offline
[ 1415.750798] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1415.805673] smpboot: CPU 5 is now offline
[ 1415.846802] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1415.903687] smpboot: CPU 2 is now offline
[ 1415.940749] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1415.993722] smpboot: CPU 4 is now offline
[ 1416.030799] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1416.081715] smpboot: CPU 4 is now offline
[ 1416.118801] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1416.170663] smpboot: CPU 4 is now offline
[ 1416.206751] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1416.261798] smpboot: CPU 2 is now offline
[ 1416.299771] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1416.355734] smpboot: CPU 5 is now offline
[ 1416.395804] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1416.452808] smpboot: CPU 4 is now offline
[ 1416.490809] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1416.544694] smpboot: CPU 3 is now offline
[ 1416.581800] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1416.632732] smpboot: CPU 2 is now offline
[ 1416.672770] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1416.728722] smpboot: CPU 2 is now offline
[ 1416.742662] smpboot: CPU 3 is now offline
[ 1416.766711] smpboot: CPU 4 is now offline
[ 1416.783693] smpboot: CPU 5 is now offline
[ 1416.895771] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1416.911742] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1416.928748] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1416.946755] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1417.067726] smpboot: CPU 4 is now offline
[ 1417.107749] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1417.165633] smpboot: CPU 2 is now offline
[ 1417.202749] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1417.255715] smpboot: CPU 4 is now offline
[ 1417.291747] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1417.344574] smpboot: CPU 3 is now offline
[ 1417.382795] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1417.439726] smpboot: CPU 4 is now offline
[ 1417.475799] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1417.533716] smpboot: CPU 2 is now offline
[ 1417.551883] smpboot: CPU 3 is now offline
[ 1417.569688] smpboot: CPU 4 is now offline
[ 1417.586634] smpboot: CPU 5 is now offline
[ 1417.695747] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1417.710762] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1417.731772] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1417.748762] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1417.871722] smpboot: CPU 5 is now offline
[ 1417.906804] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1417.969725] smpboot: CPU 2 is now offline
[ 1417.987778] smpboot: CPU 3 is now offline
[ 1418.003629] smpboot: CPU 4 is now offline
[ 1418.010740] smpboot: CPU 5 is now offline
[ 1418.120757] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1418.137751] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1418.165749] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1418.187803] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1418.310728] smpboot: CPU 4 is now offline
[ 1418.347753] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1418.402739] smpboot: CPU 5 is now offline
[ 1418.440774] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1418.491744] smpboot: CPU 5 is now offline
[ 1418.527767] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1418.587752] smpboot: CPU 2 is now offline
[ 1418.603832] smpboot: CPU 3 is now offline
[ 1418.621734] smpboot: CPU 4 is now offline
[ 1418.638497] smpboot: CPU 5 is now offline
[ 1418.749754] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1418.767749] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1418.787749] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1418.811790] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1418.935687] smpboot: CPU 4 is now offline
[ 1418.972759] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1419.027728] smpboot: CPU 2 is now offline
[ 1419.045677] smpboot: CPU 3 is now offline
[ 1419.066682] smpboot: CPU 4 is now offline
[ 1419.082732] smpboot: CPU 5 is now offline
[ 1419.193783] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1419.213798] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1419.231773] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1419.248806] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1419.372888] smpboot: CPU 4 is now offline
[ 1419.415791] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1419.470752] smpboot: CPU 2 is now offline
[ 1419.507784] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1419.559714] smpboot: CPU 5 is now offline
[ 1419.599787] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1419.657110] smpboot: CPU 2 is now offline
[ 1419.695779] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1419.751795] smpboot: CPU 2 is now offline
[ 1419.769728] smpboot: CPU 3 is now offline
[ 1419.790074] smpboot: CPU 4 is now offline
[ 1419.806844] smpboot: CPU 5 is now offline
[ 1419.917762] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1419.929761] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1419.950896] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1419.969803] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1420.093760] smpboot: CPU 4 is now offline
[ 1420.131802] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1420.182695] smpboot: CPU 4 is now offline
[ 1420.218758] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1420.277756] smpboot: CPU 2 is now offline
[ 1420.298711] smpboot: CPU 3 is now offline
[ 1420.317724] smpboot: CPU 4 is now offline
[ 1420.335712] smpboot: CPU 5 is now offline
[ 1420.445758] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1420.461761] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1420.476784] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1420.494770] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1420.617793] smpboot: CPU 4 is now offline
[ 1420.656757] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1420.715730] smpboot: CPU 4 is now offline
[ 1420.752792] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1420.809695] smpboot: CPU 4 is now offline
[ 1420.847756] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1420.902981] smpboot: CPU 4 is now offline
[ 1420.941769] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1420.992709] smpboot: CPU 4 is now offline
[ 1421.027763] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1421.081753] smpboot: CPU 2 is now offline
[ 1421.119761] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1421.170676] smpboot: CPU 2 is now offline
[ 1421.184836] smpboot: CPU 3 is now offline
[ 1421.208662] smpboot: CPU 4 is now offline
[ 1421.225609] smpboot: CPU 5 is now offline
[ 1421.333753] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1421.346755] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1421.363802] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1421.379789] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1421.500740] smpboot: CPU 5 is now offline
[ 1421.536746] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1421.590789] smpboot: CPU 2 is now offline
[ 1421.604698] smpboot: CPU 3 is now offline
[ 1421.621736] smpboot: CPU 4 is now offline
[ 1421.634697] smpboot: CPU 5 is now offline
[ 1421.744746] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1421.759748] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1421.774804] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1421.796800] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1421.921712] smpboot: CPU 4 is now offline
[ 1421.958796] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1422.017682] smpboot: CPU 5 is now offline
[ 1422.056794] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1422.106648] smpboot: CPU 5 is now offline
[ 1422.144794] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1422.208589] smpboot: CPU 2 is now offline
[ 1422.250798] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1422.309682] smpboot: CPU 3 is now offline
[ 1422.345770] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1422.404694] smpboot: CPU 4 is now offline
[ 1422.444807] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1422.499788] smpboot: CPU 4 is now offline
[ 1422.537794] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1422.594818] smpboot: CPU 3 is now offline
[ 1422.634755] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1422.689483] smpboot: CPU 2 is now offline
[ 1422.700644] smpboot: CPU 3 is now offline
[ 1422.720556] smpboot: CPU 4 is now offline
[ 1422.737799] smpboot: CPU 5 is now offline
[ 1422.846755] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1422.858772] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1422.877755] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1422.895803] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1423.032710] smpboot: CPU 5 is now offline
[ 1423.070806] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1423.129729] smpboot: CPU 4 is now offline
[ 1423.166760] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1423.229648] smpboot: CPU 2 is now offline
[ 1423.254797] smpboot: CPU 3 is now offline
[ 1423.275679] smpboot: CPU 4 is now offline
[ 1423.295666] smpboot: CPU 5 is now offline
[ 1423.404774] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1423.417793] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1423.434787] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1423.453762] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1423.578681] smpboot: CPU 4 is now offline
[ 1423.615760] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1423.671641] smpboot: CPU 5 is now offline
[ 1423.710785] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1423.764737] smpboot: CPU 2 is now offline
[ 1423.778616] smpboot: CPU 3 is now offline
[ 1423.802722] smpboot: CPU 4 is now offline
[ 1423.819832] smpboot: CPU 5 is now offline
[ 1423.929749] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1423.947767] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1423.964747] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1423.984751] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1424.106682] smpboot: CPU 5 is now offline
[ 1424.143802] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1424.194669] smpboot: CPU 5 is now offline
[ 1424.232757] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1424.286888] smpboot: CPU 2 is now offline
[ 1424.310753] smpboot: CPU 3 is now offline
[ 1424.329642] smpboot: CPU 4 is now offline
[ 1424.347645] smpboot: CPU 5 is now offline
[ 1424.461762] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1424.478759] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1424.501766] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1424.519769] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1424.648733] smpboot: CPU 5 is now offline
[ 1424.684775] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1424.746700] smpboot: CPU 4 is now offline
[ 1424.783775] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1424.841727] smpboot: CPU 5 is now offline
[ 1424.880790] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1424.937678] smpboot: CPU 4 is now offline
[ 1424.977789] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1425.033825] smpboot: CPU 2 is now offline
[ 1425.046621] smpboot: CPU 3 is now offline
[ 1425.065944] smpboot: CPU 4 is now offline
[ 1425.087558] smpboot: CPU 5 is now offline
[ 1425.197775] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1425.210784] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1425.231780] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1425.254777] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1425.383741] smpboot: CPU 3 is now offline
[ 1425.422807] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1425.485648] smpboot: CPU 2 is now offline
[ 1425.524773] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1425.577695] smpboot: CPU 4 is now offline
[ 1425.612787] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1425.667669] smpboot: CPU 3 is now offline
[ 1425.705798] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1425.758643] smpboot: CPU 2 is now offline
[ 1425.770633] smpboot: CPU 3 is now offline
[ 1425.781793] smpboot: CPU 4 is now offline
[ 1425.789562] smpboot: CPU 5 is now offline
[ 1425.900769] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1425.914753] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1425.933750] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1425.955806] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1426.081687] smpboot: CPU 4 is now offline
[ 1426.120843] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1426.179602] smpboot: CPU 3 is now offline
[ 1426.217966] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1426.275679] smpboot: CPU 3 is now offline
[ 1426.311772] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1426.368866] smpboot: CPU 2 is now offline
[ 1426.385741] smpboot: CPU 3 is now offline
[ 1426.402673] smpboot: CPU 4 is now offline
[ 1426.411596] smpboot: CPU 5 is now offline
[ 1426.520770] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1426.539775] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1426.559754] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1426.580757] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1426.706688] smpboot: CPU 2 is now offline
[ 1426.747781] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1426.806711] smpboot: CPU 4 is now offline
[ 1426.846780] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1426.899693] smpboot: CPU 2 is now offline
[ 1426.922663] smpboot: CPU 3 is now offline
[ 1426.940711] smpboot: CPU 4 is now offline
[ 1426.957677] smpboot: CPU 5 is now offline
[ 1427.069756] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1427.090757] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1427.120761] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1427.140787] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1427.265779] smpboot: CPU 2 is now offline
[ 1427.307787] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1427.363742] smpboot: CPU 2 is now offline
[ 1427.384680] smpboot: CPU 3 is now offline
[ 1427.407233] smpboot: CPU 4 is now offline
[ 1427.424815] smpboot: CPU 5 is now offline
[ 1427.533776] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1427.546786] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1427.567756] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1427.587794] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1427.713661] smpboot: CPU 3 is now offline
[ 1427.751803] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1427.806698] smpboot: CPU 5 is now offline
[ 1427.843828] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1427.899742] smpboot: CPU 2 is now offline
[ 1427.921650] smpboot: CPU 3 is now offline
[ 1427.942596] smpboot: CPU 4 is now offline
[ 1427.958686] smpboot: CPU 5 is now offline
[ 1428.067779] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1428.083747] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1428.106778] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1428.126772] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1428.253656] smpboot: CPU 3 is now offline
[ 1428.291835] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1428.345764] smpboot: CPU 4 is now offline
[ 1428.383778] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1428.437689] smpboot: CPU 3 is now offline
[ 1428.480785] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1428.542664] smpboot: CPU 2 is now offline
[ 1428.552813] smpboot: CPU 3 is now offline
[ 1428.565740] smpboot: CPU 4 is now offline
[ 1428.581564] smpboot: CPU 5 is now offline
[ 1428.696803] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1428.712764] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1428.737789] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1428.753775] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1428.874552] smpboot: CPU 5 is now offline
[ 1428.916830] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1428.978685] smpboot: CPU 3 is now offline
[ 1429.018796] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1429.072778] smpboot: CPU 2 is now offline
[ 1429.089809] smpboot: CPU 3 is now offline
[ 1429.112725] smpboot: CPU 4 is now offline
[ 1429.129684] smpboot: CPU 5 is now offline
[ 1429.239781] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1429.256773] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1429.270783] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1429.290754] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1429.416656] smpboot: CPU 5 is now offline
[ 1429.454812] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1429.507134] smpboot: CPU 4 is now offline
[ 1429.542781] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1429.597728] smpboot: CPU 3 is now offline
[ 1429.634829] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1429.693678] smpboot: CPU 2 is now offline
[ 1429.713594] smpboot: CPU 3 is now offline
[ 1429.731633] smpboot: CPU 4 is now offline
[ 1429.747817] smpboot: CPU 5 is now offline
[ 1429.859775] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1429.876765] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1429.890784] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1429.907807] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1430.032669] smpboot: CPU 5 is now offline
[ 1430.068836] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1430.125799] smpboot: CPU 2 is now offline
[ 1430.164768] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1430.220641] smpboot: CPU 2 is now offline
[ 1430.243763] smpboot: CPU 3 is now offline
[ 1430.269724] smpboot: CPU 4 is now offline
[ 1430.286616] smpboot: CPU 5 is now offline
[ 1430.397911] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1430.410753] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1430.434789] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1430.456802] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1430.578621] smpboot: CPU 5 is now offline
[ 1430.618760] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1430.673034] smpboot: CPU 4 is now offline
[ 1430.715777] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1430.774474] smpboot: CPU 2 is now offline
[ 1430.794633] smpboot: CPU 3 is now offline
[ 1430.823674] smpboot: CPU 4 is now offline
[ 1430.842613] smpboot: CPU 5 is now offline
[ 1430.950775] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1430.962779] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1430.980810] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1430.995800] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1431.119980] smpboot: CPU 2 is now offline
[ 1431.161804] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1431.218676] smpboot: CPU 5 is now offline
[ 1431.260773] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1431.318683] smpboot: CPU 2 is now offline
[ 1431.332915] smpboot: CPU 3 is now offline
[ 1431.351733] smpboot: CPU 4 is now offline
[ 1431.369719] smpboot: CPU 5 is now offline
[ 1431.481771] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1431.498775] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1431.519765] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1431.542792] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1431.668666] smpboot: CPU 2 is now offline
[ 1431.708767] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1431.762643] smpboot: CPU 2 is now offline
[ 1431.774724] smpboot: CPU 3 is now offline
[ 1431.796835] smpboot: CPU 4 is now offline
[ 1431.813690] smpboot: CPU 5 is now offline
[ 1431.924751] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1431.939787] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1431.951805] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1431.969833] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1432.090722] smpboot: CPU 5 is now offline
[ 1432.124804] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1432.180659] smpboot: CPU 5 is now offline
[ 1432.212815] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1432.264686] smpboot: CPU 5 is now offline
[ 1432.300803] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1432.358652] smpboot: CPU 4 is now offline
[ 1432.398845] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1432.453675] smpboot: CPU 3 is now offline
[ 1432.490747] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1432.541757] smpboot: CPU 2 is now offline
[ 1432.560611] smpboot: CPU 3 is now offline
[ 1432.580521] smpboot: CPU 4 is now offline
[ 1432.597619] smpboot: CPU 5 is now offline
[ 1432.708770] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1432.724773] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1432.738821] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1432.759817] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1432.884691] smpboot: CPU 5 is now offline
[ 1432.924830] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1432.979651] smpboot: CPU 2 is now offline
[ 1432.993628] smpboot: CPU 3 is now offline
[ 1433.016650] smpboot: CPU 4 is now offline
[ 1433.036603] smpboot: CPU 5 is now offline
[ 1433.148783] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1433.166781] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1433.190779] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1433.210778] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1433.336922] smpboot: CPU 2 is now offline
[ 1433.374756] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1433.433676] smpboot: CPU 5 is now offline
[ 1433.472757] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1433.527714] smpboot: CPU 5 is now offline
[ 1433.564833] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1433.616598] smpboot: CPU 4 is now offline
[ 1433.658782] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1433.711732] smpboot: CPU 2 is now offline
[ 1433.729722] smpboot: CPU 3 is now offline
[ 1433.750645] smpboot: CPU 4 is now offline
[ 1433.767550] smpboot: CPU 5 is now offline
[ 1433.879759] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1433.898779] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1433.919770] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1433.943767] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1434.066928] smpboot: CPU 2 is now offline
[ 1434.105756] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1434.158656] smpboot: CPU 4 is now offline
[ 1434.198756] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1434.259750] smpboot: CPU 5 is now offline
[ 1434.300783] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1434.358683] smpboot: CPU 2 is now offline
[ 1434.368636] smpboot: CPU 3 is now offline
[ 1434.381645] smpboot: CPU 4 is now offline
[ 1434.400621] smpboot: CPU 5 is now offline
[ 1434.509753] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1434.531752] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1434.552754] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1434.571781] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1434.693689] smpboot: CPU 4 is now offline
[ 1434.733881] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1434.796713] smpboot: CPU 5 is now offline
[ 1434.834847] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1434.890680] smpboot: CPU 5 is now offline
[ 1434.925793] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1434.977676] smpboot: CPU 5 is now offline
[ 1435.014776] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1435.068683] smpboot: CPU 2 is now offline
[ 1435.104828] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1435.159715] smpboot: CPU 4 is now offline
[ 1435.197781] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1435.253809] smpboot: CPU 5 is now offline
[ 1435.291857] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1435.345776] smpboot: CPU 2 is now offline
[ 1435.383785] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1435.440750] smpboot: CPU 2 is now offline
[ 1435.448642] smpboot: CPU 3 is now offline
[ 1435.465668] smpboot: CPU 4 is now offline
[ 1435.476797] smpboot: CPU 5 is now offline
[ 1435.585772] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1435.603777] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1435.623767] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1435.643797] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1435.768688] smpboot: CPU 5 is now offline
[ 1435.805777] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1435.860679] smpboot: CPU 5 is now offline
[ 1435.898777] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1435.952763] smpboot: CPU 2 is now offline
[ 1435.966581] smpboot: CPU 3 is now offline
[ 1435.986687] smpboot: CPU 4 is now offline
[ 1436.004712] smpboot: CPU 5 is now offline
[ 1436.112775] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1436.130778] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1436.154795] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1436.174835] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1436.298741] smpboot: CPU 3 is now offline
[ 1436.333781] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1436.389947] smpboot: CPU 2 is now offline
[ 1436.401863] smpboot: CPU 3 is now offline
[ 1436.411845] smpboot: CPU 4 is now offline
[ 1436.418615] smpboot: CPU 5 is now offline
[ 1436.531783] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1436.550787] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1436.570784] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1436.590795] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1436.717453] smpboot: CPU 3 is now offline
[ 1436.753837] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1436.808758] smpboot: CPU 3 is now offline
[ 1436.845765] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1436.905629] smpboot: CPU 2 is now offline
[ 1436.913612] smpboot: CPU 3 is now offline
[ 1436.932588] smpboot: CPU 4 is now offline
[ 1436.948591] smpboot: CPU 5 is now offline
[ 1437.061751] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1437.080771] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1437.104774] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1437.124829] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1437.248651] smpboot: CPU 2 is now offline
[ 1437.287835] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1437.345602] smpboot: CPU 4 is now offline
[ 1437.381785] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1437.438637] smpboot: CPU 2 is now offline
[ 1437.475751] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1437.535626] smpboot: CPU 4 is now offline
[ 1437.573773] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1437.632664] smpboot: CPU 2 is now offline
[ 1437.651656] smpboot: CPU 3 is now offline
[ 1437.669641] smpboot: CPU 4 is now offline
[ 1437.687925] smpboot: CPU 5 is now offline
[ 1437.797779] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1437.819783] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1437.839782] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1437.858831] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1437.984230] smpboot: CPU 4 is now offline
[ 1438.021780] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1438.080732] smpboot: CPU 5 is now offline
[ 1438.121790] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1438.176636] smpboot: CPU 2 is now offline
[ 1438.186624] smpboot: CPU 3 is now offline
[ 1438.203612] smpboot: CPU 4 is now offline
[ 1438.220612] smpboot: CPU 5 is now offline
[ 1438.332769] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1438.351758] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1438.372754] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1438.391787] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1438.517754] smpboot: CPU 3 is now offline
[ 1438.553794] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1438.608830] smpboot: CPU 3 is now offline
[ 1438.645758] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1438.698610] smpboot: CPU 2 is now offline
[ 1438.721608] smpboot: CPU 3 is now offline
[ 1438.740650] smpboot: CPU 4 is now offline
[ 1438.759718] smpboot: CPU 5 is now offline
[ 1438.868774] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1438.889777] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1438.911776] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1438.932757] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1439.059649] smpboot: CPU 2 is now offline
[ 1439.097787] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1439.149696] smpboot: CPU 3 is now offline
[ 1439.186784] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1439.244615] smpboot: CPU 4 is now offline
[ 1439.286812] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1439.340629] smpboot: CPU 5 is now offline
[ 1439.379792] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1439.436658] smpboot: CPU 2 is now offline
[ 1439.447554] smpboot: CPU 3 is now offline
[ 1439.471780] smpboot: CPU 4 is now offline
[ 1439.487905] smpboot: CPU 5 is now offline
[ 1439.596772] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1439.618762] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1439.639769] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1439.659824] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1439.788626] smpboot: CPU 2 is now offline
[ 1439.828774] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1439.888638] smpboot: CPU 2 is now offline
[ 1439.901615] smpboot: CPU 3 is now offline
[ 1439.921684] smpboot: CPU 4 is now offline
[ 1439.940619] smpboot: CPU 5 is now offline
[ 1440.050777] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1440.068761] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1440.088753] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1440.108833] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1440.232785] smpboot: CPU 5 is now offline
[ 1440.268759] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1440.321744] smpboot: CPU 2 is now offline
[ 1440.333548] smpboot: CPU 3 is now offline
[ 1440.356831] smpboot: CPU 4 is now offline
[ 1440.372680] smpboot: CPU 5 is now offline
[ 1440.482779] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1440.500775] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1440.520763] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1440.540770] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1440.666759] smpboot: CPU 4 is now offline
[ 1440.703780] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1440.758714] smpboot: CPU 2 is now offline
[ 1440.769678] smpboot: CPU 3 is now offline
[ 1440.793823] smpboot: CPU 4 is now offline
[ 1440.811662] smpboot: CPU 5 is now offline
[ 1440.923771] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1440.939752] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1440.960782] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1440.981824] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1441.103838] smpboot: CPU 4 is now offline
[ 1441.142807] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1441.199731] smpboot: CPU 2 is now offline
[ 1441.213668] smpboot: CPU 3 is now offline
[ 1441.225824] smpboot: CPU 4 is now offline
[ 1441.246782] smpboot: CPU 5 is now offline
[ 1441.360782] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1441.381780] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1441.402780] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1441.422822] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1441.548724] smpboot: CPU 3 is now offline
[ 1441.584774] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1441.643623] smpboot: CPU 2 is now offline
[ 1441.664659] smpboot: CPU 3 is now offline
[ 1441.682740] smpboot: CPU 4 is now offline
[ 1441.704587] smpboot: CPU 5 is now offline
[ 1441.814774] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1441.832780] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1441.852778] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1441.872777] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1441.999695] smpboot: CPU 4 is now offline
[ 1442.037749] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1442.092871] smpboot: CPU 4 is now offline
[ 1442.132773] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1442.188691] smpboot: CPU 2 is now offline
[ 1442.226757] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1442.277843] smpboot: CPU 3 is now offline
[ 1442.315776] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1442.368674] smpboot: CPU 2 is now offline
[ 1442.387577] smpboot: CPU 3 is now offline
[ 1442.403687] smpboot: CPU 4 is now offline
[ 1442.418666] smpboot: CPU 5 is now offline
[ 1442.529792] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1442.547782] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1442.567779] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1442.587824] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1442.708659] smpboot: CPU 2 is now offline
[ 1442.744785] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1442.798766] smpboot: CPU 5 is now offline
[ 1442.837795] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1442.893690] smpboot: CPU 3 is now offline
[ 1442.931794] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1442.987903] smpboot: CPU 5 is now offline
[ 1443.025784] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1443.083642] smpboot: CPU 2 is now offline
[ 1443.102863] smpboot: CPU 3 is now offline
[ 1443.122997] smpboot: CPU 4 is now offline
[ 1443.137759] smpboot: CPU 5 is now offline
[ 1443.247779] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1443.269775] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1443.289797] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1443.310438] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1443.432646] smpboot: CPU 5 is now offline
[ 1443.469167] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1443.522924] smpboot: CPU 2 is now offline
[ 1443.545623] smpboot: CPU 3 is now offline
[ 1443.563822] smpboot: CPU 4 is now offline
[ 1443.582644] smpboot: CPU 5 is now offline
[ 1443.693778] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1443.712772] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1443.733838] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1443.753838] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1443.880901] smpboot: CPU 4 is now offline
[ 1443.919804] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1443.976699] smpboot: CPU 2 is now offline
[ 1444.015802] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1444.068779] smpboot: CPU 4 is now offline
[ 1444.108780] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1444.163653] smpboot: CPU 2 is now offline
[ 1444.183934] smpboot: CPU 3 is now offline
[ 1444.202935] smpboot: CPU 4 is now offline
[ 1444.219815] smpboot: CPU 5 is now offline
[ 1444.329773] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1444.348773] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1444.368792] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1444.388775] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1444.511603] smpboot: CPU 3 is now offline
[ 1444.550823] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1444.600764] smpboot: CPU 2 is now offline
[ 1444.613738] smpboot: CPU 3 is now offline
[ 1444.633863] smpboot: CPU 4 is now offline
[ 1444.648717] smpboot: CPU 5 is now offline
[ 1444.757776] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1444.782782] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1444.803754] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1444.825782] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1444.947691] smpboot: CPU 5 is now offline
[ 1444.993774] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1445.048969] smpboot: CPU 2 is now offline
[ 1445.067587] smpboot: CPU 3 is now offline
[ 1445.085696] smpboot: CPU 4 is now offline
[ 1445.104803] smpboot: CPU 5 is now offline
[ 1445.214755] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1445.235772] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1445.254836] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1445.275805] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1445.401728] smpboot: CPU 4 is now offline
[ 1445.440786] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1445.493881] smpboot: CPU 3 is now offline
[ 1445.534774] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1445.590850] smpboot: CPU 2 is now offline
[ 1445.628785] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1445.680824] smpboot: CPU 2 is now offline
[ 1445.718783] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1445.777662] smpboot: CPU 5 is now offline
[ 1445.813832] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1445.868818] smpboot: CPU 5 is now offline
[ 1445.905788] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1445.956661] smpboot: CPU 3 is now offline
[ 1445.999802] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1446.057919] smpboot: CPU 2 is now offline
[ 1446.069681] smpboot: CPU 3 is now offline
[ 1446.088659] smpboot: CPU 4 is now offline
[ 1446.103857] smpboot: CPU 5 is now offline
[ 1446.211772] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1446.230777] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1446.260776] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1446.279800] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1446.406850] smpboot: CPU 5 is now offline
[ 1446.443818] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1446.500598] smpboot: CPU 2 is now offline
[ 1446.538788] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1446.591763] smpboot: CPU 2 is now offline
[ 1446.604872] smpboot: CPU 3 is now offline
[ 1446.617852] smpboot: CPU 4 is now offline
[ 1446.630581] smpboot: CPU 5 is now offline
[ 1446.740778] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1446.762780] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1446.786823] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1446.807761] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1446.933633] smpboot: CPU 5 is now offline
[ 1446.969787] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1447.025669] smpboot: CPU 2 is now offline
[ 1447.062776] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1447.128568] smpboot: CPU 4 is now offline
[ 1447.164778] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1447.221573] smpboot: CPU 2 is now offline
[ 1447.233626] smpboot: CPU 3 is now offline
[ 1447.254656] smpboot: CPU 4 is now offline
[ 1447.273774] smpboot: CPU 5 is now offline
[ 1447.383778] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1447.402762] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1447.422779] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1447.449795] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1447.581566] smpboot: CPU 4 is now offline
[ 1447.617802] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1447.676607] smpboot: CPU 2 is now offline
[ 1447.734684] smpboot: CPU 3 is now offline
[ 1447.753789] smpboot: CPU 4 is now offline
[ 1447.770660] smpboot: CPU 5 is now offline
[ 1447.879806] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1447.901784] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1447.921778] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1447.943780] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1448.069731] smpboot: CPU 2 is now offline
[ 1448.108789] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1448.164840] smpboot: CPU 5 is now offline
[ 1448.203788] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1448.259563] smpboot: CPU 2 is now offline
[ 1448.296839] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1448.350567] smpboot: CPU 2 is now offline
[ 1448.365618] smpboot: CPU 3 is now offline
[ 1448.383792] smpboot: CPU 4 is now offline
[ 1448.400714] smpboot: CPU 5 is now offline
[ 1448.510799] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1448.531780] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1448.550794] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1448.571839] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1448.698755] smpboot: CPU 3 is now offline
[ 1448.735788] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1448.787819] smpboot: CPU 3 is now offline
[ 1448.825777] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1448.886619] smpboot: CPU 4 is now offline
[ 1448.925757] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1448.987699] smpboot: CPU 3 is now offline
[ 1449.027788] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1449.087604] smpboot: CPU 2 is now offline
[ 1449.098672] smpboot: CPU 3 is now offline
[ 1449.123821] smpboot: CPU 4 is now offline
[ 1449.137719] smpboot: CPU 5 is now offline
[ 1449.247754] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1449.266753] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1449.286792] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1449.306827] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1449.427795] smpboot: CPU 2 is now offline
[ 1449.465835] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1449.526576] smpboot: CPU 2 is now offline
[ 1449.567830] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1449.618645] smpboot: CPU 2 is now offline
[ 1449.634861] smpboot: CPU 3 is now offline
[ 1449.657785] smpboot: CPU 4 is now offline
[ 1449.672787] smpboot: CPU 5 is now offline
[ 1449.780772] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1449.798748] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1449.817839] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1449.838786] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1449.965694] smpboot: CPU 3 is now offline
[ 1450.001777] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1450.057797] smpboot: CPU 4 is now offline
[ 1450.096780] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1450.147587] smpboot: CPU 2 is now offline
[ 1450.163610] smpboot: CPU 3 is now offline
[ 1450.183759] smpboot: CPU 4 is now offline
[ 1450.199741] smpboot: CPU 5 is now offline
[ 1450.309779] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1450.331766] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1450.350787] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1450.371789] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1450.501719] smpboot: CPU 4 is now offline
[ 1450.541795] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1450.601760] smpboot: CPU 4 is now offline
[ 1450.640774] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1450.694760] smpboot: CPU 4 is now offline
[ 1450.732843] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1450.789572] smpboot: CPU 2 is now offline
[ 1450.801721] smpboot: CPU 3 is now offline
[ 1450.818690] smpboot: CPU 4 is now offline
[ 1450.835673] smpboot: CPU 5 is now offline
[ 1450.945789] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1450.963779] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1450.986834] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1451.008795] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1451.136550] smpboot: CPU 2 is now offline
[ 1451.172829] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1451.228787] smpboot: CPU 3 is now offline
[ 1451.266794] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1451.321826] smpboot: CPU 2 is now offline
[ 1451.333712] smpboot: CPU 3 is now offline
[ 1451.359750] smpboot: CPU 4 is now offline
[ 1451.374690] smpboot: CPU 5 is now offline
[ 1451.483783] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1451.502110] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1451.521852] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1451.541797] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1451.664834] smpboot: CPU 4 is now offline
[ 1451.702841] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1451.758808] smpboot: CPU 2 is now offline
[ 1451.796762] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1451.852539] smpboot: CPU 3 is now offline
[ 1451.889780] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1451.954571] smpboot: CPU 4 is now offline
[ 1451.990772] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1452.046785] smpboot: CPU 2 is now offline
[ 1452.080865] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1452.137752] smpboot: CPU 3 is now offline
[ 1452.175757] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1452.231921] smpboot: CPU 4 is now offline
[ 1452.269804] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1452.324788] smpboot: CPU 5 is now offline
[ 1452.362840] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1452.418625] smpboot: CPU 3 is now offline
[ 1452.456795] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1452.512624] smpboot: CPU 2 is now offline
[ 1452.535986] smpboot: CPU 3 is now offline
[ 1452.557806] smpboot: CPU 4 is now offline
[ 1452.575542] smpboot: CPU 5 is now offline
[ 1452.684757] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1452.702768] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1452.722790] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1452.742757] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1452.865908] smpboot: CPU 3 is now offline
[ 1452.903835] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1452.957614] smpboot: CPU 2 is now offline
[ 1452.996840] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1453.056541] smpboot: CPU 2 is now offline
[ 1453.075536] smpboot: CPU 3 is now offline
[ 1453.097555] smpboot: CPU 4 is now offline
[ 1453.118852] smpboot: CPU 5 is now offline
[ 1453.242790] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1453.260794] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1453.281788] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1453.303768] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1453.432550] smpboot: CPU 2 is now offline
[ 1453.470789] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1453.522743] smpboot: CPU 5 is now offline
[ 1453.560779] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1453.620523] smpboot: CPU 3 is now offline
[ 1453.662795] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1453.719538] smpboot: CPU 2 is now offline
[ 1453.742538] smpboot: CPU 3 is now offline
[ 1453.767544] smpboot: CPU 4 is now offline
[ 1453.782718] smpboot: CPU 5 is now offline
[ 1453.894781] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1453.915786] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1453.935779] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1453.955790] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1454.078824] smpboot: CPU 5 is now offline
[ 1454.115794] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1454.169782] smpboot: CPU 5 is now offline
[ 1454.206838] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1454.262804] smpboot: CPU 5 is now offline
[ 1454.301839] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1454.358554] smpboot: CPU 2 is now offline
[ 1454.395772] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1454.450979] smpboot: CPU 3 is now offline
[ 1454.487976] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1454.540833] smpboot: CPU 3 is now offline
[ 1454.577795] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1454.630561] smpboot: CPU 5 is now offline
[ 1454.668767] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1454.723848] smpboot: CPU 2 is now offline
[ 1454.759770] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1454.818744] smpboot: CPU 2 is now offline
[ 1454.832211] smpboot: CPU 3 is now offline
[ 1454.851893] smpboot: CPU 4 is now offline
[ 1454.869721] smpboot: CPU 5 is now offline
[ 1454.981786] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1455.003777] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1455.024772] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1455.045773] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 1455.170157] smpboot: CPU 2 is now offline
[ 1455.209787] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1455.264745] smpboot: CPU 2 is now offline
[ 1455.276626] smpboot: CPU 3 is now offline
[ 1455.296573] smpboot: CPU 4 is now offline
[ 1455.311754] smpboot: CPU 5 is now offline
[ 1455.420806] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 1455.439775] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 1455.460781] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 1455.478796] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2603.352009] smpboot: CPU 2 is now offline
[ 2603.398770] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2603.472807] smpboot: CPU 2 is now offline
[ 2603.517812] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2603.588711] smpboot: CPU 2 is now offline
[ 2603.599737] smpboot: CPU 3 is now offline
[ 2603.611618] smpboot: CPU 4 is now offline
[ 2603.619752] smpboot: CPU 5 is now offline
[ 2603.707797] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2603.721780] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2603.736775] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2603.751759] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2603.873654] smpboot: CPU 4 is now offline
[ 2603.919801] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2603.996719] smpboot: CPU 2 is now offline
[ 2604.003839] smpboot: CPU 3 is now offline
[ 2604.013697] smpboot: CPU 4 is now offline
[ 2604.021609] smpboot: CPU 5 is now offline
[ 2604.110751] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2604.137796] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2604.157756] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2604.179805] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2604.305683] smpboot: CPU 2 is now offline
[ 2604.354765] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2604.431314] smpboot: CPU 2 is now offline
[ 2604.481774] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2604.561732] smpboot: CPU 2 is now offline
[ 2604.573667] smpboot: CPU 3 is now offline
[ 2604.594814] smpboot: CPU 4 is now offline
[ 2604.603634] smpboot: CPU 5 is now offline
[ 2604.693745] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2604.711760] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2604.731768] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2604.748796] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2604.869663] smpboot: CPU 4 is now offline
[ 2604.913770] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2604.985789] smpboot: CPU 2 is now offline
[ 2604.995185] smpboot: CPU 3 is now offline
[ 2605.014743] smpboot: CPU 4 is now offline
[ 2605.023756] smpboot: CPU 5 is now offline
[ 2605.114815] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2605.127769] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2605.144755] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2605.166780] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2605.295169] smpboot: CPU 2 is now offline
[ 2605.338771] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2605.416730] smpboot: CPU 2 is now offline
[ 2605.424817] smpboot: CPU 3 is now offline
[ 2605.438923] smpboot: CPU 4 is now offline
[ 2605.445674] smpboot: CPU 5 is now offline
[ 2605.535784] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2605.547865] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2605.560817] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2605.574813] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2605.698781] smpboot: CPU 2 is now offline
[ 2605.748799] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2605.822815] smpboot: CPU 2 is now offline
[ 2605.836776] smpboot: CPU 3 is now offline
[ 2605.850049] smpboot: CPU 4 is now offline
[ 2605.866684] smpboot: CPU 5 is now offline
[ 2605.955785] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2605.969777] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2605.983811] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2606.006810] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2606.128659] smpboot: CPU 2 is now offline
[ 2606.177812] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2606.255769] smpboot: CPU 2 is now offline
[ 2606.267839] smpboot: CPU 3 is now offline
[ 2606.276737] smpboot: CPU 4 is now offline
[ 2606.291699] smpboot: CPU 5 is now offline
[ 2606.380760] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2606.395761] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2606.412846] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2606.434806] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2606.560641] smpboot: CPU 3 is now offline
[ 2606.609761] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2606.689854] smpboot: CPU 3 is now offline
[ 2606.745857] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2606.819728] smpboot: CPU 2 is now offline
[ 2606.828732] smpboot: CPU 3 is now offline
[ 2606.836605] smpboot: CPU 4 is now offline
[ 2606.844743] smpboot: CPU 5 is now offline
[ 2606.933759] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2606.944764] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2606.965790] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2606.985759] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2607.106725] smpboot: CPU 3 is now offline
[ 2607.147796] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2607.224728] smpboot: CPU 2 is now offline
[ 2607.236648] smpboot: CPU 3 is now offline
[ 2607.247649] smpboot: CPU 4 is now offline
[ 2607.256588] smpboot: CPU 5 is now offline
[ 2607.347793] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2607.362017] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2607.375800] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2607.397766] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2607.522693] smpboot: CPU 4 is now offline
[ 2607.570809] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2607.645727] smpboot: CPU 2 is now offline
[ 2607.658752] smpboot: CPU 3 is now offline
[ 2607.674723] smpboot: CPU 4 is now offline
[ 2607.683114] smpboot: CPU 5 is now offline
[ 2607.771774] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2607.785797] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2607.799767] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2607.818770] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2607.944712] smpboot: CPU 3 is now offline
[ 2607.993807] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2608.075691] smpboot: CPU 3 is now offline
[ 2608.128757] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2608.202443] smpboot: CPU 2 is now offline
[ 2608.213740] smpboot: CPU 3 is now offline
[ 2608.226760] smpboot: CPU 4 is now offline
[ 2608.234466] smpboot: CPU 5 is now offline
[ 2608.322773] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2608.344765] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2608.365742] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2608.389758] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2608.514646] smpboot: CPU 4 is now offline
[ 2608.561746] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2608.641817] smpboot: CPU 2 is now offline
[ 2608.693761] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2608.771712] smpboot: CPU 2 is now offline
[ 2608.830756] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2608.905721] smpboot: CPU 5 is now offline
[ 2608.954784] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2609.033691] smpboot: CPU 5 is now offline
[ 2609.081818] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2609.161586] smpboot: CPU 2 is now offline
[ 2609.174796] smpboot: CPU 3 is now offline
[ 2609.186617] smpboot: CPU 4 is now offline
[ 2609.192767] smpboot: CPU 5 is now offline
[ 2609.282791] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2609.299906] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2609.320769] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2609.339794] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2609.464173] smpboot: CPU 3 is now offline
[ 2609.515764] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2609.592711] smpboot: CPU 3 is now offline
[ 2609.639797] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2609.718794] smpboot: CPU 2 is now offline
[ 2609.768804] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2609.844733] smpboot: CPU 4 is now offline
[ 2609.892801] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2609.967825] smpboot: CPU 2 is now offline
[ 2609.979763] smpboot: CPU 3 is now offline
[ 2609.991699] smpboot: CPU 4 is now offline
[ 2609.999509] smpboot: CPU 5 is now offline
[ 2610.097747] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2610.110753] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2610.125790] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2610.143803] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2610.265687] smpboot: CPU 5 is now offline
[ 2610.307810] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2610.385666] smpboot: CPU 2 is now offline
[ 2610.398678] smpboot: CPU 3 is now offline
[ 2610.410784] smpboot: CPU 4 is now offline
[ 2610.418695] smpboot: CPU 5 is now offline
[ 2610.506836] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2610.518810] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2610.531809] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2610.552814] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2610.683827] smpboot: CPU 2 is now offline
[ 2610.732805] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2610.803549] smpboot: CPU 5 is now offline
[ 2610.849769] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2610.921714] smpboot: CPU 2 is now offline
[ 2610.933673] smpboot: CPU 3 is now offline
[ 2610.944697] smpboot: CPU 4 is now offline
[ 2610.952533] smpboot: CPU 5 is now offline
[ 2611.042778] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2611.056782] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2611.073800] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2611.092774] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2611.223678] smpboot: CPU 4 is now offline
[ 2611.272760] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2611.355740] smpboot: CPU 4 is now offline
[ 2611.401818] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2611.477719] smpboot: CPU 2 is now offline
[ 2611.530769] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2611.610287] smpboot: CPU 3 is now offline
[ 2611.659806] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2611.735775] smpboot: CPU 2 is now offline
[ 2611.786801] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2611.859609] smpboot: CPU 3 is now offline
[ 2611.904797] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2611.978716] smpboot: CPU 4 is now offline
[ 2612.023805] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2612.099678] smpboot: CPU 4 is now offline
[ 2612.145762] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2612.215672] smpboot: CPU 3 is now offline
[ 2612.267759] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2612.341678] smpboot: CPU 5 is now offline
[ 2612.389830] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2612.465607] smpboot: CPU 2 is now offline
[ 2612.477820] smpboot: CPU 3 is now offline
[ 2612.491335] smpboot: CPU 4 is now offline
[ 2612.498647] smpboot: CPU 5 is now offline
[ 2612.585790] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2612.600752] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2612.622800] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2612.642763] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2612.763682] smpboot: CPU 3 is now offline
[ 2612.811754] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2612.884764] smpboot: CPU 3 is now offline
[ 2612.931756] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2613.005883] smpboot: CPU 2 is now offline
[ 2613.017760] smpboot: CPU 3 is now offline
[ 2613.028711] smpboot: CPU 4 is now offline
[ 2613.035639] smpboot: CPU 5 is now offline
[ 2613.124743] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2613.146749] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2613.172764] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2613.192766] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2613.320785] smpboot: CPU 3 is now offline
[ 2613.372777] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2613.453748] smpboot: CPU 2 is now offline
[ 2613.506809] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2613.580669] smpboot: CPU 2 is now offline
[ 2613.592665] smpboot: CPU 3 is now offline
[ 2613.603674] smpboot: CPU 4 is now offline
[ 2613.610511] smpboot: CPU 5 is now offline
[ 2613.700842] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2613.720795] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2613.739801] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2613.761759] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2613.887787] smpboot: CPU 3 is now offline
[ 2613.936775] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2614.011689] smpboot: CPU 4 is now offline
[ 2614.060752] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2614.133963] smpboot: CPU 3 is now offline
[ 2614.185757] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2614.261761] smpboot: CPU 4 is now offline
[ 2614.317754] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2614.390910] smpboot: CPU 2 is now offline
[ 2614.403675] smpboot: CPU 3 is now offline
[ 2614.414633] smpboot: CPU 4 is now offline
[ 2614.421550] smpboot: CPU 5 is now offline
[ 2614.510807] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2614.525776] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2614.541794] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2614.564802] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2614.688749] smpboot: CPU 3 is now offline
[ 2614.736758] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2614.811813] smpboot: CPU 2 is now offline
[ 2614.827783] smpboot: CPU 3 is now offline
[ 2614.838603] smpboot: CPU 4 is now offline
[ 2614.847190] smpboot: CPU 5 is now offline
[ 2614.936781] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2614.950903] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2614.972758] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2614.993766] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2615.118644] smpboot: CPU 5 is now offline
[ 2615.169853] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2615.243640] smpboot: CPU 3 is now offline
[ 2615.293801] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2615.374992] smpboot: CPU 2 is now offline
[ 2615.387568] smpboot: CPU 3 is now offline
[ 2615.398594] smpboot: CPU 4 is now offline
[ 2615.407847] smpboot: CPU 5 is now offline
[ 2615.496773] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2615.513780] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2615.540760] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2615.566767] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2615.695872] smpboot: CPU 2 is now offline
[ 2615.743788] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2615.820807] smpboot: CPU 2 is now offline
[ 2615.832673] smpboot: CPU 3 is now offline
[ 2615.840631] smpboot: CPU 4 is now offline
[ 2615.848610] smpboot: CPU 5 is now offline
[ 2615.938801] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2615.950758] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2615.966855] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2615.994795] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2616.116611] smpboot: CPU 3 is now offline
[ 2616.168789] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2616.245893] smpboot: CPU 5 is now offline
[ 2616.292767] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2616.370710] smpboot: CPU 2 is now offline
[ 2616.380612] smpboot: CPU 3 is now offline
[ 2616.394763] smpboot: CPU 4 is now offline
[ 2616.401561] smpboot: CPU 5 is now offline
[ 2616.492856] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2616.509867] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2616.533762] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2616.561755] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2616.689624] smpboot: CPU 2 is now offline
[ 2616.735834] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2616.811827] smpboot: CPU 5 is now offline
[ 2616.857802] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2616.937667] smpboot: CPU 2 is now offline
[ 2616.948724] smpboot: CPU 3 is now offline
[ 2616.964682] smpboot: CPU 4 is now offline
[ 2616.973682] smpboot: CPU 5 is now offline
[ 2617.062787] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2617.088835] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2617.112813] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2617.136781] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2617.261810] smpboot: CPU 5 is now offline
[ 2617.316765] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2617.390760] smpboot: CPU 2 is now offline
[ 2617.407802] smpboot: CPU 3 is now offline
[ 2617.420765] smpboot: CPU 4 is now offline
[ 2617.428773] smpboot: CPU 5 is now offline
[ 2617.519794] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2617.532784] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2617.550791] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2617.575835] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2617.702667] smpboot: CPU 4 is now offline
[ 2617.752803] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2617.828753] smpboot: CPU 4 is now offline
[ 2617.875795] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2617.952740] smpboot: CPU 3 is now offline
[ 2618.003764] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2618.080740] smpboot: CPU 3 is now offline
[ 2618.131816] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2618.207673] smpboot: CPU 5 is now offline
[ 2618.258763] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2618.334860] smpboot: CPU 2 is now offline
[ 2618.346642] smpboot: CPU 3 is now offline
[ 2618.360623] smpboot: CPU 4 is now offline
[ 2618.367563] smpboot: CPU 5 is now offline
[ 2618.457830] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2618.469768] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2618.489793] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2618.518797] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2618.645585] smpboot: CPU 3 is now offline
[ 2618.695870] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2618.773739] smpboot: CPU 2 is now offline
[ 2618.787773] smpboot: CPU 3 is now offline
[ 2618.800639] smpboot: CPU 4 is now offline
[ 2618.808617] smpboot: CPU 5 is now offline
[ 2618.898792] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2618.910783] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2618.936814] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2618.955785] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2619.085802] smpboot: CPU 5 is now offline
[ 2619.141789] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2619.223675] smpboot: CPU 2 is now offline
[ 2619.236673] smpboot: CPU 3 is now offline
[ 2619.248765] smpboot: CPU 4 is now offline
[ 2619.257624] smpboot: CPU 5 is now offline
[ 2619.347866] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2619.361769] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2619.378801] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2619.400779] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2619.526643] smpboot: CPU 2 is now offline
[ 2619.576756] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2619.651745] smpboot: CPU 4 is now offline
[ 2619.700787] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2619.779654] smpboot: CPU 2 is now offline
[ 2619.790680] smpboot: CPU 3 is now offline
[ 2619.802676] smpboot: CPU 4 is now offline
[ 2619.812669] smpboot: CPU 5 is now offline
[ 2619.901849] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2619.915750] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2619.934249] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2619.957816] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2620.084675] smpboot: CPU 5 is now offline
[ 2620.136774] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2620.212801] smpboot: CPU 4 is now offline
[ 2620.258816] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2620.330668] smpboot: CPU 5 is now offline
[ 2620.381778] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2620.460637] smpboot: CPU 3 is now offline
[ 2620.507800] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2620.582716] smpboot: CPU 2 is now offline
[ 2620.594642] smpboot: CPU 3 is now offline
[ 2620.605759] smpboot: CPU 4 is now offline
[ 2620.613641] smpboot: CPU 5 is now offline
[ 2620.702818] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2620.721833] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2620.746830] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2620.774838] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2620.900727] smpboot: CPU 4 is now offline
[ 2620.950860] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2621.033631] smpboot: CPU 2 is now offline
[ 2621.048657] smpboot: CPU 3 is now offline
[ 2621.057744] smpboot: CPU 4 is now offline
[ 2621.065624] smpboot: CPU 5 is now offline
[ 2621.155864] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2621.167821] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2621.186776] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2621.209791] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2621.335739] smpboot: CPU 5 is now offline
[ 2621.382816] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2621.463686] smpboot: CPU 2 is now offline
[ 2621.475646] smpboot: CPU 3 is now offline
[ 2621.489424] smpboot: CPU 4 is now offline
[ 2621.496678] smpboot: CPU 5 is now offline
[ 2621.584834] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2621.599770] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2621.622774] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2621.643789] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2621.771856] smpboot: CPU 5 is now offline
[ 2621.820746] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2621.901653] smpboot: CPU 4 is now offline
[ 2621.950822] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2622.032620] smpboot: CPU 2 is now offline
[ 2622.045631] smpboot: CPU 3 is now offline
[ 2622.057649] smpboot: CPU 4 is now offline
[ 2622.065611] smpboot: CPU 5 is now offline
[ 2622.156856] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2622.175828] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2622.195838] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2622.216866] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2622.340716] smpboot: CPU 3 is now offline
[ 2622.388807] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2622.462900] smpboot: CPU 2 is now offline
[ 2622.475690] smpboot: CPU 3 is now offline
[ 2622.483613] smpboot: CPU 4 is now offline
[ 2622.492747] smpboot: CPU 5 is now offline
[ 2622.582756] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2622.597865] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2622.620762] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2622.642761] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2622.768683] smpboot: CPU 5 is now offline
[ 2622.826832] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2622.895716] smpboot: CPU 4 is now offline
[ 2622.952785] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2623.030880] smpboot: CPU 2 is now offline
[ 2623.078819] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2623.150780] smpboot: CPU 2 is now offline
[ 2623.162819] smpboot: CPU 3 is now offline
[ 2623.174673] smpboot: CPU 4 is now offline
[ 2623.181621] smpboot: CPU 5 is now offline
[ 2623.271802] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2623.286780] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2623.308790] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2623.331781] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2623.458945] smpboot: CPU 4 is now offline
[ 2623.508833] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2623.581832] smpboot: CPU 3 is now offline
[ 2623.631813] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2623.705759] smpboot: CPU 2 is now offline
[ 2623.716769] smpboot: CPU 3 is now offline
[ 2623.730816] smpboot: CPU 4 is now offline
[ 2623.739686] smpboot: CPU 5 is now offline
[ 2623.829778] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2623.848858] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2623.866827] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2623.889847] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2624.016641] smpboot: CPU 3 is now offline
[ 2624.064856] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2624.139867] smpboot: CPU 2 is now offline
[ 2624.152807] smpboot: CPU 3 is now offline
[ 2624.164796] smpboot: CPU 4 is now offline
[ 2624.172730] smpboot: CPU 5 is now offline
[ 2624.262757] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2624.276811] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2624.294797] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2624.318776] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2624.447631] smpboot: CPU 5 is now offline
[ 2624.495778] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2624.567829] smpboot: CPU 2 is now offline
[ 2624.579717] smpboot: CPU 3 is now offline
[ 2624.591143] smpboot: CPU 4 is now offline
[ 2624.599679] smpboot: CPU 5 is now offline
[ 2624.689832] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2624.710846] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2624.732763] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2624.756756] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2624.885973] smpboot: CPU 2 is now offline
[ 2624.939838] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2625.015721] smpboot: CPU 2 is now offline
[ 2625.065807] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2625.138727] smpboot: CPU 5 is now offline
[ 2625.188821] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2625.264865] smpboot: CPU 2 is now offline
[ 2625.277133] smpboot: CPU 3 is now offline
[ 2625.287648] smpboot: CPU 4 is now offline
[ 2625.295634] smpboot: CPU 5 is now offline
[ 2625.384855] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2625.399825] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2625.422776] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2625.447853] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2625.579670] smpboot: CPU 3 is now offline
[ 2625.630751] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2625.711920] smpboot: CPU 2 is now offline
[ 2625.724690] smpboot: CPU 3 is now offline
[ 2625.734578] smpboot: CPU 4 is now offline
[ 2625.742676] smpboot: CPU 5 is now offline
[ 2625.832850] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2625.844778] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2625.861799] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2625.886862] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2626.011823] smpboot: CPU 3 is now offline
[ 2626.058810] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2626.130900] smpboot: CPU 2 is now offline
[ 2626.142728] smpboot: CPU 3 is now offline
[ 2626.155851] smpboot: CPU 4 is now offline
[ 2626.164677] smpboot: CPU 5 is now offline
[ 2626.255771] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2626.267794] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2626.288854] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2626.309803] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2626.435619] smpboot: CPU 3 is now offline
[ 2626.488736] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2626.562643] smpboot: CPU 2 is now offline
[ 2626.574620] smpboot: CPU 3 is now offline
[ 2626.587619] smpboot: CPU 4 is now offline
[ 2626.593623] smpboot: CPU 5 is now offline
[ 2626.683846] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2626.703791] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2626.723832] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2626.749837] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2626.873846] smpboot: CPU 5 is now offline
[ 2626.921828] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2626.998746] smpboot: CPU 4 is now offline
[ 2627.049775] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2627.122790] smpboot: CPU 2 is now offline
[ 2627.136585] smpboot: CPU 3 is now offline
[ 2627.150597] smpboot: CPU 4 is now offline
[ 2627.158560] smpboot: CPU 5 is now offline
[ 2627.248765] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2627.262816] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2627.283797] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2627.305785] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2627.429673] smpboot: CPU 3 is now offline
[ 2627.479748] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2627.553695] smpboot: CPU 3 is now offline
[ 2627.603916] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2627.680661] smpboot: CPU 2 is now offline
[ 2627.737752] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2627.810630] smpboot: CPU 2 is now offline
[ 2627.819843] smpboot: CPU 3 is now offline
[ 2627.832911] smpboot: CPU 4 is now offline
[ 2627.840644] smpboot: CPU 5 is now offline
[ 2627.933799] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2627.946752] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2627.964798] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2627.986846] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2628.114925] smpboot: CPU 2 is now offline
[ 2628.163815] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2628.236728] smpboot: CPU 2 is now offline
[ 2628.282789] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2628.353802] smpboot: CPU 2 is now offline
[ 2628.369144] smpboot: CPU 3 is now offline
[ 2628.380659] smpboot: CPU 4 is now offline
[ 2628.389798] smpboot: CPU 5 is now offline
[ 2628.480806] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2628.495778] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2628.514789] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2628.539802] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2628.662602] smpboot: CPU 5 is now offline
[ 2628.710807] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2628.786834] smpboot: CPU 4 is now offline
[ 2628.838786] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2628.911013] smpboot: CPU 2 is now offline
[ 2628.918763] smpboot: CPU 3 is now offline
[ 2628.930806] smpboot: CPU 4 is now offline
[ 2628.939859] smpboot: CPU 5 is now offline
[ 2629.029810] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2629.053789] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2629.076790] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2629.108787] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2629.234808] smpboot: CPU 4 is now offline
[ 2629.285828] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2629.369830] smpboot: CPU 2 is now offline
[ 2629.384635] smpboot: CPU 3 is now offline
[ 2629.394647] smpboot: CPU 4 is now offline
[ 2629.400756] smpboot: CPU 5 is now offline
[ 2629.488800] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2629.502764] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2629.524816] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2629.545789] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2629.669806] smpboot: CPU 5 is now offline
[ 2629.718799] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2629.793577] smpboot: CPU 2 is now offline
[ 2629.806586] smpboot: CPU 3 is now offline
[ 2629.818576] smpboot: CPU 4 is now offline
[ 2629.826817] smpboot: CPU 5 is now offline
[ 2629.914854] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2629.928816] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2629.946816] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2629.972835] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2630.101574] smpboot: CPU 2 is now offline
[ 2630.153833] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2630.227731] smpboot: CPU 5 is now offline
[ 2630.276833] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2630.356848] smpboot: CPU 2 is now offline
[ 2630.378942] smpboot: CPU 3 is now offline
[ 2630.391858] smpboot: CPU 4 is now offline
[ 2630.402583] smpboot: CPU 5 is now offline
[ 2630.491745] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2630.506784] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2630.526783] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2630.546789] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2630.672607] smpboot: CPU 5 is now offline
[ 2630.723794] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2630.796576] smpboot: CPU 4 is now offline
[ 2630.846856] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2630.921676] smpboot: CPU 3 is now offline
[ 2630.969820] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2631.045592] smpboot: CPU 5 is now offline
[ 2631.094851] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2631.169681] smpboot: CPU 3 is now offline
[ 2631.214854] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2631.290598] smpboot: CPU 2 is now offline
[ 2631.300737] smpboot: CPU 3 is now offline
[ 2631.314902] smpboot: CPU 4 is now offline
[ 2631.322710] smpboot: CPU 5 is now offline
[ 2631.411859] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2631.423810] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2631.441780] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2631.461851] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2631.587759] smpboot: CPU 5 is now offline
[ 2631.633824] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2631.707902] smpboot: CPU 2 is now offline
[ 2631.720693] smpboot: CPU 3 is now offline
[ 2631.731830] smpboot: CPU 4 is now offline
[ 2631.739567] smpboot: CPU 5 is now offline
[ 2631.832798] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2631.847842] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2631.864823] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2631.899857] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2632.029822] smpboot: CPU 3 is now offline
[ 2632.078858] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2632.156884] smpboot: CPU 2 is now offline
[ 2632.169710] smpboot: CPU 3 is now offline
[ 2632.180796] smpboot: CPU 4 is now offline
[ 2632.189652] smpboot: CPU 5 is now offline
[ 2632.280763] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2632.292850] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2632.314844] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2632.337805] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2632.468578] smpboot: CPU 3 is now offline
[ 2632.519803] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2632.596628] smpboot: CPU 2 is now offline
[ 2632.607643] smpboot: CPU 3 is now offline
[ 2632.619574] smpboot: CPU 4 is now offline
[ 2632.626583] smpboot: CPU 5 is now offline
[ 2632.715786] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2632.728818] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2632.753813] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2632.777831] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2632.907641] smpboot: CPU 4 is now offline
[ 2632.961808] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2633.032994] smpboot: CPU 2 is now offline
[ 2633.083752] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2633.157638] smpboot: CPU 2 is now offline
[ 2633.170559] smpboot: CPU 3 is now offline
[ 2633.182589] smpboot: CPU 4 is now offline
[ 2633.192647] smpboot: CPU 5 is now offline
[ 2633.284836] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2633.301828] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2633.323822] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2633.344789] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2633.467732] smpboot: CPU 3 is now offline
[ 2633.516812] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2633.590826] smpboot: CPU 3 is now offline
[ 2633.637860] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2633.718328] smpboot: CPU 2 is now offline
[ 2633.776824] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2633.849836] smpboot: CPU 2 is now offline
[ 2633.861876] smpboot: CPU 3 is now offline
[ 2633.873746] smpboot: CPU 4 is now offline
[ 2633.881627] smpboot: CPU 5 is now offline
[ 2633.971847] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2633.989743] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2634.012813] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2634.038784] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2634.165558] smpboot: CPU 3 is now offline
[ 2634.211857] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2634.285672] smpboot: CPU 2 is now offline
[ 2634.295869] smpboot: CPU 3 is now offline
[ 2634.307658] smpboot: CPU 4 is now offline
[ 2634.314617] smpboot: CPU 5 is now offline
[ 2634.403805] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2634.416832] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2634.441864] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2634.463798] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2634.588575] smpboot: CPU 3 is now offline
[ 2634.638850] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2634.713562] smpboot: CPU 2 is now offline
[ 2634.725604] smpboot: CPU 3 is now offline
[ 2634.735721] smpboot: CPU 4 is now offline
[ 2634.743766] smpboot: CPU 5 is now offline
[ 2634.834749] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2634.850853] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2634.873785] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2634.899808] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2635.028552] smpboot: CPU 5 is now offline
[ 2635.075825] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2635.156716] smpboot: CPU 2 is now offline
[ 2635.168572] smpboot: CPU 3 is now offline
[ 2635.188567] smpboot: CPU 4 is now offline
[ 2635.198577] smpboot: CPU 5 is now offline
[ 2635.287770] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2635.300871] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2635.327796] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2635.347828] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2635.477547] smpboot: CPU 5 is now offline
[ 2635.526867] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2635.607568] smpboot: CPU 2 is now offline
[ 2635.621590] smpboot: CPU 3 is now offline
[ 2635.632893] smpboot: CPU 4 is now offline
[ 2635.640613] smpboot: CPU 5 is now offline
[ 2635.731787] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2635.749858] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2635.769799] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2635.789747] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2635.918560] smpboot: CPU 5 is now offline
[ 2635.964806] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2636.043553] smpboot: CPU 2 is now offline
[ 2636.055569] smpboot: CPU 3 is now offline
[ 2636.066793] smpboot: CPU 4 is now offline
[ 2636.074745] smpboot: CPU 5 is now offline
[ 2636.162860] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2636.174851] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2636.195807] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2636.223793] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2636.355887] smpboot: CPU 2 is now offline
[ 2636.407756] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2636.479824] smpboot: CPU 4 is now offline
[ 2636.530862] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2636.612997] smpboot: CPU 2 is now offline
[ 2636.625650] smpboot: CPU 3 is now offline
[ 2636.638725] smpboot: CPU 4 is now offline
[ 2636.651564] smpboot: CPU 5 is now offline
[ 2636.741777] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2636.754825] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2636.774750] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2636.802800] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2636.928797] smpboot: CPU 3 is now offline
[ 2636.978782] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2637.057827] smpboot: CPU 5 is now offline
[ 2637.108791] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2637.182772] smpboot: CPU 4 is now offline
[ 2637.230778] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2637.304875] smpboot: CPU 4 is now offline
[ 2637.353843] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2637.428675] smpboot: CPU 2 is now offline
[ 2637.440759] smpboot: CPU 3 is now offline
[ 2637.452637] smpboot: CPU 4 is now offline
[ 2637.460712] smpboot: CPU 5 is now offline
[ 2637.551781] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2637.564831] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2637.586780] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2637.607847] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2637.737800] smpboot: CPU 2 is now offline
[ 2637.787815] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2637.867778] smpboot: CPU 2 is now offline
[ 2637.879942] smpboot: CPU 3 is now offline
[ 2637.891656] smpboot: CPU 4 is now offline
[ 2637.907714] smpboot: CPU 5 is now offline
[ 2637.995745] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2638.010779] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2638.033873] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2638.060822] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2638.183562] smpboot: CPU 4 is now offline
[ 2638.233753] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2638.311567] smpboot: CPU 4 is now offline
[ 2638.360879] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2638.436796] smpboot: CPU 3 is now offline
[ 2638.485822] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2638.557727] smpboot: CPU 2 is now offline
[ 2638.568733] smpboot: CPU 3 is now offline
[ 2638.579712] smpboot: CPU 4 is now offline
[ 2638.587651] smpboot: CPU 5 is now offline
[ 2638.680785] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2638.694077] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2638.714804] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2638.743836] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2638.868796] smpboot: CPU 3 is now offline
[ 2638.919849] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2638.991591] smpboot: CPU 3 is now offline
[ 2639.043877] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2639.120538] smpboot: CPU 2 is now offline
[ 2639.131548] smpboot: CPU 3 is now offline
[ 2639.142649] smpboot: CPU 4 is now offline
[ 2639.150666] smpboot: CPU 5 is now offline
[ 2639.241814] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2639.257778] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2639.277798] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2639.295844] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2639.418617] smpboot: CPU 3 is now offline
[ 2639.467875] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2639.546671] smpboot: CPU 2 is now offline
[ 2639.558764] smpboot: CPU 3 is now offline
[ 2639.571641] smpboot: CPU 4 is now offline
[ 2639.587547] smpboot: CPU 5 is now offline
[ 2639.676863] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2639.689878] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2639.711791] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2639.735789] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2639.862248] smpboot: CPU 4 is now offline
[ 2639.911866] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2639.985826] smpboot: CPU 2 is now offline
[ 2639.998918] smpboot: CPU 3 is now offline
[ 2640.017978] smpboot: CPU 4 is now offline
[ 2640.025842] smpboot: CPU 5 is now offline
[ 2640.116841] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2640.130844] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2640.149778] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2640.169832] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2640.293982] smpboot: CPU 2 is now offline
[ 2640.343775] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2640.416779] smpboot: CPU 2 is now offline
[ 2640.464951] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2640.541409] smpboot: CPU 4 is now offline
[ 2640.593746] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2640.672857] smpboot: CPU 2 is now offline
[ 2640.714716] smpboot: CPU 3 is now offline
[ 2640.723776] smpboot: CPU 4 is now offline
[ 2640.731816] smpboot: CPU 5 is now offline
[ 2640.821804] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2640.835792] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2640.855804] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2640.885786] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2641.012031] smpboot: CPU 2 is now offline
[ 2641.064791] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2641.146545] smpboot: CPU 2 is now offline
[ 2641.158701] smpboot: CPU 3 is now offline
[ 2641.168761] smpboot: CPU 4 is now offline
[ 2641.175801] smpboot: CPU 5 is now offline
[ 2641.265816] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2641.277798] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2641.295820] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2641.317863] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2641.438693] smpboot: CPU 4 is now offline
[ 2641.485800] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2641.559509] smpboot: CPU 3 is now offline
[ 2641.605865] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2641.685748] smpboot: CPU 2 is now offline
[ 2641.705864] smpboot: CPU 3 is now offline
[ 2641.718811] smpboot: CPU 4 is now offline
[ 2641.726610] smpboot: CPU 5 is now offline
[ 2641.815858] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2641.836818] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2641.859870] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2641.880833] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2642.002008] smpboot: CPU 2 is now offline
[ 2642.047813] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2642.126797] smpboot: CPU 2 is now offline
[ 2642.137638] smpboot: CPU 3 is now offline
[ 2642.148612] smpboot: CPU 4 is now offline
[ 2642.156522] smpboot: CPU 5 is now offline
[ 2642.246864] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2642.264817] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2642.286826] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2642.305761] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2642.435529] smpboot: CPU 4 is now offline
[ 2642.483830] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2642.558976] smpboot: CPU 2 is now offline
[ 2642.570811] smpboot: CPU 3 is now offline
[ 2642.581827] smpboot: CPU 4 is now offline
[ 2642.589494] smpboot: CPU 5 is now offline
[ 2642.680840] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2642.695802] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2642.722833] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2642.745803] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2642.871813] smpboot: CPU 4 is now offline
[ 2642.919842] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2642.995678] smpboot: CPU 2 is now offline
[ 2643.005610] smpboot: CPU 3 is now offline
[ 2643.018730] smpboot: CPU 4 is now offline
[ 2643.026459] smpboot: CPU 5 is now offline
[ 2643.116870] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2643.128791] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2643.150785] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2643.173762] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2643.296767] smpboot: CPU 2 is now offline
[ 2643.351785] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2643.426881] smpboot: CPU 5 is now offline
[ 2643.478804] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2643.556074] smpboot: CPU 2 is now offline
[ 2643.567674] smpboot: CPU 3 is now offline
[ 2643.578708] smpboot: CPU 4 is now offline
[ 2643.593572] smpboot: CPU 5 is now offline
[ 2643.682864] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2643.694825] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2643.710857] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2643.734813] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2643.858890] smpboot: CPU 2 is now offline
[ 2643.905801] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2643.977849] smpboot: CPU 2 is now offline
[ 2643.989754] smpboot: CPU 3 is now offline
[ 2644.003999] smpboot: CPU 4 is now offline
[ 2644.020751] smpboot: CPU 5 is now offline
[ 2644.109760] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2644.121870] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2644.140836] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2644.162782] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2644.287727] smpboot: CPU 5 is now offline
[ 2644.344757] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2644.420726] smpboot: CPU 4 is now offline
[ 2644.472862] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2644.552794] smpboot: CPU 2 is now offline
[ 2644.565849] smpboot: CPU 3 is now offline
[ 2644.577633] smpboot: CPU 4 is now offline
[ 2644.585811] smpboot: CPU 5 is now offline
[ 2644.673870] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2644.693822] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2644.712754] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2644.733868] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2644.861844] smpboot: CPU 2 is now offline
[ 2644.910742] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2644.989018] smpboot: CPU 2 is now offline
[ 2645.037828] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2645.111776] smpboot: CPU 4 is now offline
[ 2645.160824] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2645.236828] smpboot: CPU 2 is now offline
[ 2645.248780] smpboot: CPU 3 is now offline
[ 2645.260646] smpboot: CPU 4 is now offline
[ 2645.267685] smpboot: CPU 5 is now offline
[ 2645.356773] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2645.368871] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2645.387867] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2645.410880] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2645.532920] smpboot: CPU 2 is now offline
[ 2645.583787] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2645.654827] smpboot: CPU 4 is now offline
[ 2645.707837] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2645.811766] smpboot: CPU 3 is now offline
[ 2645.861861] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2645.934736] smpboot: CPU 2 is now offline
[ 2645.947671] smpboot: CPU 3 is now offline
[ 2645.960759] smpboot: CPU 4 is now offline
[ 2645.968665] smpboot: CPU 5 is now offline
[ 2646.058864] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2646.072777] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2646.090942] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2646.113826] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2646.236866] smpboot: CPU 2 is now offline
[ 2646.285855] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2646.357891] smpboot: CPU 5 is now offline
[ 2646.407790] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2646.484996] smpboot: CPU 5 is now offline
[ 2646.535838] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2646.610944] smpboot: CPU 4 is now offline
[ 2646.659825] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2646.737978] smpboot: CPU 3 is now offline
[ 2646.787863] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2646.864515] smpboot: CPU 3 is now offline
[ 2646.915817] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2646.997489] smpboot: CPU 2 is now offline
[ 2647.044857] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2647.128489] smpboot: CPU 2 is now offline
[ 2647.180818] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2647.260486] smpboot: CPU 5 is now offline
[ 2647.311769] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2647.384722] smpboot: CPU 5 is now offline
[ 2647.438758] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2647.515484] smpboot: CPU 2 is now offline
[ 2647.527491] smpboot: CPU 3 is now offline
[ 2647.536522] smpboot: CPU 4 is now offline
[ 2647.545500] smpboot: CPU 5 is now offline
[ 2647.634867] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2647.655835] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2647.674867] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2647.699826] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2647.829569] smpboot: CPU 5 is now offline
[ 2647.876761] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2647.950762] smpboot: CPU 2 is now offline
[ 2647.965492] smpboot: CPU 3 is now offline
[ 2647.977557] smpboot: CPU 4 is now offline
[ 2647.984662] smpboot: CPU 5 is now offline
[ 2648.073814] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2648.086800] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2648.105792] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2648.129875] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2648.257822] smpboot: CPU 5 is now offline
[ 2648.305851] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2648.377479] smpboot: CPU 2 is now offline
[ 2648.389495] smpboot: CPU 3 is now offline
[ 2648.401461] smpboot: CPU 4 is now offline
[ 2648.410497] smpboot: CPU 5 is now offline
[ 2648.499817] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2648.513820] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2648.531817] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2648.553836] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2651.229586] smpboot: CPU 5 is now offline
[ 2651.310776] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2651.386542] smpboot: CPU 2 is now offline
[ 2651.396480] smpboot: CPU 3 is now offline
[ 2651.403588] smpboot: CPU 4 is now offline
[ 2651.413521] smpboot: CPU 5 is now offline
[ 2651.502781] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2651.517910] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2651.540780] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2651.563872] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2651.686029] smpboot: CPU 5 is now offline
[ 2651.735850] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2651.814512] smpboot: CPU 2 is now offline
[ 2651.827510] smpboot: CPU 3 is now offline
[ 2651.838747] smpboot: CPU 4 is now offline
[ 2651.854831] smpboot: CPU 5 is now offline
[ 2651.943803] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2651.958796] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2651.977847] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2652.000778] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2652.126633] smpboot: CPU 3 is now offline
[ 2652.174815] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2652.253493] smpboot: CPU 2 is now offline
[ 2652.266512] smpboot: CPU 3 is now offline
[ 2652.284854] smpboot: CPU 4 is now offline
[ 2652.294731] smpboot: CPU 5 is now offline
[ 2652.385796] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2652.409822] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2652.429799] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2652.449794] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2652.577473] smpboot: CPU 2 is now offline
[ 2652.627778] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2652.712801] smpboot: CPU 4 is now offline
[ 2652.760817] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2652.837844] smpboot: CPU 2 is now offline
[ 2652.849473] smpboot: CPU 3 is now offline
[ 2652.859660] smpboot: CPU 4 is now offline
[ 2652.868867] smpboot: CPU 5 is now offline
[ 2652.960802] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2652.976766] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2652.991793] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2653.013827] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2653.141465] smpboot: CPU 5 is now offline
[ 2653.188807] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2653.263475] smpboot: CPU 2 is now offline
[ 2653.274535] smpboot: CPU 3 is now offline
[ 2653.281809] smpboot: CPU 4 is now offline
[ 2653.288627] smpboot: CPU 5 is now offline
[ 2653.377807] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2653.390830] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2653.410844] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2653.431797] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2653.559791] smpboot: CPU 4 is now offline
[ 2653.610784] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2653.686923] smpboot: CPU 2 is now offline
[ 2653.696755] smpboot: CPU 3 is now offline
[ 2653.705723] smpboot: CPU 4 is now offline
[ 2653.712653] smpboot: CPU 5 is now offline
[ 2653.801866] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2653.813856] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2653.829830] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2653.849825] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2653.972458] smpboot: CPU 4 is now offline
[ 2654.025779] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2654.102445] smpboot: CPU 2 is now offline
[ 2654.113688] smpboot: CPU 3 is now offline
[ 2654.122828] smpboot: CPU 4 is now offline
[ 2654.133641] smpboot: CPU 5 is now offline
[ 2654.223814] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2654.240840] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2654.265861] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2654.282790] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2654.413453] smpboot: CPU 2 is now offline
[ 2654.465768] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2654.545448] smpboot: CPU 5 is now offline
[ 2654.595800] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2654.673962] smpboot: CPU 2 is now offline
[ 2654.688483] smpboot: CPU 3 is now offline
[ 2654.694559] smpboot: CPU 4 is now offline
[ 2654.705468] smpboot: CPU 5 is now offline
[ 2654.795842] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2654.807828] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2654.825848] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2654.852826] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2654.988482] smpboot: CPU 3 is now offline
[ 2655.039864] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2655.113871] smpboot: CPU 5 is now offline
[ 2655.159879] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2655.232737] smpboot: CPU 2 is now offline
[ 2655.244758] smpboot: CPU 3 is now offline
[ 2655.252599] smpboot: CPU 4 is now offline
[ 2655.260746] smpboot: CPU 5 is now offline
[ 2655.349814] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2655.370836] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2655.395813] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2655.418862] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2655.545444] smpboot: CPU 5 is now offline
[ 2655.604874] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2655.678860] smpboot: CPU 2 is now offline
[ 2655.691681] smpboot: CPU 3 is now offline
[ 2655.704742] smpboot: CPU 4 is now offline
[ 2655.713711] smpboot: CPU 5 is now offline
[ 2655.803833] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2655.816867] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2655.834813] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2655.855837] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2655.978785] smpboot: CPU 4 is now offline
[ 2656.026865] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2656.098817] smpboot: CPU 2 is now offline
[ 2656.114728] smpboot: CPU 3 is now offline
[ 2656.123587] smpboot: CPU 4 is now offline
[ 2656.131696] smpboot: CPU 5 is now offline
[ 2656.222848] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2656.234870] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2656.287905] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2656.307845] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2656.434443] smpboot: CPU 4 is now offline
[ 2656.483799] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2656.564476] smpboot: CPU 2 is now offline
[ 2656.575562] smpboot: CPU 3 is now offline
[ 2656.589453] smpboot: CPU 4 is now offline
[ 2656.595606] smpboot: CPU 5 is now offline
[ 2656.685840] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2656.697825] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2656.717799] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2656.739830] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2656.877455] smpboot: CPU 3 is now offline
[ 2656.925886] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2657.008500] smpboot: CPU 2 is now offline
[ 2657.020467] smpboot: CPU 3 is now offline
[ 2657.030448] smpboot: CPU 4 is now offline
[ 2657.041577] smpboot: CPU 5 is now offline
[ 2657.130775] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2657.148789] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2657.179766] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2657.207823] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2657.331472] smpboot: CPU 5 is now offline
[ 2657.379832] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2657.457735] smpboot: CPU 2 is now offline
[ 2657.468714] smpboot: CPU 3 is now offline
[ 2657.476598] smpboot: CPU 4 is now offline
[ 2657.488711] smpboot: CPU 5 is now offline
[ 2657.578754] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2657.594863] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2657.615831] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2657.640848] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2657.770826] smpboot: CPU 5 is now offline
[ 2657.820859] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2657.896505] smpboot: CPU 4 is now offline
[ 2657.948831] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2658.021521] smpboot: CPU 4 is now offline
[ 2658.070883] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2658.146501] smpboot: CPU 2 is now offline
[ 2658.157591] smpboot: CPU 3 is now offline
[ 2658.164775] smpboot: CPU 4 is now offline
[ 2658.172588] smpboot: CPU 5 is now offline
[ 2658.262812] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2658.275930] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2658.296830] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2658.323894] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2658.453516] smpboot: CPU 4 is now offline
[ 2658.505755] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2658.581494] smpboot: CPU 2 is now offline
[ 2658.591694] smpboot: CPU 3 is now offline
[ 2658.599681] smpboot: CPU 4 is now offline
[ 2658.606697] smpboot: CPU 5 is now offline
[ 2658.695863] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2658.718825] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2658.743812] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2658.764858] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2658.891689] smpboot: CPU 4 is now offline
[ 2658.939827] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2659.015760] smpboot: CPU 4 is now offline
[ 2659.063829] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2659.142534] smpboot: CPU 2 is now offline
[ 2659.200878] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2659.274419] smpboot: CPU 2 is now offline
[ 2659.285675] smpboot: CPU 3 is now offline
[ 2659.293588] smpboot: CPU 4 is now offline
[ 2659.301775] smpboot: CPU 5 is now offline
[ 2659.389781] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2659.403857] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2659.426847] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2659.452763] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2659.585491] smpboot: CPU 2 is now offline
[ 2659.642922] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2659.720514] smpboot: CPU 2 is now offline
[ 2659.731712] smpboot: CPU 3 is now offline
[ 2659.743822] smpboot: CPU 4 is now offline
[ 2659.751557] smpboot: CPU 5 is now offline
[ 2659.842865] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2659.854864] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2659.876744] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2659.904781] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2660.029731] smpboot: CPU 3 is now offline
[ 2660.079813] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2660.158479] smpboot: CPU 2 is now offline
[ 2660.168638] smpboot: CPU 3 is now offline
[ 2660.179567] smpboot: CPU 4 is now offline
[ 2660.186583] smpboot: CPU 5 is now offline
[ 2660.275830] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2660.288784] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2660.306819] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2660.326813] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2660.449882] smpboot: CPU 5 is now offline
[ 2660.498758] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2660.579457] smpboot: CPU 4 is now offline
[ 2660.628867] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2660.703438] smpboot: CPU 4 is now offline
[ 2660.751761] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2660.829415] smpboot: CPU 4 is now offline
[ 2660.877847] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2660.954414] smpboot: CPU 2 is now offline
[ 2660.966807] smpboot: CPU 3 is now offline
[ 2660.975539] smpboot: CPU 4 is now offline
[ 2660.984070] smpboot: CPU 5 is now offline
[ 2661.073861] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2661.085838] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2661.103790] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2661.124819] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2661.253718] smpboot: CPU 5 is now offline
[ 2661.338758] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2661.421752] smpboot: CPU 2 is now offline
[ 2661.470820] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2661.546489] smpboot: CPU 2 is now offline
[ 2661.557774] smpboot: CPU 3 is now offline
[ 2661.567698] smpboot: CPU 4 is now offline
[ 2661.575760] smpboot: CPU 5 is now offline
[ 2661.664784] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2661.678782] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2661.694900] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2661.712798] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2661.839587] smpboot: CPU 4 is now offline
[ 2661.888799] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2661.962728] smpboot: CPU 2 is now offline
[ 2662.012756] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2662.088861] smpboot: CPU 2 is now offline
[ 2662.100746] smpboot: CPU 3 is now offline
[ 2662.108719] smpboot: CPU 4 is now offline
[ 2662.118877] smpboot: CPU 5 is now offline
[ 2662.208755] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2662.220776] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2662.240849] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2662.263763] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2662.390837] smpboot: CPU 4 is now offline
[ 2662.436835] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2662.519771] smpboot: CPU 2 is now offline
[ 2662.566875] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2662.641673] smpboot: CPU 5 is now offline
[ 2662.696899] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2662.773778] smpboot: CPU 2 is now offline
[ 2662.785744] smpboot: CPU 3 is now offline
[ 2662.797717] smpboot: CPU 4 is now offline
[ 2662.805573] smpboot: CPU 5 is now offline
[ 2662.894882] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2662.912816] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2662.931249] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2662.955868] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2663.084647] smpboot: CPU 3 is now offline
[ 2663.128829] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2663.205820] smpboot: CPU 2 is now offline
[ 2663.219738] smpboot: CPU 3 is now offline
[ 2663.227765] smpboot: CPU 4 is now offline
[ 2663.234598] smpboot: CPU 5 is now offline
[ 2663.324814] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2663.336773] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2663.354762] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2663.376843] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2663.498737] smpboot: CPU 5 is now offline
[ 2663.548833] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2663.623417] smpboot: CPU 2 is now offline
[ 2663.635016] smpboot: CPU 3 is now offline
[ 2663.643957] smpboot: CPU 4 is now offline
[ 2663.654425] smpboot: CPU 5 is now offline
[ 2663.744790] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2663.759806] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2663.777783] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2663.799780] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2663.931473] smpboot: CPU 2 is now offline
[ 2663.981796] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2664.060499] smpboot: CPU 2 is now offline
[ 2664.075403] smpboot: CPU 3 is now offline
[ 2664.082554] smpboot: CPU 4 is now offline
[ 2664.091937] smpboot: CPU 5 is now offline
[ 2664.179768] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2664.193810] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2664.212826] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2664.234843] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2664.358746] smpboot: CPU 4 is now offline
[ 2664.406824] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2664.483155] smpboot: CPU 2 is now offline
[ 2664.493650] smpboot: CPU 3 is now offline
[ 2664.501799] smpboot: CPU 4 is now offline
[ 2664.510689] smpboot: CPU 5 is now offline
[ 2664.599838] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2664.611840] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2664.629806] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2664.651815] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2664.778411] smpboot: CPU 5 is now offline
[ 2664.831798] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2664.906644] smpboot: CPU 3 is now offline
[ 2664.957789] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2665.035417] smpboot: CPU 3 is now offline
[ 2665.079857] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2665.155432] smpboot: CPU 4 is now offline
[ 2665.203830] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2665.284803] smpboot: CPU 2 is now offline
[ 2665.296981] smpboot: CPU 3 is now offline
[ 2665.305536] smpboot: CPU 4 is now offline
[ 2665.313548] smpboot: CPU 5 is now offline
[ 2665.402833] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2665.414762] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2665.429864] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2665.449877] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2665.575738] smpboot: CPU 2 is now offline
[ 2665.628860] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2665.709637] smpboot: CPU 2 is now offline
[ 2665.721607] smpboot: CPU 3 is now offline
[ 2665.728672] smpboot: CPU 4 is now offline
[ 2665.737719] smpboot: CPU 5 is now offline
[ 2665.827747] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2665.839885] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2665.859818] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2665.888833] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2666.016714] smpboot: CPU 3 is now offline
[ 2666.067791] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2666.143766] smpboot: CPU 2 is now offline
[ 2666.157693] smpboot: CPU 3 is now offline
[ 2666.165640] smpboot: CPU 4 is now offline
[ 2666.176871] smpboot: CPU 5 is now offline
[ 2666.266762] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2666.310839] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2666.330791] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2666.351836] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2666.480776] smpboot: CPU 5 is now offline
[ 2666.528898] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2666.610872] smpboot: CPU 2 is now offline
[ 2666.622603] smpboot: CPU 3 is now offline
[ 2666.630655] smpboot: CPU 4 is now offline
[ 2666.638679] smpboot: CPU 5 is now offline
[ 2666.725828] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2666.736839] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2666.760877] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2666.786846] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2666.913805] smpboot: CPU 5 is now offline
[ 2666.958838] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2667.041759] smpboot: CPU 2 is now offline
[ 2667.054849] smpboot: CPU 3 is now offline
[ 2667.063720] smpboot: CPU 4 is now offline
[ 2667.075926] smpboot: CPU 5 is now offline
[ 2667.163862] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2667.177789] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2667.201860] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2667.223927] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2667.352981] smpboot: CPU 2 is now offline
[ 2667.400752] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2667.477456] smpboot: CPU 3 is now offline
[ 2667.531880] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2667.615506] smpboot: CPU 2 is now offline
[ 2667.664846] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2667.740498] smpboot: CPU 4 is now offline
[ 2667.788863] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2667.869378] smpboot: CPU 2 is now offline
[ 2667.883396] smpboot: CPU 3 is now offline
[ 2667.895396] smpboot: CPU 4 is now offline
[ 2667.903446] smpboot: CPU 5 is now offline
[ 2667.993872] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2668.007787] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2668.031862] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2668.052829] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2668.173732] smpboot: CPU 2 is now offline
[ 2668.222847] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2668.302659] smpboot: CPU 5 is now offline
[ 2668.353786] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2668.426771] smpboot: CPU 2 is now offline
[ 2668.472821] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2668.548771] smpboot: CPU 5 is now offline
[ 2668.598836] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2668.672760] smpboot: CPU 2 is now offline
[ 2668.684693] smpboot: CPU 3 is now offline
[ 2668.698355] smpboot: CPU 4 is now offline
[ 2668.704665] smpboot: CPU 5 is now offline
[ 2668.793814] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2668.806868] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2668.826827] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2668.851940] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2668.974656] smpboot: CPU 4 is now offline
[ 2669.024874] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2669.100856] smpboot: CPU 5 is now offline
[ 2669.148872] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2669.224905] smpboot: CPU 2 is now offline
[ 2669.235646] smpboot: CPU 3 is now offline
[ 2669.243653] smpboot: CPU 4 is now offline
[ 2669.252589] smpboot: CPU 5 is now offline
[ 2669.342867] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2669.356799] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2669.377873] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2669.402876] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2669.524758] smpboot: CPU 3 is now offline
[ 2669.584935] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2669.667366] smpboot: CPU 2 is now offline
[ 2669.681950] smpboot: CPU 3 is now offline
[ 2669.691369] smpboot: CPU 4 is now offline
[ 2669.699712] smpboot: CPU 5 is now offline
[ 2669.789778] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2669.811871] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2669.837869] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2669.859815] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2669.985431] smpboot: CPU 2 is now offline
[ 2670.033765] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2670.108385] smpboot: CPU 3 is now offline
[ 2670.164872] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2670.247384] smpboot: CPU 3 is now offline
[ 2670.296763] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2670.370727] smpboot: CPU 4 is now offline
[ 2670.424747] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2670.504359] smpboot: CPU 2 is now offline
[ 2670.516377] smpboot: CPU 3 is now offline
[ 2670.522633] smpboot: CPU 4 is now offline
[ 2670.530712] smpboot: CPU 5 is now offline
[ 2670.619830] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2670.632787] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2670.656800] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2670.677744] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2670.809380] smpboot: CPU 2 is now offline
[ 2670.860888] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2670.934370] smpboot: CPU 2 is now offline
[ 2670.946364] smpboot: CPU 3 is now offline
[ 2670.953539] smpboot: CPU 4 is now offline
[ 2670.959582] smpboot: CPU 5 is now offline
[ 2671.047836] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2671.060812] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2671.079891] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2671.100794] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2671.227808] smpboot: CPU 4 is now offline
[ 2671.274763] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2671.355471] smpboot: CPU 2 is now offline
[ 2671.367368] smpboot: CPU 3 is now offline
[ 2671.375351] smpboot: CPU 4 is now offline
[ 2671.386340] smpboot: CPU 5 is now offline
[ 2671.477863] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2671.495798] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2671.519827] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2671.539816] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2671.662907] smpboot: CPU 5 is now offline
[ 2671.715784] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2671.791995] smpboot: CPU 2 is now offline
[ 2671.804649] smpboot: CPU 3 is now offline
[ 2671.811652] smpboot: CPU 4 is now offline
[ 2671.819606] smpboot: CPU 5 is now offline
[ 2671.908814] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2671.929823] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2671.949830] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2671.973828] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2672.099974] smpboot: CPU 2 is now offline
[ 2672.146828] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2672.222777] smpboot: CPU 2 is now offline
[ 2672.235808] smpboot: CPU 3 is now offline
[ 2672.244637] smpboot: CPU 4 is now offline
[ 2672.252569] smpboot: CPU 5 is now offline
[ 2672.342865] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2672.354803] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2672.374780] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2672.398802] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2672.523752] smpboot: CPU 2 is now offline
[ 2672.571797] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2672.655356] smpboot: CPU 2 is now offline
[ 2672.708831] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2672.786377] smpboot: CPU 2 is now offline
[ 2672.798399] smpboot: CPU 3 is now offline
[ 2672.807402] smpboot: CPU 4 is now offline
[ 2672.821563] smpboot: CPU 5 is now offline
[ 2672.909825] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2672.927835] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2672.947758] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2672.969869] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2673.100461] smpboot: CPU 2 is now offline
[ 2673.181828] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2673.255443] smpboot: CPU 2 is now offline
[ 2673.271000] smpboot: CPU 3 is now offline
[ 2673.278778] smpboot: CPU 4 is now offline
[ 2673.289757] smpboot: CPU 5 is now offline
[ 2673.379821] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2673.391823] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2673.412847] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2673.442824] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2673.574818] smpboot: CPU 5 is now offline
[ 2673.624827] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2673.700362] smpboot: CPU 5 is now offline
[ 2673.748865] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2673.832934] smpboot: CPU 2 is now offline
[ 2673.846637] smpboot: CPU 3 is now offline
[ 2673.855506] smpboot: CPU 4 is now offline
[ 2673.864762] smpboot: CPU 5 is now offline
[ 2673.953789] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2673.968853] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2673.991856] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2674.017820] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2674.152371] smpboot: CPU 2 is now offline
[ 2674.202828] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2674.286355] smpboot: CPU 5 is now offline
[ 2674.335768] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2674.420376] smpboot: CPU 2 is now offline
[ 2674.429627] smpboot: CPU 3 is now offline
[ 2674.436439] smpboot: CPU 4 is now offline
[ 2674.442549] smpboot: CPU 5 is now offline
[ 2674.531816] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2674.550818] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2674.574916] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2674.597835] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2674.720824] smpboot: CPU 4 is now offline
[ 2674.770823] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2674.847740] smpboot: CPU 2 is now offline
[ 2674.859526] smpboot: CPU 3 is now offline
[ 2674.867598] smpboot: CPU 4 is now offline
[ 2674.875743] smpboot: CPU 5 is now offline
[ 2674.965868] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2674.979835] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2675.003869] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2675.024787] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2675.157347] smpboot: CPU 2 is now offline
[ 2675.206778] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2675.278348] smpboot: CPU 2 is now offline
[ 2675.325754] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2675.411486] smpboot: CPU 3 is now offline
[ 2675.462822] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2675.538830] smpboot: CPU 2 is now offline
[ 2675.590813] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2675.667512] smpboot: CPU 3 is now offline
[ 2675.719800] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2675.792789] smpboot: CPU 3 is now offline
[ 2675.843815] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2675.917761] smpboot: CPU 2 is now offline
[ 2675.930826] smpboot: CPU 3 is now offline
[ 2675.937668] smpboot: CPU 4 is now offline
[ 2675.945846] smpboot: CPU 5 is now offline
[ 2676.035783] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2676.048772] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2676.066896] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2676.092885] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2676.219887] smpboot: CPU 3 is now offline
[ 2676.269829] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2676.343901] smpboot: CPU 2 is now offline
[ 2676.359366] smpboot: CPU 3 is now offline
[ 2676.367366] smpboot: CPU 4 is now offline
[ 2676.375676] smpboot: CPU 5 is now offline
[ 2676.465868] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2676.478801] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2676.499755] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2676.520837] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2676.645861] smpboot: CPU 5 is now offline
[ 2676.693788] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2676.770872] smpboot: CPU 4 is now offline
[ 2676.820891] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2676.896771] smpboot: CPU 4 is now offline
[ 2676.946879] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2677.025960] smpboot: CPU 2 is now offline
[ 2677.037538] smpboot: CPU 3 is now offline
[ 2677.044541] smpboot: CPU 4 is now offline
[ 2677.053682] smpboot: CPU 5 is now offline
[ 2677.143798] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2677.157790] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2677.176784] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2677.200868] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2677.325797] smpboot: CPU 5 is now offline
[ 2677.378792] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2677.455894] smpboot: CPU 5 is now offline
[ 2677.501796] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2677.574847] smpboot: CPU 2 is now offline
[ 2677.624866] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2677.699863] smpboot: CPU 2 is now offline
[ 2677.714375] smpboot: CPU 3 is now offline
[ 2677.725390] smpboot: CPU 4 is now offline
[ 2677.731711] smpboot: CPU 5 is now offline
[ 2677.820824] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2677.835829] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2677.853792] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2677.873871] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2677.996772] smpboot: CPU 5 is now offline
[ 2678.045866] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2678.130323] smpboot: CPU 2 is now offline
[ 2678.142343] smpboot: CPU 3 is now offline
[ 2678.173302] smpboot: CPU 4 is now offline
[ 2678.187721] smpboot: CPU 5 is now offline
[ 2678.277817] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2678.291831] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2678.310889] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2678.335829] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2678.464327] smpboot: CPU 2 is now offline
[ 2678.513827] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2678.593842] smpboot: CPU 2 is now offline
[ 2678.613830] smpboot: CPU 3 is now offline
[ 2678.620553] smpboot: CPU 4 is now offline
[ 2678.629715] smpboot: CPU 5 is now offline
[ 2678.718812] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2678.732864] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2678.750864] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2678.769783] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2678.896687] smpboot: CPU 3 is now offline
[ 2678.945843] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2679.021864] smpboot: CPU 2 is now offline
[ 2679.043795] smpboot: CPU 3 is now offline
[ 2679.051692] smpboot: CPU 4 is now offline
[ 2679.059727] smpboot: CPU 5 is now offline
[ 2679.149860] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2679.162834] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2679.180826] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2679.206785] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2679.327772] smpboot: CPU 4 is now offline
[ 2679.372833] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2679.447696] smpboot: CPU 4 is now offline
[ 2679.496834] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2679.573887] smpboot: CPU 2 is now offline
[ 2679.623821] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2679.697801] smpboot: CPU 2 is now offline
[ 2679.709623] smpboot: CPU 3 is now offline
[ 2679.717685] smpboot: CPU 4 is now offline
[ 2679.725813] smpboot: CPU 5 is now offline
[ 2679.816817] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2679.837742] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2679.859906] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2679.888865] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2680.017349] smpboot: CPU 3 is now offline
[ 2680.068863] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2680.145375] smpboot: CPU 2 is now offline
[ 2680.160346] smpboot: CPU 3 is now offline
[ 2680.166549] smpboot: CPU 4 is now offline
[ 2680.174719] smpboot: CPU 5 is now offline
[ 2680.264863] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2680.276819] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2680.299836] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2680.319812] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2680.449291] smpboot: CPU 4 is now offline
[ 2680.494878] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2680.569318] smpboot: CPU 2 is now offline
[ 2680.615818] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2680.690304] smpboot: CPU 2 is now offline
[ 2680.702315] smpboot: CPU 3 is now offline
[ 2680.715326] smpboot: CPU 4 is now offline
[ 2680.723314] smpboot: CPU 5 is now offline
[ 2680.814839] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2680.828875] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2680.850771] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2680.878763] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2681.009345] smpboot: CPU 4 is now offline
[ 2681.058772] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2681.133306] smpboot: CPU 3 is now offline
[ 2681.182829] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2681.265317] smpboot: CPU 2 is now offline
[ 2681.317751] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2681.401409] smpboot: CPU 5 is now offline
[ 2681.450796] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2681.533315] smpboot: CPU 2 is now offline
[ 2681.545310] smpboot: CPU 3 is now offline
[ 2681.555339] smpboot: CPU 4 is now offline
[ 2681.568363] smpboot: CPU 5 is now offline
[ 2681.658862] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2681.673810] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2681.692969] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2681.715867] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2681.842253] smpboot: CPU 5 is now offline
[ 2681.890809] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2681.963761] smpboot: CPU 2 is now offline
[ 2681.974644] smpboot: CPU 3 is now offline
[ 2681.993782] smpboot: CPU 4 is now offline
[ 2682.003326] smpboot: CPU 5 is now offline
[ 2682.093793] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2682.106888] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2682.131830] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2682.156864] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2682.278720] smpboot: CPU 3 is now offline
[ 2682.327831] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2682.407894] smpboot: CPU 2 is now offline
[ 2682.426781] smpboot: CPU 3 is now offline
[ 2682.435653] smpboot: CPU 4 is now offline
[ 2682.443689] smpboot: CPU 5 is now offline
[ 2682.534812] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2682.549826] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2682.564830] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2682.585826] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2682.718312] smpboot: CPU 5 is now offline
[ 2682.767827] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2682.847296] smpboot: CPU 5 is now offline
[ 2682.905815] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2682.990334] smpboot: CPU 2 is now offline
[ 2683.045937] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2683.122316] smpboot: CPU 2 is now offline
[ 2683.134307] smpboot: CPU 3 is now offline
[ 2683.151301] smpboot: CPU 4 is now offline
[ 2683.161317] smpboot: CPU 5 is now offline
[ 2683.274805] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2683.291830] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2683.323819] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2683.344826] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2683.472291] smpboot: CPU 4 is now offline
[ 2683.522798] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2683.600317] smpboot: CPU 4 is now offline
[ 2683.651758] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2683.728290] smpboot: CPU 4 is now offline
[ 2683.776832] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2683.856361] smpboot: CPU 2 is now offline
[ 2683.869287] smpboot: CPU 3 is now offline
[ 2683.878307] smpboot: CPU 4 is now offline
[ 2683.890319] smpboot: CPU 5 is now offline
[ 2683.980862] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2684.003771] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2684.023833] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2684.041822] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2684.172395] smpboot: CPU 2 is now offline
[ 2684.220876] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2684.295289] smpboot: CPU 4 is now offline
[ 2684.344876] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2684.418890] smpboot: CPU 2 is now offline
[ 2684.431814] smpboot: CPU 3 is now offline
[ 2684.439731] smpboot: CPU 4 is now offline
[ 2684.446758] smpboot: CPU 5 is now offline
[ 2684.535818] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2684.556819] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2684.580838] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2684.601831] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2684.730049] smpboot: CPU 5 is now offline
[ 2684.778862] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2684.852738] smpboot: CPU 3 is now offline
[ 2684.898938] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2684.972850] smpboot: CPU 2 is now offline
[ 2685.019868] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2685.092818] smpboot: CPU 2 is now offline
[ 2685.105564] smpboot: CPU 3 is now offline
[ 2685.114719] smpboot: CPU 4 is now offline
[ 2685.121787] smpboot: CPU 5 is now offline
[ 2685.212783] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2685.245791] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2685.266757] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2685.293814] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2685.420806] smpboot: CPU 3 is now offline
[ 2685.475834] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2685.552333] smpboot: CPU 2 is now offline
[ 2685.602815] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2685.681810] smpboot: CPU 2 is now offline
[ 2685.694805] smpboot: CPU 3 is now offline
[ 2685.702741] smpboot: CPU 4 is now offline
[ 2685.711582] smpboot: CPU 5 is now offline
[ 2685.801870] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2685.823813] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2685.844889] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2685.868758] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2685.995300] smpboot: CPU 2 is now offline
[ 2686.046744] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2686.120739] smpboot: CPU 3 is now offline
[ 2686.168884] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2686.245332] smpboot: CPU 2 is now offline
[ 2686.258278] smpboot: CPU 3 is now offline
[ 2686.268269] smpboot: CPU 4 is now offline
[ 2686.281293] smpboot: CPU 5 is now offline
[ 2686.371790] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2686.403085] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2686.426864] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2686.451889] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2686.581602] smpboot: CPU 2 is now offline
[ 2686.630841] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2686.707718] smpboot: CPU 2 is now offline
[ 2686.720732] smpboot: CPU 3 is now offline
[ 2686.729619] smpboot: CPU 4 is now offline
[ 2686.737831] smpboot: CPU 5 is now offline
[ 2686.828795] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2686.851847] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2686.877146] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2686.901791] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2687.030324] smpboot: CPU 5 is now offline
[ 2687.080833] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2687.151794] smpboot: CPU 2 is now offline
[ 2687.165297] smpboot: CPU 3 is now offline
[ 2687.174302] smpboot: CPU 4 is now offline
[ 2687.183288] smpboot: CPU 5 is now offline
[ 2687.271786] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2687.294782] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2687.316779] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2687.336772] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2687.465910] smpboot: CPU 5 is now offline
[ 2687.512779] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2687.588294] smpboot: CPU 2 is now offline
[ 2687.601483] smpboot: CPU 3 is now offline
[ 2687.616380] smpboot: CPU 4 is now offline
[ 2687.623604] smpboot: CPU 5 is now offline
[ 2687.712787] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2687.735809] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2687.752755] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2687.773832] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2687.905333] smpboot: CPU 4 is now offline
[ 2687.951829] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2688.028285] smpboot: CPU 2 is now offline
[ 2688.082814] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2688.156285] smpboot: CPU 5 is now offline
[ 2688.207788] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2688.318289] smpboot: CPU 2 is now offline
[ 2688.329618] smpboot: CPU 3 is now offline
[ 2688.339670] smpboot: CPU 4 is now offline
[ 2688.347636] smpboot: CPU 5 is now offline
[ 2688.437756] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2688.455821] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2688.476822] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2688.498841] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2688.624304] smpboot: CPU 5 is now offline
[ 2688.674820] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2688.747262] smpboot: CPU 2 is now offline
[ 2688.794864] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2688.872310] smpboot: CPU 2 is now offline
[ 2688.882591] smpboot: CPU 3 is now offline
[ 2688.890743] smpboot: CPU 4 is now offline
[ 2688.897716] smpboot: CPU 5 is now offline
[ 2688.987815] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2689.012820] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2689.039800] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2689.064813] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2689.192294] smpboot: CPU 4 is now offline
[ 2689.245779] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2689.320267] smpboot: CPU 4 is now offline
[ 2689.371794] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2689.450269] smpboot: CPU 2 is now offline
[ 2689.500789] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2689.577320] smpboot: CPU 5 is now offline
[ 2689.628825] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2689.699892] smpboot: CPU 2 is now offline
[ 2689.712745] smpboot: CPU 3 is now offline
[ 2689.721768] smpboot: CPU 4 is now offline
[ 2689.730681] smpboot: CPU 5 is now offline
[ 2689.819775] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2689.841861] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2689.860828] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2689.882826] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2690.016696] smpboot: CPU 5 is now offline
[ 2690.066766] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2690.143765] smpboot: CPU 2 is now offline
[ 2690.155498] smpboot: CPU 3 is now offline
[ 2690.162741] smpboot: CPU 4 is now offline
[ 2690.177433] smpboot: CPU 5 is now offline
[ 2690.266861] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2690.287808] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2690.313842] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2690.338837] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2690.468403] smpboot: CPU 5 is now offline
[ 2690.515874] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2690.602312] smpboot: CPU 2 is now offline
[ 2690.612624] smpboot: CPU 3 is now offline
[ 2690.619564] smpboot: CPU 4 is now offline
[ 2690.629594] smpboot: CPU 5 is now offline
[ 2690.718834] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2690.738844] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2690.761871] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2690.783869] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2690.909741] smpboot: CPU 3 is now offline
[ 2690.957809] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2691.031797] smpboot: CPU 2 is now offline
[ 2691.087782] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2691.162799] smpboot: CPU 2 is now offline
[ 2691.218845] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2691.290729] smpboot: CPU 2 is now offline
[ 2691.302824] smpboot: CPU 3 is now offline
[ 2691.314839] smpboot: CPU 4 is now offline
[ 2691.322835] smpboot: CPU 5 is now offline
[ 2691.410862] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2691.428844] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2691.452926] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2691.478767] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2691.606838] smpboot: CPU 2 is now offline
[ 2691.656840] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2691.733387] smpboot: CPU 2 is now offline
[ 2691.782832] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2691.857878] smpboot: CPU 4 is now offline
[ 2691.912868] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2691.993293] smpboot: CPU 2 is now offline
[ 2692.042818] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2692.116288] smpboot: CPU 2 is now offline
[ 2692.166768] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2692.239251] smpboot: CPU 4 is now offline
[ 2692.288851] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2692.363846] smpboot: CPU 2 is now offline
[ 2692.377728] smpboot: CPU 3 is now offline
[ 2692.383718] smpboot: CPU 4 is now offline
[ 2692.392811] smpboot: CPU 5 is now offline
[ 2692.481813] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2692.506829] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2692.527939] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2692.550865] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2692.680249] smpboot: CPU 3 is now offline
[ 2692.730830] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2692.806688] smpboot: CPU 2 is now offline
[ 2692.817849] smpboot: CPU 3 is now offline
[ 2692.826743] smpboot: CPU 4 is now offline
[ 2692.835685] smpboot: CPU 5 is now offline
[ 2692.925813] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2692.951787] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2692.977818] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2692.999873] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2693.124728] smpboot: CPU 3 is now offline
[ 2693.170821] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2693.244645] smpboot: CPU 2 is now offline
[ 2693.290795] smpboot: CPU 3 is now offline
[ 2693.302690] smpboot: CPU 4 is now offline
[ 2693.311548] smpboot: CPU 5 is now offline
[ 2693.401824] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2693.421900] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2693.443774] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2693.463776] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2693.587390] smpboot: CPU 5 is now offline
[ 2693.636785] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2693.709806] smpboot: CPU 2 is now offline
[ 2693.758829] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2693.840276] smpboot: CPU 5 is now offline
[ 2693.891751] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2693.963710] smpboot: CPU 2 is now offline
[ 2693.976588] smpboot: CPU 3 is now offline
[ 2693.987799] smpboot: CPU 4 is now offline
[ 2693.995797] smpboot: CPU 5 is now offline
[ 2694.085830] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2694.108938] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2694.129861] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2694.156929] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2694.286258] smpboot: CPU 4 is now offline
[ 2694.337788] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2694.416251] smpboot: CPU 3 is now offline
[ 2694.462831] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2694.536807] smpboot: CPU 2 is now offline
[ 2694.549647] smpboot: CPU 3 is now offline
[ 2694.556823] smpboot: CPU 4 is now offline
[ 2694.567796] smpboot: CPU 5 is now offline
[ 2694.655812] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2694.678828] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2694.697859] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2694.718765] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2694.843980] smpboot: CPU 2 is now offline
[ 2694.895785] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2694.972597] smpboot: CPU 2 is now offline
[ 2694.984793] smpboot: CPU 3 is now offline
[ 2694.992637] smpboot: CPU 4 is now offline
[ 2695.003789] smpboot: CPU 5 is now offline
[ 2695.093744] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2695.112876] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2695.136874] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2695.158882] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2695.284227] smpboot: CPU 4 is now offline
[ 2695.335823] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2697.164301] smpboot: CPU 5 is now offline
[ 2697.214833] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2697.290747] smpboot: CPU 2 is now offline
[ 2697.300761] smpboot: CPU 3 is now offline
[ 2697.309608] smpboot: CPU 4 is now offline
[ 2697.318722] smpboot: CPU 5 is now offline
[ 2697.408756] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2697.420834] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2697.436843] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2697.452840] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2697.579238] smpboot: CPU 5 is now offline
[ 2697.623849] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2697.700238] smpboot: CPU 2 is now offline
[ 2697.708638] smpboot: CPU 3 is now offline
[ 2697.716721] smpboot: CPU 4 is now offline
[ 2697.723804] smpboot: CPU 5 is now offline
[ 2697.814841] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2697.827796] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2697.844836] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2697.862868] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2697.988885] smpboot: CPU 4 is now offline
[ 2698.036789] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2698.114795] smpboot: CPU 4 is now offline
[ 2698.170825] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2698.247765] smpboot: CPU 2 is now offline
[ 2698.288798] smpboot: CPU 3 is now offline
[ 2698.295685] smpboot: CPU 4 is now offline
[ 2698.306854] smpboot: CPU 5 is now offline
[ 2698.397769] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2698.412800] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2698.425775] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2698.450777] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2698.574282] smpboot: CPU 5 is now offline
[ 2698.624796] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2698.696439] smpboot: CPU 2 is now offline
[ 2698.710242] smpboot: CPU 3 is now offline
[ 2698.719755] smpboot: CPU 4 is now offline
[ 2698.728870] smpboot: CPU 5 is now offline
[ 2698.818802] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2698.830837] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2698.847763] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2698.864828] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2698.985286] smpboot: CPU 3 is now offline
[ 2699.033768] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2699.104851] smpboot: CPU 2 is now offline
[ 2699.116847] smpboot: CPU 3 is now offline
[ 2699.124557] smpboot: CPU 4 is now offline
[ 2699.132886] smpboot: CPU 5 is now offline
[ 2699.223806] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2699.240825] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2699.264782] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2699.283799] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2699.411835] smpboot: CPU 4 is now offline
[ 2699.455862] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2699.526346] smpboot: CPU 5 is now offline
[ 2699.576813] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2699.658246] smpboot: CPU 2 is now offline
[ 2699.709853] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2699.784217] smpboot: CPU 4 is now offline
[ 2699.826805] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2699.903248] smpboot: CPU 3 is now offline
[ 2699.953833] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2700.024790] smpboot: CPU 2 is now offline
[ 2700.075842] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2700.146927] smpboot: CPU 3 is now offline
[ 2700.193841] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2700.277816] smpboot: CPU 2 is now offline
[ 2700.328774] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2700.411791] smpboot: CPU 2 is now offline
[ 2700.422728] smpboot: CPU 3 is now offline
[ 2700.431662] smpboot: CPU 4 is now offline
[ 2700.439543] smpboot: CPU 5 is now offline
[ 2700.505539] ------------[ cut here ]------------
[ 2700.506440] list_del corruption. next->prev should be ffff8afdd81f6648, but was ffffffffbb95b7b0. (next=ffff8afdc136f648)
[ 2700.508458] WARNING: CPU: 0 PID: 101622 at lib/list_debug.c:65 __list_del_entry_valid_or_report+0xc9/0xd0
[ 2700.510106] Modules linked in: crct10dif_pclmul(E) crc32_pclmul(E) crc32c_intel(E) ghash_clmulni_intel(E) sr_mod(E) cdrom(E) sha512_ssse3(E) serio_raw(E)
[ 2700.512363] CPU: 0 PID: 101622 Comm: bash Kdump: loaded Tainted: G        W   E       6.6.0+ #1
[ 2700.513849] Hardware name: QEMU Standard PC (i440FX + PIIX, 1996), BIOS rel-1.16.0-0-gd239552ce722-prebuilt.qemu.org 04/01/2014
[ 2700.515752] RIP: 0010:__list_del_entry_valid_or_report+0xc9/0xd0
[ 2700.516822] Code: 89 fe 48 89 c2 48 c7 c7 98 46 68 ba e8 f0 ec 88 ff 0f 0b eb a7 48 89 d1 48 c7 c7 e0 46 68 ba 48 89 f2 48 89 c6 e8 d7 ec 88 ff <0f> 0b eb 8e cc cc cc 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90
[ 2700.519844] RSP: 0018:ffffd11f46aa3d28 EFLAGS: 00010086
[ 2700.520797] RAX: 0000000000000000 RBX: ffff8afdd81f6400 RCX: 0000000000000027
[ 2700.522038] RDX: ffff8afdfba21688 RSI: 0000000000000001 RDI: ffff8afdfba21680
[ 2700.523281] RBP: ffffd11f46aa3d58 R08: 0000000000000000 R09: ffffd11f46aa3bb0
[ 2700.524520] R10: 0000000000000003 R11: ffffffffbabe2808 R12: ffff8afdd81f6648
[ 2700.525759] R13: 0000000000000000 R14: ffffd11f46aa3d58 R15: ffffffffbb95b7a8
[ 2700.527000] FS:  00007f7f82385740(0000) GS:ffff8afdfba00000(0000) knlGS:0000000000000000
[ 2700.528393] CS:  0010 DS: 0000 ES: 0000 CR0: 0000000080050033
[ 2700.529426] CR2: 000055bae1fc85d2 CR3: 00000001050c8004 CR4: 00000000003706f0
[ 2700.530663] Call Trace:
[ 2700.531202]  <TASK>
[ 2700.531679]  remote_partition_disable+0xac/0x140
[ 2700.532542]  update_prstate+0x24b/0x390
[ 2700.533292]  sched_partition_write+0xb7/0x180
[ 2700.534119]  kernfs_fop_write_iter+0x12e/0x210
[ 2700.534958]  new_sync_write+0xcb/0x170
[ 2700.535701]  vfs_write+0x1d6/0x260
[ 2700.536456]  ksys_write+0x63/0xe0
[ 2700.537188]  do_syscall_64+0x55/0x100
[ 2700.537934]  entry_SYSCALL_64_after_hwframe+0x78/0xe2
[ 2700.538902] RIP: 0033:0x7f7f8247e704
[ 2700.539598] Code: c7 00 16 00 00 00 b8 ff ff ff ff c3 66 2e 0f 1f 84 00 00 00 00 00 f3 0f 1e fa 80 3d 85 ac 0d 00 00 74 13 b8 01 00 00 00 0f 05 <48> 3d 00 f0 ff ff 77 54 c3 0f 1f 00 48 83 ec 28 48 89 54 24 18 48
[ 2700.542548] RSP: 002b:00007ffc4b4311e8 EFLAGS: 00000202 ORIG_RAX: 0000000000000001
[ 2700.543923] RAX: ffffffffffffffda RBX: 0000000000000007 RCX: 00007f7f8247e704
[ 2700.545227] RDX: 0000000000000007 RSI: 000055bae1fc85d0 RDI: 0000000000000001
[ 2700.546480] RBP: 000055bae1fc85d0 R08: 0000000000000073 R09: 0000000000000001
[ 2700.547732] R10: 0000000000000000 R11: 0000000000000202 R12: 0000000000000007
[ 2700.548988] R13: 00007f7f825525c0 R14: 00007f7f8254ff40 R15: 000055baa2227790
[ 2700.550299]  </TASK>
[ 2700.550780] ---[ end trace 0000000000000000 ]---
[ 2700.559830] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2700.575897] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2700.598832] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2700.621807] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2700.644584] ------------[ cut here ]------------
[ 2700.645489] list_del corruption. next->prev should be ffff8afdc136f648, but was ffff8afdd81f6648. (next=ffff8afdd81f6648)
[ 2700.647323] WARNING: CPU: 0 PID: 101623 at lib/list_debug.c:65 __list_del_entry_valid_or_report+0xc9/0xd0
[ 2700.648930] Modules linked in: crct10dif_pclmul(E) crc32_pclmul(E) crc32c_intel(E) ghash_clmulni_intel(E) sr_mod(E) cdrom(E) sha512_ssse3(E) serio_raw(E)
[ 2700.651175] CPU: 0 PID: 101623 Comm: bash Kdump: loaded Tainted: G        W   E       6.6.0+ #1
[ 2700.652639] Hardware name: QEMU Standard PC (i440FX + PIIX, 1996), BIOS rel-1.16.0-0-gd239552ce722-prebuilt.qemu.org 04/01/2014
[ 2700.654543] RIP: 0010:__list_del_entry_valid_or_report+0xc9/0xd0
[ 2700.655611] Code: 89 fe 48 89 c2 48 c7 c7 98 46 68 ba e8 f0 ec 88 ff 0f 0b eb a7 48 89 d1 48 c7 c7 e0 46 68 ba 48 89 f2 48 89 c6 e8 d7 ec 88 ff <0f> 0b eb 8e cc cc cc 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90
[ 2700.658607] RSP: 0018:ffffd11f46a9bd20 EFLAGS: 00010082
[ 2700.659558] RAX: 0000000000000000 RBX: ffff8afdc136f400 RCX: 0000000000000027
[ 2700.660795] RDX: ffff8afdfba21688 RSI: 0000000000000001 RDI: ffff8afdfba21680
[ 2700.662031] RBP: ffffd11f46a9bd50 R08: 0000000000000000 R09: ffffd11f46a9bba8
[ 2700.663265] R10: 0000000000000003 R11: ffffffffbabe2808 R12: ffff8afdc136f648
[ 2700.664502] R13: 0000000000000001 R14: ffff8afdc63db000 R15: ffffd11f46a9bd50
[ 2700.665744] FS:  00007f7f82385740(0000) GS:ffff8afdfba00000(0000) knlGS:0000000000000000
[ 2700.667159] CS:  0010 DS: 0000 ES: 0000 CR0: 0000000080050033
[ 2700.668192] CR2: 000055bae1fc85d0 CR3: 0000000111fea006 CR4: 00000000003706f0
[ 2700.669432] Call Trace:
[ 2700.669963]  <TASK>
[ 2700.670454]  remote_partition_disable+0xac/0x140
[ 2700.671318]  update_exclusive_cpumask+0x3f2/0x420
[ 2700.672198]  cpuset_write_resmask+0x1c9/0x1e0
[ 2700.673019]  kernfs_fop_write_iter+0x12e/0x210
[ 2700.673855]  new_sync_write+0xcb/0x170
[ 2700.674593]  vfs_write+0x1d6/0x260
[ 2700.675277]  ksys_write+0x63/0xe0
[ 2700.675931]  do_syscall_64+0x55/0x100
[ 2700.676657]  entry_SYSCALL_64_after_hwframe+0x78/0xe2
[ 2700.677590] RIP: 0033:0x7f7f8247e704
[ 2700.678304] Code: c7 00 16 00 00 00 b8 ff ff ff ff c3 66 2e 0f 1f 84 00 00 00 00 00 f3 0f 1e fa 80 3d 85 ac 0d 00 00 74 13 b8 01 00 00 00 0f 05 <48> 3d 00 f0 ff ff 77 54 c3 0f 1f 00 48 83 ec 28 48 89 54 24 18 48
[ 2700.682188] RSP: 002b:00007ffc4b4310d8 EFLAGS: 00000202 ORIG_RAX: 0000000000000001
[ 2700.683490] RAX: ffffffffffffffda RBX: 0000000000000002 RCX: 00007f7f8247e704
[ 2700.684740] RDX: 0000000000000002 RSI: 000055bae1fc85d0 RDI: 0000000000000001
[ 2700.685993] RBP: 000055bae1fc85d0 R08: 0000000000000073 R09: 0000000000000001
[ 2700.687256] R10: 0000000000000000 R11: 0000000000000202 R12: 0000000000000002
[ 2700.688503] R13: 00007f7f825525c0 R14: 00007f7f8254ff40 R15: 000055baa2227790
[ 2700.689741]  </TASK>
[ 2700.690243] ---[ end trace 0000000000000000 ]---
[ 2700.722187] ------------[ cut here ]------------
[ 2700.723140] list_add corruption. next->prev should be prev (ffffffffbb95b7b0), but was ffff8afdc136f648. (next=ffff8afdc136f648).
[ 2700.725162] WARNING: CPU: 3 PID: 101622 at lib/list_debug.c:29 __list_add_valid_or_report+0x66/0xa0
[ 2700.726751] Modules linked in: crct10dif_pclmul(E) crc32_pclmul(E) crc32c_intel(E) ghash_clmulni_intel(E) sr_mod(E) cdrom(E) sha512_ssse3(E) serio_raw(E)
[ 2700.729086] CPU: 3 PID: 101622 Comm: bash Kdump: loaded Tainted: G        W   E       6.6.0+ #1
[ 2700.730603] Hardware name: QEMU Standard PC (i440FX + PIIX, 1996), BIOS rel-1.16.0-0-gd239552ce722-prebuilt.qemu.org 04/01/2014
[ 2700.732607] RIP: 0010:__list_add_valid_or_report+0x66/0xa0
[ 2700.733632] Code: 88 ff 0f 0b 31 c0 c3 cc cc cc cc 48 c7 c7 d8 44 68 ba e8 fd ed 88 ff 0f 0b eb e9 48 89 c1 48 c7 c7 00 45 68 ba e8 ea ed 88 ff <0f> 0b eb d6 48 89 d1 48 89 c6 4c 89 c2 48 c7 c7 50 45 68 ba e8 d1
[ 2700.736884] RSP: 0018:ffffd11f46aa3d20 EFLAGS: 00010082
[ 2700.737917] RAX: 0000000000000000 RBX: ffffd11f46aa3d58 RCX: 0000000000000027
[ 2700.739267] RDX: ffff8afdfbba1688 RSI: 0000000000000001 RDI: ffff8afdfbba1680
[ 2700.740769] RBP: ffff8afdd81f6400 R08: 0000000000000000 R09: ffffd11f46aa3ba8
[ 2700.742260] R10: 0000000000000003 R11: ffffffffbabe2808 R12: ffff8afdd81f6648
[ 2700.743791] R13: ffff8afdc136f648 R14: ffffd11f46aa3d58 R15: ffffffffbb95b7a8
[ 2700.745190] FS:  00007f7f82385740(0000) GS:ffff8afdfbb80000(0000) knlGS:0000000000000000
[ 2700.746675] CS:  0010 DS: 0000 ES: 0000 CR0: 0000000080050033
[ 2700.747844] CR2: 000055bae1fc85d0 CR3: 00000001050c8002 CR4: 00000000003706e0
[ 2700.749229] Call Trace:
[ 2700.749788]  <TASK>
[ 2700.750336]  remote_partition_enable+0x104/0x170
[ 2700.751294]  update_prstate+0x31f/0x390
[ 2700.752142]  sched_partition_write+0xb7/0x180
[ 2700.753043]  kernfs_fop_write_iter+0x12e/0x210
[ 2700.753939]  new_sync_write+0xcb/0x170
[ 2700.754750]  vfs_write+0x1d6/0x260
[ 2700.755493]  ksys_write+0x63/0xe0
[ 2700.756244]  do_syscall_64+0x55/0x100
[ 2700.757004]  entry_SYSCALL_64_after_hwframe+0x78/0xe2
[ 2700.758063] RIP: 0033:0x7f7f8247e704
[ 2700.758911] Code: c7 00 16 00 00 00 b8 ff ff ff ff c3 66 2e 0f 1f 84 00 00 00 00 00 f3 0f 1e fa 80 3d 85 ac 0d 00 00 74 13 b8 01 00 00 00 0f 05 <48> 3d 00 f0 ff ff 77 54 c3 0f 1f 00 48 83 ec 28 48 89 54 24 18 48
[ 2700.762364] RSP: 002b:00007ffc4b4311e8 EFLAGS: 00000202 ORIG_RAX: 0000000000000001
[ 2700.763783] RAX: ffffffffffffffda RBX: 0000000000000005 RCX: 00007f7f8247e704
[ 2700.765179] RDX: 0000000000000005 RSI: 000055bae1fc85d0 RDI: 0000000000000001
[ 2700.766508] RBP: 000055bae1fc85d0 R08: 0000000000000073 R09: 0000000000000001
[ 2700.767882] R10: 0000000000000000 R11: 0000000000000202 R12: 0000000000000005
[ 2700.769260] R13: 00007f7f825525c0 R14: 00007f7f8254ff40 R15: 000055baa2227790
[ 2700.770613]  </TASK>
[ 2700.771205] ---[ end trace 0000000000000000 ]---
[ 2700.796839] smpboot: CPU 5 is now offline
[ 2700.803307] ------------[ cut here ]------------
[ 2700.804242] list_add corruption. next->prev should be prev (ffffffffbb95b7b0), but was ffff8afdc136f648. (next=ffff8afdc136f648).
[ 2700.806289] WARNING: CPU: 0 PID: 101622 at lib/list_debug.c:29 __list_add_valid_or_report+0x66/0xa0
[ 2700.807838] Modules linked in: crct10dif_pclmul(E) crc32_pclmul(E) crc32c_intel(E) ghash_clmulni_intel(E) sr_mod(E) cdrom(E) sha512_ssse3(E) serio_raw(E)
[ 2700.810170] CPU: 0 PID: 101622 Comm: bash Kdump: loaded Tainted: G        W   E       6.6.0+ #1
[ 2700.811659] Hardware name: QEMU Standard PC (i440FX + PIIX, 1996), BIOS rel-1.16.0-0-gd239552ce722-prebuilt.qemu.org 04/01/2014
[ 2700.813600] RIP: 0010:__list_add_valid_or_report+0x66/0xa0
[ 2700.814613] Code: 88 ff 0f 0b 31 c0 c3 cc cc cc cc 48 c7 c7 d8 44 68 ba e8 fd ed 88 ff 0f 0b eb e9 48 89 c1 48 c7 c7 00 45 68 ba e8 ea ed 88 ff <0f> 0b eb d6 48 89 d1 48 89 c6 4c 89 c2 48 c7 c7 50 45 68 ba e8 d1
[ 2700.817600] RSP: 0018:ffffd11f46aa3d20 EFLAGS: 00010082
[ 2700.818531] RAX: 0000000000000000 RBX: ffffd11f46aa3d58 RCX: 0000000000000027
[ 2700.819745] RDX: ffff8afdfba21688 RSI: 0000000000000001 RDI: ffff8afdfba21680
[ 2700.820996] RBP: ffff8afdc174c000 R08: 0000000000000000 R09: ffffd11f46aa3ba8
[ 2700.822298] R10: 0000000000000003 R11: ffffffffbabe2808 R12: ffff8afdc174c248
[ 2700.823546] R13: ffff8afdc136f648 R14: ffffd11f46aa3d58 R15: ffffffffbb95b7a8
[ 2700.824759] FS:  00007f7f82385740(0000) GS:ffff8afdfba00000(0000) knlGS:0000000000000000
[ 2700.826161] CS:  0010 DS: 0000 ES: 0000 CR0: 0000000080050033
[ 2700.827166] CR2: 000055bae1fc85d0 CR3: 00000001050c8005 CR4: 00000000003706f0
[ 2700.828376] Call Trace:
[ 2700.828900]  <TASK>
[ 2700.829377]  remote_partition_enable+0x104/0x170
[ 2700.830222]  update_prstate+0x31f/0x390
[ 2700.830946]  sched_partition_write+0xb7/0x180
[ 2700.831755]  kernfs_fop_write_iter+0x12e/0x210
[ 2700.832573]  new_sync_write+0xcb/0x170
[ 2700.833297]  vfs_write+0x1d6/0x260
[ 2700.833950]  ksys_write+0x63/0xe0
[ 2700.834602]  do_syscall_64+0x55/0x100
[ 2700.835326]  entry_SYSCALL_64_after_hwframe+0x78/0xe2
[ 2700.836281] RIP: 0033:0x7f7f8247e704
[ 2700.836986] Code: c7 00 16 00 00 00 b8 ff ff ff ff c3 66 2e 0f 1f 84 00 00 00 00 00 f3 0f 1e fa 80 3d 85 ac 0d 00 00 74 13 b8 01 00 00 00 0f 05 <48> 3d 00 f0 ff ff 77 54 c3 0f 1f 00 48 83 ec 28 48 89 54 24 18 48
[ 2700.840023] RSP: 002b:00007ffc4b4311e8 EFLAGS: 00000202 ORIG_RAX: 0000000000000001
[ 2700.841338] RAX: ffffffffffffffda RBX: 0000000000000005 RCX: 00007f7f8247e704
[ 2700.842582] RDX: 0000000000000005 RSI: 000055bae1fc85d0 RDI: 0000000000000001
[ 2700.843827] RBP: 000055bae1fc85d0 R08: 0000000000000073 R09: 0000000000000001
[ 2700.845090] R10: 0000000000000000 R11: 0000000000000202 R12: 0000000000000005
[ 2700.846334] R13: 00007f7f825525c0 R14: 00007f7f8254ff40 R15: 000055baa2227790
[ 2700.847579]  </TASK>
[ 2700.848085] ---[ end trace 0000000000000000 ]---
[ 2700.863874] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2700.943795] smpboot: CPU 2 is now offline
[ 2700.975719] ------------[ cut here ]------------
[ 2700.976598] list_add corruption. next->prev should be prev (ffffffffbb95b7b0), but was ffff8afdc136f648. (next=ffff8afdc136f648).
[ 2700.978482] WARNING: CPU: 0 PID: 101622 at lib/list_debug.c:29 __list_add_valid_or_report+0x66/0xa0
[ 2700.980363] Modules linked in: crct10dif_pclmul(E) crc32_pclmul(E) crc32c_intel(E) ghash_clmulni_intel(E) sr_mod(E) cdrom(E) sha512_ssse3(E) serio_raw(E)
[ 2700.982646] CPU: 0 PID: 101622 Comm: bash Kdump: loaded Tainted: G        W   E       6.6.0+ #1
[ 2700.984177] Hardware name: QEMU Standard PC (i440FX + PIIX, 1996), BIOS rel-1.16.0-0-gd239552ce722-prebuilt.qemu.org 04/01/2014
[ 2700.986108] RIP: 0010:__list_add_valid_or_report+0x66/0xa0
[ 2700.987080] Code: 88 ff 0f 0b 31 c0 c3 cc cc cc cc 48 c7 c7 d8 44 68 ba e8 fd ed 88 ff 0f 0b eb e9 48 89 c1 48 c7 c7 00 45 68 ba e8 ea ed 88 ff <0f> 0b eb d6 48 89 d1 48 89 c6 4c 89 c2 48 c7 c7 50 45 68 ba e8 d1
[ 2700.990005] RSP: 0018:ffffd11f46aa3d20 EFLAGS: 00010082
[ 2700.990935] RAX: 0000000000000000 RBX: ffffd11f46aa3d58 RCX: 0000000000000027
[ 2700.992160] RDX: ffff8afdfba21688 RSI: 0000000000000001 RDI: ffff8afdfba21680
[ 2700.993364] RBP: ffff8afdc174c000 R08: 0000000000000000 R09: ffffd11f46aa3ba8
[ 2700.994566] R10: 0000000000000003 R11: ffffffffbabe2808 R12: ffff8afdc174c248
[ 2700.995770] R13: ffff8afdc136f648 R14: ffffd11f46aa3d58 R15: ffffffffbb95b7a8
[ 2700.996977] FS:  00007f7f82385740(0000) GS:ffff8afdfba00000(0000) knlGS:0000000000000000
[ 2700.998336] CS:  0010 DS: 0000 ES: 0000 CR0: 0000000080050033
[ 2700.999338] CR2: 000055bae1fc85d0 CR3: 00000001050c8002 CR4: 00000000003706f0
[ 2701.000543] Call Trace:
[ 2701.001069]  <TASK>
[ 2701.001538]  remote_partition_enable+0x104/0x170
[ 2701.002377]  update_prstate+0x31f/0x390
[ 2701.003108]  sched_partition_write+0xb7/0x180
[ 2701.003903]  kernfs_fop_write_iter+0x12e/0x210
[ 2701.004717]  new_sync_write+0xcb/0x170
[ 2701.005433]  vfs_write+0x1d6/0x260
[ 2701.006091]  ksys_write+0x63/0xe0
[ 2701.006730]  do_syscall_64+0x55/0x100
[ 2701.007440]  entry_SYSCALL_64_after_hwframe+0x78/0xe2
[ 2701.008350] RIP: 0033:0x7f7f8247e704
[ 2701.009040] Code: c7 00 16 00 00 00 b8 ff ff ff ff c3 66 2e 0f 1f 84 00 00 00 00 00 f3 0f 1e fa 80 3d 85 ac 0d 00 00 74 13 b8 01 00 00 00 0f 05 <48> 3d 00 f0 ff ff 77 54 c3 0f 1f 00 48 83 ec 28 48 89 54 24 18 48
[ 2701.011969] RSP: 002b:00007ffc4b4311e8 EFLAGS: 00000202 ORIG_RAX: 0000000000000001
[ 2701.013246] RAX: ffffffffffffffda RBX: 0000000000000005 RCX: 00007f7f8247e704
[ 2701.014448] RDX: 0000000000000005 RSI: 000055bae1fc85d0 RDI: 0000000000000001
[ 2701.015651] RBP: 000055bae1fc85d0 R08: 0000000000000073 R09: 0000000000000001
[ 2701.016855] R10: 0000000000000000 R11: 0000000000000202 R12: 0000000000000005
[ 2701.018069] R13: 00007f7f825525c0 R14: 00007f7f8254ff40 R15: 000055baa2227790
[ 2701.019274]  </TASK>
[ 2701.019754] ---[ end trace 0000000000000000 ]---
[ 2701.037826] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2701.111234] smpboot: CPU 2 is now offline
[ 2701.158753] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2709.647642] ------------[ cut here ]------------
[ 2709.648537] list_add corruption. next->prev should be prev (ffffffffbb95b7b0), but was ffff8afdc136f648. (next=ffff8afdc136f648).
[ 2709.650440] WARNING: CPU: 1 PID: 103068 at lib/list_debug.c:29 __list_add_valid_or_report+0x66/0xa0
[ 2709.651944] Modules linked in: crct10dif_pclmul(E) crc32_pclmul(E) crc32c_intel(E) ghash_clmulni_intel(E) sr_mod(E) cdrom(E) sha512_ssse3(E) serio_raw(E)
[ 2709.654146] CPU: 1 PID: 103068 Comm: bash Kdump: loaded Tainted: G        W   E       6.6.0+ #1
[ 2709.655587] Hardware name: QEMU Standard PC (i440FX + PIIX, 1996), BIOS rel-1.16.0-0-gd239552ce722-prebuilt.qemu.org 04/01/2014
[ 2709.657482] RIP: 0010:__list_add_valid_or_report+0x66/0xa0
[ 2709.658463] Code: 88 ff 0f 0b 31 c0 c3 cc cc cc cc 48 c7 c7 d8 44 68 ba e8 fd ed 88 ff 0f 0b eb e9 48 89 c1 48 c7 c7 00 45 68 ba e8 ea ed 88 ff <0f> 0b eb d6 48 89 d1 48 89 c6 4c 89 c2 48 c7 c7 50 45 68 ba e8 d1
[ 2709.661434] RSP: 0018:ffffd11f4586bd20 EFLAGS: 00010082
[ 2709.662380] RAX: 0000000000000000 RBX: ffffd11f4586bd58 RCX: 0000000000000027
[ 2709.663602] RDX: ffff8afdfbaa1688 RSI: 0000000000000001 RDI: ffff8afdfbaa1680
[ 2709.664827] RBP: ffff8afdc10c0800 R08: 0000000000000000 R09: ffffd11f4586bba8
[ 2709.666057] R10: 0000000000000003 R11: ffffffffbabe2808 R12: ffff8afdc10c0a48
[ 2709.667280] R13: ffff8afdc136f648 R14: ffffd11f4586bd58 R15: ffffffffbb95b7a8
[ 2709.668544] FS:  00007fa80c06a740(0000) GS:ffff8afdfba80000(0000) knlGS:0000000000000000
[ 2709.669917] CS:  0010 DS: 0000 ES: 0000 CR0: 0000000080050033
[ 2709.670934] CR2: 000055af71cdd0d0 CR3: 0000000106442001 CR4: 00000000003706e0
[ 2709.672178] Call Trace:
[ 2709.672699]  <TASK>
[ 2709.673180]  remote_partition_enable+0x104/0x170
[ 2709.674030]  update_prstate+0x31f/0x390
[ 2709.674761]  sched_partition_write+0xb7/0x180
[ 2709.675569]  kernfs_fop_write_iter+0x12e/0x210
[ 2709.676393]  new_sync_write+0xcb/0x170
[ 2709.677117]  vfs_write+0x1d6/0x260
[ 2709.677779]  ksys_write+0x63/0xe0
[ 2709.678431]  do_syscall_64+0x55/0x100
[ 2709.679146]  entry_SYSCALL_64_after_hwframe+0x78/0xe2
[ 2709.680106] RIP: 0033:0x7fa80c163704
[ 2709.681663] Code: c7 00 16 00 00 00 b8 ff ff ff ff c3 66 2e 0f 1f 84 00 00 00 00 00 f3 0f 1e fa 80 3d 85 ac 0d 00 00 74 13 b8 01 00 00 00 0f 05 <48> 3d 00 f0 ff ff 77 54 c3 0f 1f 00 48 83 ec 28 48 89 54 24 18 48
[ 2709.684752] RSP: 002b:00007fffdf925b78 EFLAGS: 00000202 ORIG_RAX: 0000000000000001
[ 2709.686122] RAX: ffffffffffffffda RBX: 0000000000000005 RCX: 00007fa80c163704
[ 2709.687385] RDX: 0000000000000005 RSI: 000055af71d5e5d0 RDI: 0000000000000001
[ 2709.688642] RBP: 000055af71d5e5d0 R08: 0000000000000073 R09: 0000000000000001
[ 2709.689902] R10: 0000000000000000 R11: 0000000000000202 R12: 0000000000000005
[ 2709.691130] R13: 00007fa80c2375c0 R14: 00007fa80c234f40 R15: 000055af39227790
[ 2709.692351]  </TASK>
[ 2709.692838] ---[ end trace 0000000000000000 ]---
[ 2709.747467] ------------[ cut here ]------------
[ 2709.748412] list_add corruption. next->prev should be prev (ffffffffbb95b7b0), but was ffff8afdc136f648. (next=ffff8afdc136f648).
[ 2709.750439] WARNING: CPU: 4 PID: 103068 at lib/list_debug.c:29 __list_add_valid_or_report+0x66/0xa0
[ 2709.752060] Modules linked in: crct10dif_pclmul(E) crc32_pclmul(E) crc32c_intel(E) ghash_clmulni_intel(E) sr_mod(E) cdrom(E) sha512_ssse3(E) serio_raw(E)
[ 2709.754374] CPU: 4 PID: 103068 Comm: bash Kdump: loaded Tainted: G        W   E       6.6.0+ #1
[ 2709.755842] Hardware name: QEMU Standard PC (i440FX + PIIX, 1996), BIOS rel-1.16.0-0-gd239552ce722-prebuilt.qemu.org 04/01/2014
[ 2709.757723] RIP: 0010:__list_add_valid_or_report+0x66/0xa0
[ 2709.758709] Code: 88 ff 0f 0b 31 c0 c3 cc cc cc cc 48 c7 c7 d8 44 68 ba e8 fd ed 88 ff 0f 0b eb e9 48 89 c1 48 c7 c7 00 45 68 ba e8 ea ed 88 ff <0f> 0b eb d6 48 89 d1 48 89 c6 4c 89 c2 48 c7 c7 50 45 68 ba e8 d1
[ 2709.761695] RSP: 0018:ffffd11f4586bd20 EFLAGS: 00010082
[ 2709.762696] RAX: 0000000000000000 RBX: ffffd11f4586bd58 RCX: 0000000000000027
[ 2709.764014] RDX: ffff8afdfbc21688 RSI: 0000000000000001 RDI: ffff8afdfbc21680
[ 2709.765264] RBP: ffff8afdc1372c00 R08: 0000000000000000 R09: ffffd11f4586bba8
[ 2709.766493] R10: 0000000000000003 R11: ffffffffbabe2808 R12: ffff8afdc1372e48
[ 2709.767721] R13: ffff8afdc136f648 R14: ffffd11f4586bd58 R15: ffffffffbb95b7a8
[ 2709.768953] FS:  00007fa80c06a740(0000) GS:ffff8afdfbc00000(0000) knlGS:0000000000000000
[ 2709.770342] CS:  0010 DS: 0000 ES: 0000 CR0: 0000000080050033
[ 2709.771365] CR2: 000055af71d2a1e0 CR3: 0000000106442002 CR4: 00000000003706e0
[ 2709.772592] Call Trace:
[ 2709.773129]  <TASK>
[ 2709.773601]  remote_partition_enable+0x104/0x170
[ 2709.774461]  update_prstate+0x31f/0x390
[ 2709.775208]  sched_partition_write+0xb7/0x180
[ 2709.776025]  kernfs_fop_write_iter+0x12e/0x210
[ 2709.776846]  new_sync_write+0xcb/0x170
[ 2709.777577]  vfs_write+0x1d6/0x260
[ 2709.778254]  ksys_write+0x63/0xe0
[ 2709.778907]  do_syscall_64+0x55/0x100
[ 2709.779624]  entry_SYSCALL_64_after_hwframe+0x78/0xe2
[ 2709.780550] RIP: 0033:0x7fa80c163704
[ 2709.781257] Code: c7 00 16 00 00 00 b8 ff ff ff ff c3 66 2e 0f 1f 84 00 00 00 00 00 f3 0f 1e fa 80 3d 85 ac 0d 00 00 74 13 b8 01 00 00 00 0f 05 <48> 3d 00 f0 ff ff 77 54 c3 0f 1f 00 48 83 ec 28 48 89 54 24 18 48
[ 2709.784306] RSP: 002b:00007fffdf925b78 EFLAGS: 00000202 ORIG_RAX: 0000000000000001
[ 2709.785607] RAX: ffffffffffffffda RBX: 0000000000000005 RCX: 00007fa80c163704
[ 2709.786848] RDX: 0000000000000005 RSI: 000055af71d5e5d0 RDI: 0000000000000001
[ 2709.788095] RBP: 000055af71d5e5d0 R08: 0000000000000073 R09: 0000000000000001
[ 2709.789336] R10: 0000000000000000 R11: 0000000000000202 R12: 0000000000000005
[ 2709.790579] R13: 00007fa80c2375c0 R14: 00007fa80c234f40 R15: 000055af39227790
[ 2709.791825]  </TASK>
[ 2709.792325] ---[ end trace 0000000000000000 ]---
[ 2709.847313] ------------[ cut here ]------------
[ 2709.848278] list_add corruption. next->prev should be prev (ffffffffbb95b7b0), but was ffff8afdc136f648. (next=ffff8afdc136f648).
[ 2709.850294] WARNING: CPU: 4 PID: 103068 at lib/list_debug.c:29 __list_add_valid_or_report+0x66/0xa0
[ 2709.851849] Modules linked in: crct10dif_pclmul(E) crc32_pclmul(E) crc32c_intel(E) ghash_clmulni_intel(E) sr_mod(E) cdrom(E) sha512_ssse3(E) serio_raw(E)
[ 2709.854133] CPU: 4 PID: 103068 Comm: bash Kdump: loaded Tainted: G        W   E       6.6.0+ #1
[ 2709.855627] Hardware name: QEMU Standard PC (i440FX + PIIX, 1996), BIOS rel-1.16.0-0-gd239552ce722-prebuilt.qemu.org 04/01/2014
[ 2709.857551] RIP: 0010:__list_add_valid_or_report+0x66/0xa0
[ 2709.858562] Code: 88 ff 0f 0b 31 c0 c3 cc cc cc cc 48 c7 c7 d8 44 68 ba e8 fd ed 88 ff 0f 0b eb e9 48 89 c1 48 c7 c7 00 45 68 ba e8 ea ed 88 ff <0f> 0b eb d6 48 89 d1 48 89 c6 4c 89 c2 48 c7 c7 50 45 68 ba e8 d1
[ 2709.861891] RSP: 0018:ffffd11f4586bd20 EFLAGS: 00010082
[ 2709.862920] RAX: 0000000000000000 RBX: ffffd11f4586bd58 RCX: 0000000000000027
[ 2709.864232] RDX: ffff8afdfbc21688 RSI: 0000000000000001 RDI: ffff8afdfbc21680
[ 2709.865480] RBP: ffff8afdc1a2e400 R08: 0000000000000000 R09: ffffd11f4586bba8
[ 2709.866739] R10: 0000000000000003 R11: ffffffffbabe2808 R12: ffff8afdc1a2e648
[ 2709.868045] R13: ffff8afdc136f648 R14: ffffd11f4586bd58 R15: ffffffffbb95b7a8
[ 2709.869297] FS:  00007fa80c06a740(0000) GS:ffff8afdfbc00000(0000) knlGS:0000000000000000
[ 2709.870694] CS:  0010 DS: 0000 ES: 0000 CR0: 0000000080050033
[ 2709.871745] CR2: 000055af71d62eb0 CR3: 0000000106442002 CR4: 00000000003706e0
[ 2709.873008] Call Trace:
[ 2709.873536]  <TASK>
[ 2709.874034]  remote_partition_enable+0x104/0x170
[ 2709.874900]  update_prstate+0x31f/0x390
[ 2709.875650]  sched_partition_write+0xb7/0x180
[ 2709.876488]  kernfs_fop_write_iter+0x12e/0x210
[ 2709.877382]  new_sync_write+0xcb/0x170
[ 2709.878174]  vfs_write+0x1d6/0x260
[ 2709.879100]  ksys_write+0x63/0xe0
[ 2709.879827]  do_syscall_64+0x55/0x100
[ 2709.880601]  entry_SYSCALL_64_after_hwframe+0x78/0xe2
[ 2709.881588] RIP: 0033:0x7fa80c163704
[ 2709.882362] Code: c7 00 16 00 00 00 b8 ff ff ff ff c3 66 2e 0f 1f 84 00 00 00 00 00 f3 0f 1e fa 80 3d 85 ac 0d 00 00 74 13 b8 01 00 00 00 0f 05 <48> 3d 00 f0 ff ff 77 54 c3 0f 1f 00 48 83 ec 28 48 89 54 24 18 48
[ 2709.885403] RSP: 002b:00007fffdf925b78 EFLAGS: 00000202 ORIG_RAX: 0000000000000001
[ 2709.886733] RAX: ffffffffffffffda RBX: 0000000000000005 RCX: 00007fa80c163704
[ 2709.887993] RDX: 0000000000000005 RSI: 000055af71d5e5d0 RDI: 0000000000000001
[ 2709.889247] RBP: 000055af71d5e5d0 R08: 0000000000000073 R09: 0000000000000001
[ 2709.890496] R10: 0000000000000000 R11: 0000000000000202 R12: 0000000000000005
[ 2709.891758] R13: 00007fa80c2375c0 R14: 00007fa80c234f40 R15: 000055af39227790
[ 2709.893061]  </TASK>
[ 2709.893554] ---[ end trace 0000000000000000 ]---
[ 2709.948324] ------------[ cut here ]------------
[ 2709.949226] list_add corruption. next->prev should be prev (ffffffffbb95b7b0), but was ffff8afdc136f648. (next=ffff8afdc136f648).
[ 2709.951165] WARNING: CPU: 5 PID: 103068 at lib/list_debug.c:29 __list_add_valid_or_report+0x66/0xa0
[ 2709.952700] Modules linked in: crct10dif_pclmul(E) crc32_pclmul(E) crc32c_intel(E) ghash_clmulni_intel(E) sr_mod(E) cdrom(E) sha512_ssse3(E) serio_raw(E)
[ 2709.954944] CPU: 5 PID: 103068 Comm: bash Kdump: loaded Tainted: G        W   E       6.6.0+ #1
[ 2709.956424] Hardware name: QEMU Standard PC (i440FX + PIIX, 1996), BIOS rel-1.16.0-0-gd239552ce722-prebuilt.qemu.org 04/01/2014
[ 2709.958315] RIP: 0010:__list_add_valid_or_report+0x66/0xa0
[ 2709.959308] Code: 88 ff 0f 0b 31 c0 c3 cc cc cc cc 48 c7 c7 d8 44 68 ba e8 fd ed 88 ff 0f 0b eb e9 48 89 c1 48 c7 c7 00 45 68 ba e8 ea ed 88 ff <0f> 0b eb d6 48 89 d1 48 89 c6 4c 89 c2 48 c7 c7 50 45 68 ba e8 d1
[ 2709.962330] RSP: 0018:ffffd11f4586bd20 EFLAGS: 00010082
[ 2709.963329] RAX: 0000000000000000 RBX: ffffd11f4586bd58 RCX: 0000000000000027
[ 2709.964572] RDX: ffff8afdfbca1688 RSI: 0000000000000001 RDI: ffff8afdfbca1680
[ 2709.965812] RBP: ffff8afdc1371000 R08: 0000000000000000 R09: ffffd11f4586bba8
[ 2709.967059] R10: 0000000000000003 R11: ffffffffbabe2808 R12: ffff8afdc1371248
[ 2709.968299] R13: ffff8afdc136f648 R14: ffffd11f4586bd58 R15: ffffffffbb95b7a8
[ 2709.969539] FS:  00007fa80c06a740(0000) GS:ffff8afdfbc80000(0000) knlGS:0000000000000000
[ 2709.970931] CS:  0010 DS: 0000 ES: 0000 CR0: 0000000080050033
[ 2709.972093] CR2: 000055af71d2a1e8 CR3: 0000000106442005 CR4: 00000000003706e0
[ 2709.973460] Call Trace:
[ 2709.974034]  <TASK>
[ 2709.974553]  remote_partition_enable+0x104/0x170
[ 2709.975462]  update_prstate+0x31f/0x390
[ 2709.976234]  sched_partition_write+0xb7/0x180
[ 2709.977089]  kernfs_fop_write_iter+0x12e/0x210
[ 2709.978032]  new_sync_write+0xcb/0x170
[ 2709.978803]  vfs_write+0x1d6/0x260
[ 2709.979540]  ksys_write+0x63/0xe0
[ 2709.980237]  do_syscall_64+0x55/0x100
[ 2709.981001]  entry_SYSCALL_64_after_hwframe+0x78/0xe2
[ 2709.981954] RIP: 0033:0x7fa80c163704
[ 2709.982748] Code: c7 00 16 00 00 00 b8 ff ff ff ff c3 66 2e 0f 1f 84 00 00 00 00 00 f3 0f 1e fa 80 3d 85 ac 0d 00 00 74 13 b8 01 00 00 00 0f 05 <48> 3d 00 f0 ff ff 77 54 c3 0f 1f 00 48 83 ec 28 48 89 54 24 18 48
[ 2709.985976] RSP: 002b:00007fffdf925b78 EFLAGS: 00000202 ORIG_RAX: 0000000000000001
[ 2709.987346] RAX: ffffffffffffffda RBX: 0000000000000005 RCX: 00007fa80c163704
[ 2709.988648] RDX: 0000000000000005 RSI: 000055af71d5e5d0 RDI: 0000000000000001
[ 2709.989973] RBP: 000055af71d5e5d0 R08: 0000000000000073 R09: 0000000000000001
[ 2709.991238] R10: 0000000000000000 R11: 0000000000000202 R12: 0000000000000005
[ 2709.992495] R13: 00007fa80c2375c0 R14: 00007fa80c234f40 R15: 000055af39227790
[ 2709.993747]  </TASK>
[ 2709.994260] ---[ end trace 0000000000000000 ]---
[ 2710.069868] smpboot: CPU 4 is now offline
[ 2710.121812] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2710.197191] smpboot: CPU 2 is now offline
[ 2710.246809] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2710.325085] smpboot: CPU 3 is now offline
[ 2710.376836] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2710.449759] smpboot: CPU 2 is now offline
[ 2710.460151] smpboot: CPU 3 is now offline
[ 2710.478772] smpboot: CPU 4 is now offline
[ 2710.494727] smpboot: CPU 5 is now offline
[ 2710.584855] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2710.611786] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2710.633785] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2710.654803] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2710.778234] smpboot: CPU 3 is now offline
[ 2710.832790] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2710.906767] smpboot: CPU 5 is now offline
[ 2710.956814] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2711.030162] smpboot: CPU 5 is now offline
[ 2711.079809] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2711.154831] smpboot: CPU 5 is now offline
[ 2711.202795] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2711.279917] smpboot: CPU 2 is now offline
[ 2711.291629] smpboot: CPU 3 is now offline
[ 2711.326173] smpboot: CPU 4 is now offline
[ 2711.332774] smpboot: CPU 5 is now offline
[ 2711.424763] smpboot: Booting Node 0 Processor 2 APIC 0x2
[ 2711.443842] smpboot: Booting Node 0 Processor 3 APIC 0x3
[ 2711.467754] smpboot: Booting Node 0 Processor 4 APIC 0x4
[ 2711.492796] smpboot: Booting Node 0 Processor 5 APIC 0x5
[ 2711.534125] BUG: kernel NULL pointer dereference, address: 0000000000000000
[ 2711.535397] #PF: supervisor read access in kernel mode
[ 2711.536354] #PF: error_code(0x0000) - not-present page
[ 2711.537622] PGD 0 P4D 0 
[ 2711.538224] Oops: 0000 [#1] SMP PTI
[ 2711.538944] CPU: 0 PID: 103115 Comm: bash Kdump: loaded Tainted: G        W   E       6.6.0+ #1
[ 2711.540556] Hardware name: QEMU Standard PC (i440FX + PIIX, 1996), BIOS rel-1.16.0-0-gd239552ce722-prebuilt.qemu.org 04/01/2014
[ 2711.542496] RIP: 0010:__bitmap_intersects+0x44/0x70
[ 2711.543417] Code: 39 f9 74 1b 48 89 f8 49 8b 7c c0 f8 48 23 7c c6 f8 74 e8 b9 01 00 00 00 89 c8 c3 cc cc cc cc 31 c9 f6 c2 3f 74 f2 89 c0 f7 da <49> 8b 0c c0 48 23 0c c6 48 c7 c0 ff ff ff ff 48 89 ce 89 d1 48 d3
[ 2711.546679] RSP: 0018:ffffd11f45763d10 EFLAGS: 00010297
[ 2711.547680] RAX: 0000000000000000 RBX: ffff8afdc136f400 RCX: 0000000000000000
[ 2711.548979] RDX: 00000000fffffffa RSI: ffff8afdd492bf80 RDI: 0000000000000000
[ 2711.550233] RBP: fffffffffffffdb8 R08: 0000000000000000 R09: ffff8afdc1457098
[ 2711.551508] R10: 0000000000000000 R11: 0000000000000000 R12: ffff8afdd492bf80
[ 2711.552763] R13: ffffd11f45763d50 R14: 0000000000000000 R15: ffffd11f45763d50
[ 2711.554105] FS:  00007fa80c06a740(0000) GS:ffff8afdfba00000(0000) knlGS:0000000000000000
[ 2711.555578] CS:  0010 DS: 0000 ES: 0000 CR0: 0000000080050033
[ 2711.556680] CR2: 0000000000000000 CR3: 00000001022c0006 CR4: 00000000003706f0
[ 2711.557998] Call Trace:
[ 2711.558554]  <TASK>
[ 2711.559071]  remote_partition_check.isra.0+0xa5/0xe0
[ 2711.560025]  update_exclusive_cpumask+0x318/0x420
[ 2711.560926]  cpuset_write_resmask+0x1c9/0x1e0
[ 2711.561810]  kernfs_fop_write_iter+0x12e/0x210
[ 2711.562849]  new_sync_write+0xcb/0x170
[ 2711.563615]  vfs_write+0x1d6/0x260
[ 2711.564322]  ksys_write+0x63/0xe0
[ 2711.565043]  do_syscall_64+0x55/0x100
[ 2711.565831]  entry_SYSCALL_64_after_hwframe+0x78/0xe2
[ 2711.566865] RIP: 0033:0x7fa80c163704
[ 2711.567625] Code: c7 00 16 00 00 00 b8 ff ff ff ff c3 66 2e 0f 1f 84 00 00 00 00 00 f3 0f 1e fa 80 3d 85 ac 0d 00 00 74 13 b8 01 00 00 00 0f 05 <48> 3d 00 f0 ff ff 77 54 c3 0f 1f 00 48 83 ec 28 48 89 54 24 18 48
[ 2711.571287] RSP: 002b:00007fffdf925be8 EFLAGS: 00000202 ORIG_RAX: 0000000000000001
[ 2711.572681] RAX: ffffffffffffffda RBX: 0000000000000002 RCX: 00007fa80c163704
[ 2711.574019] RDX: 0000000000000002 RSI: 000055af71d5e5d0 RDI: 0000000000000001
[ 2711.575344] RBP: 000055af71d5e5d0 R08: 0000000000000073 R09: 0000000000000001
[ 2711.576655] R10: 0000000000000000 R11: 0000000000000202 R12: 0000000000000002
[ 2711.578012] R13: 00007fa80c2375c0 R14: 00007fa80c234f40 R15: 000055af39227790
[ 2711.579597]  </TASK>
[ 2711.580228] Modules linked in: crct10dif_pclmul(E) crc32_pclmul(E) crc32c_intel(E) ghash_clmulni_intel(E) sr_mod(E) cdrom(E) sha512_ssse3(E) serio_raw(E)
[ 2711.582640] CR2: 0000000000000000
[ 2711.585260] kexec: Bye!
```