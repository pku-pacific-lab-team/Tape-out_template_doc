# Tape-out 模板说明文档

因为流片流程较为繁杂，涉及到多个 EDA 工具以及相应的脚本文件，本文档中整理了一份**适用于 TSMC 12/22nm** 的数字芯片前端和后端设计流程文件模板，并对相关命令和脚本文件进行了简要说明和解释。

我们希望通过模板文件和说明文档，帮助后续接触该模板的朋友们快速熟悉数字前端和后端设计流程。然而，一份说明文档不可能做到面面俱到，要更加深入地了解数字前端和后端设计流程，还需要阅读 EDA 工具的用户手册和其他官方文档，并通过实践和不断试错来积累经验。

!!! info "22nm vs. 28nm vs. 32nm"
    22nm、28nm 和 32nm 属于同一个工艺节点，这意味着三者的区别**仅限于尺寸**，其他的例如 DRC、LVS 规则**完全相同**。EDA 工具中，无论是 22nm、28nm 还是 32nm 工艺，其坐标或者其他尺寸均为 32nm 下的尺寸。22nm 工艺只会在流片的时候进行尺寸缩放（长宽均 $\times0.855$）。

!!! info "12nm vs. 16nm"
    12nm、16nm 属于同一个工艺节点，不同于 22nm 的平面结构，其物理结构为 **FinFet**。EDA 工具中，无论是 12nm 还是 16nm 工艺，其坐标或者其他尺寸均为 16nm 下的尺寸。12nm 工艺只会在流片的时候进行尺寸缩放（长宽均 $\times 0.98$）。


<!-- <figure>
  <img src="./assets/images/shared/digital_design_flow.png" width=80%>
  <figcaption>数字芯片设计流程</figcaption>
</figure> -->

!!! question "关于文档"
    该文档还在持续开发更新之中，若出现错误或纰漏，还请在 GitHub 仓库中提出 Issue！
    如果有改进意见，欢迎提交 Pull Request！

## 设计流程

EDA 的设计流程主要包含了**逻辑综合**和**后端实现**两个部分。
逻辑综合把 Verilog/SystemVerilog 设计文件中的电路结构映射到工艺库的**标准单元**，形成一个和原电路逻辑等价的**网表（Netlist）**。
后端实现部分更加复杂，包括了**布局规划（Floorplan）**、**电源规划（Powerplan）**、
**布局（Placement）**、**时钟树综合（Clock Tree Synthesis, CTS）**和**布线（Signal Routing）**这些主要
部分。
后端实现工具读入综合阶段生成的网表，运行后获得芯片的**几何信息文件（GDSII）**，该文件可以交付代工厂进行实际的生产。


<figure>
  <img src="./assets/images/shared/design_flow.png" width=80%>
  <figcaption>EDA 设计流程</figcaption>
</figure>

图 (a)-(h) 展示了 EDA 工具的流程和中间结果的简单描述（注：为了便于显示，(e)-(g) 中 Powerplan 的结果被暂时隐藏）。
在该流程当中，综合阶段的步骤 (a)-(b) 较少且**自动化程度较高**，用户只需要设置好输入的文件和参数即可运行工具得到综合结果。
后端实现部分 (b)-(h) 的步骤较多，为追求芯片极致的性能，工程师们往往需要分析各个阶段的结果
并且必要时进行**手动设计**，例如手动实现布局规划和手动解决设计规则约束（Design Rule Constraint, DRC）违例的问题。

!!! tip "关于验证与签核（Verification & Signoff）在学术流片中的取舍"
    在课题组实际的学术流片中，核心主线通常是 **逻辑综合（Genus）→ 布局布线并检查工具内部时序报告收敛（Innovus）→ 物理验证（Calibre DRC + LVS，顶层含 Merge 与 Dummy）**；受限于时间与人力，以往不少流片甚至未必完整做过门级后仿或上板 FPGA 验证，更不用说模板中额外集成的各类进阶签核流程（LEC 等价性检查、PrimeTime 独立 STA 与物理 ECO、DCO 标定、PTPX 功耗分析、RedHawk IR Drop 分析等）了。

    模板将这些验证与签核流程完整集成并整理成文档，主要是为了在冲击高频时序、排查网表修改风险或撰写论文需要功耗/IR Drop 数据时提供现成可用的脚本，**大家在日常学术流片中不必将所有可选步骤逐一执行，按项目实际需要选做即可**。

??? info "附：TSMC N22 全流程命令与章节速查表（点击展开）"
    | 阶段 | 任务说明 | 常用顶层命令（`$ROOT` 下通过 `bsub` 提交） | 对应文档 |
    |---|---|---|---|
    | **0. 环境与配置** | 了解集群 `bsub` 规范、修改 `config/user_define.tcl` 与 SDC | — | [EDA 工具与环境](background/eda_tools_environment.md)、[模板总览与参数参考](background/template_config_reference.md) |
    | **1. 前端与前仿** | 系统集成、RTL 行为仿真（Top 可选硅前 JTAG+GDB） | `make vcs TOP=<tb> SIM_MODE=RTL`<br>`make jtag` / `make jtag_gdb`（Top） | [系统集成](frontend/rtl_design/system_integration.md)、[数字子系统仿真](verification/simulation.md) |
    | **2. 逻辑综合** | Genus 综合（可选跑 SYN LEC） | `make genus`（可选 `make lec MODE=syn`） | [TSMC N22 逻辑综合](frontend/submodule_synthesis_22nm.md)、[等价性检查 (LEC)](verification/lec.md) |
    | **3. 后端实现** | Innovus 完成 Floorplan 至 Finish | `make innovus` / `make restore_innovus STAGE=...` | [子系统后端设计](backend/submodule_implementation_22nm.md)、[顶层后端设计](backend/top_io_implementation_22nm.md) |
    | **4. 物理验证（必做）** | 顶层合并电源线与 SealRing、LVS/DRC/Antenna 与 Dummy | `make merge`（Top）→ `make pv`<br>`make dummy` → `make pv DM=1` | [模块物理验证](backend/lvs_drc_block.md)、[顶层物理验证](backend/lvs_drc_top.md) |
    | **5. 进阶签核（按需选做）** | PNR LEC、PrimeTime STA & 物理 ECO、后仿与 DCO、PTPX、RedHawk | `make lec MODE=pnr` / `make sta` / `make ptpx` / `make redhawk` | [STA & ECO](verification/sta.md)、[PTPX 功耗](verification/sta_power.md)、[RedHawk IR Drop](verification/redhawk.md) |

## 模板文件结构

因为学术流片大多是 [MPW](https://en.wikipedia.org/wiki/Multi-project_wafer_service)（多项目晶圆服务），每个流片项目最起码是一个数字子系统，甚至可能由多个层级的数字子系统嵌套而成，而多个流片项目共用一个顶层模块，从而给顶层模块的设计与规划带来了新的挑战。

??? info "扩展：全掩膜"
    与 MPW 相对的流片模式为 Full-Mask（全掩膜），即一整块晶圆只有一个项目，通常用于大规模生产。

因此，在此整理归纳出**两份不同**的流片模板文件，一份用于**数字子系统**的后端设计，一份用于**顶层模块**的后端设计。

* **数字子系统**的流片模板位于：`/project/holi/common/block_flow_tsmc_n22/`（GitHub 仓库：`pku-pacific-lab-team/Block_Flow_TSMC_N22`）
* **顶层模块**的流片模板位于：`/project/holi/common/top_flow_tsmc_n22_wirebond/`（GitHub 仓库：`pku-pacific-lab-team/Top_Flow_Wirebond_TSMC_N22`）

!!! tip "路径约定"
    本教程中出现的所有**相对路径**均以各自复制出来的模板工程根目录作为基准，我们称这个根目录为 `$ROOT`。若从 GitHub 仓库克隆，需从服务器模板目录复制或用编译器生成所需的 `src/sram/*` 文件。

!!! question "关于模板"
    模板文件会持续更新和完善，可以查看 `CHANGELOG` 了解版本间的差异。
    旧版本的模板文件会被保留在 `/project/common/archive` 目录下。

在该文档后续章节中，将会先介绍**数字子系统**的流片模板，这是任何流片项目后端设计的基础，再介绍**顶层模块**的流片模板。
最后介绍流片之后的**封装测试**。

## 目录

* I. EDA 工具与环境背景
    * [EDA 工具与环境介绍](background/eda_tools_environment.md)
    * [模板目录总览与全局配置参考](background/template_config_reference.md)
* II. 前端设计
    * RTL 设计
        * [SRAM IP 使用规范](frontend/rtl_design/sram_ip_spec.md)
        * [FPU IP 使用规范](frontend/rtl_design/fpu_ip_spec.md)
        * [系统集成](frontend/rtl_design/system_integration.md)
    * 数字子系统逻辑综合
        * [TSMC N22](frontend/submodule_synthesis_22nm.md)
        * [TSMC N12](frontend/submodule_synthesis_12nm.md)
* III. 后端实现
    * 数字子系统后端设计
        * [TSMC N22](backend/submodule_implementation_22nm.md)
        * [TSMC N12](backend/submodule_implementation_12nm.md)
    * 顶层模块后端设计
        * [TSMC N22](backend/top_io_implementation_22nm.md)
        * [TSMC N12](backend/top_io_implementation_12nm.md)
    * 物理验证
        * [模块物理验证](backend/lvs_drc_block.md)
        * [顶层物理验证](backend/lvs_drc_top.md)
    * [拼版](backend/final_layout.md)
* IV. 验证与签核
    * [数字子系统仿真](verification/simulation.md)
    * [形式等价性检查 (LEC)](verification/lec.md)
    * [静态时序签核与物理 ECO](verification/sta.md)
    * [功耗分析 (PTPX)](verification/sta_power.md)
    * [IR Drop 与 EM 分析 (RedHawk)](verification/redhawk.md)
    * [FPGA 验证](verification/fpga_verification.md)
        * [AXU15EG 上使用 DRAM](verification/fpga_dram_axu15eg.md)
        * [VU19P-SOLO V3 上使用 DRAM](verification/fpga_dram_vu19p.md)
* V. 回片测试
    * [PCB 绘制](post_tapeout/pcb.md)
    * [封装](post_tapeout/package.md)
    * 测试
        * [测试仪器使用指南](post_tapeout/testing/testing_equipment.md)
        * [RISC-V CPU 调试](post_tapeout/testing/cpu_debugging.md)
* VI. 附录
    * [C 代码编译](appendix/c_compiling.md)
    * [WSL](appendix/wsl.md)
    * [PDK 设置](appendix/pdk_setup.md)
    * [Linux 环境与常用工具](appendix/linux_environment.md)
* VII. 旧版文档
    * [Digital-CIM 使用规范（Deprecated）](legacy/dcim_ip_spec.md)
    * [行为级仿真（Deprecated）](legacy/behavioral_simulation.md)
    * [门级仿真（Deprecated）](legacy/gate_level_simulation.md)
    * [子模块综合（Deprecated）](legacy/submodule_synthesis_deprecated.md)
    * [子模块综合（New）](legacy/submodule_synthesis_new.md)
    * [子模块后端（Deprecated）](legacy/submodule_implementation_deprecated.md)
    * [子模块后端（New）](legacy/submodule_implementation_new.md)
* [VIII. 如何贡献](contribute.md)

## 更新日志

### 当前版本

* **2026.11（适配 TSMC N22 Flow `Version 1.2`）**：补充集群 `bsub` 提交规范与模板参数速查页；更新 N22 系统集成、逻辑综合（含 SDC 修改说明与进阶选项）、后端实现与前后仿文档；新增可选的 LEC、PrimeTime STA 与物理 ECO、PTPX 及 RedHawk IR Drop / EM 分析指南。

### 历史版本

## 致谢

感谢所有为该文档提供帮助的朋友们以及 AI (Gemini, ChatGPT, Claude Code, DeepSeek, etc.)！

{{ git_site_authors }}
