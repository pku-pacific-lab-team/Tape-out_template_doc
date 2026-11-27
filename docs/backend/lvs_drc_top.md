# 顶层 LVS/DRC/Antenna 物理验证

## 1. 验证流程

1. 确保已经完成了电源连接线、Seal Ring 的合并（在 `$ROOT` 下执行 `make merge`），并设置好 `config/user_define.tcl` 中的 `project` 变量。
2. 查看 LVS 验证结果：`make lvs` 后查看 `pv/reports/lvs.summary`。
3. 查看添加 Dummy 前 DRC 验证结果：`make drc` 后查看 `pv/reports/<project_name>_wo_dummy.drc.summary`。
4. 查看添加 Dummy 前天线验证结果：`make ant` 后查看 `pv/reports/<project_name>_wo_dummy.antenna.summary`。
5. 查看添加 Dummy 前 PAD 验证结果：`make -C pv wb` 后查看 `pv/reports/<project_name>_wo_dummy.wirebond.summary`。
6. 一键运行添加 Dummy 前所有验证：`make pv`（等价于在 `pv/` 目录下执行 `make all`）。
7. 添加 Dummy：`make dummy`。
8. 查看添加 Dummy 后 DRC 验证结果：`make drc DM=1` 后查看 `pv/reports/<project_name>.drc.summary`。
9. 查看添加 Dummy 后天线验证结果：`make ant DM=1` 后查看 `pv/reports/<project_name>.antenna.summary`。
10. 查看添加 Dummy 后 PAD 验证结果：`make -C pv wb DM=1` 后查看 `pv/reports/<project_name>.wirebond.summary`。
11. 一键运行添加 Dummy 后所有验证：`make pv DM=1`（含 Dummy 的版图不能跑 LVS，脚本会自动跳过 LVS 并依次检查 DRC、Antenna 与 Wirebond）。

!!! tip "可选复核"
    如果项目需要进一步确认 Dummy 金属填充对耦合电容与时序的影响，可在完成 `make dummy` 后运行 `make sta STAGE=Finish DM=1`（详见 [静态时序签核与物理 ECO](../verification/sta.md)）。

## 2. Final Check

!!! Warning "Final Check"
    在完成 Dummy Fill 之后，确保 DRC、Antenna、PAD 所有验证**均通过**，该 GDS 可以作为最终交付 TSMC 的文件。
