# IR Drop 与 EM 分析指南 (Ansys RedHawk)

!!! tip "TLDR"
    * **分析脚本**：`$ROOT/Makefile`、`pwr/Makefile`
    * **前置条件**：
        * **Block 模板**：已完成 Innovus Finishing 并保存 `pnr/<top>/backup/<top>_postFinish.enc.dat`。
        * **Top 模板**：已保存 `_postFinish.enc.dat`，且已完成 Virtuoso `pwr_link` 绘制并运行 **`make merge`** 生成 `pv/<project>/<project>_wo_dummy.gds.gz`。
    * **运行分析（默认 `MODE=static GUI=1`，算完自动打开 GUI）**：`make redhawk [MODE=static|static_fsdb|dynamic] [GUI=1|0]`
    * **复用上次结果直接打开 GUI**：`make restore_redhawk [MODE=static|static_fsdb|dynamic]`
    * **报告目录**：`pwr/reports/<MODE>/`（先看 `summary.rpt`）

---

## 1. 功能说明与三种分析模式

在常规学术流片中一般未必每次都进行电源完整性分析；当模块面积较大、功耗密度较高，或者在顶层手绘完 `pwr_link` 后希望检查各电源域是否存在漏打通孔、虚接开路及局部过大压降时，可以使用 `pwr/` 目录集成的 **Ansys RedHawk** 流程。

模板通过 `MODE` 参数支持以下三种分析模式：

| 模式 (`MODE=`) | 激励来源 | 分析内容 | 适用场景 |
|---|---|---|---|
| **`static`**（默认） | 无波形（按时钟频率与默认翻转率估算平均电流） | 供电网络电阻提取 + 静态平均 IR Drop | 完成 Finishing 或顶层 Merge 后，快速检查供电网格连通性、开路通孔与静态压降分布 |
| **`static_fsdb`** | PR 后仿波形（`waveform.fsdb`） | 基于真实测试程序平均翻转功率的静态 IR Drop | 结合实际工作负载复核静态平均压降 |
| **`dynamic`** | PR 后仿波形 + APL 瞬态电流与去耦模型 | 供电网络 R+C 提取 + 动态瞬态压降（Dynamic IR Drop）+ 电源互连 EM 检查 | 评估开关电流尖峰下的最差瞬态压降、去耦电容效果与电源线电迁移裕量 |

---

## 2. 前置条件与参数配置

### 2.1 完成版图前置步骤

- **Block 模板**：在 Innovus 中完成 Block Finishing（已添加 Decap/Filler、通过 `pin_label.tcl` 创建好顶层电源端口 `PGPin`、导出文件并执行 `saveDesign ../${top_module}/backup/${top_module}_postFinish.enc`）。
- **Top 模板**：除保存 `_postFinish.enc` 外，由于顶层外圈电源 Pad 到内部核心 Power Stripe 的宽金属连接线（`pwr_link.gds.gz`）是在 Virtuoso 中手绘并通过 `make merge` 合并的，**运行 Top `make redhawk` 前请先执行完最新一版 `make merge`**，确保 `pv/<project>/<project>_wo_dummy.gds.gz` 已更新。
- **后仿波形准备（仅 `static_fsdb` 与 `dynamic` 模式需要）**：需先完成对应测试程序的 PNR 后仿（`make vcs TOP=<top>_tb SIM_MODE=PR CORNER=tt_0p80v_85c`），确保生成了 `waveform.fsdb`。

### 2.2 检查配置文件

1. **`pnr/scripts/global_param_def.tcl` 中的供电电压**：
   确认 `power_voltage(*)` 中列出了设计所有电源/地网络的标称电压（例如 `VDD_CPU = 0.8`、`VDD_SRAM = 0.8`、Top `VDD_IO = 1.8`、`VSS = 0.0`）。若设计新增了自定义电源域，请同步在此补充对应电压。
2. **`config/user_define.tcl` 中的 RedHawk 参数**：
   ```tcl
   # RedHawk 使用的单个功耗 Analysis View
   set proj(analysis_view,power)   "func_tt_0p80v_85c"

   # 是否启用代工厂 APL 单元瞬态电流与去耦模型
   # 注意：服务器当前安装的 APL 库仅提供 tt_0p80v_85c；若使用其他 View，需设为 false
   set proj(redhawk,use_apl)       true

   # 可选：为 static_fsdb / dynamic 截取 PR 后仿波形的时间窗口 {start_ps end_ps}
   # 留空 {} 表示使用整段波形；长波形动态分析建议截取核心高负载运算区间以缩短运行时间
   set proj(redhawk,time_window)   {}

   # EM 检查允许的 RMS 自热温升上限（°C）
   set proj(redhawk,delta_t_rms_em) 10
   ```

---

## 3. 运行流程与 GUI 操作

RedHawk 的命令行入口设计与 Innovus 一致，提供 **`make redhawk`**（执行导出与求解）和 **`make restore_redhawk`**（不重算直接打开已有结果）两个目标。

### 3.1 运行 RedHawk 分析（`make redhawk`）

在工程根目录 `$ROOT` 下运行 `make redhawk`，支持两个参数：

- **`MODE=<static|static_fsdb|dynamic>`**：默认 `static`。
- **`GUI=<1|0>`**：默认 `1`。设为 `1` 时，自动导出物理与时序数据、完成 RedHawk 求解并生成报告后，会直接弹出 RedHawk GUI 窗口供查看热力图；设为 `GUI=0` 时，求解并生成报告后直接退出，不打开图形界面。

常用命令示例：

```bash
# 运行静态无波形 IR Drop 分析，完成后自动弹出 GUI（默认 MODE=static GUI=1）
make redhawk

# 运行基于后仿波形的静态或动态分析并弹出 GUI
make redhawk MODE=static_fsdb
make redhawk MODE=dynamic

# 只运行求解并输出报告，不弹出图形界面（例如耗时较长的顶层或 dynamic 分析）
make redhawk MODE=dynamic GUI=0
```

### 3.2 复用已有结果打开图形界面（`make restore_redhawk`）

如果之前已经跑过某模式的 `make redhawk`（例如先用 `GUI=0` 算完，或者关闭窗口后想再次查看热力图），无需重新导出和求解，直接在 `$ROOT` 下运行：

```bash
make restore_redhawk                  # 默认打开 static 模式结果
make restore_redhawk MODE=dynamic     # 打开 dynamic 模式结果
```

该命令会直接读取 `pwr/results/` 下保存的结果数据库并弹出 RedHawk GUI。

---

## 4. 查看报告与 GUI 热力图

### 4.1 查看文本报告（`pwr/reports/<MODE>/`）

每次运行完成后，关键报告统一整理在 **`pwr/reports/<MODE>/`** 目录下：

1. **`summary.rpt`（总览报告，建议首先查看）**：
   汇总当前运行模式、Analysis View、总功耗（`Total power: ... mW`）以及**每条电源和地网络的最差压降/地弹幅值**（如 `VDD_CPU worst drop/bounce: ... mV`）。通常静态压降建议控制在标称供电电压的 `5%` 以内（0.8V 下约 `40 mV`），动态峰值压降建议控制在 `10%` 以内。
2. **电源连通性与开路检查报告**：
   检查同目录下的 `shorts.rpt`（电源地短路）、`*.PinInst.unconnect*`（未连上电源网格的标准单元或 Macro 电源引脚）、`*.Wire.unconnect*` 与 `*.Via.unconnect*`（悬空电源线或通孔）。一旦发现未连接引脚或异常高压降孤岛，需回到 Innovus `power_stripe.tcl` / `power_route.tcl`（或顶层 Virtuoso `pwr_link`）补打通孔与电源连线。
3. **最差压降与电迁移明细**：
   - `*.ir.worst`：按压降从大到小列出最差实例名称、所在坐标与有效供电电压。
   - `*.em.worst*` 与 `decap_summary.rpt`（`MODE=dynamic` 生成）：列出电流密度超标的金属线段/通孔位置及片上去耦电容统计。

<figure>
  <img src="../../assets/images/verification/redhawk_summary_rpt.png" width=75%>
  <figcaption>RedHawk 输出的 summary.rpt 总览与 soc.ir.worst 最差压降坐标明细</figcaption>
</figure>

### 4.2 在 RedHawk GUI 中查看压降与功耗热力图

在弹出的 RedHawk 图形界面右侧 **View Results** 面板中，可直接点击对应按钮切换热力图（也可点击上方 `Configuration` 栏最右侧按钮开启供电点标记）：

- **`IR`（快捷键 `F4`）**：显示供电网络金属走线与通孔的电压降（IR Drop）热力图，红色区域代表压降最集中的供电条带位置，配合橙白方块标记的 `PG.ploc` 供电点可直观看出远离供电点处的压降梯度。
- **`IPM`（快捷键 `F5`）**：显示全芯片各实例（SRAM、IO Pad 与标准单元）的功耗分布热力图。
- **`EM`（快捷键 `F7`，`MODE=dynamic` 下可用）**：显示电源互连线段的电迁移电流密度热力图。

模块级（`soc`）与芯片顶层（`soc_pad_wrapper`，含外圈 IO Pad Ring 与 `pwr_link`）在 RedHawk GUI 中的 `IR` 压降图与 `IPM` 功耗分布图如下所示：

<figure>
  <img src="../../assets/images/verification/redhawk_block_ir.png" width=88%>
  <figcaption>模块级（Block）RedHawk 静态 IR Drop 热力图与顶层供电点分布（点击右侧 IR）</figcaption>
</figure>

<figure>
  <img src="../../assets/images/verification/redhawk_block_ipm.png" width=88%>
  <figcaption>模块级（Block）RedHawk 实例功耗分布热力图（点击右侧 IPM）</figcaption>
</figure>

<figure>
  <img src="../../assets/images/verification/redhawk_top_ir.png" width=88%>
  <figcaption>芯片顶层（Top 合并版图后）RedHawk 静态 IR Drop 热力图</figcaption>
</figure>

<figure>
  <img src="../../assets/images/verification/redhawk_top_ipm.png" width=88%>
  <figcaption>芯片顶层（Top 合并版图后）RedHawk 实例功耗分布热力图（含外圈 IO Pad 与内部核心）</figcaption>
</figure>
