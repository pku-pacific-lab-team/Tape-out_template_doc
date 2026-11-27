# 数字子系统仿真指南

!!! tip "TLDR"
    - 模板文件路径：`/project/holi/common/block_flow_tsmc_n22/`（顶层为 `/project/holi/common/top_flow_tsmc_n22_wirebond/`）
    - **仿真脚本**: `$ROOT/Makefile`、`sim/Makefile`
    - **前仿命令**: `make verdi TOP=<top_module_name>_tb SIM_MODE=RTL`（或只运行仿真 `make vcs ...`）
    - **后仿命令**: `make verdi TOP=<top_module_name>_tb SIM_MODE=SYN` 或 `SIM_MODE=PR`

完成 RTL 设计后，需要通过不同层级的仿真来验证设计的功能和时序是否符合预期。本文档将说明如何使用 Synopsys VCS 进行**行为级仿真（前仿）**以及**门级仿真（后仿）**，并使用 Verdi 查看波形。

仿真流程主要分为三个阶段：

1.  **行为级仿真 (RTL Simulation)**：验证设计的逻辑功能是否正确。
2.  **综合后仿真 (Post-synthesis Gate-level Simulation)**：验证综合后网表的功能是否与 RTL 一致，并进行初步的时序评估。
3.  **PNR 后仿真 (Post-PNR Gate-level Simulation)**：在物理实现后，使用精确的布局布线延时信息进行最接近真实硬件行为的时序仿真。

<a id="behavioral-simulation"></a>
## 1. 行为级仿真 (前仿)

行为级仿真在 RTL 设计完成后进行，用于验证设计的逻辑功能是否符合预期。

### 1.1 模板文件与环境

我们使用一个基于开源 CPU 和 AXI 总线的 SoC 作为模板示例。其文件夹结构如下：

```
$ROOT
├── src
│   ├── filelist.f                  # RTL文件列表
│   └── ...
├── sim
│   ├── soc_tb.sv                   # SoC测试平台
│   ├── init_mem.hex                # 内存初始化文件
│   └── Makefile                    # 仿真脚本
├── syn
│   └── ...                         # 综合输出目录
├── pnr
│   └── ...                         # PNR输出目录
├── Makefile                        # 顶层Makefile
└── ...
```

!!! question "集成到 SoC"
    在进行 SoC 级别的仿真前，请参考[系统集成](../frontend/rtl_design/system_integration.md)相关章节，将你的模块正确集成到 SoC 中。

### 1.2 添加源文件

- **RTL 文件**: 在 `src/filelist.f` 中添加你的子模块源文件路径（不要将 Testbench 加入 `filelist.f`）。
- **IP 行为级模型**: 仿真脚本会自动加载 `src/sram/*/*.v` 与 `src/macro/*/*.v` 下的行为级模型，一般无需手动修改 `sim/Makefile`。

!!! tip "SRAM 行为级模型"
    当前脚本会自动获取 `src/sram/` 路径下所有 SRAM 对应的行为级模型，无需重复添加。


### 1.3 编写 Testbench

通常情况下，SoC 级别的 `sim/soc_tb.sv` 已经提供了时钟和复位信号。你只需关注内存初始化文件 `sim/init_mem.hex` 的内容，该文件包含了 CPU 需要执行的程序。如果你只想仿真子模块，可以在 Testbench 中单独例化你的模块。

### 1.4 运行仿真

在 `$ROOT` 根目录（或 `sim/` 目录）下运行如下指令，即可完成 RTL 编译、仿真并使用 Verdi 查看波形。

```bash
# 运行仿真并打开Verdi
make verdi TOP=<top_module_name>_tb SIM_MODE=RTL

# 只运行仿真，不打开Verdi（可附加 DUMP_WAVE=false 关闭波形导出以加快长仿真速度）
make vcs TOP=<top_module_name>_tb SIM_MODE=RTL
```
- `TOP` 变量用于指定顶层 Testbench 模块名（模块级默认为 `soc_tb`，顶层默认为 `soc_pad_wrapper_tb`）。
- `SIM_MODE=RTL` 指定进行行为级仿真。

仿真脚本会在 `sim/build/<TOP>/` 下按仿真模式与 Corner 创建子文件夹（如 `RTL/`、`SYN/<CORNER>/`、`PR/<CORNER>/`），所有仿真生成的文件（如可执行文件 `simv`、日志 `compile.log`、波形文件 `waveform.fsdb` 等）都存放在对应子目录中。

!!! danger "build 文件夹"
    请不要在 `build` 文件夹中保存任何重要文件！每一次重新编译同一模式都会**清空**对应的运行子文件夹。

## 2. 门级仿真 (后仿)

逻辑综合或布局布线后会生成门级网表，我们需要对其进行仿真以验证其功能正确性，并结合 SDF（Standard Delay Format）文件验证时序。

### 2.1 综合后仿真 (Post-synthesis)

此阶段使用综合后生成的网表和时序信息进行仿真。

在 `sim/` 目录下运行如下指令：
```bash
make verdi TOP=<top_module_name>_tb SIM_MODE=SYN
```
脚本会自动执行以下操作：

1.  在默认路径 `../syn/<top_module_name>/` 下查找综合后的网表文件 (`<top_module_name>_postsyn.v.gz`)。
2.  在相同路径下查找对应的 SDF 时序文件 (`<top_module_name>_<corner>.sdf.gz`)。
3.  包含标准单元库、SRAM 等 IP 的 Verilog 模型。
4.  在仿真中进行 SDF 时序反标。

!!! warning "网表与 SDF 文件路径"
    脚本只会搜索默认位置的网表和 SDF 文件。如果你的文件位置或命名有变，请手动修改 `sim/Makefile`。

!!! info "综合后仿真的时序意义"
    综合后的网表没有时钟树等真实的布线信息，因此其时序仿真结果**参考意义有限**，主要用于验证网表的功能正确性。

### 2.2 PNR 后仿真 (Post-PNR)

此阶段使用布局布线后生成的网表和更精确的时序信息进行仿真，其结果最接近芯片的实际表现。

在 `sim/` 目录下运行如下指令：
```bash
make verdi TOP=<top_module_name>_tb SIM_MODE=PR
```
脚本会自动在默认路径 `../pnr/<top_module_name>/` 下查找 PNR 后的网表 (`..._hier_postpnr.v.gz`) 和 SDF 文件，并进行时序反标。PNR 后仿真是验证芯片时序收敛情况的重要手段。

### 2.3 后仿的关键注意事项

#### 2.3.1 内存加载时机

在后仿中，SoC 的启动流程如下：上电复位后，BootROM 中的固化程序会首先运行，它的一项任务是将主内存（Main Memory）的基地址处前 256 bit 区域清零。之后，CPU 才会从主内存取指执行程序。

因此，我们必须在**主内存基地址清零操作完成之后**、**CPU 从主内存取第一条指令之前**，将我们的测试程序 (`init_mem.hex`) 加载到主内存中。

下图展示了这一过程：CPU 发起了四次地址递增的写 0 操作，然后发起了第一次读操作。加载内存的时机必须位于这两次操作之间的窗口期内。

<figure>
  <img src="../../assets/images/frontend/simulation_load_mem.png" width=100%>
  <figcaption>Memory Load Timing Window</figcaption>
</figure>

!!! success "内存文件自动切分与加载"
    - 你只需要准备一个完整的 `sim/init_mem.hex` 文件（每行一个 64-bit 十六进制字）。仿真脚本会自动调用 `split_mem.py` 将其切分为 `init_mem_0.bin` ~ `init_mem_15.bin` 供主存加载。
    - 模板 `soc_tb.sv`（及顶层 `soc_pad_wrapper_tb.sv`）中的 `load_main_mem_before_fetch` 任务已自动监测主存 Bank 0 完成上述 4 次清零写操作，并在随后的时钟下降沿加载全部 16 个 Bank，默认 SoC 下无需手动调整延迟时间。如果你修改了 BootROM 清零次数或主存实例路径，同步调整 Testbench 中的 `load_main_mem_before_fetch` / `load_main_mem` 任务即可。

#### 2.3.2 查看后仿波形

成功的后仿（特别是带 SDF 反标的）波形具有以下特征，这些是时序信息被正确加载的体现：

1.  **非理想时钟边沿**：时钟信号的上升沿和下降沿不会出现在整数时间点（如 10000 ps, 20000 ps），而是带有精确延时的小数时间点。
2.  **信号毛刺 (Glitch)**：由于不同路径的延时差异，组合逻辑的输出在稳定前可能会出现短暂的毛刺。

下图展示了一个典型的后仿波形，光标所在位置 `6,220,308 ps` 并非整数，`clk_i` 在此时刻发生跳变，且 `result_o` 在 `out_valid_o` 跳变为 1 后仍有密集毛刺，这表明 SDF 反标成功。

<figure>
  <img src="../../assets/images/frontend/simulation_glitch.png" width=100%>
  <figcaption>SDF Back-Annotated Waveform</figcaption>
</figure>


#### 2.3.3 检查 SDF 反标成功率

在运行完 PNR 后仿后，除了通过观察波形特征来判断外，我们还必须检查 VCS 生成的 SDF 反标报告，以量化地确认反标的成功率。

该报告位于对应运行子目录（如 `sim/build/<TOP>/PR/<CORNER>/`）下的 `sdf.log` / `sdfAnnotateInfo` 文件中。打开该文件，你会看到类似下面的摘要信息：

<figure>
  <img src="../../assets/images/frontend/simulation_sdf_annotation.png" width=80%>
  <figcaption>SDF Annotation Summary Report</figcaption>
</figure>


报告中列出了路径延时（Pathdelays）和时序检查（Tchecks）的反标数量和百分比。我们需要重点关注 `Annotated` 的百分比。**通常情况下，整体反标率不应低于 97%**。

反标率低的一个常见原因是 SDF 文件中的延迟档位与仿真设置不匹配。模板通过命令行参数 `SDF_MODE=MAXIMUM`（默认）或 `SDF_MODE=MINIMUM` 选择读取 SDF 中的最大或最小延迟（若手动调用 `$sdf_annotate` 且不指定档位，VCS 默认读取 `TYPICAL`）。

因此，我们需要确认 Innovus 工具导出的 SDF 文件中包含了对应的延迟档位。SDF 文件中的延时值通常以 `(MIN:TYP:MAX)` 的三元组格式表示。

<figure>
  <img src="../../assets/images/frontend/simulation_sdf_file.png" width=80%>
  <figcaption>SDF File Delay Format</figcaption>
</figure>

例如，上图中 `(INTERCONNECT ... (0.012::0.012))` 的格式代表 `(MIN::MAX)`，中间的 `TYPICAL` 值是缺失的。使用默认的 `SDF_MODE=MAXIMUM` 或 `MINIMUM` 即可正常读取两端延迟。

### 2.4 Verdi 波形查看技巧

- **保存信号**: 对于需要频繁查看的信号，在 Verdi 中将它们添加到波形窗口后，可以使用快捷键 `Shift + s` 将当前信号列表保存为 `.rc` 文件。
- **恢复信号**: 再次打开 Verdi 时，点击波形区域，使用快捷键 `r` 可以快速加载上次保存的 `.rc` 文件，恢复信号列表。

---

## 3. 片上 DCO 标定与 PR 后仿流程

示例 SoC 集成了两路基于标准单元搭接的片上数字控制振荡器（`i_sys_dco` 与 `i_phy_dco`）。在进行 PNR 门级后仿（`SIM_MODE=PR`）时，模板通过 `DCO` 参数提供两种时钟仿真方式：

- **`DCO=ring`（默认）**：直接仿真带 SDF 反标延迟的门级环形振荡器网表，无需额外前置步骤。
- **`DCO=char`（电路级标定模型）**：从 PNR 完成后的数据库提取两路 DCO 的晶体管级网表与 SPEF 寄生 RC，调用 Cadence Spectre 扫描粗调码 `CC[5:0]` 与细调码 `FC[5:0]` 拟合出完整的 `64 x 64` 稳态周期与占空比查找表，并在后仿中将其绑定到 DCO 实例上。这样既能反映版图寄生下的真实振荡频率，又能在测试程序动态改写 DCO 控制字时即时切换输出频率。

### 3.1 前置条件

1. 已完成 Innovus Block Finishing，生成了 `pnr/<top>/<top>_hier_postpnr.v.gz` 并保存了 `pnr/<top>/backup/<top>_postFinish.enc.dat`。
2. `CORNER` 选择 `tt_0p80v_25c`（默认）或 `tt_0p80v_85c`。

### 3.2 运行步骤

在 `$ROOT` 根目录下，可以先单独运行标定，也可以直接运行带 `DCO=char` 的后仿（未标定时会自动先触发标定）：

```bash
# 1.（可选）单独执行 Spectre 标定并生成缓存
make dco TOP=soc_tb CORNER=tt_0p80v_25c

# 2. 使用标定后的时钟模型运行 PR 后仿（或将 vcs 换为 verdi 打开波形）
make vcs TOP=soc_tb SIM_MODE=PR CORNER=tt_0p80v_25c DCO=char
```

顶层模板只需将 `TOP=soc_tb` 替换为 `TOP=soc_pad_wrapper_tb`。

### 3.3 输出结果与缓存刷新

- **标定结果目录**：`sim/build/<TOP>/dco/<CORNER>/`，其中包含拟合报告 `profiles.json`、两路查找表 `sys.table` / `phy.table` 以及自动生成的绑定文件 `bind.sv`。
- **后仿输出目录**：`sim/build/<TOP>/PR/<CORNER>/char/`（与默认 `DCO=ring` 的输出目录分开存放，互不覆盖）。
- **缓存机制**：如果 PNR 存档和 DCO 网表未发生变化，再次运行 `DCO=char` 会直接复用已有标定结果（终端显示 `[DCO] HIT`）；若希望忽略缓存强制重新跑一遍 Spectre，加上 Make 的 `-B` 选项即可：
  ```bash
  make -B dco TOP=soc_tb CORNER=tt_0p80v_25c
  ```

<figure>
  <img src="../../assets/images/verification/sim_dco_char_log.png" width=80%>
  <figcaption>片上 DCO Spectre 标定拟合输出与缓存命中（HIT）日志示例</figcaption>
</figure>

---

## 4. 生成 SAIF 翻转率文件（`make saif`）

如果希望在 Genus 逻辑综合或 Innovus 布局布线阶段启用基于真实翻转率的低功耗优化（即 `config/user_define.tcl` 中设置 `proj(power,enable) = true` 且 `proj(power,activity_driven) = true`），需要先通过 RTL 仿真生成 SAIF 翻转率文件：

1. 将具有代表性的测试程序编译并放入 `sim/init_mem.hex`。
2. 在 `$ROOT` 根目录下运行：
   ```bash
   make saif TOP=<top_module_name>_tb SIM_MODE=RTL
   ```
   （例如 Block 模板为 `TOP=soc_tb`，Top 模板为 `TOP=soc_pad_wrapper_tb`。）
3. 该命令会先运行一次 RTL 仿真生成 `waveform.fsdb`，随后自动调用 `fsdb2saif` 按顶层 DUT 作用域（`/<top>_tb/<top>_inst`）提取信号翻转统计并压缩为：
   ```text
   sim/build/<top_module_name>_tb/RTL/activity.saif.gz
   ```
4. 生成该文件后，再去运行 `make genus` 和 `make innovus`，综合与后端脚本会自动加载该 SAIF 文件。

---

## 5. 顶层硅前 JTAG + OpenOCD + GDB 调试流程（仅 Top 模板）

顶层模板（`top_flow_tsmc_n22_wirebond`）在 `sim/jtag/` 目录下集成了与回片实测一致的 JTAG 调试链路：VCS 中的 `SimJTAG` 模块通过 Remote Bitbang TCP 端口连接 **`openocd`**，再由 **`riscv-none-elf-gdb`** 连接 OpenOCD 对芯片内的 RISC-V Debug Module、CVA6 核心及挂在 AXI 总线上的存储器/外设进行读写和单步调试。

该流程同时支持前仿（`SIM_MODE=RTL`）与门级后仿（`SIM_MODE=SYN` 或 `PR`）。

### 5.1 准备待加载的 `.elf` 程序

JTAG 流程默认读取路径为 `sim/build/program/main.elf`，也可以在命令行通过 `JTAG_ELF=/path/to/your_app.elf` 指定任意编译好的 RISC-V `.elf` 可执行文件（编译方法见 [C 代码编译](../appendix/c_compiling.md)）。

### 5.2 交互式 GDB 单步调试（`make jtag_gdb`）

用于日常调试自己的 C/汇编程序。由于 JTAG 通信周期数较多，如果不需要看波形，建议加上 `DUMP_WAVE=false` 关闭 FSDB 导出以显著加快仿真响应速度：

```bash
make jtag_gdb TOP=soc_pad_wrapper_tb SIM_MODE=RTL JTAG_ELF=/path/to/your_app.elf DUMP_WAVE=false
```

执行后，脚本会在后台自动启动 VCS 仿真器与 OpenOCD，待链路握手就绪后直接在当前终端进入 `(gdb)` 交互提示符并已完成远程连接。随后即可输入常规 GDB 调试命令：

```gdb
(gdb) monitor halt          # 暂停 CPU 核心
(gdb) load                  # 通过 JTAG 将 ELF 各段写入片上主存
(gdb) b main                # 在 main 函数入口打断点
(gdb) c                     # 全速运行至断点
(gdb) si                    # 单步执行一条汇编指令
(gdb) info registers        # 查看通用寄存器与 PC
(gdb) x/8xw 0x80000000      # 查看主存指定地址内容
(gdb) quit                  # 退出 GDB（后台 OpenOCD 与 VCS 会自动随之关闭）
```

更多回片实测常用的 OpenOCD/GDB 调试指令可参考 [RISC-V CPU 调试](../post_tapeout/testing/cpu_debugging.md)。

### 5.3 自动化回归自检（`make jtag`）

模板还提供了非交互式的批处理自检目标：

```bash
make jtag TOP=soc_pad_wrapper_tb SIM_MODE=RTL
```

该命令会自动执行 `sim/jtag/batch.gdb` 脚本（暂停核心 → `load` 下载程序 → 运行至结束标签 `loop` → 检查返回寄存器标志位），终端打印 `[Info] JTAG_GDB_PASS` 即代表整条 JTAG 调试通路工作正常。相关运行日志（`simulator.log`、`openocd.log`、`gdb.log`）保存在 `sim/build/soc_pad_wrapper_tb/JTAG/<SIM_MODE>/` 下。

<figure>
  <img src="../../assets/images/verification/sim_jtag_gdb_log.png" width=80%>
  <figcaption>硅前 JTAG 仿真中 OpenOCD 握手与 GDB 加载验证日志（JTAG_GDB_PASS）</figcaption>
</figure>

!!! note "关于 `make jtag` 的程序约定"
    `sim/jtag/batch.gdb` 会检查自检程序约定的 `_start` / `loop` 符号以及 `a0`/`a1`/`a2` 中的校验魔数（`0x600DCAFE`、`0xC0DEDEAD`）。调试普通用户程序时请使用上面的 **`make jtag_gdb`**。
