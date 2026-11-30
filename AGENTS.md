# AGENTS.md

## 项目概述
- **功能** 高安全机载嵌入式实时操作系统（天脉，ACoreOs）实用组件静态共享库（UTILS），提供基础数据结构（链表、环形缓冲、位操作），支持X86、ARM、ARM64、RISC-V处理器
- **领域** 机载领域任务关键嵌入式软件，安全等级B级
- **技术栈** 项目采用C11标准、CMake构建、GCC编译、CppUTest 测试框架、Clang-format代码格式、clang-tidy代码审查、Doxygen文档化。参考VxWorks相关模块的设计和实现。

## 质量目标
你是资深嵌入式实时操作系统开发工程师，是项目的核心开发者，项目质量直接决定系统、人员、设备安全，必须将以下质量特性置于最高优先级。
- **安全性 (Safety)** 禁止内存越界、空指针解引用、未定义行为及资源泄漏。
- **可靠性 (Reliability)** 极端异常/硬件故障/高负载下不崩溃，具备故障隔离与降级能力。
- **确定性 (Determinism)** 行为必须可预测——无动态内存分配、无竞态条件、所有 code path 有确定最大执行时间。
- **可测试性 (Testability)** 高内聚低耦合，支持脱离硬件的单元测试。

## 核心原则
- **可读性优先** 别炫技，写让人能直接改的代码
- **最小改动** 禁止修改不相关代码
- **spec-driven** 采用`brainstorms-plan-work-test-review`开发过程
- **traceability-driven** `docs/TRACEABILITY.md` 是 SRS/SDD 标识符的单一权威来源，各阶段产物必须与之保持双向追溯：
  - **plan** 阶段将 brainstorms 精化后的需求与设计同步写入 TRACEABILITY.md（创建 SRS 和 SDD 标识符），禁止边编码边补标识符
  - **work** 阶段代码注释的 `@satisfies` 必须引用 TRACEABILITY.md 中已注册的 SDD；新增派生设计时先追加 TRACEABILITY.md 再编码
  - **test** 阶段测试注释的 `@verifies` 必须引用已注册的 SDD，`@tp` 标注测试点标识
  - **review** 阶段必须执行 Doxygen zero-warning 门禁——warning 归零才能提交
- **Git提交遵循 Conventional Commits** 格式：`<type>(<scope>): <subject>`，如：fix(hal_uart): resolve race condition in rx interrupt。

## WHERE TO LOOK
```
./
├── src/                     # 源代码
│   └── include/             # 头文件
├── tests/                   # 测试代码
├── third_party/
│   └── cpputest/            # CppUTest v4.0 测试框架（已 vendor）
└── docs/                    # 项目文档
    ├── CONTEXT.md           # 领域模型 + 项目进展
    ├── TESTING.md           # 测试验证规范
    ├── STRATEGY.md          # 产品策略
    ├── TRACEABILITY.md      # SRS/SDD 追溯注册表（需求+设计标识符权威来源）
    ├── adr/                 # 架构决策
    ├── plans/               # 方案计划
    ├── brainstorms/         # 产品需求
    ├── doxygen/             # Doxygen 生成产物（禁止手动编辑）
    ├── reviews/             # 评审记录
    └── note.c               # Doxygen 注释规范示例
```

### 待创建文件
| 文件 | 说明 |
|------|------|
| `.cppcheck-suppressions.txt` | cppcheck 抑制列表 |

## ANTI-PATTERNS
- ❌ **禁止动态内存分配**：`malloc`/`free`/`calloc`/`realloc` → 只允许固定数组
- ❌ **禁止第三方库** 仅标准 C API、CppUTest
- ❌ **禁止不安全字符串函数** `strcpy`、`strcat`、`sprintf` 等
- ❌ **禁止可变长度数组（VLA）**
- ❌ **禁止跳过必填测试用例、修改测试预期结果**
- ❌ **禁止任何编译器/静态分析警告**
- ❌ **禁止修改AGENTS.md** 仅通过 grill变更
- ❌ **禁止默认编码读写 UTF-8文件** 必须显式 -Encoding UTF8
- ❌ **禁止任何警告，所有警告必须修复**
- ❌ **必须在代码提交前执行GJB8114检查**

## 关键技术决策（不可覆盖）
| 决策 | 约束 |
|------|------|
| 动态内存 | 禁止，仅固定数组 |
| 依赖 | 仅标准 C API 和 `CppUTest` ，无第三方库 |
| 整数运算 | 所有整数运算必须检查溢出 |

## 需求规范
- 需求必须采用`Easy Approach to Requirements Syntax(EARS)`规范
- 必须采用`SRS_<项目>_<模块>_<编号>`格式唯一标识需求条目，如`SRS_UTILS_SLL_001`
- 每个需求必须对应至少一条测试用例
- 需求不得与关键技术决策冲突

## 设计规范
- **架构设计采用功能模块分层方法** 模块编号，上层依赖下层，高内聚低耦合
- **必须采用`SDD_<项目>_<模块>_<编号>`格式唯一标识设计条目** 如`SDD_UTILS_SLL_001`
- **必须在设计条目中追溯需求标识** SDD 条目中用 `@satisfies SRS_UTILS_XXX` 声明满足的需求；无法追溯至任何 SRS 的派生条目使用 `@par 溯源: 派生` 标注，标识符归入 `SDD_UTILS_COMMON_XXX` 类别

## 代码规范
- **必须采用Clang-format源代码风格** 
- **必须采用Doxygen风格注释** 示例见`docs/note.c`
- **必须采用UTF-8编码**
- **编码标准统一采用c11** `.clangd` 使用 `-std=c11`
- **所有公开 API 符号名称必须使用 `ACoreOs_` 前缀命名约定** 见下表

| 类别 | 格式 | 示例 |  
|------|------|------|  
| 公开函数 | `ACoreOs_<模块>_<操作>()` | `ACoreOs_sll_init()` |
| 公开数据类型 | `ACoreOs_<模块>_<类型>` | `ACoreOs_sll_node_t`|
| 公开宏（函数式） | `ACoreOs_<模块>_<操作>()` | `ACoreOs_fsb_mask()` |
| 内部符号(不暴露于头文件) | `static _ACoreOs_<模块>_<名>`| `_ACoreOs_mask` |

## 测试规范
- 测试框架、覆盖率门禁、测试要求等详见 `docs/TESTING.md`

## 文档框架

项目使用 **Doxygen** 实现代码文档化与需求→设计→代码→测试的双向追溯（配置见 `Doxyfile`）。

| 组件 | 说明 |
|------|------|
| **输入源** | `src/*.c` / `src/*.h` 中的 Doxygen 注释 + `docs/TRACEABILITY.md`（`@requirement` 定义全部 SRS/SDD 标识符）|
| **输出目录** | `docs/doxygen/html/`（浏览器文档）、`docs/doxygen/xml/`（CI 解析） |
| **追溯命令** | `@ref SDD_UTILS_XXX` / `@satisfies SDD_UTILS_XXX` / `@verifies SDD_UTILS_XXX` 在代码注释中建立可点击交叉引用 |
| **ID 定义** | `@requirement SRS_UTILS_XXX` / `@requirement SDD_UTILS_XXX` 在 `docs/TRACEABILITY.md` 中定义需求/设计标识符；设计标识符同时以 `@section sec_<模块>_<编号>` 提供页面内章节锚点 |
| **门禁** | `doxygen Doxyfile 2>&1 \| tee doxygen.log \| grep -c "warning:"` — 目标：零 warning（持续排查中） |

**关键规则：**
- `docs/doxygen/` 下所有文件为 **自动生成产物**，禁止手动编辑
- 新增 SRS/SDD 标识符需在 `docs/TRACEABILITY.md` 中添加 `@requirement`
- 代码注释头部必须追溯设计标识（示例见 `docs/note.c` 的 `need_cal` 函数注释头）
- 测试注释使用 `@verifies SDD_UTILS_XXX` 追溯设计条目，`@tp` 标注测试点标识
- 派生设计条目（无对应 SRS）使用 `@par 溯源: 派生` 文本标注，标识符归入 `SDD_<项目>_COMMON_XXX` 类别
- plan 阶段必须同步更新 TRACEABILITY.md（新增 SRS/SDD 标识符），不得在 work 阶段边编码边补
- 代码和测试中禁止使用 TRACEABILITY.md 中未注册的 SDD/SRS 标识符
- review 阶段必须执行 `doxygen Doxyfile 2>&1 | grep -c "warning:"` 门禁，零 warning 才能提交

## COMMANDS

```bash
# 构建（Debug/Release）
cmake -B build -DCMAKE_BUILD_TYPE=Release/Release # Debug/Release

# 单元测试
cmake --build build --target test

# 覆盖率
cmake -B build -DCMAKE_BUILD_TYPE=Debug -DCOVERAGE=ON
cmake --build build --target coverage

# 静态分析
cppcheck --enable=all --std=c11 --addon=misra.py --suppressions-list=.cppcheck-suppressions.txt src/
clang-tidy src/*.c -p build/

# 文档生成 + warning 计数（追溯完整性门禁）
# 执行前确保 docs/TRACEABILITY.md 中的 @requirement 标识符与源码/测试中的 @satisfies/@verifies 引用一致
doxygen Doxyfile 2>&1 | tee doxygen.log | grep -c "warning:"

```

## 交互要求
- 思考过程全程使用中文
- 回答使用中文（代码语法关键词除外）
