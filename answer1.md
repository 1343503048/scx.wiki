````
好的，我来深入挖掘崩溃 1 的根因。先从 WARN 的精确源码定位入手。

有重大发现 —— git 历史中有一个提交 `39431592e935 "cpuset: remove impossible warning in update_parent_effective_cpumask"`，很可能就是针对这个 WARN 的修复。让我查看详细内容。

找到关键线索了。git 历史中 `39431592e935` 正是移除了 `update_parent_effective_cpumask` 中的一个 `WARN_ON_ONCE(!is_partition_valid(parent))`。现在让我确认崩溃内核的代码版本结构（6.6 backport 应对应 v6.12 时代的代码）。

v6.12 确实有 `remote_partition_check`，证实崩溃内核是 v6.12 时代的 cpuset 代码 backport 到 6.6。让我看 v6.12 中 `update_parent_effective_cpumask` 的完整结构。

让我直接查看 v6.12 中这两个 WARN 的上下文，并确认 update_prstate 的调用路径。

现在需要确认崩溃 WARN 到底是哪个。v6.12 中该函数有两个 WARN：line 1730（partcmd_update w/o newmask 分支，"member" 写入的 partcmd_disable 路径**不可达**）和 line 1833（`parent->nr_subparts < 0`，**所有路径都经过**）。让我进一步验证。

`dynamic_affinity` 在当前代码树中不存在（是测试内核自有的补丁）。让我看看几个关键的 cpuset 修复提交。

`nr_subparts` 字段在 v6.19 才被移除（`d5cf4d34a333`），所以崩溃内核（v6.12 时代代码）确实还有这个计数器。现在梳理 v6.12 的 `nr_subparts` 完整记账逻辑。

v6.6 原生代码用的是 `nr_subparts_cpus`，而崩溃内核用的是 `nr_subparts` + `subparts_delta`（v6.12 重写后的记账方式），进一步确认是 v6.12 系列代码的 backport。现在查看几个关键的记账点上下文。

现在找到了完整证据链。`nr_subparts` 有一个关键的热插拔特殊路径（v6.12 line 3854-3857）：当所有剩余 CPU 都属于子分区时，直接把 `top_cpuset.nr_subparts = 0` 并清空 `subpartitions_cpus`，**但不使子分区失效** —— 这正是计数器失步的来源。让我验证后续的修复提交和崩溃 2 的前置热插拔活动。

崩溃 2 在 246s WARN 之前同样有 CPU 热插拔活动（51s 就开始）。让我看完整时间线和那个 remote partition 警告修复提交。

这个 `aa7d3a56a20f` 提交（v6.19，华为陈日冬）的复现场景与崩溃完全一致：**CPU offline + `echo member > cpuset.cpus.partition`**。现在让我验证最后一个关键细节 —— v6.12 中 partcmd_disable 分支的 `subparts_delta--` 是否无条件执行。

v6.12 的 `partcmd_disable` 分支确认：`subparts_delta--` 只在 `adding`（分区仍有 CPU 归还给父级）时执行。最后验证当前代码树（含修复版）的热插拔处理逻辑。

当前代码树（已含修复版）在热插拔处理中增加了 `cpumask_empty(subpartitions_cpus)` 时强制 `partcmd_invalidate` 的逻辑 —— 这正是缺失的修复。最后确认崩溃 1 的热插拔起始时间。

所有证据链已闭环。以下是崩溃 1 的详细根因分析。

---

## 崩溃 1 根因深度分析

### 一、精确定位：触发的是哪条 WARN

崩溃内核的 `update_parent_effective_cpumask()`（v6.12 系列 backport 代码）中只有两条 `WARN_ON_ONCE`：

| 位置（v6.12 行号） | 条件 | 所在分支 |
|---|---|---|
| cpuset.c:1730 | `!is_partition_valid(parent)` | 仅 **partcmd_update w/o newmask** 分支 |
| cpuset.c:1833 | `parent->nr_subparts < 0` | 函数尾部**公共路径**（所有命令都经过） |

崩溃时用户写入的是 **7 字节 = `"member\n"`**（`RDX=7`、`RDI=1`，即 `echo member > .../cpuset.cpus.partition`）。`update_prstate()` 对 member 转换只会传 `partcmd_disable`，**永远进不了** 1730 行所在的 `partcmd_update w/o newmask` 分支（该分支的调用方只有 `update_cpumasks_hier()` 和热插拔路径）。

因此唯一可达的 WARN 是：

```c
// v6.12 cpuset.c:1830-1833（崩溃内核中位于 cpuset.c:2195，backport 行号偏移约 +362）
if (is_partition_valid(parent)) {
        parent->nr_subparts += subparts_delta;
        WARN_ON_ONCE(parent->nr_subparts < 0);   // ← 触发点
}
```

**寄存器佐证**：`R15 = 0xffffffff` = **-1**，正是 `nr_subparts` 计算后的结果；`RAX = 1` 为 delta 绝对值（`Code:` 中可见 `neg %ebx` 即 `subparts_delta = -1` 的计算）。崩溃 2 在 246.3s 触发的同一条 WARN 寄存器形态完全一致（R15=-1），互为印证。

### 二、触发场景还原

```
242s ────── 387s                        387.129s
   525 次 CPU offline/online 循环          echo member > cpuset.cpus.partition
   （CPU 2-5 反复上下线）                        │
                                                ▼
                                    update_prstate(cs, PRS_MEMBER)
                                    └→ update_parent_effective_cpumask(cs, partcmd_disable)
                                          └→ parent->nr_subparts: 0 + (-1) = -1
                                                └→ WARN → panic_on_warn → panic → kdump
```

测试脚本在**分区操作与 CPU 热插拔并发**运行。VM 共 6 个 CPU（`RDX=0x3f` = CPU 0-5 掩码），分区占用了部分 CPU，热插拔不断从 top_cpuset 挤压可用 CPU。

### 三、核心缺陷：热插拔清空 `subpartitions_cpus` 时未失效分区

v6.12 代码 `cpuset_hotplug_workfn()` 中有一个特殊路径（v6.12 cpuset.c:3848-3857）：

```c
if (!cpumask_empty(subpartitions_cpus)) {
        if (cpumask_subset(&new_cpus, subpartitions_cpus)) {
                top_cpuset.nr_subparts = 0;          // 计数器直接清零
                cpumask_clear(subpartitions_cpus);   // 全局分区 CPU 掩码清空
        } else {
                cpumask_andnot(&new_cpus, &new_cpus, subpartitions_cpus);
        }
}
```

当 CPU offline 导致 top_cpuset 剩余 CPU **全部**属于子分区时（`new_cpus ⊆ subpartitions_cpus`），代码清零计数器并清空掩码，注释说“让子分区重新争抢 CPU"——**但没有把这些子分区置为 invalid**。

于是产生状态失步：

| 时刻 | 子分区状态 | `parent->nr_subparts` |
|---|---|---|
| 热插拔前 | valid (PRS_ISOLATED=2) | 1 |
| CPU 全部下线，触发清零路径 | **仍然 valid**（未失效，CPU 变为与 top 共享） | **0** ← 失步 |
| CPU 上线后用户写 "member" | valid → partcmd_disable，`subparts_delta--` | 0 - 1 = **-1** → WARN |

`partcmd_disable` 分支中 `subparts_delta--` 的条件是 `adding`（有 CPU 归还父级）——由于清空 `subpartitions_cpus` 后 CPU 已变为共享，`xcpus ∩ parent->effective_xcpus ≠ ∅` 成立，`adding = true`，减计数必然执行。加上 `panic_on_warn=1`，WARNING 直接升级为 panic。

### 四、上游佐证（关键证据）

**`aa7d3a56a20f` "cpuset: fix warning when disabling remote partition"**（Chen Ridong/华为，2025-12，v6.19）描述的是**同一机制**，复现步骤与本次崩溃一模一样：

```
echo "root" > A1/A2/cpuset.cpus.partition
echo 0 > /sys/devices/system/cpu/cpu15/online     # CPU 热插拔
echo member > A1/A2/cpuset.cpus.partition         # ← 与崩溃 1 完全相同
```

提交信息明确确认：*"When CPU is offlined, subpartitions_cpus gets cleared because no CPUs remain available for the top_cpuset, forcing partitions to share CPUs with the top_cpuset... **Partitions should be invalidated in this case**"* —— 即热插拔清空 `subpartitions_cpus` 时**应当**失效分区，v6.12 代码没有做。该修复的落地形态就是当前代码树 kernel/cgroup/cpuset.c:3811-3815 的条件 3：

```c
if (is_local_partition(cs) &&
    (!is_partition_valid(parent) ||
     tasks_nocpu_error(parent, cs, &new_cpus) ||
     cpumask_empty(subpartitions_cpus)))   // ← 修复：subpartitions_cpus 为空时强制失效
        partcmd = partcmd_invalidate;
```

另外 `nr_subparts` 计数器本身（本 WARN 的载体）在 v6.19 被 `d5cf4d34a333` **整个移除**——Waiman Long 认为这种记账方式维护成本高于收益，直接改为遍历子 cgroup，从根源上消灭了这类计数失步 bug。

### 五、结论

**崩溃 1 根因**：v6.12 时代的 cpuset 代码在 CPU 热插拔把 top_cpuset 可用 CPU 清空时，重置了 `nr_subparts` 计数器和 `subpartitions_cpus` 掩码，却未失效仍处于 valid 状态的子分区，导致计数器与实际分区数失步；之后 `echo member` 禁用该分区时计数器被减为 -1，触发 `WARN_ON_ONCE(parent->nr_subparts < 0)`，在 `panic_on_warn=1` 下引发 panic。这不是测试脚本的问题，是内核 bug。

**修复建议**：将该 6.6 backport 内核同步以下上游修复（均已在你当前的 7.2-rc6 代码树中）：

1. `aa7d3a56a20f` —— 热插拔时 `subpartitions_cpus` 为空则强制 `partcmd_invalidate`（核心状态修复，同时也能消除崩溃 2/3 中 `remote_partition_disable` 的关联警告）
2. `d5cf4d34a333` —— 移除 `nr_subparts` 计数器（彻底消除此类 WARN）
3. `f62a5d39368e` —— 移除 `remote_partition_check()` 并重写 `update_cpumasks_hier()` 的 remote partition 处理（针对崩溃 2/3 的 NULL 解引用和链表损坏，那两个崩溃是同一状态失步引发的后续连锁破坏）

若不方便整体回移，最小修复是给 backport 内核打上 `aa7d3a56a20f` 的等价补丁（`cpuset_hotplug_update_tasks()` 中增加 `cpumask_empty(subpartitions_cpus)` 失效条件）。
`````