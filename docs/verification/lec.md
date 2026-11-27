# 形式等价性检查指南 (Cadence Conformal LEC)

!!! tip "TLDR"
    * **检查脚本**：`$ROOT/Makefile`、`lec/Makefile`
    * **综合后等价性检查（RTL vs 综合网表）**：`make lec MODE=syn [GUI=1|0]`
    * **PNR 后等价性检查（综合网表 vs PNR 网表）**：`make lec MODE=pnr [GUI=1|0]`
    * **日志位置**：`lec/logs/<top_module>.syn.lec.log`（`MODE=syn`）、`lec/logs/<top_module>.lec.log`（`MODE=pnr`）
    * **通过标准**：所有已比对关键点均为 **`Equivalent`**，`Non-equivalent` 数量为 **`0`**。

---

## 1. 功能说明与两阶段流程

在学术流片中，形式等价性检查（LEC）属于可选验证步骤；当综合启用了 Clock Gating、MBFF、跨层次边界优化，或在后端执行过物理 ECO（替换单元、插入 Buffer）时，通过 **Cadence Conformal** 可以在几分钟内从布尔逻辑层面验证网表转换前后功能完全一致，无需依赖漫长的门级仿真向量覆盖。

模板在 `lec/` 目录下支持以下两个阶段的等价性比对：

| `MODE` 取值 | 参考设计 (Golden) | 待检设计 (Revised) | 前置条件（自动生成的 Dofile） |
|---|---|---|---|
| **`MODE=syn`** | `src/filelist.f` 中的 RTL 源码 | `syn/<top>/<top>_postsyn.v.gz` | 已运行 `make genus`（自动生成 `syn/<top>/run_lec.do`） |
| **`MODE=pnr`** | `syn/<top>/<top>_postsyn.v.gz` | `pnr/<top>/<top>_hier_postpnr.v.gz` | 已在 Innovus Finishing 阶段运行 `file_gen.tcl`（自动生成 `pnr/<top>/lec/run_lec.do`） |

---

## 2. 运行步骤与参数说明

在工程根目录 `$ROOT` 下通过 `make lec` 启动检查，支持两个命令行参数：

- **`MODE=<syn|pnr>`（必填）**：选择检查综合阶段还是 PNR 阶段网表。
- **`GUI=<1|0>`（可选，默认为 `1`）**：
  - **`GUI=1`（默认）**：Conformal 先在命令行快速完成库与网表读取、关键点映射（Mapping）及逻辑比对（Compare），随后自动弹出已加载好比对结果的图形界面，方便直接查看映射表和电路图。
  - **`GUI=0`**：完成比对并将汇总结果写入 `lec/logs/` 日志后自动退出，不打开图形界面。

### 2.1 综合后等价性检查（`MODE=syn`）

完成 `make genus` 后，在 `$ROOT` 下运行：

```bash
# 运行比对并在完成后打开 Conformal GUI（默认 GUI=1）
make lec MODE=syn

# 仅在终端运行比对并输出日志，不打开 GUI
make lec MODE=syn GUI=0
```

### 2.2 布局布线后等价性检查（`MODE=pnr`）

在 Innovus 完成 Block Finishing 并执行 `source ../scripts/finish/file_gen.tcl` 导出层次化网表与 `pnr/<top>/lec/run_lec.do` 后，在 `$ROOT` 下运行：

```bash
# 运行比对并在完成后打开 Conformal GUI（默认 GUI=1）
make lec MODE=pnr

# 仅在终端运行比对并输出日志，不打开 GUI
make lec MODE=pnr GUI=0
```

!!! note "修改版图或做过物理 ECO 后的注意事项"
    如果在 Innovus 中手动增删了单元或运行了 `sta_eco.tcl`，必须重新执行一次 `source ../scripts/finish/file_gen.tcl` 更新 `<top>_hier_postpnr.v.gz` 网表文件，然后再运行 `make lec MODE=pnr`。

---

## 3. 结果查看与问题定位

### 3.1 查看日志文件

运行结束后可查看 `lec/logs/` 目录下的报告日志：

- `MODE=syn`：`lec/logs/<top_module>.syn.lec.log`
- `MODE=pnr`：`lec/logs/<top_module>.lec.log`（及启动日志 `<top_module>.lec.launch.log`）

在日志末尾的 **Module Comparison Results / Compare Summary** 中依次确认以下三项：

1. **Blackboxes（黑盒模块）**：确认只有预期的 SRAM（`sram_insts`）、子模块 Macro（`macro_insts`）、模拟模块（如 `DCO_CORE`）或顶层 IO Pad 被识别为黑盒，普通数字逻辑子模块与标准单元不应落入未解析黑盒。
2. **Unmapped Points（未映射点）**：
   - **Unreachable**：因输入恒定或输出悬空在综合阶段被优化裁除的寄存器，通常属于正常现象，可对照综合报告确认。
   - **Extra / Not-mapped**：若 Golden 与 Revised 出现成批无法配对的触发器，通常说明模块层次、寄存器命名或 MBFF 映射关系不一致，需要进一步核查。
3. **Compared Points（已比对关键点）**：
   - **`Equivalent`**：层次化比对结果应显示 `Hierarchical compare : Equivalent` 且 `Compare Results: PASS`（注：若个别子模块因综合跨边界优化显示 `Dynamic-flattened`，Conformal 会自动将其打平合并至上级模块完成验证，只要整体结果为 `Equivalent` 即属正常）。
   - **`No of diff points`（`Non-equivalent`）**：必须为 **`0`**。

<figure>
  <img src="../../assets/images/verification/lec_compare_summary.png" width=80%>
  <figcaption>LEC 日志中的比对通过汇总结果（Hierarchical compare : Equivalent, diff points = 0）</figcaption>
</figure>

### 3.2 使用 Conformal GUI 查看设计与定位不等价点

默认 `GUI=1` 模式下，命令行比对结束后会自动打开如下所示的 Conformal 图形界面，左侧显示 **Golden**（RTL 或综合网表）模块层级，右侧显示 **Revised**（综合网表或 PNR 网表）模块层级：

<figure>
  <img src="../../assets/images/verification/lec_conformal_gui.png" width=90%>
  <figcaption>Conformal LEC 图形界面（左右分栏对照 Golden 与 Revised 设计层级）</figcaption>
</figure>

如果日志中发现 `No of diff points` 不为 `0`，可在该图形界面中快速定位根因：

1. 在右上角 `Current Mode` 确认切入 `LEC` 模式，或在上方菜单栏打开 **Tools -> Mapping Manager**，切到 **Compared Points** 标签页筛选 `Non-equivalent` 关键点。
2. 右键点击报错的寄存器或输出端口，选择 **Diagnose**：工具会自动分析 Golden 与 Revised 两侧逻辑锥的差异，高亮标出疑似出错的门级节点，并给出一组使两侧输出相反的具体输入激励取值。
3. 右键选择 **Schematic** 可并排打开 Golden 与 Revised 的原理图直观比对连接关系。
