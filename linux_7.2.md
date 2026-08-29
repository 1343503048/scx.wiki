```
[88445.680400] WARNING: kernel/cgroup/cpuset.c:867 at generate_sched_domains+0x489/0x900, CPU#72: <COMM>/<PID>
[88445.680415] Modules linked in: nft_fib_inet nft_fib_ipv4 nft_fib_ipv6 nft_fib nft_reject_inet nf_reject_ipv4 nf_reject_ipv6 nft_reject nft_ct nft_chain_nat nf_nat nf_conntrack nf_defrag_ipv6 nf_defrag_ipv4 rfkill ip_set nf_tables intel_rapl_msr intel_rapl_common intel_uncore_frequency intel_uncore_frequency_common i10nm_edac skx_edac_common nfit rpcrdma x86_pkg_temp_thermal intel_powerclamp coretemp cxl_pci cxl_mem sunrpc cxl_acpi cxl_port kvm_intel cxl_pmem rdma_ucm libnvdimm kvm ib_uverbs iTCO_wdt ib_srpt dax_hmem ipmi_ssif isst_if_mbox_pci irqbypass isst_if_mmio vfat fat rapl intel_cstate ib_isert cxl_core intel_th_gth intel_uncore acpi_power_meter intel_th_pci mei_me i2c_i801 einj pcspkr ipmi_si intel_th isst_if_common acpi_ipmi i2c_smbus mei intel_vsec intel_pch_thermal ioatdma ipmi_devintf ipmi_msghandler acpi_pad joydev sg fuse iscsi_target_mod target_core_mod ib_iser libiscsi scsi_transport_iscsi ib_umad rdma_cm ib_ipoib iw_cm ib_cm mlx5_ib ib_uverbs_support ib_core ext4 crc16 mbcache jbd2 ast drm_client_lib
[88445.680581]  sd_mod drm_shmem_helper mlx5_core drm_kms_helper ahci libahci rndis_host igb drm cdc_ether dca usbnet libata i2c_algo_bit mii mlxfw wmi dm_multipath dm_mod
[88445.680620] CPU: 72 UID: 0 PID: <PID> Comm: <COMM> Kdump: loaded Tainted: G S      W           7.2.0 #2 PREEMPTLAZY
[88445.680629] Tainted: [S]=CPU_OUT_OF_SPEC, [W]=WARN
[88445.680631] Hardware name: <VENDOR> <MODEL>/<MOTHERBOARD>, BIOS <BIOS> <DATE>
[88445.680635] RIP: 0010:generate_sched_domains+0x489/0x900
[88445.680641] Code: b0 88 01 00 00 43 0f b6 04 2f 38 44 24 08 7c 08 84 c0 0f 85 73 02 00 00 8b 15 43 92 53 04 4c 89 c7 e8 3b ea e6 00 84 c0 74 02 <0f> 0b 41 83 c4 01 44 39 24 24 0f 8f 62 ff ff ff 8b 54 24 10 49 83
[88445.680646] RSP: 0018:ff1100414cc2fa78 EFLAGS: 00010202
[88445.680652] RAX: 0000000000000001 RBX: ffe21c084c3a8da1 RCX: 00000000000000a0
[88445.680656] RDX: 00000000000000a0 RSI: ff11004600d2e1c0 RDI: ff11004754e84ec0
[88445.680659] RBP: ff11004261d46d00 R08: ff11004754e84ec0 R09: ff11007efc167580
[88445.680663] R10: 0000000000000c00 R11: ffffffffb8981ac2 R12: 0000000000000002
[88445.680666] R13: dffffc0000000000 R14: ff11004261d46d08 R15: 1ffffffff70ce3b6
[88445.680670] FS:  00007ff7d4ddf740(0000) GS:ff11007f45083000(0000) knlGS:0000000000000000
[88445.680674] CS:  0010 DS: 0000 ES: 0000 CR0: 0000000080050033
[88445.680677] CR2: 00007fe654bfade0 CR3: 00000040cb4eb001 CR4: 0000000000773ef0
[88445.680681] PKRU: 55555554
[88445.680683] Call Trace:
[88445.680686]  <TASK>
[88445.680689]  ? update_cpumask+0x617/0x7c0
[88445.680697]  rebuild_sched_domains_locked+0x8c/0x1c0
[88445.680703]  ? __pfx_rebuild_sched_domains_locked+0x10/0x10
[88445.680709]  ? kasan_save_track+0x10/0x30
[88445.680718]  ? cpuset_write_resmask+0x1fc/0x880
[88445.680723]  ? kfree+0x162/0x440
[88445.680729]  cpuset_update_sd_hk_unlock+0xc7/0xf0
[88445.680735]  cpuset_write_resmask+0x201/0x880
[88445.680741]  cgroup_file_write+0x1b4/0x600
[88445.680746]  ? __pfx_cgroup_file_write+0x10/0x10
[88445.680750]  ? __pfx_mutex_lock+0x10/0x10
[88445.680759]  ? 0xffffffffb3a00000
[88445.680763]  ? __check_object_size+0x60/0x1e0
[88445.680789]  kernfs_fop_write_iter+0x31c/0x500
[88445.680797]  ? __pfx_kernfs_fop_write_iter+0x10/0x10
[88445.680801]  vfs_write+0x58c/0xca0
[88445.680809]  ? __pfx_vfs_write+0x10/0x10
[88445.680815]  ? count_memcg_events+0x258/0x3d0
[88445.680821]  ksys_write+0xef/0x1c0
[88445.680827]  ? __pfx_ksys_write+0x10/0x10
[88445.680833]  ? do_user_addr_fault+0x493/0xa30
[88445.680843]  do_syscall_64+0xaf/0x550
[88445.680850]  entry_SYSCALL_64_after_hwframe+0x76/0x7e
[88445.680855] RIP: 0033:0x7ff7d4ed8704
[88445.680859] Code: c7 00 16 00 00 00 b8 ff ff ff ff c3 66 2e 0f 1f 84 00 00 00 00 00 f3 0f 1e fa 80 3d 85 ac 0d 00 00 74 13 b8 01 00 00 00 0f 05 <48> 3d 00 f0 ff ff 77 54 c3 0f 1f 00 48 83 ec 28 48 89 54 24 18 48
[88445.680864] RSP: 002b:00007ffc0fb8b1a8 EFLAGS: 00000202 ORIG_RAX: 0000000000000001
[88445.680869] RAX: ffffffffffffffda RBX: 0000000000000001 RCX: 00007ff7d4ed8704
[88445.680872] RDX: 0000000000000001 RSI: 0000562a04ea3040 RDI: 0000000000000001
[88445.680875] RBP: 0000562a04ea3040 R08: 0000000000000073 R09: 0000000000000001
[88445.680879] R10: 0000000000000000 R11: 0000000000000202 R12: 0000000000000001
[88445.680882] R13: 00007ff7d4fac5c0 R14: 00007ff7d4fa9f40 R15: 00005629d5f09790
[88445.680887]  </TASK>
[88445.680890] ---[ end trace 0000000000000000 ]---

```