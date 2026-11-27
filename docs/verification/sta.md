# 静态时序签核与物理 ECO 指南 (Synopsys PrimeTime)

!!! tip "TLDR"
    * **分析脚本**：`$ROOT/Makefile`、`sta/Makefile`、`sta/scripts/run_sta.tcl`
    * **运行命令**：`make sta [STAGE=Route|RouteECO|Finish] [DM=0|1]`（`STAGE` 默认为 `Route`）
    * **报告目录**：`sta/reports/<view>/`（覆盖 `config/user_define.tcl` 中配置的全部 Setup / Hold Analysis View）
    * **物理 ECO 流程**：设置 `proj(sta,eco_*)` → `make sta STAGE=Route` → 检查 `pt_eco_*_preview.rpt` → 在 Innovus 执行 `source ../scripts/routing/sta_eco.tcl` → `make sta STAGE=RouteECO`

---

## 1. 功能说明与适用场景

在常规学术流片中，许多项目直接查看 Innovus 各阶段内置生成的 `timeDesign` 时序报告即可完成设计收敛；当设计工作频率较高、多个 Corner 下 Hold 裕量较紧，或者希望在不重跑整套布局布线的情况下微调修复布线后残留的少量时序违例时，可以使用 `sta/` 目录下的 **Synopsys PrimeTime (`pt`)** 流程：

1. **独立多 View 静态时序检查**：从指定阶段的 Innovus 存档自动导出网表、SPEF 寄生参数和约束，对 `user_define.tcl` 中激活的所有 Analysis View（如 `func_tt_0p80v_25c`、`func_tt_0p80v_85c`）进行独立时序与可选串扰（SI）检查。
2. **增量物理 ECO 修复**：针对布线后剩余的小范围 Setup 或 Hold 违例，利用 PrimeTime 的 `fix_eco_timing` 生成最小改动的单元尺寸/阈值替换（`size_cell`）与插 Buffer（`insert_buffer`）脚本，再交由 Innovus 执行局部增量合法化与 ECO 绕线。

（功耗分析位于独立的 `ptpx/` 目录，详见下一节 [功耗分析 (PrimeTime PX)](sta_power.md)。）

---

## 2. 运行流程与参数说明

### 2.1 检查 `config/user_define.tcl` 相关配置

`make sta` 会自动读取 `config/user_define.tcl` 中的以下设置：

```tcl
# 待检查的 Setup 与 Hold Analysis View（自动合并去重后逐一运行）
set proj(analysis_view,setup)   "func_tt_0p80v_25c func_tt_0p80v_85c"
set proj(analysis_view,hold)    "func_tt_0p80v_25c func_tt_0p80v_85c"

# 是否启用耦合电容串扰（Crosstalk SI）延迟分析
set proj(si,enable)             false
```

### 2.2 在不同后端阶段运行 `make sta`

在工程根目录 `$ROOT` 下运行 `make sta`，支持以下参数组合：

- **`STAGE=<Route|RouteECO|Finish>`（可选，默认为 `Route`）**：指定要检查的 Innovus 备份存档阶段（对应 `pnr/<top>/backup/<top>_post<STAGE>.enc.dat`）。
- **`DM=<0|1>`（仅 Top 模板可选，默认为 `0`）**：`DM=1` 需配合 `STAGE=Finish` 使用，用于在顶层完成 `make merge` 与 `make dummy` 后计入真实 Dummy 金属填充寄生电容进行最终时序复核。

常用运行命令如下：

```bash
# 1. 布线并修完 DRC、保存 _postRoute.enc 后运行 STA（同时生成 ECO 预览）
make sta STAGE=Route

# 2. 在 Innovus 中执行过 sta_eco.tcl 保存 _postRouteECO.enc 后，验证修复效果
make sta STAGE=RouteECO

# 3. 完成 Block Finishing 保存 _postFinish.enc 后运行最终 STA
make sta STAGE=Finish

# 4. 【仅 Top 模板】完成 make merge 与 make dummy 后，计入 Dummy 填充复核时序
make sta STAGE=Finish DM=1
```

每次执行 `make sta` 时，脚本会自动从对应的 Innovus 存档导出各 View 的网表、SPEF 与传播态 SDC 至 `sta/work/`，自动调用 `lib_compiler` 将所需的 `.lib` 编译为 `.db` 库，随后对每个 Analysis View 运行 PrimeTime 并生成报告。

---

## 3. 输出报告解读

运行完成后，打开 `sta/reports/<view>/`（例如 `sta/reports/func_tt_0p80v_25c/` 与 `sta/reports/func_tt_0p80v_85c/`），按以下顺序查看报告：

| 报告文件 | 检查要点 |
|---|---|
| **`pt_parasitics.rpt`** | 检查 SPEF 寄生参数反标完整性，确认内部网络不存在大量未反标（Not annotated）告警 |
| **`pt_check_timing.rpt`** | 检查是否有未约束寄存器端点、缺失时钟定义或未打断的组合逻辑环路 |
| **`pt_qor.rpt`** | 查看各路径组（如 `sys_clk`）的整体 WNS、TNS 与违例端点数；收敛目标为各时钟组 Setup 与 Hold 的 **WNS ≥ 0、违例数 = 0** |
| **`pt_setup.rpt` / `pt_hold.rpt`** | 查看全设计（含输入输出端口）最差前 100 条 Setup 与 Hold 路径的完整逐级延迟与时钟偏斜明细 |
| **`pt_reg2reg_setup.rpt` / `hold.rpt`** | 仅统计片内寄存器到寄存器（Reg-to-Reg）路径，便于排除片外 I/O 延迟预算假设的干扰 |
| **`pt_innovus_reg2reg_*.rpt`** | 将子模块时钟源网络按 Innovus 同口径处理后的 Reg-to-Reg 报告，用于与 Innovus 内置 `timeDesign` 报告直接对比 |
| **`pt_si_setup.rpt` / `hold.rpt` / `bottleneck.rpt`** | 当 `proj(si,enable) = true` 时生成，列出耦合串扰带来的延迟增量与受害网络瓶颈 |

收敛后的 `pt_qor.rpt` 示例如下，重点确认 `sys_clk` 等时钟组的 Setup（`max_delay`）与 Hold（`min_delay`）均满足 `Critical Path Slack >= 0` 且 `No. of Violating Paths = 0`：

<figure>
  <img src="../../assets/images/verification/sta_pt_qor.png" width=60%>
  <figcaption>PrimeTime 时序收敛后的 pt_qor.rpt 示例</figcaption>
</figure>

---

## 4. PrimeTime → Innovus 物理 ECO 完整步骤

如果 `make sta STAGE=Route` 报告某个 View 仍有小幅 Setup 或 Hold 违例（例如几十至几百 ps 以内），可以按以下四步通过增量物理 ECO 快速收敛，建议遵循**先修 Setup、再修 Hold**的顺序：

### 第 1 步：在 `config/user_define.tcl` 中设置目标 ECO 参数

```tcl
# 1) 若存在 Setup 违例，先针对最差 View 修复 Setup（使用 size_cell 增强驱动或换低阈值单元）
set proj(sta,eco_view)          func_tt_0p80v_25c
set proj(sta,eco_type)          setup
set proj(sta,eco_group)         sys_clk
set proj(sta,eco_methods)       {size_cell}
set proj(sta,eco_cell_type)     combinational

# 2) 待所有 View 的 Setup 收敛后，若仍存在 Hold 违例，再切换为修复 Hold
#    （仅靠降速换单元不够时，可将 eco_methods 设为 {size_cell insert_buffer} 自动插入延迟 Buffer）
# set proj(sta,eco_view)        func_tt_0p80v_85c
# set proj(sta,eco_type)        hold
# set proj(sta,eco_group)       sys_clk
# set proj(sta,eco_methods)     {size_cell insert_buffer}
# set proj(sta,eco_cell_type)   combinational
```

### 第 2 步：运行 `make sta STAGE=Route` 并检查 ECO 预览报告

在 `$ROOT` 下运行：

```bash
make sta STAGE=Route
```

当处理到 `proj(sta,eco_view)` 指定的 View 时，PrimeTime 会调用 `fix_eco_timing` 评估修复方案（此时尚未修改 Innovus 版图），并生成两类文件：

- **修改指令清单**：`sta/work/<eco_view>/eco_changes.txt`（文本摘要）与 `eco_changes.aprtcl`（供 Innovus 读取的修改脚本）。
- **修复后时序预估报告**：`sta/reports/<eco_view>/pt_eco_qor_preview.rpt`、`pt_eco_setup_preview.rpt` 与 `pt_eco_hold_preview.rpt`。

先打开 `eco_changes.txt` 和三份 `*_preview.rpt`，确认改动单元数量合理、目标 Setup/Hold 违例已被消除，且同一 View 另一端时序没有明显恶化。下图展示了 `eco_changes.txt` 生成的单元替换清单以及修复前后 `sys_clk` 建立时间违例（从 `476` 条负裕量路径收敛至 `0` 条）的预览对比：

<figure>
  <img src="../../assets/images/verification/sta_eco_preview.png" width=85%>
  <figcaption>PrimeTime 生成的物理 ECO 单元替换清单与修复前后 QoR 预览对比</figcaption>
</figure>

### 第 3 步：在 Innovus 中执行 `sta_eco.tcl` 应用修改

在 `$ROOT` 下恢复 `Route` 阶段存档打开 Innovus：

```bash
make restore_innovus STAGE=Route
```

在 Innovus 命令行中输入：

```tcl
source ../scripts/routing/sta_eco.tcl
```

脚本会自动读取 `../../sta/work/$proj(sta,eco_view)/eco_changes.aprtcl`，批量完成单元替换（`ecoChangeCell`）和缓冲器插入（`ecoAddRepeater`），接着运行 `ecoPlace`（局部合法化）与 `ecoRoute`（增量修线），最后自动保存新存档 **`pnr/<top>/backup/<top>_postRouteECO.enc`**。完成后可在 Innovus 中运行一次 `verify_drc`（或 `source ../scripts/routing/calibre_drc.tcl`）确认增量绕线未引入 DRC 违例。

### 第 4 步：运行 `make sta STAGE=RouteECO` 复核并进入 Finishing

1. 在 `$ROOT` 下运行：
   ```bash
   make sta STAGE=RouteECO
   ```
   检查**所有配置的 Analysis View** 下的 `pt_qor.rpt` 是否全部达标。如果第一轮修完 Setup 后某个 View 还有少量 Hold 违例，可将 `proj(sta,eco_type)` 改为 `hold` 再迭代一轮。
2. 确认所有 View 的 Setup 与 Hold 均收敛后，恢复 `RouteECO` 存档（`make restore_innovus STAGE=RouteECO`），继续执行 Block Finishing 阶段脚本（`filler_decap.tcl` → `pin_label.tcl` → `file_gen.tcl` → `saveDesign ..._postFinish.enc`）。
