# CONTEXT.md — 机载嵌入式实用组件库（领域模型）

> 仅记录领域概念与项目进展快照。规范细则见 `AGENTS.md`。
> 最后更新: 2026-07-07（经 grill-with-docs 评审更新：SLL/DLL API 扩展、RNG 契约重述、阶段分组重映射）

## 术语表

| 术语 | 定义 |
|------|------|

| 天脉操作系统| 高安全机载嵌入式实时操作系统 |
| ACoreOs| 高安全机载嵌入式实时操作系统 |
| UTILS | 机载嵌入式实用组件库，提供基础数据结构和工具组件 |
| SLL | 单向链表（Singly Linked List），提供 init/insert_head/insert_after/append/pop_head/remove（前驱+目标双参数）/find_prev/count/for_each 共9个 API。保留为轻量级裸链表，不向上封装 |
| DLL | 双向链表（Doubly Linked List），提供 init/insert_head/insert_after/append/remove/pop_head/count/for_each 共8个 API。裸链表操作层，节点计数需 O(n) 遍历；高阶封装见 LIST |
| FSB | 位操作（Find Set Bit），提供最高/最低有效位查找（32/64 位）、位段提取（32/64 位）等功能 |
| LIST | 通用链表（List），基于 DLL 带尾指针实现的上层封装，复用 `ACoreOs_dll_node_t` 类型；核心增量是在 DLL 句柄（head/tail）基础上扩展 `count` 字段实现 **O(1) 节点计数**，并在此之上提供增强操作（拼接、提取子链、按索引查找、步进遍历等）。DLL 仅提供裸链表操作，节点计数需 O(n) 遍历；LIST 为高阶封装，节点计数 O(1)。子链提取后新链表头节点 prev 置 NULL，两端均为合法独立链表 |
| RNG | 环形缓冲（Ring Buffer），提供 FIFO 循环缓冲区；窥视操作支持任意长度（不前进指针），不限于单字节；读写指针以 volatile 访问防止编译器缓存优化，但**不提供并发安全保证**——包括单核中断服务程序（ISR）场景。调用者须为所有并发访问（ISR/任务、多核）提供外部互斥机制或同步原语。内部写入顺序：单核架构上 data store 先于 pointer store（volatile 写入语义阻止编译器重排），调用者可依赖此顺序；多核/弱序架构上调用者须提供显式内存屏障（DMB/DSB 等）。UTILS 不自带平台相关屏障宏 |
| 静态实例模式 | 所有数据结构由调用者提供存储空间（栈或全局变量），UTILS 只操作已分配的存储，不进行内部内存管理 |
| 遍历回调模式 | 所有遍历/访问函数回调签名为 `void (*visit)(node_t *node, void *ctx)`，通过 `void *ctx` 携带用户上下文，避免依赖全局变量 |
| 侵入式节点 | 链表节点（`ACoreOs_sll_node_t`/`ACoreOs_dll_node_t`）作为成员嵌入用户自定义数据结构体，调用者通过 `ACoreOs_container_of(ptr, type, member)` 宏从节点指针获取包含该节点的用户数据对象。ACoreOs 在公共头文件中提供该宏定义，加 `ACoreOs_` 前缀避免与 BSP 或 OS 已有定义冲突。节点存储由调用者在其自有数据结构中分配（栈或全局），UTILS 不进行内存分配 |
| FSB 哨兵值 | 位操作模块 MSB/LSB 接口无置位位时统一返回 -1，返回类型统一使用 `int32_t`（覆盖 32/64 位位序号范围，预留 128 位扩展空间，避免 int8_t 的审查疑问）。位段提取接口返回类型为 `uint32_t`/`uint64_t`，无哨兵值 |
| FSB 位段提取 | 位段提取接口采用（起始位, 长度）参数，不暴露裸掩码；提供 `ACoreOs_fsb_mask(start,len)` 辅助宏供底层使用 |
| SLL 删除模式 | SLL 节点删除采用「前驱 + 目标」双参数模式，签名 `ACoreOs_sll_remove(ACoreOs_sll_t *list, ACoreOs_sll_node_t *prev, ACoreOs_sll_node_t *target)`。`prev=NULL` 仅当 target 为头节点，否则触发 assert。调用者先通过 SLL_006 查找前驱再执行 O(1) 删除，不内部遍历——此设计确保持有前驱上下文的调用者无隐藏 O(n) 开销。不提供内部遍历的 `ACoreOs_sll_remove_by_node` 便捷包装，强制调用者显式管理前驱 |
| RNG 空满判别 | 环形缓冲预留一个槽位区分空/满，有效容量 = 缓冲区大小 - 1，不维护独立计数 |
| RNG 窥视语义 | peek 操作请求长度超过可用数据量时触发 assert（与 ADR-0001 fail-fast 一致），不返回部分数据。调用者应先通过查询接口获知可用数据量 |
| 防御策略 | 所有 UTILS 函数对非法输入（NULL 指针、空链表操作、语义无意义参数等）采取断言模式（fail-fast）。合法查询无结果时返回 NULL/哨兵值，不 assert |
| 错误分类 | assert：违反 API 前置条件（NULL 指针、空链表 pop、无意义的参数如 step=0、写入/读取请求量超过可用数据、peek 请求量超过可用数据）；返回值：操作合法但查询无结果（查找不到、走到头）。`ACoreOs_dll_remove` 等修改操作中，若 node 不在链中，因无法 O(1) 验证，Debug 构建 O(n) 遍历 assert 归属权，Release 构建信任调用者（零开销） |

## 模块依赖

```
SLL    ── 基础层，独立
DLL ──┐
      ├── LIST
FSB    ── 独立
RNG    ── 独立
```

基础层（SLL/DLL/FSB/RNG）无依赖。封装层 LIST 固定基于 DLL 实现，带尾指针。<br>
SLL 保留为轻量级裸链表，不向上封装。SLL 的使用场景严格限定为单向线性操作（FIFO 队列、标记/释放列表），不需要逆向遍历或高阶操作。任何需要增强操作（索引查找、步进遍历、拼接等）的场景等价地需要双向能力，应直接使用 DLL/LIST。SLL 提供 insert_after（已知节点后 O(1) 插入）以覆盖持有节点指针后的插入场景，但不提供 insert_before（单向链表无前驱指针，insert_before 须 O(n) 遍历，应使用 DLL）。

## 项目进展

| 交付物 | 状态 |
|--------|------|
| 需求 `docs/req.md` | ✅ 完成（SLL×9 + DLL×8 + LIST×17 + FSB×6 + RNG×7，待迁移至 TRACEABILITY.md 后删除） |
| SRS/SDD 追溯注册表 `docs/TRACEABILITY.md` | ✅ 骨架已创建，代码成形后精化 |
| `src/` 代码 | ⏳ |
| `tests/` 测试 | ⏳ |
| 根 `CMakeLists.txt` | ⏳ |

## 实施顺序

> 实际执行分组见 `docs/plans/2026-07-07-utils-implementation-plan.md`。以下为原始阶段定义与重映射关系。

| 原始阶段 | 内容 | 本计划重映射 |
|----------|------|-------------|
| 0 | TRACEABILITY.md 骨架 | ✅ 已完成，归入阶段0 |
| 1 | 根 CMakeLists.txt + 模块目录结构 | Group 0（Foundation） |
| 2 | SLL 实现 + 测试（9 API） | Group A（与 FSB 并行） |
| 3 | DLL 实现 + 测试（8 API） | Group B |
| 4 | LIST 实现 + 测试（17 API） | Group B（依赖 DLL） |
| 5 | FSB 实现 + 测试（6 API） | Group A（与 SLL 并行） |
| 6 | RNG 实现 + 测试（8 API） | Group B（与 DLL/LIST 并行） |
| 7 | TRACEABILITY.md 精化 | 内嵌到每组 module-level review gate |
| 8 | Doxygen 零 warning 门禁 | 内嵌到每组 module-level review gate；Final 步骤全量确认 |

> **TRACEABILITY.md 交互节奏**：
> - **SDD 编码就绪度评审（前置串行步骤）**：直接完成全量 SDD 设计描述精化并写入 TRACEABILITY.md
> - 每个模块的 **Plan** 阶段仅补充编码中发现的新遗漏
> - **work** 阶段新增派生设计时同步追加 `SDD_UTILS_COMMON_XXX` 条目
> - **review** 阶段通过 Doxygen zero-warning 门禁验证双向追溯完整性
> - TRACEABILITY.md 的写入按分组顺序化：Group A 内 SLL→FSB 串行写入，Group B 内 DLL→LIST→RNG 串行写入
