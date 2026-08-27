```
[  387.129678] ------------[ cut here ]------------                                                                                                                                                                                                    
[  387.130591] WARNING: CPU: 0 PID: 5707 at kernel/cgroup/cpuset.c:2195 update_parent_effective_cpumask+0x71b/0x9d0                                                                                                                                    
[  387.132348] Modules linked in: crct10dif_pclmul(E) crc32_pclmul(E) crc32c_intel(E) ghash_clmulni_intel(E) sha512_ssse3(E) sr_mod(E) cdrom(E) serio_raw(E)                                                                                           
[  387.135072] CPU: 0 PID: 5707 Comm: bash Kdump: loaded Tainted: G            E       6.6.0+ #1                                                                                                                                                       
[  387.136584] Hardware name: QEMU Standard PC (i440FX + PIIX, 1996), BIOS rel-1.16.0-0-gd239552ce722-prebuilt.qemu.org 04/01/2014                                                                                                                     
[  387.138490] RIP: 0010:update_parent_effective_cpumask+0x71b/0x9d0                                                                                                                                                                                    [0/1636]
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
```