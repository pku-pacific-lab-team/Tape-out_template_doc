# 基于总线的系统集成

## 1. 模板文件

我们使用开源 CPU CVA6 以及 AXI 总线构成的 SoC 作为系统集成模板示例，其文件夹路径为：

```
/project/holi/common/block_flow_tsmc_n22/
```

该文件夹的结构为：

```
block_flow_tsmc_n22
├── src
│   ├── cpu_cva6
│   │   ├── ...
│   │   └── cva6.sv                     # CVA6 Top Module
│   ├── soc_axi
│   │   ├── ...
│   │   ├── axi_bus
│   │   │   ├── ...
│   │   │   └── axi_dw_converter.sv     # AXI Data Width Converter
│   │   ├── reg_bus
│   │   │   ├── ...
│   │   │   └── reg_intf.sv             # Reg Bus Interface
│   │   ├── bus_converter
│   │   │   ├── ...
│   │   │   ├── axi_to_reg.sv           # AXI to Reg Bus Converter
│   │   │   ├── axi_to_mem.sv           # AXI to Memory Interface (Multi-Cycle / Multi-Bank)
│   │   │   └── axi2mem.sv              # Simple 1-Cycle AXI to Memory Interface
│   │   ├── main_mem
│   │   │   └── main_mem_wrapper.sv     # Multi-SRAM Main Memory Wrapper
│   │   └── bootrom.sv                  # Boot ROM
│   ├── sram                            # Compiler Generated RF/SRAM
│   │   ├── sram_be_128x46
│   │   │   ├── sram_be_128x46.v
│   │   │   └── ...
│   │   ├── sram_be_128x128
│   │   │   └── ...
│   │   └── sram_be_1024x64
│   │       └── ...
│   ├── misc
│   │   ├── mem_to_banks_detailed.sv    # Multi-Bank Memory Dispatcher
│   │   └── tc_sram.sv                  # Behavioral SRAM
│   ├── tech_specific
│   │   ├── tech_cell.vh                # 7T30/7T40 & Vt Standard-Cell Macro Header
│   │   └── tech_sram_wrapper.v         # Unified ASIC/FPGA/Verilator SRAM Wrapper
│   ├── soc_pkg.sv                      # Address Mapping Definition
│   ├── soc.sv                          # SoC Top Module
│   └── filelist.f                      # Filelist for RTL
├── Makefile                            # Top-level Makefile
├── ...
...                                     # Other Folders/Files
```

## 2. 子模块集成

### 2.1 总线接口

服务器上的 SoC 使用 AXI 总线，因此我们需要在子模块和 AXI 总线之间添加适配器（adapter），以实现子模块与 AXI 总线的通信。
有两种常见的适配方式：

- **AXI to Reg Bus Converter**：将 AXI 总线转换为寄存器总线，适用于控制、指令寄存器。
- **AXI to Memory Converter**：将 AXI 总线转换为内存接口，适用于子模块缓存（local buffer）。

*(I) AXI to Reg Bus Converter*

该适配器适用于需要将**少量寄存器**映射到 AXI 总线的场景，例如控制寄存器、状态寄存器等。

你需要调用的模块为：

- `src/soc_axi/reg_bus/reg_intf.sv`：寄存器总线接口定义。
- `src/soc_axi/axi_bus/include/axi_intf.sv`：AXI 总线接口定义。
- `src/soc_axi/bus_converter/axi_to_reg.sv`：AXI 到寄存器总线转换器。

如果 AXI 总线的数据位宽和寄存器总线的数据位宽不一致，你还需要调用：

- `src/soc_axi/bus_converter/axi_dw_converter.sv`：AXI 数据位宽转换器。

接下来，你需要理解**寄存器总线接口**、阅读 `src/soc_axi/include/reg_*.svh` 并**自行编写**寄存器与寄存器总线之间的逻辑，如下是一个简单的例子。

```systemverilog
// soc.sv
module soc (
    ...
);
    ...

    REG_BUS #(
        .ADDR_WIDTH(64),
        .DATA_WIDTH(64)
    ) my_reg_bus(.clk_i(clk));

    axi_to_reg_intf #(
        .ADDR_WIDTH  (64),
        .DATA_WIDTH  (64),
        .ID_WDITH    (4),
        .USER_WIDTH  (64)
    ) my_axi_to_reg_intf (
        .clk_i,
        .rst_ni,
        .testmode_i,
        .in         (master[soc_pkg::REG]),
        .reg_o      (my_reg_bus)
    );

    // define reg type
    `REG_BUS_TYPEDEF_ALL(my_reg, logic[63:0], logic[63:0], logic[3:0])
    my_reg_req_t my_reg_req;
    my_reg_rsp_t my_reg_rsp;

    // assign REG_BUS.out to (req_t, rsp_t) pair
    `REG_BUS_ASSIGN_TO_REQ(my_reg_req, my_reg_bus)
    `REG_BUS_ASSIGN_FROM_RSP(my_reg_bus, my_reg_rsp)

    my_reg #(
        .reg_req_t   (my_reg_req_t),
        .reg_rsp_t   (my_reg_rsp_t)
    ) my_reg_inst (
        .clk_i    (clk),
        .rst_ni   (rst_n),
        .req_i    (my_reg_req),
        .rsp_o    (my_reg_rsp)
    );

    ...

endmodule
```

```systemverilog
module my_reg #(
    parameter type reg_req_t = logic,
    parameter type reg_rsp_t = logic
) (
    input  logic      clk_i,
    input  logic      rst_ni,
    input  reg_req_t  req_i,
    output reg_rsp_t  rsp_o
);

    logic [63:0] reg0_d, reg0_q, reg1_d, reg1_q;

    always_comb begin
        rsp_o.ready  = 1'b1;
        rsp_o.rdata  = 64'b0;
        rsp_o.error  = 1'b0;

        reg0_d       = reg0_q;
        reg1_d       = reg1_q;

        if (req_i.valid) begin
            if (req_i.write) begin
                unique case (req_i.addr)
                    0:          reg0_d       = req_i.wdata;
                    1:          reg1_d       = req_i.wdata;
                    default:    rsp_o.error  = 1'b1;
                endcase
            end // if req_i.write
            else begin
                unique case (req_i.addr)
                    0:          rsp_o.rdata  = reg0_q;
                    1:          rsp_o.rdata  = reg1_q;
                    default:    rsp_o.error  = 1'b1;
                endcase
            end // else
        end // if req_i.valid
    end // always_comb

    always_ff @(posedge clk_i or negedge rst_ni) begin
        if (!rst_ni) begin
            reg0_q <= 64'b0;
            reg1_q <= 64'b0;
        end
        else begin
            reg0_q <= reg0_d;
            reg1_q <= reg1_d;
        end
    end

endmodule
```

在上述例子中，寄存器在 `req_i.valid` 信号为高的**当周期内**读出或者写入寄存器。

*(II) AXI to Memory Converter*

该适配器适用于需要将**大量数据**映射到 AXI 总线的场景，例如主存、子模块本地缓存（Local Buffer）等。

模板中提供了两种 AXI-to-Memory 适配器：

1. **带握手信号的 `axi_to_mem_intf`**（位于 `src/soc_axi/bus_converter/axi_to_mem.sv`，示例主存 `src/soc_axi/main_mem/main_mem_wrapper.sv` 使用此模块）：支持 `mem_gnt_i`（请求接收允许）与 `mem_rvalid_i`（读数据有效）可变延迟握手。当多块 SRAM 拼接为较大阵列时（例如 `main_mem_wrapper.sv` 用 16 块 `1024x64` SRAM 组成 128 KB 主存），可在读出数据后打拍寄存器再做多路选择并拉高 `mem_rvalid_i`，避免大位宽/多路 MUX 影响高频时序；设置 `NUM_BANKS > 1` 时还支持多 Bank 自动分发与仲裁。

`soc.sv` 中接入 `main_mem_wrapper` 的示例如下：

```systemverilog
// soc.sv：将 AXI 接口转换为带 mem_gnt_i / mem_rvalid_i 握手的存储器接口
axi_to_mem_intf #(
    .ADDR_WIDTH     ( AxiAddrWidth     ),
    .DATA_WIDTH     ( AxiDataWidth     ),
    .ID_WIDTH       ( AxiIdWidthSlaves ),
    .USER_WIDTH     ( AxiUserWidth     ),
    .NUM_BANKS      ( 1                ),
    .BUF_DEPTH      ( 2                ),
    .HIDE_STRB      ( 1'b0             ),
    .OUT_FIFO_DEPTH ( 1                )
) i_main_mem_axi2mem (
    .clk_i          ( clk                   ),
    .rst_ni         ( ndmreset_n            ),
    .busy_o         (                       ),
    .slv            ( master[soc_pkg::SRAM] ),
    .mem_req_o      ( main_mem_req          ),
    .mem_gnt_i      ( main_mem_gnt          ),
    .mem_addr_o     ( main_mem_addr         ),
    .mem_wdata_o    ( main_mem_wdata        ),
    .mem_strb_o     ( main_mem_be           ),
    .mem_atop_o     (                       ),
    .mem_we_o       ( main_mem_we           ),
    .mem_rvalid_i   ( main_mem_rdata_valid  ),
    .mem_rdata_i    ( main_mem_rdata        )
);

main_mem_wrapper i_main_mem_wrapper (
    .clk_i          ( clk                  ),
    .rstn_i         ( ndmreset_n           ),
    .mem_req_i      ( main_mem_req         ),
    .mem_gnt_o      ( main_mem_gnt         ),
    .mem_we_i       ( main_mem_we          ),
    .mem_addr_i     ( main_mem_addr        ),
    .mem_be_i       ( main_mem_be          ),
    .mem_wdata_i    ( main_mem_wdata       ),
    .mem_rdata_o    ( main_mem_rdata       ),
    .mem_rvalid_o   ( main_mem_rdata_valid )
);
```

2. **固定单拍返回的轻量级 `axi2mem`**（位于 `src/soc_axi/bus_converter/axi2mem.sv`）：如果子模块内部缓存较小、无多拍流水且固定在请求下一拍返回数据，也可直接使用 `axi2mem`，其端口与时序说明如下：

你需要调用的模块为：

- `src/soc_axi/axi_bus/include/axi_intf.sv`：AXI 总线接口定义。
- `src/soc_axi/bus_converter/axi2mem.sv`：AXI 到 memory 接口转换器。

`axi2mem` 模块 memory 接口的定义如下所示：

<div style="display: flex; justify-content: center;">

<table style="border-collapse: collapse;">
    <thead>
        <tr style="border: 2px solid black; background-color: #9a0000; color: white;">
            <th style="border: 1px solid black; padding: 8px; text-align: center; vertical-align: middle;">端口</th>
            <th style="border: 1px solid black; padding: 8px; text-align: center; vertical-align: middle;">方向</th>
            <th style="border: 1px solid black; padding: 8px; text-align: center; vertical-align: middle;">描述</th>
        </tr>
    </thead>
    <tbody>
        <tr style="border: 2px solid black; background-color: white; color: black;">
            <td style="border: 1px solid black; padding: 8px; text-align: center; vertical-align: middle;">req_o</td>
            <td style="border: 1px solid black; padding: 8px; text-align: center; vertical-align: middle;">output</td>
            <td style="border: 1px solid black; padding: 8px; text-align: center; vertical-align: middle;">读写使能</td>
        </tr>
        <tr style="border: 2px solid black; background-color: #eeeeee; color: black;">
            <td style="border: 1px solid black; padding: 8px; text-align: center; vertical-align: middle;">we_o</td>
            <td style="border: 1px solid black; padding: 8px; text-align: center; vertical-align: middle;">output</td>
            <td style="border: 1px solid black; padding: 8px; text-align: center; vertical-align: middle;">写使能</td>
        </tr>
        <tr style="border: 2px solid black; background-color: white; color: black;">
            <td style="border: 1px solid black; padding: 8px; text-align: center; vertical-align: middle;">addr_o[ADDR_WIDTH-1:0]</td>
            <td style="border: 1px solid black; padding: 8px; text-align: center; vertical-align: middle;">output</td>
            <td style="border: 1px solid black; padding: 8px; text-align: center; vertical-align: middle;">地址，行索引</td>
        </tr>
        <tr style="border: 2px solid black; background-color: #eeeeee; color: black;">
            <td style="border: 1px solid black; padding: 8px; text-align: center; vertical-align: middle;">be_o</td>
            <td style="border: 1px solid black; padding: 8px; text-align: center; vertical-align: middle;">output</td>
            <td style="border: 1px solid black; padding: 8px; text-align: center; vertical-align: middle;">写掩码，粒度为 1-byte</td>
        </tr>
        <tr style="border: 2px solid black; background-color: white; color: black;">
            <td style="border: 1px solid black; padding: 8px; text-align: center; vertical-align: middle;">user_o</td>
            <td style="border: 1px solid black; padding: 8px; text-align: center; vertical-align: middle;">output</td>
            <td style="border: 1px solid black; padding: 8px; text-align: center; vertical-align: middle;">用户自定义</td>
        </tr>
        <tr style="border: 2px solid black; background-color: #eeeeee; color: black;">
            <td style="border: 1px solid black; padding: 8px; text-align: center; vertical-align: middle;">data_o[DATA_WIDTH-1:0]</td>
            <td style="border: 1px solid black; padding: 8px; text-align: center; vertical-align: middle;">output</td>
            <td style="border: 1px solid black; padding: 8px; text-align: center; vertical-align: middle;">写数据</td>
        </tr>
        <tr style="border: 2px solid black; background-color: white; color: black;">
            <td style="border: 1px solid black; padding: 8px; text-align: center; vertical-align: middle;">user_i</td>
            <td style="border: 1px solid black; padding: 8px; text-align: center; vertical-align: middle;">input</td>
            <td style="border: 1px solid black; padding: 8px; text-align: center; vertical-align: middle;">用户自定义</td>
        </tr>
        <tr style="border: 2px solid black; background-color: #eeeeee; color: black;">
            <td style="border: 1px solid black; padding: 8px; text-align: center; vertical-align: middle;">data_i[DATA_WIDTH-1]</td>
            <td style="border: 1px solid black; padding: 8px; text-align: center; vertical-align: middle;">input</td>
            <td style="border: 1px solid black; padding: 8px; text-align: center; vertical-align: middle;">读数据</td>
        </tr>
    </tbody>
</table>

</div>

读操作的时序如下：

<figure>
  <img src="../../../assets/images/appendix/axi2mem_read.png" width=80%>
  <figcaption>axi2mem Memory Port Read Timing Diagram</figcaption>
</figure>

写操作的时序如下：

<figure>
  <img src="../../../assets/images/appendix/axi2mem_write.png" width=80%>
  <figcaption>axi2mem Memory Port Write Timing Diagram</figcaption>
</figure>

对于**读操作**，上述端口会采样 `req_o` 拉高的**下一个周期**的 `data_i` 信号。
接下来，你需要根据上述端口和时序，**自行编写** 子模块 memory 接口，如下是一个简单的例子。

```systemverilog
// soc.sv
module soc (
    ...
);
    ...

    logic req;
    logic we;
    logic [63:0] addr;
    logic [7:0] be;
    logic [63:0] wdata;
    logic [63:0] rdata;

    axi2mem #(
        .ADDR_WIDTH(64),
        .DATA_WIDTH(64)
    ) my_axi2mem (
        .clk_i,
        .rst_ni,
        .slave      (master[soc_pkg::MEM]),
        .req_o      (req),
        .we_o       (we),
        .addr_o     (addr),
        .be_o       (be),
        .data_o     (wdata),
        .user_o     (),
        .user_i     (64'b0),
        .data_i     (rdata)
    );

    YOUR_SUBMODULE your_submodule (
        .clk_i,
        .rst_ni,
        .req_i      (req),
        .we_i       (we),
        .addr_i     (addr),
        .be_i       (be),
        .data_i     (wdata),
        .data_o     (rdata),
        ...        // other ports
    );

    ...

endmodule
```

### 2.2 地址映射

CPU 通过地址访问外围设备，因此需要给每个设备**分配地址空间**，这个过程称为**地址映射（memory mapping）**。

你需要修改的文件为：

- `src/soc_pkg.sv`：地址映射定义。
- `src/soc.sv`：SoC 顶层模块。

在 `soc_pkg.sv` 中，**仿照**其他模块的地址分配，你需要定义每个子模块的**名称、起始地址、空间大小**。

!!! warning "Peripheral 数量"
    在修改地址映射时，注意 `NB_PERIPHERALS` 变量的正确性，否则会导致总线接口数目异常。

在 `soc.sv` 中，你需要在 `addr_map` 变量中**添加**你的子模块地址映射，如下所示。

```systemverilog
assign addr_map = '{
    '{ idx: soc_pkg::Debug,    start_addr: soc_pkg::DebugBase,    end_addr: soc_pkg::DebugBase    + soc_pkg::DebugLength    },
    '{ idx: soc_pkg::ROM,      start_addr: soc_pkg::ROMBase,      end_addr: soc_pkg::ROMBase      + soc_pkg::ROMLength      },
    '{ idx: soc_pkg::CLINT,    start_addr: soc_pkg::CLINTBase,    end_addr: soc_pkg::CLINTBase    + soc_pkg::CLINTLength    },
    '{ idx: soc_pkg::PLIC,     start_addr: soc_pkg::PLICBase,     end_addr: soc_pkg::PLICBase     + soc_pkg::PLICLength     },
    '{ idx: soc_pkg::UART,     start_addr: soc_pkg::UARTBase,     end_addr: soc_pkg::UARTBase     + soc_pkg::UARTLength     },
    '{ idx: soc_pkg::Timer,    start_addr: soc_pkg::TimerBase,    end_addr: soc_pkg::TimerBase    + soc_pkg::TimerLength    },
    '{ idx: soc_pkg::SysDCO,   start_addr: soc_pkg::SysDCOBase,   end_addr: soc_pkg::SysDCOBase   + soc_pkg::SysDCOLength   },
    '{ idx: soc_pkg::PhyDCO,   start_addr: soc_pkg::PhyDCOBase,   end_addr: soc_pkg::PhyDCOBase   + soc_pkg::PhyDCOLength   },
    '{ idx: soc_pkg::SysPLL,   start_addr: soc_pkg::SysPLLBase,   end_addr: soc_pkg::SysPLLBase   + soc_pkg::SysPLLLength   },
    '{ idx: soc_pkg::NPU,      start_addr: soc_pkg::NPUBase,      end_addr: soc_pkg::NPUBase      + soc_pkg::NPULength      },
    '{ idx: soc_pkg::SRAM,     start_addr: soc_pkg::SRAMBase,     end_addr: soc_pkg::SRAMBase     + soc_pkg::SRAMLength     },
    '{ idx: soc_pkg::Hyperbus, start_addr: soc_pkg::HyperbusBase, end_addr: soc_pkg::HyperbusBase + soc_pkg::HyperbusLength },
    '{ idx: soc_pkg::Hypercfg, start_addr: soc_pkg::HypercfgBase, end_addr: soc_pkg::HypercfgBase + soc_pkg::HypercfgLength }
};
```

### 2.3 工艺相关单元与 SRAM 封装（`src/tech_specific/`）

- **标准单元例化宏（`tech_cell.vh`）**：如果在 Clock Gating、Clock Mux 或延迟链（如 `src/tech_specific/tc_clk.v`、`delay_chain.v`）中需要直接例化标准单元，请包含 `src/tech_specific/tech_cell.vh` 并使用 `` `TECH_CELL(...) `` 宏（不要硬编码 `BWP7T40P140` 等库后缀），这样在 `config/user_define.tcl` 切换 `stdcell_option`（`7t30` / `7t40`）或 `v_th` 时无需改动 RTL 代码。
- **统一 SRAM 封装（`tech_sram_wrapper.v`）**：在主存或子模块中例化 SRAM 时，推荐封装或直接调用 `src/tech_specific/tech_sram_wrapper.v` 中的 `tech_sram_be_<depth>x<width>`（如 `tech_sram_be_1024x64`）。该模块对外统一使用高电平有效的 `chip_enable_i`、`write_enable_i`、`bit_enable_i`，在 ASIC 分支自动连接 `src/sram/` 下的 SRAM 模型并接好 `ema`/`ret1n`/`rawl`/`wabl` 控制端，在 `` `ifdef FPGA `` 与 `` `ifdef VERILATOR `` 分支自动切换为 BRAM 或行为级模型。

## 3. 初始化内存

CPU 的程序存储在主存中，因此需要在仿真开始前**初始化内存**。
[C 代码编译的 GitHub 仓库](https://github.com/Siris-Li/C_compile_template)中有我们提供的 Python 脚本，用于将反汇编文件 `*.asm` 转化为内存初始化文件 `init_mem.hex`。

!!! question "编译"
    由于服务器上没有 RISC-V 编译链，因此你需要在**本地**编译代码。
    如果你不会编译，可以参考 [C 代码编译](../../appendix/c_compiling.md)。

## 4. 系统级行为级仿真

参考 [数字子系统的行为级仿真](../../verification/simulation.md#behavioral-simulation)。
