# 功耗分析指南 (PrimeTime PX)

在完成逻辑综合或物理实现（PNR）后，如果需要评估设计的功耗或获取论文实验所需的功耗分解数据，可以使用 Synopsys **PrimeTime (PT)** 的 **PrimeTime PX (PTPX)** 组件进行功耗分析（同时也会输出当前 Corner 的时序报告）。

!!! info "独立 STA 签核说明"
    多 Analysis View 静态时序签核与物理 ECO 位于 `sta/` 目录（`make sta`），详见上一节 [静态时序签核与物理 ECO](sta.md)；功耗分析独立位于 **`ptpx/`** 目录下。

!!! tip "TLDR"
    1.  **分析脚本**: `ptpx/Makefile`、`ptpx/scripts/run_ptpx.tcl`
    2.  **前置配置**: 在 `config/user_define.tcl` 中设置 `proj(ptpx,corner)`；使用基于波形的模式前需填写实例路径 `proj(ptpx,strip_path)`（如 `"soc_tb/soc_inst"` 或 `"soc_pad_wrapper_tb/soc_pad_wrapper_inst"`）
    3.  **运行命令**: `make ptpx MODE=<mode> [STAGE=pnr|syn]`
    4.  **分析模式**: `Averaged`, `VectorFree`, `Time_Based`

## 1. 前置配置与整体工作流程

### 1.1 配置 `config/user_define.tcl`

运行功耗分析前，先在 `config/user_define.tcl` 底部确认以下两个参数：

```tcl
# 1. 指定本次功耗分析使用的单个 Corner（不带 func_ 前缀）
set proj(ptpx,corner)           tt_0p80v_25c

# 2. 基于波形的模式（Averaged / Time_Based）必填：
#    填写 FSDB 波形中从顶层 Testbench 到待测设计实例的层次路径
set proj(ptpx,strip_path)       "soc_tb/soc_inst"
```

- **如何确认 `proj(ptpx,strip_path)`**：打开 `sim/<top>_tb.sv`（或在 Verdi 中点开波形层级树），查看顶层 Testbench 模块名和例化的 DUT 实例名。例如 Block 模板默认为 `"soc_tb/soc_inst"`，Top 模板默认为 `"soc_pad_wrapper_tb/soc_pad_wrapper_inst"`。运行 `VectorFree` 无波形模式时该参数无需填写；也可在命令行临时通过环境变量 `PTPX_STRIP_PATH=...` 指定。
- **准备后仿波形（针对 `Averaged` / `Time_Based` 模式）**：确保已跑过对应阶段与同一 `CORNER` 的门级仿真生成 `waveform.fsdb`：
  - 分析 PNR 后网表（默认 `STAGE=pnr`）：需先运行 `make vcs TOP=<top>_tb SIM_MODE=PR CORNER=<corner>`（波形位于 `sim/build/<top>_tb/PR/<corner>/waveform.fsdb`）。
  - 分析综合后网表（`STAGE=syn`）：需先运行 `make vcs TOP=<top>_tb SIM_MODE=SYN CORNER=<corner>`（波形位于 `sim/build/<top>_tb/SYN/<corner>/waveform.fsdb`）。

### 1.2 启动命令

在 `$ROOT` 根目录下运行 `make ptpx`：

```bash
# 分析 PNR 后网表功耗（默认 STAGE=pnr）
make ptpx MODE=<Averaged|VectorFree|Time_Based>

# 分析综合后网表功耗（指定 STAGE=syn）
make ptpx MODE=<Averaged|VectorFree|Time_Based> STAGE=syn
```

该命令会自动依次完成以下两步：

#### (1) 库文件编译（`lib`）

由于编译器（如 22nm 下的 `rf_sp_compiler`）通常只生成 `.lib` 格式的库文件，而 Synopsys 工具链需要编译后的 `.db` 格式库，脚本会首先自动调用 `lib_compiler` 将当前 `proj(ptpx,corner)` 所需的标准单元、SRAM 和 Macro 的 `.lib` 文件编译为 `.db` 文件并保存在 `ptpx/work/lib/` 下。

#### (2) 运行 PT/PTPX 分析

脚本调用 `pt` 执行 `ptpx/scripts/run_ptpx.tcl`：

- **输入文件**：`STAGE=pnr`（默认）时从 `pnr/<top>/` 加载 PNR 后的**层次化网表**、**SPEF 寄生参数文件**和 **SDF 时序文件**；`STAGE=syn` 时从 `syn/<top>/` 加载综合网表与 SDF（无 SPEF）。
- **输出文件**：所有生成的日志和报告存放在 `ptpx/logs/` 和 `ptpx/reports/` 目录下。

## 2. 三种分析模式

你可以根据拥有的数据和分析目标选择不同的模式。

### 2.1 `Averaged` 模式

- **适用场景**: 当你已经完成了 PNR 后仿真，并拥有了 `waveform.fsdb` 波形文件时，希望得到整个仿真时间段内的**平均功耗**。
- **运行命令**: `make ptpx MODE=Averaged`
- **核心逻辑**: 读取后仿波形文件中的信号翻转活动（switching activity），并基于此计算平均的内部功耗、开关功耗和泄漏功耗。
- **输出**: 脚本运行结束后自动退出，功耗结果在 `ptpx/reports/report_power_avg.rpt` 中查看。

### 2.2 `VectorFree` 模式

- **适用场景**: 当你完成了后端实现，但**暂时没有后仿波形**时，希望快速得到一个**粗略的功耗估计**。
- **运行命令**: `make ptpx MODE=VectorFree`
- **核心逻辑**: 不依赖外部波形文件。它使用设计中定义的时钟频率和默认的翻转率（toggle rate）在设计中进行传播，从而估算功耗。结果通常没有基于波形的模式准确，但可作为早期参考。
- **输出**: 脚本运行结束后自动退出，功耗结果在 `ptpx/reports/report_power_avg.rpt` 中查看。

### 2.3 `Time_Based` 模式

- **适用场景**: 当你拥有后仿波形，并且希望分析**功耗随时间变化的具体情况**，找出功耗峰值。
- **运行命令**: `make ptpx MODE=Time_Based`
- **核心逻辑**: 同样读取 `waveform.fsdb` 文件，但它会计算每个时间点的瞬时功耗，并生成一个功耗波形。
- **输出**: 脚本批处理运行结束后会在 `ptpx/logs/power_wave.fsdb` 生成功耗波形文件；在计算节点 GUI 会话中执行 `make -C ptpx nwave` 即可打开 **nWave (Verdi)** 窗口查看。

## 3. 关键检查点与结果分析

无论使用哪种模式，成功运行后都需要检查以下几个关键点：

### 3.1 检查输入文件加载

首先检查 `ptpx/logs/ptpx.log` 文件，确保网表、SPEF 和 SDF 文件都被成功加载。任何关于文件找不到或格式错误的 "Error" 或 "Warning" 都需要被解决。

### 3.2 检查时序违例 (STA 结果)

PrimeTime 会首先进行静态时序分析。你可以检查 `ptpx/reports/report_global_timing.rpt` 文件中是否存在时序违例，以及 `ptpx/reports/report_timing.rpt` 文件中的最差时序路径。

<figure>
  <img src="../../assets/images/appendix/sta_global_timing.png" width=50%>
  <figcaption>Global Timing Report Example</figcaption>
</figure>

报告的关键指标：
- **WNS (Worst Negative Slack)**: 最差路径的时序余量。如果为负数，代表存在建立时间（Setup）或保持时间（Hold）违例。
- **TNS (Total Negative Slack)**: 所有违例路径的时序余量总和。
- **NUM**: 违例路径的总数量。

### 3.3 检查翻转活动标注率 (针对 Averaged/Time_Based 模式)

如果使用了基于波形的分析模式，必须确认波形中的信号翻转信息被成功地标注到了设计的网络（net）上。检查 `ptpx/reports/report_activity_summary.rpt` 与 `report_activity_coverage.rpt` 文件。

<figure>
  <img src="../../assets/images/appendix/sta_switching_coverage.png" width=80%>
  <figcaption>Switching Activity Coverage Report</figcaption>
</figure>

关注 `Nets` 这一行。`From Activity File (%)` 列的数值代表了从 FSDB 波形文件中成功标注的信号网的百分比，这个值应该非常高（如 99.59%）。`Not Annotated (%)` 列应该非常低。如果标注率过低（多为 `proj(ptpx,strip_path)` 层级路径填写不匹配），功耗分析结果将不准确。

### 3.4 分析功耗结果

- **Averaged/VectorFree 模式**: 打开 `ptpx/reports/report_power_avg.rpt` 或 `report_power_verbose.rpt` 查看功耗 breakdown，包括内部功耗 (Internal Power，寄生参数充放电的功耗如 CMOS 短路电流)、开关功耗 (Switching Power，晶体管负载充放电的功耗) 和泄漏功耗 (Leakage Power，非理想漏电流的功耗) 的分布。

    <figure>
    <img src="../../assets/images/appendix/ptpx_pwr_avg.png" width=80%>
    <figcaption>Averaged Power Report Example</figcaption>
    </figure>

    上图展示了平均功耗的 hierarchical 分布。

- **Time_Based 模式**:
    执行 `make -C ptpx nwave` 打开的 nWave 窗口中默认没有信号。你需要通过菜单栏 **Signal -> Get Signals** 或 **Get All Signals** 来加载功耗信号。你可以按层级查看不同模块的功耗波形，从而定位功耗热点。

    <figure>
    <img src="../../assets/images/appendix/ptpx_pwr_wave.png" width=80%>
    <figcaption>Time-Based Power Waveform in nWave</figcaption>
    </figure>
    
    上图展示了不同模块（`soc`、`i_axi2rom` 等）的功耗波形。可以看到，当时钟翻转且 CPU 正在执行任务（如 AXI 总线读写）时，总功耗会出现明显的峰值。