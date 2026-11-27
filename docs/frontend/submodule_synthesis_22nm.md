# 数字子系统逻辑综合（TSMC N22）

!!! tip "TLDR"
    1. 模板文件路径：`/project/holi/common/block_flow_tsmc_n22/`（顶层为 `/project/holi/common/top_flow_tsmc_n22_wirebond/`）
    2. 综合脚本：`./Makefile`、`./syn/Makefile`
    3. 综合命令：`make genus`

## 1. 模板文件

我们使用 CVA6 作为逻辑综合模板示例，其文件夹路径为：

```
/project/holi/common/block_flow_tsmc_n22/
```

该文件夹的结构为：

```
$ROOT
├── src                                         # RTL Source Files
│   ├── macro
│   │   └── dcim_ip_bm
│   │       ├── dcim_ip_bm.lef                  # DCIM physical library
│   │       ├── dcim_ip_bm_tt_0p80v_25c.lib     # DCIM timing library
│   │       └── dcim_ip_bm_tt_0p80v_85c.lib     # DCIM timing library
│   ├── sram                                    # Compiler Generated SRAM
│   │   └── sram_sp_hde
│   │       ├── sram_sp_hde.v                   # SRAM Behavior Module
│   │       └── ...
│   └── ...
├── syn
│   ├── scripts
│   │   ├── genus_synthesis.tcl                 # main synthesis script
│   │   ├── init_syn_wo_opt.tcl                 # init synthesis script
│   │   ├── init_syn.tcl                        # init synthesis script
│   │   └── syn_mmmc.tcl                        # define MMMC constraints
│   └── Makefile
├── config
│   ├── constraints_soc.sdc                     # define timing constraints
│   ├── global_define.tcl                       # define global parameters
│   └── user_define.tcl                         # user-specific parameters
├── Makefile                                    # Top-level Makefile
├── ...
...                                             # Other Folders/Files
```

## 2. 逻辑综合流程

### 2.1 添加源文件

在 `src/filelist.f` 中添加你的子模块源文件。

如果在子模块中例化了 SRAM IP 或其他定制 IP，则**不需要**在 `src/filelist.f` 中添加源文件，但是需要在后续综合参数中添加 SRAM 实例以及宏单元的名称。

### 2.2 修改综合参数

根据注释修改 `config/user_define.tcl` 中的综合参数（完整参数字典见 [模板目录总览与全局配置参考](../background/template_config_reference.md)）。
你需要定义的参数如下：

- `stdcell_option`：选择标准单元库架构（`7t30` 或 `7t40`，默认 `7t30`）。
- `v_th` 与 `v_th_list`：`v_th` 为基准阈值电压（如 `svt`），`v_th_list` 为允许逻辑映射的阈值集合（默认 `[list hvt svt lvt]`，须包含 `v_th`）。
- `proj(analysis_view,[setup|hold|power])`：选择时序分析的 PVT，学术片考虑 `tt` 的两个选项即可（`power` 仅填单个 View）。
- `top_module`：顶层模块的名称。
- `clock_period`：时钟周期，单位 ns。
- `sram_insts`：SRAM 实例的名称，请在 `src/sram` 文件夹中使用 `rf_sp_compiler` 生成（或复用模板已有）对应名称的 SRAM 目录（若无 SRAM，保留空列表 `[list ]`，不要注释掉变量）。
- `macro_insts`：Macro 的名称，请将对应文件（`.v`，`.lib`，`.lef`）放在 `src/macro/<name>` 文件夹中，分别命名为 `<name>.v` `<name>_[ss|tt|ff]_*v_*c.lib` `<name>.lef`。
- `syn_opt_level`：综合优化等级，可以选择 `none, standard`，一般默认 `standard` 即可。
- `syn_physical_mode`：物理综合模式，可选 `none | simple_ple | ispatial`，首次综合保持默认 `none` 即可。

!!! tip "lib 文件命名"
    lib 文件命名规则为 `<name>_<process>_<voltage>_<tempurature>`，可以参考 SRAM 的 lib 文件。

!!! warning "SRAM 与 Macro 文件"
    请注意，SRAM 与 Macro 文件夹下的文件名**务必**与 `sram_insts` 与 `macro_insts` 中的名称**一致**！参考模板文件夹的命名规则。

!!! question "综合参数进阶"

    如果你想要进一步修改综合参数，可以参考 `syn/scripts/init_syn.tcl`。

<a id="修改时序约束"></a>
### 2.3 修改时序约束

每个子模块的时序约束都需要**自行编写** `sdc` 文件，可以参考 `config/constraints_soc.sdc`。

你需要定义的内容如下：

- `create_clock`：设置时钟信号，告诉工具哪些信号是时钟。
- `set_clock_uncertainty`：设置时钟不确定性，所有时钟都需要设置 `setup, hold` 的不确定性。
- `set_clock_groups`：设置时钟组，告诉工具哪些时钟是同步的。
- `set_input_delay`：设置输入延迟，告诉工具输入信号的延迟。
- `set_output_delay`：设置输出延迟，告诉工具输出信号的延迟。
- `set_false_path`：设置假路径，告诉工具哪些路径不需要做时序分析。

其中，`set_input_delay` 和 `set_output_delay` 需要知道与该子模块对接的其他模块的时序信息，在第一次综合时可以假定为经验值 `30% clock_period`。

!!! question "虚拟时钟"
    时序约束中，虚拟时钟是一个很常见的概念。
    虚拟时钟是为了描述**输入输出的时序信息**而引入的，对于综合工具来说，它**不了解**所综合的**子模块之外**的任何信息，因此需要一个虚拟时钟来告诉工具输入输出的时序信息。

    大部分情况下，虚拟时钟和实际时钟是**同步**的。
    这种情况下，这和直接将输入输出约束到实际时钟上是**等效**的。

请将你编写的 `sdc` 文件命名为 `constraints_<top_module_name>.sdc`，并放在 `config/` 文件夹中（顶层模板若修改了 `top_module` 名称，还需同步重命名 `config/cts_constraints_<top_module_name>.sdc`）。

#### 2.3.1 不同设计下如何修改模板 SDC

模板自带的 `config/constraints_soc.sdc`（及顶层 `constraints_soc_pad_wrapper.sdc`）针对完整示例 SoC（含双路片上 DCO、JTAG、HyperBus DDR 接口）编写。迁移到你自己的设计时，可按以下要点修改：

1. **建议保留的段落与取值参考**：
    - **单位与 DRC 约束（文件开头与末尾）**：保留 `set_units -time ns -capacitance pF`、`set_max_fanout 16 ${top_module}`，以及文件末尾的 `set_input_transition` / `set_max_transition` 段落（相关 Transition 变量已在 `global_define.tcl` 中按 `clock_period` 计算好，一般无需手改）。
    - **输出电容负载 `output_load`**：Block 模板（驱动片内走线）一般取 **`0.02`–`0.05` pF**（默认 `0.04`）；带 IO Pad 的 Top 模板（驱动封装引脚与 PCB 走线）一般取 **`2`–`5` pF**（默认 `3`）。
    - **主时钟与 `set_clock_uncertainty`**：若模块直接从顶层端口输入时钟，把示例中的 `[get_pins i_sys_dco/CLK]` 改为 **`[get_ports <时钟端口名>]`**（只有片内 DCO/PLL Macro 产生时钟时才用 `get_pins`）；保留 `foreach clk_member` 循环对所有时钟设置 Setup/Hold Uncertainty。
    - **手写时钟与 IO 模块保护**：若用到了 `tc_clk_gating`、`tc_clk_mux2` 或顶层 `signal_io_pad_*`，保留对应的 `set_dont_touch [get_designs ...]`。
2. **无对应外设时应删除的段落**：
    - 若设计中**没有第二路 DCO 或 HyperBus DDR 接口**，删去 `phy_clk`、`hyper_rwds_in_clk`、`phy_real_clk_*`、`hyper_ck_out_clk`、`rwds_clk` 的时钟定义、所有 `hyper_dq*` 延迟约束以及 `i_hyperbus/*` 路径上的 `set_max_delay` / `set_false_path`（顶层一并删去 `dram_clk_delay` / `rwds_clk_delay` 的 `set_clock_latency`）。
    - 若**没有 JTAG 口**，删去 `jtag_clk` 及其 `jtag_tms` / `tdi` / `tdo` 延迟约束。
    - 若**未使用 `cdc_2phase` 模块**（网名 `async*`），删去 `-through [get_nets -hierarchical async*]` 的两行约束，改按实际使用的异步 FIFO/握手模块添加 CDC 约束。
3. **补充端口延迟与多时钟约束时的注意点**：
    - **常规同步 I/O 预算**：除时钟和异步复位外的同步输入/输出端口，可绑定到对应时钟并设为 **`0.25 * clock_period` ~ `0.35 * clock_period`**（如 `30%` 周期）。
    - **DDR 双沿约束需加 `-add_delay`**：若同一端口同时约束上升沿和下降沿，后写的 `-clock_fall` 命令需带 `-add_delay`，以免覆盖前面的上升沿约束。
    - **异步时钟组与 False Path**：单时钟设计直接删掉 `set_clock_groups`；多异步时钟设计将同源主时钟与生成时钟放在同一个 `-group` 内声明 `-asynchronous`；异步复位（如 `rst_ni`）与静态配置信号放入 `set_false_path`。

### 2.4 运行逻辑综合

在 `$ROOT` 路径下运行以下命令：

```
make genus
```

综合 CVA6 的时间大致需要 40-50 min。
逻辑综合会在如下 2 个文件夹内生成文件： `syn/logs, syn/<top_module_name>`，文件结构如下所示。

```
syn
├── logs
│   ├── fv                              # functional verification folder
│   ├── <top_module_name>.cmd           # genus command file
│   └── <top_module_name>.log           # genus log file
├── <top_module_name>
│   ├── reports
│   │   ├── area
│   │   │   └── area.rpt                # area report
│   │   ├── timing
│   │   │   └── *_timing.rpt            # timing report
│   │   ├── power
│   │   │   ├── *_power_hier.rpt        # power hierarchy report
│   │   │   └── *_power.rpt             # power report
│   │   ├── time_intent
│   │   │   └── *_timing_intent_*.rpt   # timing constraint check
│   │   ├── runtime
│   │   │   └── check_*.rpt             # design check
│   │   └── others
│   │       └── *.rpt
│   ├── *.sdf                           # strandard delay format for post-synthesis simulation
│   ├── *_postsyn.v                     # generated netlist
│   └── design_backup                   # files for restoring design
│       └── ...
├── ...
...
```

### 2.5 查看主要输出报告

* `./syn/logs/<top_module_name>.log`：逻辑综合的日志文件，可以查找 `Error`, `Warning` 等关键词检查逻辑综合流程是否有误。
* `./syn/<top_module_name>/*_postsyn.v`：生成的门级网表，用于后续 Cadence Innovus 的后端设计
* `./syn/<top_module_name>/reports/timing/*_timing.rpt`：各个 PVT 的时序报告，可以查找 `VIOLATED` 关键词检查时序是否满足。
* `./syn/<top_module_name>/reports/area/area.rpt`：该模块的面积报告，可以作为后续后端设计版图大小的参考。

### 2.6 恢复设计

在进行一次逻辑综合后，可以在 `$ROOT` 路径下通过如下指令快速恢复设计：

```
make restore_genus
```

## 3. 进阶综合流程与顶层综合说明

除默认综合流程外，模板在 `config/user_define.tcl` 中提供了多阈值优化、物理综合、基于翻转率的低功耗综合及顶层层次化综合支持，可按设计需要选用。

### 3.1 标准单元库架构、多阈值（Multi-Vt）与 MBFF

在 `config/user_define.tcl` 中可通过以下参数调整标准单元映射策略：

```tcl
set stdcell_option              7t30                  # 7t30 | 7t40
set v_th                        svt                   # 基准阈值电压
set v_th_list                   [list hvt svt lvt]    # 允许普通逻辑使用的阈值列表
set use_mbff                    false                 # 仅 7t40 + svt 支持设为 true
```

- **多阈值协同（`v_th` + `v_th_list`）**：当 `v_th_list` 填入多个阈值（如 `[list hvt svt lvt]`）时，Genus 会在关键路径上使用低阈值（`lvt` / `svt`）满足时序，在时序裕量充足的路径上自动替换为高阈值（`hvt`）降低静态漏电；同时 `syn/scripts/clock_vt.tcl` 会自动将直接时钟树路径上的单元固定在基准 `v_th` 上。
- **多比特触发器（`use_mbff`）**：在 `stdcell_option = 7t40` 且 `v_th = svt` 时，将 `use_mbff` 设为 `true` 可让 Genus 将相邻同源触发器合并为无扫描链的多比特触发器（MBFF）以节省时钟树功耗和面积，合并统计输出在 `syn/<top>/reports/others/multibit_mapping.rpt` 中。

### 3.2 物理综合流程（`simple_ple` / `ispatial`）

常规逻辑综合（`syn_physical_mode = none`）仅根据线负载统计估算互连延迟。当设计面积较大或包含较多 SRAM/Macro 时，常规综合估算的线延迟可能与实际布局存在明显偏差。此时可引入真实版图规划（Floorplan DEF）运行物理综合，完整操作步骤如下：

1. **先跑一轮常规综合导出初始网表**：保持 `set syn_physical_mode none`，运行 `make genus` 生成初始网表。
2. **在 Innovus 中完成布局与电源规划并导出 DEF**：启动 `make innovus`，按后端流程依次执行 Floorplan、Powerplan 以及 `physical_cell_insert.tcl`、`general_constraints.tcl`，随后在 Innovus 终端执行：
   ```tcl
   source ../scripts/powerplan/export_powerplan_def.tcl
   ```
   该脚本会将包含芯片尺寸、Macro 摆放位置、端口引脚、电源网格及物理单元（不含普通标准单元）的版图导出到 `pnr/<top>/<top>_postPowerplan.def.gz`。
3. **切换物理综合模式重跑 `make genus`**：修改 `config/user_define.tcl` 中的 `syn_physical_mode`：
   - **`simple_ple`**：Genus 读取上述 DEF 提取物理线负载模型进行 `syn_generic -physical` 与 `syn_map -physical`。完成后仍使用常规 **`make innovus`** 进入后端。
   - **`ispatial`**：Genus 进一步调用 `syn_opt -spatial` 进行物理布局优化，并将带标准单元预布局位置的数据库导出至 `syn/<top>/ispatial/<top>`。
4. **进入后端实现**：若上一步使用了 `ispatial`，进入后端时改用以下命令启动 Innovus：
   ```bash
   make innovus_ispatial
   ```
   该入口会自动加载 Genus 导出的预布局数据库与 `_postPowerplan.def.gz`，后续衔接步骤见 [数字子系统的物理设计 — 3.1 节](../backend/submodule_implementation_22nm.md#ispatial-handoff)。

### 3.3 基于翻转率（SAIF）的低功耗综合流程

若希望利用测试程序的真实信号翻转率指导 Clock Gating 与动态/静态功耗优化，按以下三步运行：

1. **生成前仿 SAIF 文件**：准备好 `sim/init_mem.hex` 测试激励后，在工程根目录执行：
   ```bash
   make saif TOP=<top_module>_tb SIM_MODE=RTL
   ```
   仿真结束后会自动将 FSDB 波形转换为 `sim/build/<top_module>_tb/RTL/activity.saif.gz`。
2. **开启低功耗综合开关**：在 `config/user_define.tcl` 中设置：
   ```tcl
   set proj(power,enable)          true
   set proj(power,activity_driven) true
   set proj(power,effort)          high    # low | high
   set proj(power,leakage_ratio)   0.5     # 0.0 侧重动态功耗，1.0 侧重静态漏电
   ```
   （若暂时没有仿真激励，也可只将 `proj(power,enable)` 设为 `true`、保持 `activity_driven` 为 `false`，使用默认翻转率进行低功耗优化。）
3. **运行综合并查看报告**：执行 `make genus`，综合日志会打印 SAIF 反标命中情况，功耗与门控时钟统计输出在 `syn/<top>/reports/power/` 及 `others/clock_gating.rpt` 中；同一份 `activity.saif.gz` 在后续 Innovus 布局布线阶段也会自动加载。

### 3.4 顶层（Top）与层次化综合

顶层模板（`top_flow_tsmc_n22_wirebond`）同样使用 `make genus` 运行逻辑综合：

- **扁平化集成（Flat）**：直接将各子模块的 RTL 加入顶层 `src/filelist.f`，并将子模块内部用到的全部 SRAM 型号填入顶层 `sram_insts` 一起综合。
- **层次化 Macro 集成（Hierarchical）**：先在 Block 模板中独立完成子模块的综合与后端实现，将导出的 `.v`、`.lib`（25°C 与 85°C）、`.lef`、`.gds.gz`、`.cdl.gz` 放入顶层 `src/macro/<block_name>/` 目录，并在顶层 `config/user_define.tcl` 的 `macro_insts` 中填入 `<block_name>`。若需要优化顶层与子模块边界的接口时序，还可将子模块的 `ilm/` 目录一并拷入并在 `ilm_block` 中启用，或取消注释 `user_define.tcl` 底部的 `clk_tree_delay` / `hard_block_*_pins` 设置接口预算。
- 综合完成后，如需确认综合网表与 RTL 逻辑一致，可继续运行 `make lec MODE=syn`（详见 [形式等价性检查](../verification/lec.md)）。

!!! success ""
    特别感谢 [Wenjie Ren](https://ieeexplore.ieee.org/author/37089774513) 对本页内容的贡献和校对！
