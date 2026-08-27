# cpuset WARN / Oops 复现记录

> 创建时间: 2026-08-26
> 测试目标: OLK-6.6 (kernel 6.6.0+) 6-CPU QEMU
> 触发源: cpuset.cpus.partition v2 补丁引入的 remote partition / local partition 路径 race

## 1. 复现目标与达成情况

| 目标问题 | 位置 | 复现用例 | 稳定性 | 状态 |
|---|---|---|---|---|
| nr_subparts < 0 | cpuset.c:2195 | fn_warn_repro_001 | 稳定(iter 1) | ✅ |
| remote_partition_disable 失败 | cpuset.c:1753 | fn_warn_repro_002 / 003 / 006 / 007 | 稳定(iter 2-3) | ✅ |
| remote_cpus_update 失败 | cpuset.c:1793 | fn_warn_repro_002 | 稳定(iter 3) | ✅ |
| list_add 腐败 | lib/list_debug.c:29 | fn_warn_repro_003 / 007 | 较稳定(1/4-8 概率) | ✅ |
| list_del 腐败 | lib/list_debug.c:65 | fn_warn_repro_003 / 007 | 较稳定 | ✅ |
| soft lockup in remote_partition_check | cpuset.c:1871 | fn_warn_repro_003 | 较稳定 | ✅ |
| **NULL deref Oops (UAF) → vmcore** | __bitmap_intersects in remote_partition_check | fn_warn_repro_007 | 较稳定(iter 6, 60s × 5) | ✅ |
| **KASAN slab-use-after-free** (css_free + list residue) | __list_del_entry_valid_or_report / __list_add_valid_or_report | fn_warn_repro_008 | 稳定(iter 1-2) | ✅ |
| update_parent_effective_cpumask w/o newmask | cpuset.c:2088 | fn_warn_repro_004 / 005 | 未复现 | ❌(防御性 WARN) |
| use_parent_ecpus 计数失配 | cpuset.c:2376 | fn_warn_repro_004 | 未复现 | ❌ |
| cpuset_attach_task set_cpus_allowed_ptr 失败 | cpuset.c:3517 | fn_warn_repro_006 | 未复现 | ❌(防御性 WARN) |

## 2. 共同根因

`cpuset_handle_hotplug` (cpuset.c:4789) 在释放 `cpuset_mutex` 后,才在 line 4797-4807 重新获取 mutex 并遍历后代调用 `cpuset_hotplug_update_tasks`。在这个 mutex 释放窗口,userspace write 路径(`sched_partition_write` / `cpuset_write_resmask`)竞争 cpuset_mutex 修改了 cs 状态。

### 两个表现分支

**分支 A — 本地 partition 计数失配**:
- 触发点: `update_parent_effective_cpumask` 中 `parent->nr_subparts += subparts_delta`
- race 对象: 父子 partition root 间的 nr_subparts 计数器
- 复现: fn_warn_repro_001 (cpuset.c:2195)

**分支 B — remote partition 链表/状态失配**:
- 触发点:
  - `remote_partition_disable` 中 `!is_remote_partition(cs)` (cpuset.c:1753)
  - `remote_cpus_update` 中 `!cpumask_subset(cs->effective_xcpus, subpartitions_cpus)` (cpuset.c:1793)
  - `remote_partition_enable` 在腐败的 remote_children 链表上 `list_add` (lib/list_debug.c:29)
- race 对象: `remote_children` 链表节点 + `subpartitions_cpus` 掩码
- 复现: fn_warn_repro_002 / 003 / 007

**分支 B 的两种 Oops 走向**:
- **soft lockup**: 链表成环,`list_for_each_entry_safe` 在 `__bitmap_intersects` 内死循环 → fn_warn_repro_003
- **NULL deref**: 链表节点 next 指向已释放 cs 内存,`child->effective_cpus` 读到 0 → fn_warn_repro_007

## 3. 用例清单与复现证据

### fn_warn_repro_001 — cpuset.c:2195 (本地 partition race)
- **设计**: TEST_CGROOT=partition root,4 个子级 S0-S3 也是 partition root;6 个并发扰动(hotplug / partition 切换 / exclusive 写 / cpus 写 / 任务迁移 / 孙组 ops)
- **触发路径**: `sched_partition_write → update_prstate → update_parent_effective_cpumask` → nr_subparts 计数失配
- **稳定性**: 第 1 轮即复现
- **关键代码**: cpuset.c:2194 `parent->nr_subparts += subparts_delta` 后 `WARN_ON_ONCE(parent->nr_subparts < 0)`

### fn_warn_repro_002 — cpuset.c:1753 + 1793 (remote partition race)
- **设计**: TEST_CGROOT=member,4 个子级 S0-S3 是 remote partition root(借走 pool CPU);同样 6 个并发扰动
- **触发路径**:
  - 1753: `sched_partition_write → update_prstate → remote_partition_disable`
  - 1793: `cpuset_write_resmask → update_cpumask → remote_cpus_update`
- **稳定性**: 2-3 轮复现
- **关键代码**: cpuset.c:1753 `WARN_ON_ONCE(!is_remote_partition(cs))`,cpuset.c:1793 `WARN_ON_ONCE(!cpumask_subset(cs->effective_xcpus, subpartitions_cpus))`

### fn_warn_repro_003 — lib/list_debug.c:29 + soft lockup (链表腐败 + 死循环)
- **设计**: 类似 002 但扰动频率更高(sleep 0.05 vs 0.15),孙组上限 30,制造大量短生命周期 remote partition 孙组
- **触发路径**:
  - list_add 腐败: `sched_partition_write → update_prstate → remote_partition_enable` (cpuset.c:1728) 在腐败链表上 list_add
  - list_del 腐败: `cpuset_write_resmask → update_cpumask/update_exclusive_cpumask → remote_partition_disable` (cpuset.c:1762)
  - soft lockup: `cpuset_write_resmask → update_exclusive_cpumask → remote_partition_check` (cpuset.c:1871) 在腐败链表上死循环
- **稳定性**: 1/4-8 概率(本机 6-CPU 上通常 5-10 次迭代)
- **关键代码**: lib/list_debug.c:29 `__list_add_valid_or_report`,lib/list_debug.c:65 `__list_del_entry_valid_or_report`
- **证据**: `/data2/qemu/kernel/test_cases/repro_dmesg/fn003_list_corruption.dmesg` (67KB,完整 dmesg)

### fn_warn_repro_007 — BUG: kernel NULL pointer dereference (UAF → vmcore)
- **设计**: 在 003 基础上强化 rmdir 抖动 — 孙组上限 50,**rmdir 时不先写 `member`**,直接 rmdir,让 css_offline 内部走 `update_prstate(0) → remote_partition_disable` 与链表遍历竞争
- **触发路径**:
  ```
  userspace write cpuset.cpus.exclusive
  → kernfs_fop_write_iter → cpuset_write_resmask → update_exclusive_cpumask
  → remote_partition_check (cpuset.c:1849)
  → list_for_each_entry_safe on corrupted remote_children (cpuset.c:1871)
  → next = child->remote_sibling.next  // 指向已释放 cs 内存
  → child = next
  → __bitmap_intersects(child->effective_cpus=0, delmask)
  → NULL deref → Oops → kdump 捕获 vmcore
  ```
- **稳定性**: iter 3 复现 5 个 list_debug WARN,iter 6(60s × 5) 触发 NULL deref → vmcore
- **崩溃现场**:
  ```
  [ 2711.534125] BUG: kernel NULL pointer dereference, address: 0000000000000000
  [ 2711.538224] Oops: 0000 [#1] SMP PTI
  [ 2711.542496] RIP: 0010:__bitmap_intersects+0x44/0x70
  [ 2711.548979] RDI: 0000000000000000   ← child->effective_cpus 为 NULL
  [ 2711.559071] Call Trace:
  [ 2711.560025]  remote_partition_check.isra.0+0xa5/0xe0
  [ 2711.560926]  cpuset_write_resmask+0x1c9/0x1e0
  [ 2711.561810]  kernfs_fop_write_iter+0x12e/0x210
  [ 2711.565043]  do_syscall_64+0x55/0x100
  [ 2711.585260] kexec: Bye!
  ```
- **证据**:
  - `/data2/qemu/kernel/test_cases/repro_dmesg/fn007_vmcore-dmesg.txt` (668KB,完整 vmcore-dmesg)
  - `/data2/qemu/kernel/test_cases/repro_dmesg/fn007.repro` (6 个 trace,5 WARN + 1 NULL deref Oops)
  - 目标机: `/var/crash/127.0.0.1-2026-08-26-15:17:07/vmcore` (80MB)

### fn_warn_repro_008 — KASAN slab-use-after-free(css_free + list residue race)
- **设计**: TEST_CGROOT=member,4 个 remote partition 子级 S0-S3;8 个并发扰动(高频全池热插拔 0.02s 间隔 + partition 切换 + 3 个 cpuset.cpus.exclusive 写 + cpus 写 + 任务迁移 + 80 孙组 churn/bulk rmdir)
- **关键强化(相对 007)**:
  1. 3 个并发 `cpuset.cpus.exclusive` 写进程(007 只有 1 个),最大化 `remote_partition_check` 遍历 remote_children 的频率
  2. 孙子上限 80(007 是 50),每循环 bulk rmdir 3 个(007 是 1 个),制造 css_free 批量释放窗口
  3. 热插拔 sleep 0.02(007 是 0.05),放大 cpuset_handle_hotplug mutex 释放窗口
- **触发路径**:
  ```
  css_free_rwork_fn (rcu work) → __kmem_cache_free → kfree(cs)
  // 但 remote_sibling 节点因 race 仍在 remote_children 链表上
  // css_killed_work_fn (cgroup_offline workqueue) 之后对同一 cs 调:
  cpuset_css_offline → update_prstate(0) → remote_partition_disable
  → __list_del_entry_valid_or_report 读 remote_sibling.prev (offset 592)
  → KASAN slab-use-after-free
  ```
- **稳定性**: iter 1 即复现(disable 路径 UAF),iter 2 复现(enable 路径 UAF)
- **崩溃现场(iter 1,disable 路径)**:
  ```
  [23890.029579] BUG: KASAN: slab-use-after-free in __list_del_entry_valid_or_report+0x67/0x120
  [23890.031010] Read of size 8 at addr ffff888113907a50 by task kworker/1:2/57525
  [23890.036157] Workqueue: cgroup_offline css_killed_work_fn
  [23890.046891]  __list_del_entry_valid_or_report+0x67/0x120
  [23890.047767]  remote_partition_disable+0x139/0x230
  [23890.048515]  update_prstate+0x394/0x590
  [23890.051571]  cpuset_css_offline+0x3d/0x110
  [23890.052365]  css_killed_work_fn+0x5b/0x180
  // Allocated by task 58641: cpuset_css_alloc ← css_create ← cgroup_mkdir
  // Freed by task 58687: css_free_rwork_fn ← __kmem_cache_free
  // Object: kmalloc-1k, 592 bytes inside 1024-byte region (cpuset struct)
  ```
- **崩溃现场(iter 2,enable 路径)**:
  ```
  [  529.211660] BUG: KASAN: slab-use-after-free in __list_add_valid_or_report+0x22/0xd0
  [  529.226519]  remote_partition_enable+0x1c8/0x260
  [  529.227416]  update_prstate+0x530/0x590
  [  529.229740]  sched_partition_write+0x101/0x240
  [  529.231360]  cgroup_file_write+0x17a/0x2c0
  [  529.233947]  kernfs_fop_write_iter+0x1ee/0x2e0
  // userspace 写 cpuset.cpus.partition 触发 sched_partition_write → update_prstate
  // → remote_partition_enable → list_add 在已释放 cs 的 remote_sibling 节点上操作
  ```
- **根因机制**:
  1. cs A 创建为 remote partition,`remote_sibling` 加入 `remote_children` 链表
  2. rmdir A → `css_killed_work_fn` 调 `cpuset_css_offline`,但**与 `css_free_rwork_fn` 是两个独立 workqueue work**
  3. `css_free_rwork_fn`(rcu work)可能先于 `css_killed_work_fn` 完成而**释放 cs 内存**
  4. `css_killed_work_fn` 随后调 `cpuset_css_offline → update_prstate(0) → remote_partition_disable`,对已释放 cs 的 `remote_sibling.prev` 做 `list_del_init` → KASAN UAF
  5. 或:userspace `sched_partition_write` 在另一线程并发调 `update_prstate → remote_partition_enable`,对已释放 cs 的 `remote_sibling` 做 `list_add` → KASAN UAF
- **证据**:
  - `/data2/qemu/kernel/test_cases/repro_dmesg/fn008_kasan.dmesg` (iter 1, disable 路径, 118 行)
  - `/data2/qemu/kernel/test_cases/repro_dmesg/fn008_kasan_iter2_add.dmesg` (iter 2, enable 路径, 100 行)
  - `/data2/qemu/kernel/test_cases/repro_dmesg/fn008.repro` (dmesg 抽取摘要)
- **环境要求**: KASAN 必须启用(`CONFIG_KASAN=y CONFIG_KASAN_GENERIC=y`),否则只会复现 007 的 NULL deref 路径(KASAN quarantine 保持内存 poisoned 才能捕获 UAF 读访问)

### fn_warn_repro_004 — 未达成目标(2088/2376/3517)
- **设计**: 综合性用例,TEST_CGROOT=partition root,4 个子级 partition root,MAX_TASKS=4 高频迁移
- **结果**: 15 轮未复现 2088/2376/3517,仅副作用复现 2195
- **分析**: 2088 与 2195 互斥(同一 race window,parent 要么 valid → 2195,要么 invalid → 2088);invalidate 路径慢于 hotplug walk 窗口

### fn_warn_repro_005 — 未达成目标(2088,多层 partition)
- **设计**: TEST_CGROOT → S0-S3(parent partition root) → S0/L1_x(child partition root),分 parent/child 两个 partition switch 扰动
- **结果**: 3 轮未复现
- **分析**: 静态分析显示 2088 要求 parent 的 `partition_root_state` 在同一次 cpuset_mutex 持锁期间(line 1982 早返回检查 → line 2088 WARN)从 valid 变 invalid — 无 mutex bug 不可能触发

### fn_warn_repro_006 — 未达成目标(3517,任务迁移 + 全池热插拔)
- **设计**: 4 个 remote partition root,6 个任务高频迁移,全池 CPU 热插拔
- **结果**: 仅副作用复现 1753/list_debug:35,未复现 3517
- **分析**: `guarantee_online_cpus` 会向上走到 top_cpuset,其 effective_cpus 始终与 cpu_online_mask 有交集;`set_cpus_allowed_ptr` 只有在 `cpus_attach ⊄ task_cpu_possible_mask` 时返回 -EINVAL,但 cpus_attach 本身就是 `possible_mask ∩ online_mask`,不可能违反

## 4. 推荐复现矩阵

| 想要复现的问题 | 推荐用例 | 运行参数 |
|---|---|---|
| cpuset.c:2195 (nr_subparts race) | fn_warn_repro_001 | `ST_LONG_DURATION=60 bash ./fn_warn_repro_001.sh` |
| cpuset.c:1753 / 1793 (remote partition race) | fn_warn_repro_002 | `ST_LONG_DURATION=60 bash ./fn_warn_repro_002.sh` |
| lib/list_debug.c:29 + soft lockup | fn_warn_repro_003 | `ST_LONG_DURATION=60 bash ./fn_warn_repro_003.sh`(5-10 轮) |
| **kernel NULL deref Oops (vmcore)** | fn_warn_repro_007 | `ST_LONG_DURATION=60 bash ./fn_warn_repro_007.sh`(5-10 轮) |
| **KASAN slab-use-after-free** (css_free + list residue) | fn_warn_repro_008 | `ST_LONG_DURATION=60 bash ./fn_warn_repro_008.sh`(需 KASAN 内核,iter 1-2 即中) |
| 全覆盖(race WARN + Oops + KASAN UAF) | 001 + 002 + 003 + 007 + 008 | 各跑 3-5 轮 |

## 5. 复现机制详图

```
   userspace write cpuset.cpus.exclusive / cpuset.cpus / cpuset.cpus.partition
                          │
                          ▼
              kernfs_fop_write_iter
                          │
                          ▼
                cpuset_write_resmask
                          │
                ┌─────────┴─────────┐
                ▼                   ▼
        update_cpumask        update_exclusive_cpumask
                │                   │
        ┌───────┴──┐                ▼
        ▼          ▼        remote_partition_check (cpuset.c:1849)
  remote_cpus_update  update_parent_effective_cpumask   │
   (1793)            (2195)                              │
                          │                              ▼
        list_for_each_entry_safe on remote_children (cpuset.c:1871)
                          │
              ┌───────────┼───────────┐
              ▼                         ▼
       (链表成环)              (next 指向已释放 cs)
              │                         │
              ▼                         ▼
   __bitmap_intersects         child->effective_cpus = 0
   死循环 → soft lockup       NULL deref → Oops → vmcore
   (003)                      (007)
```

## 6. 链表腐败具体机制(分支 B)

1. cs A 在 remote_children 链表上,`remote_sibling.next = X, prev = head`
2. 并发 `remote_partition_disable` 在 A(来自 `update_exclusive_cpumask` 路径或 `css_offline` 的 `update_prstate(0)` 路径)尝试 `list_del_init`,与遍历竞态,导致 `next->prev` 失配 → `list_del_entry_valid_or_report` 触发 (lib/list_debug.c:65)
3. 并发 `remote_partition_enable` 在 A(来自 `sched_partition_write → update_prstate`)调 `list_add(&cs->remote_sibling, &remote_children)`,在已腐败链表上 `next->prev != prev` → `list_add_valid_or_report` 触发 (lib/list_debug.c:29)
4. 随后 `remote_partition_check` 遍历腐败链表:
   - 若腐败形成环: `__bitmap_intersects` 在同一节点死循环 → soft lockup (003)
   - 若 `next` 指向已释放 cs 内存: `child = next` 后 `child->effective_cpus` 读到 0 → NULL deref Oops (007)

## 7. 关键文件索引

- 复现用例: `/data2/qemu/kernel/test_cases/fn_warn_repro_00{1,2,3,4,5,6,7,8}.sh`
- 同步镜像: `/data2/qemu/kernel/test_cases/new_cases/fn_warn_repro_00*.sh`
- dmesg 证据:
  - `/data2/qemu/kernel/test_cases/repro_dmesg/fn003_list_corruption.dmesg` (67KB,fn003 soft lockup + list corruption 完整 dmesg)
  - `/data2/qemu/kernel/test_cases/repro_dmesg/fn007_vmcore-dmesg.txt` (668KB,fn007 NULL deref 完整 vmcore-dmesg)
  - `/data2/qemu/kernel/test_cases/repro_dmesg/fn007.repro` (fn007 6 个 trace 提取)
  - `/data2/qemu/kernel/test_cases/repro_dmesg/fn008_kasan.dmesg` (fn008 iter 1, disable 路径 KASAN UAF, 118 行)
  - `/data2/qemu/kernel/test_cases/repro_dmesg/fn008_kasan_iter2_add.dmesg` (fn008 iter 2, enable 路径 KASAN UAF, 100 行)
  - `/data2/qemu/kernel/test_cases/repro_dmesg/fn008.repro` (fn008 dmesg 抽取摘要)
- 目标机 vmcore: `/var/crash/127.0.0.1-2026-08-26-15:17:07/vmcore` (80MB,fn007 NULL deref,可用 crash 工具进一步分析)

## 8. 问题汇总(共复现 8 个问题 + 3 个未复现)

### 8.1 复现成功的 8 个问题

| # | 问题 | 触发位置 | 复现用例 | 稳定性 |
|---|---|---|---|---|
| 1 | nr_subparts < 0 | cpuset.c:2195 | fn_warn_repro_001 | iter 1 |
| 2 | remote_partition_disable 失败 | cpuset.c:1753 | 002/003/006/007/008 | iter 2-3 |
| 3 | remote_cpus_update 失败 | cpuset.c:1793 | fn_warn_repro_002 | iter 3 |
| 4 | list_add 腐败 | lib/list_debug.c:29 | 003/007/008 | 1/4-8 概率 |
| 5 | list_del 腐败 | lib/list_debug.c:65 | 003/007 | 较稳定 |
| 6 | soft lockup(链表成环死循环,186s) | cpuset.c:1871 | fn_warn_repro_003 | 较稳定 |
| 7 | NULL deref Oops(UAF)→ vmcore | __bitmap_intersects in remote_partition_check | fn_warn_repro_007 | iter 6,60s × 5 |
| 8 | KASAN slab-use-after-free | __list_del/__list_add_valid_or_report | fn_warn_repro_008 | iter 1-2(KASAN 内核) |

**按严重程度分类**:
- **Oops / Panic / UAF(3 个)**:#6 soft lockup、#7 NULL deref Oops、#8 KASAN UAF
- **WARN / 链表腐败(5 个)**:#1 nr_subparts、#2 remote_partition_disable、#3 remote_cpus_update、#4 list_add、#5 list_del

### 8.2 未复现的 3 个问题(防御性 WARN,理论要求 mutex bug 才能触发)

| 问题 | 位置 | 用例 | 原因 |
|---|---|---|---|
| update_parent_effective_cpumask w/o newmask | cpuset.c:2088 | 004/005 | 与 2195 互斥,同一次 mutex 持锁期 parent `partition_root_state` 不可能从 valid 变 invalid |
| use_parent_ecpus 计数失配 | cpuset.c:2376 | 004 | 同上 |
| cpuset_attach_task set_cpus_allowed_ptr 失败 | cpuset.c:3517 | 006 | `guarantee_online_cpus` 走到 top_cpuset,effective_cpus 始终 ⊆ cpu_online_mask;`cpus_attach = possible∩online`,不可能违反 `task_cpu_possible_mask` |

## 9. 根因分析(2 个独立 bug)

按根因归类,**8 个现象都是 2 个独立 bug 在不同访问路径 / 不同内核配置下的表现**。

### 9.1 根因 A:`cpuset_handle_hotplug` mutex 释放窗口 race

**Bug 位置**:cpuset.c:4789-4807

**机制**:`cpuset_handle_hotplug` 在 line 4789 释放 `cpuset_mutex` 后,line 4797-4807 重新获取 mutex 遍历后代调 `cpuset_hotplug_update_tasks`。在这个 mutex 释放窗口内,userspace write 路径(`sched_partition_write` / `cpuset_write_resmask`)竞争 cpuset_mutex 修改 cs 状态。

**导致的现象(7 个)**:

| 现象 | 访问者 | 路径 |
|---|---|---|
| nr_subparts < 0 (cpuset.c:2195) | `update_parent_effective_cpumask` | 父子 partition root 间 nr_subparts 计数失配 |
| remote_partition_disable 失败 (cpuset.c:1753) | `remote_partition_disable` | cs 已被另一路径修改,`!is_remote_partition(cs)` |
| remote_cpus_update 失败 (cpuset.c:1793) | `remote_cpus_update` | `effective_xcpus` 不在 `subpartitions_cpus` 内 |
| list_add 腐败 (lib/list_debug.c:29) | `remote_partition_enable` | 在已腐败链表上 `list_add` |
| list_del 腐败 (lib/list_debug.c:65) | `remote_partition_disable` | 在已腐败链表上 `list_del` |
| soft lockup (cpuset.c:1871) | `remote_partition_check` | 链表成环,`__bitmap_intersects` 死循环 |
| NULL deref Oops (UAF) | `remote_partition_check` | `next` 指向已释放 cs,`effective_cpus` 读 NULL |

**触发链**:
```
hotplug walk 遍历 remote_children(cpuset_mutex 释放窗口)
  ‖ race ‖
userspace write → update_prstate → remote_partition_enable/disable
                  → list_add / list_del 在 remote_sibling 节点上
  ↓
链表腐败 → 遍历者:
  - 死循环 → soft lockup (003)
  - 读 freed+zeroed cs → NULL deref Oops (007)
  - 计数器/状态失配 → WARN (2195/1753/1793)
  - 链表操作自身失败 → list_debug WARN (29/65)
```

**修复点**:`cpuset_handle_hotplug` 不应在释放 mutex 后遍历后代;或遍历应用 `css_tryget_online` + RCU 保护,防止节点被并发释放/重连。

### 9.2 根因 B:`cpuset_css_free` 未清理 `remote_sibling` 节点

**Bug 位置**:cpuset.c:4283(`cpuset_css_free` → `free_cpuset` → `kfree(cs)` 未检查/移除 `remote_sibling`)

**机制**:`css_free_rwork_fn`(rcu work)与 `css_killed_work_fn`(cgroup_offline workqueue)是两个**独立 workqueue work**,css_free 可能先于 css_offline 完成而释放 cs 内存,但 `remote_sibling` 节点仍残留在 `remote_children` 链表上。后续任何路径触碰该已释放 cs 的 `remote_sibling` 节点都触发 UAF。

**导致的现象(1 个,但两条访问路径)**:

| 现象 | 访问者 | 路径 |
|---|---|---|
| KASAN slab-use-after-free (iter 1, disable) | `remote_partition_disable` | `cpuset_css_offline → update_prstate(0) → remote_partition_disable → list_del_init` 读已释放 cs 的 `remote_sibling.prev`(偏移 592) |
| KASAN slab-use-after-free (iter 2, enable) | `remote_partition_enable` | userspace `sched_partition_write → update_prstate → remote_partition_enable → list_add` 读已释放 cs 的 `remote_sibling` |

**触发链**:
```
cs A 创建为 remote partition → remote_sibling 加入 remote_children 链表
  ↓
rmdir A → css_killed_work_fn 排队等待执行 cpuset_css_offline
         css_free_rwork_fn (rcu work) 独立排队
  ↓
css_free_rwork_fn 先执行 → __kmem_cache_free → kfree(cs)
  // remote_sibling 节点因未清理,仍在 remote_children 链表上
  ↓
后续访问:
  - css_killed_work_fn 后执行 → cpuset_css_offline → update_prstate(0)
    → remote_partition_disable → list_del_init(remote_sibling.prev)
    → 读已释放内存 → KASAN UAF (iter 1)
  - 或:userspace write → sched_partition_write → update_prstate
    → remote_partition_enable → list_add(remote_sibling)
    → 读已释放内存 → KASAN UAF (iter 2)
```

**KASAN 报告铁证(iter 1)**:
- Bug:`slab-use-after-free in __list_del_entry_valid_or_report+0x67/0x120`
- Read of size 8 at `ffff888113907a50`(cpuset 结构内偏移 592,即 `remote_sibling.prev`)
- Allocated by task 58641:`cpuset_css_alloc ← css_create ← cgroup_mkdir`(mkdir 创建)
- Freed by task 58687:`css_free_rwork_fn ← __kmem_cache_free ← __kasan_slab_free`(rcu work 释放)
- Object:`kmalloc-1k`,592 bytes inside 1024-byte freed region

**修复点**:`cpuset_css_free`(或 `cpuset_css_offline`)必须在释放 cs 前确保 `remote_sibling` 已从 `remote_children` 链表移除;或用 `css_tryget_online` / RCU 延迟释放保护遍历;或 css_free 路径加 `list_del_init(&cs->remote_sibling)` 兜底。

### 9.3 两个根因的关系

| 维度 | 根因 A | 根因 B |
|---|---|---|
| Race 类型 | 两条持 mutex 路径间 race | 两个独立 workqueue work 间 race |
| 触发窗口 | cpuset_handle_hotplug 释放 mutex 后 | css_free_rwork_fn 与 css_killed_work_fn 之间无同步 |
| 计数器/状态失配 | 是(2195/1753/1793) | 否 |
| 链表腐败 | 是(29/65) | 是(008 的 KASAN) |
| UAF/Oops | 是(soft lockup / NULL deref) | 是(KASAN UAF) |
| 依赖 KASAN 才能捕获 | 否(任何内核) | 是(KASAN quarantine 保持内存 poisoned) |

**007 vs 008 归属**:
- **007 = 根因 A + 根因 B 联合触发**:A 制造 race 窗口放大 race 概率,B 让 css_free 不清理节点;非 KASAN 环境下 freed 内存被 zeroed,遍历者读 `child->effective_cpus` 得 NULL → Oops
- **008 = 根因 B 主导**:KASAN quarantine 直接捕获 freed 内存上的读访问(读 `remote_sibling.prev/next`),不需要等到内存被 zeroed;触发概率更高(iter 1-2 vs iter 6)

### 9.4 修复优先级

**根因 B 优先**(直接 UAF/Oops):
- 影响:KASAN UAF / NULL deref Oops / soft lockup / vmcore
- 修复点明确:`cpuset_css_free` 或 `cpuset_css_offline` 加 `list_del_init(&cs->remote_sibling)` 兜底,或遍历路径加 RCU 保护

**根因 A 次之**(放大 race + 计数失配):
- 影响:WARNs(2195/1753/1793)、list_debug WARNs(29/65)、放大 B 触发概率
- 修复点:hotplug walk 持 mutex 或用 `css_tryget_online` + RCU 保护遍历
