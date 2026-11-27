# 模板目录总览与全局配置参考

本页汇总 TSMC N22 两套流片模板（Block 与 Wirebond Top）的目录结构、顶层 `Makefile` 命令及参数，以及 `config/user_define.tcl` 配置项说明，供日常开发速查。

---

## 1. 模板路径与目录结构

服务器模板路径：

* **数字子系统（Block）模板**：`/project/holi/common/block_flow_tsmc_n22/`
* **引线键合顶层（Wirebond Top）模板**：`/project/holi/common/top_flow_tsmc_n22_wirebond/`

开始新项目时，将对应模板复制到自己的工作目录（下文记作 `$ROOT`）。若从 GitHub 仓库（`Block_Flow_TSMC_N22` / `Top_Flow_Wirebond_TSMC_N22`）克隆代码，需从服务器模板目录复制或使用 `rf_sp_compiler` 生成所需的 SRAM 文件放到 `$ROOT/src/sram/<sram_name>/`。

### 1.1 目录结构

```text
$ROOT
├── Makefile                        # 顶层命令入口
├── CHANGELOG                       # 模板更新记录
├── config/
│   ├── user_define.tcl             # 用户主配置文件（模块名、时钟周期、工艺选项、Analysis View 与各流程参数）
│   ├── global_define.tcl           # PDK/IP 路径与公共变量定义（通常无需修改）
│   ├── constraints_<top>.sdc       # 时序约束文件（综合、PNR、STA、PTPX 共用）
│   └── cts_constraints_<top>.sdc   # （仅 Top 模板）CTS 阶段附加约束文件
├── src/
│   ├── filelist.f                  # 可综合 RTL 文件列表（不含 Testbench、SRAM 与 Macro）
│   ├── tech_specific/              # 工艺相关模块封装（tech_cell.vh、tech_sram_wrapper.v、tc_clk.v，Top 含 signal_io_pad.v）
│   ├── sram/                       # rf_sp_compiler 生成的 SRAM 目录（.v / .lib / .lef / .gds2 / .cdl）
│   ├── macro/                      # 子模块 Macro 或定制 IP 目录（Top 集成下级模块时放置于此）
│   └── ...                         # 设计 RTL 源码
├── sim/                            # VCS 前后仿、DCO 标定（Top 含硅前 JTAG 调试）
├── syn/                            # Genus 逻辑综合脚本、日志与输出网表/报告
├── lec/                            # Conformal 逻辑等价性检查
├── pnr/                            # Innovus 布局布线脚本、日志与输出版图/网表/报告
├── sta/                            # PrimeTime 静态时序签核与物理 ECO
├── ptpx/                           # PrimeTime PX 功耗分析
├── pwr/                            # RedHawk IR Drop 与 EM 分析
└── pv/                             # Virtuoso 工作目录与 Calibre 物理验证（LVS/DRC/Antenna，Top 含 Wirebond/Merge/Dummy）
```

---

## 2. 顶层 `Makefile` 命令速查表

所有命令均推荐在 `$ROOT` 根目录下通过 `bsub` 提交执行。

| 类别 | 命令 | 命令行参数与默认值 | 说明 |
|---|---|---|---|
| **仿真与激励** | `make vcs` | `TOP=<tb>`（必填，如 `soc_tb` / `soc_pad_wrapper_tb`）<br>`SIM_MODE=RTL\|SYN\|PR`（默认 `RTL`）<br>`CORNER=tt_0p80v_25c`（默认）<br>`SDF_MODE=MAXIMUM\|MINIMUM`（默认 `MAXIMUM`）<br>`DCO=ring\|char`（默认 `ring`，`char` 仅用于 `PR`）<br>`DUMP_WAVE=true\|false`（默认 `true`） | 编译并运行 RTL 前仿或门级后仿，输出位于 `sim/build/<TOP>/<SIM_MODE>[/<CORNER>]` |
| | `make verdi` | 同 `make vcs` | 运行对应 VCS 仿真，完成后打开 Verdi 加载源码/网表与波形 |
| | `make dco` | `TOP=<tb>`、`CORNER=tt_0p80v_25c`（加 `-B` 强制重新标定） | 对 PNR 后的片上 DCO 运行 Spectre 电路级频率标定，供 `PR` 后仿 `DCO=char` 使用 |
| | `make saif` | `TOP=<tb>`、`SIM_MODE=RTL`、`CORNER=...` | 运行仿真并导出 `activity.saif.gz`，供基于翻转率的低功耗综合与 PNR 使用 |
| | `make jtag`<br>`make jtag_gdb` | `TOP=soc_pad_wrapper_tb`、`SIM_MODE=RTL\|SYN\|PR`、`CORNER=...`、`SDF_MODE=...`、`DUMP_WAVE=true\|false` | **仅 Top 模板**：运行 OpenOCD + GDB 批处理自检（`jtag`）或交互式单步调试（`jtag_gdb`） |
| **逻辑综合** | `make genus` | — | 运行 Genus 逻辑综合，结果输出至 `syn/<top>/` |
| | `make restore_genus` | — | 恢复上一次保存的 Genus 会话 |
| **等价性检查** | `make lec` | `MODE=syn\|pnr`（必填）<br>`GUI=1\|0`（默认 `1`） | 运行 Conformal 等价性检查：对比 RTL 与综合网表（`syn`），或综合网表与 PNR 网表（`pnr`） |
| **布局布线** | `make innovus` | — | 启动 Innovus 进行布局布线 |
| | `make innovus_ispatial` | — | 综合阶段启用 `syn_physical_mode = ispatial` 时，使用该命令启动 Innovus |
| | `make restore_innovus` | `STAGE=Floorplan\|Powerplan\|Place\|CTS\|Route\|RouteECO\|Finish`（必填） | 恢复 `pnr/<top>/backup/` 下对应阶段的 Innovus 设计存档 |
| **时序与功耗签核** | `make sta` | `STAGE=Route\|RouteECO\|Finish`（默认 `Route`）<br>`DM=0\|1`（仅 Top，默认 `0`，`DM=1` 需配合 `STAGE=Finish`） | 对配置的各 Analysis View 运行 PrimeTime STA，并为指定 View 生成物理 ECO 预览与脚本 |
| | `make ptpx` | `MODE=VectorFree\|Averaged\|Time_Based`（必填）<br>`STAGE=pnr\|syn`（默认 `pnr`） | 运行 PrimeTime PX 功耗分析（`Time_Based` 完成后可执行 `make -C ptpx nwave` 查看功耗波形） |
| | `make redhawk` | `MODE=static\|static_fsdb\|dynamic`（默认 `static`）<br>`GUI=1\|0`（默认 `1`） | 运行 RedHawk IR Drop 与 EM 分析；`GUI=1` 时求解完成后自动打开图形界面 |
| | `make restore_redhawk` | `MODE=static\|static_fsdb\|dynamic`（默认 `static`） | 不重新求解，直接打开 `pwr/results/` 中已有的 RedHawk 分析结果界面 |
| **版图与物理验证** | `make virtuoso` | — | 启动 Virtuoso |
| | `make merge`<br>`make dummy` | — | **仅 Top 模板**：`merge` 将 PNR 版图与电源连线、Seal Ring 合并为 `<project>_wo_dummy.gds.gz`；`dummy` 添加 Dummy 生成最终 `<project>.gds.gz` |
| | `make lvs`<br>`make drc`<br>`make ant`<br>`make pv` | `GUI=0\|1`（默认 `0`）<br>`DM=0\|1`（仅 Top，默认 `0`） | 运行单项或全套（`make pv`）Calibre 物理验证；Top 单独检查焊盘规则可执行 `make -C pv wb [DM=1] [GUI=1]` |
| **清理** | `make clean` | — | 清理各子目录下的临时构建文件与运行日志 |

---

## 3. `config/user_define.tcl` 参数说明

`config/user_define.tcl` 集中管理各流程共用的工程参数。

!!! warning "前后端一致性要求"
    带 **【全流程一致】** 标记的参数在完成逻辑综合后不要中途改动；若需修改，请从 `make genus` 重新开始。

### 3.1 基础设计与工艺参数

| 参数名 | 默认示例值 | 可选范围 / 格式 | 说明 |
|---|---|---|---|
| `top_module` | Block: `soc`<br>Top: `soc_pad_wrapper` | 字符串 | 【全流程一致】顶层模块名；对应约束文件命名为 `config/constraints_<top_module>.sdc` |
| `project` | Top: `tapeout_top` | 字符串 | **仅 Top 使用**：`make merge` / `make dummy` 输出最终版图的目录与顶层名（`pv/<project>/<project>.gds.gz`） |
| `clock_period` | `2` | 正数（单位 ns） | 主时钟周期（示例 `2` ns 对应 500 MHz） |
| `sram_insts` | `[list sram_be_128x128 ...]` | Tcl 列表（无则填 `[list ]`，不要注释变量） | 设计用到的所有 SRAM 名称列表，需与 `src/sram/<name>/` 目录及内部文件名一致 |
| `macro_insts` | `[list ]` | Tcl 列表（无则填 `[list ]`，不要注释变量） | 设计例化的子模块 Macro 或定制 IP 名称列表，对应 `src/macro/<name>/` |
| `init_pwr_net`<br>`init_gnd_net` | Block: `{VDD_CPU VDD_SRAM}` / `{VSS}`<br>Top: `{VDD_CPU VDD_SRAM VDD_IO}` / `{VSS}` | 大括号列表 | 设计中的电源网络与地网络名称列表 |
| `metal_option` | `1p9m_6x1z1u` | `1p9m_6x1z1u` | 【全流程一致】TSMC 22nm 金属层叠选项 |
| `metal_direction` | `horizontal` | `horizontal`（推荐）\| `vertical` | 【全流程一致】M2 首选绕线方向 |
| `bottomRoutingLayer`<br>`topRoutingLayer` | `M2` / `M7` | `M1`–`M8`（一般从 `M2` 起） | 信号自动绕线允许使用的最低层与最高层 |

### 3.2 标准单元、多阈值与综合/优化开关

| 参数名 | 默认示例值 | 可选范围 / 格式 | 说明 |
|---|---|---|---|
| `stdcell_option` | `7t30` | `7t30` \| `7t40` | 【全流程一致】标准单元库架构（7-Track 30nm 或 40nm） |
| `v_th` | `svt` | `7t30`: `svt hvt lvt ulvt`<br>`7t40`: `svt hvt uhvt lvt ulvt` | 【全流程一致】基准阈值电压类型，用于时钟树单元、物理单元及 `tech_cell.vh` 直接例化的标准单元 |
| `v_th_list` | `[list hvt svt lvt]` | 包含 `v_th` 的列表 | 允许普通逻辑映射的阈值电压列表；填入多个类型时启用多阈值漏电优化 |
| `use_mbff`<br>`mbff_innovus_opt` | `false`<br>`splitOnly` | `false` \| `true`（仅支持 `7t40` + `svt`）<br>`splitOnly` \| `true` | 是否启用无扫描链 MBFF，以及 Innovus 中仅允许拆分（`splitOnly`）还是合并与拆分（`true`） |
| `syn_opt_level` | `standard` | `standard` \| `none` | Genus 综合优化等级 |
| `syn_physical_mode` | `none` | `none` \| `simple_ple` \| `ispatial` | 物理综合模式：`simple_ple` 与 `ispatial` 需先准备 `pnr/<top>/<top>_postPowerplan.def.gz`；`ispatial` 综合后通过 `make innovus_ispatial` 启动后端 |
| `proj(power,enable)`<br>`proj(power,activity_driven)`<br>`proj(power,effort)`<br>`proj(power,leakage_ratio)` | `false`<br>`false`<br>`low`<br>`0.5` | `false\|true`<br>`false\|true`<br>`low\|high`<br>`0.0`–`1.0` | 低功耗优化开关：`activity_driven=true` 时读取 `make saif` 生成的 `activity.saif.gz`；`leakage_ratio` 控制静态漏电与动态功耗的优化权重 |
| `timing_lib_model` | `nldm` | `nldm` \| `ccs` | 【全流程一致】时序库模型（IO 库固定为 NLDM） |
| `proj(si,enable)` | `false` | `false` \| `true` | 是否在 Innovus 布线后、PrimeTime STA 及 RedHawk 中开启 SI（Crosstalk）分析 |
| `ilm_block`<br>`clk_tree_delay` 等 | `[list ]` | 列表 / 数值（默认注释） | Top 集成下级模块 Macro 时，可选启用 ILM 或配置接口延迟预算 |

### 3.3 Analysis View、STA/ECO、PTPX 与 RedHawk 参数

| 参数名 | 默认示例值 | 可选范围 / 格式 | 说明 |
|---|---|---|---|
| `proj(analysis_view,setup)`<br>`proj(analysis_view,hold)` | `"func_tt_0p80v_25c func_tt_0p80v_85c"` | `func_<corner>` 空格分隔字符串 | Genus、Innovus 与 PrimeTime STA 使用的 Setup / Hold Analysis View 列表 |
| `proj(analysis_view,power)` | `"func_tt_0p80v_85c"` | **仅限单个** `func_<corner>` | Innovus 内部功耗分析与 RedHawk 使用的 Analysis View |
| `proj(sta,eco_view)`<br>`proj(sta,eco_type)`<br>`proj(sta,eco_group)`<br>`proj(sta,eco_methods)`<br>`proj(sta,eco_cell_type)` | `func_tt_0p80v_25c`<br>`setup`<br>`sys_clk`<br>`{size_cell}`<br>`combinational` | View 名称<br>`setup` \| `hold`<br>路径组名<br>`{size_cell}` / `{size_cell insert_buffer}`<br>`combinational` 等 | PrimeTime 生成物理 ECO 脚本（`eco_changes.aprtcl`）的控制参数；遵循先修 `setup`、后修 `hold`，确认预览报告后再在 Innovus 中执行 `sta_eco.tcl` |
| `proj(ptpx,corner)` | `tt_0p80v_25c` | **仅限单个** `<corner>`（不带 `func_` 前缀） | PrimeTime PX 功耗分析使用的 Corner |
| `proj(ptpx,strip_path)` | `""` | 字符串（也可用环境变量 `PTPX_STRIP_PATH` 指定） | `Averaged` / `Time_Based` 模式必填：FSDB 波形中从 Testbench 到顶层设计实例的层次路径（如 `soc_tb/soc_inst` 或 `soc_pad_wrapper_tb/soc_pad_wrapper_inst`） |
| `proj(redhawk,use_apl)`<br>`proj(redhawk,time_window)`<br>`proj(redhawk,delta_t_rms_em)` | `true`<br>`{}`<br>`10` | `true\|false`<br>`{}` 或 `{start_ps end_ps}`<br>正数（°C） | RedHawk 参数：服务器安装的 APL 模型仅支持 `tt_0p80v_85c`（使用其他 View 时需设 `use_apl=false`）；`time_window` 可截取后仿波形区间；`delta_t_rms_em` 为 RMS EM 温升上限 |
