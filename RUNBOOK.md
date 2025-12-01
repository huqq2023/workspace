# RUNBOOK — HIAF_BRPSMS02_FPGA_F1D_20250419

简要说明（基于 `inspect-probes.json` / `inspect-probes` 输出）:

- 项目类型: Xilinx Vivado FPGA 项目（存在 `.xpr`、`.runs`、`.srcs`、大量 `.tcl` / `.xdc` / HDL 文件）。
- 主要构建脚本位置:
  - 顶级项目文件: `HIAF_BRPSMS02_FPGA_F1D_20250419.xpr`
  - 合成/实现 TCL: `*.runs\synth_*/*.tcl`, `*.runs\impl_*/*.tcl`, 例如 `runs\synth_4\SZF_3_F1_TOP.tcl`, `runs\impl_10\SZF_3_F1_TOP.tcl`。
  - 仿真脚本（xsim）示例: `*.ip_user_files\sim_scripts\**\xsim\cmd.tcl`。

快速操作（在 Windows PowerShell 中可直接复制执行；请用实际 Vivado 安装路径替换 `vivado` 可执行路径，如果需要请先确认 Vivado 已安装并可在 PATH 中找到）:

- 在 Vivado GUI 中打开项目:
```
Start-Process vivado -ArgumentList '"HIAF_BRPSMS02_FPGA_F1D_20250419.xpr"'
```
（或在资源管理器中双击 `.xpr`）

- 批量运行合成/实现 TCL（示例 — 合成）:
```
"C:\Path\To\Vivado\bin\vivado.bat" -mode batch -source "F:\...\HIAF_BRPSMS02_FPGA_F1D_20250419\HIAF_BRPSMS02_FPGA_F1D_20250419.runs\synth_4\SZF_3_F1_TOP.tcl"
```
将上面路径替换为你机器上 Vivado 的实际路径及正确的 tcl 文件路径。

- 运行实现（implementation）TCL 的例子:
```
"C:\Path\To\Vivado\bin\vivado.bat" -mode batch -source "F:\...\HIAF_BRPSMS02_FPGA_F1D_20250419\HIAF_BRPSMS02_FPGA_F1D_20250419.runs\impl_10\SZF_3_F1_TOP.tcl"
```

- 运行 XSIM 仿真（使用现成的 `cmd.tcl`）:
```
"C:\Path\To\Vivado\bin\vivado.bat" -mode batch -source "F:\...\HIAF_BRPSMS02_FPGA_F1D_20250419\HIAF_BRPSMS02_FPGA_F1D_20250419.ip_user_files\sim_scripts\<subdir>\xsim\cmd.tcl"
```
替换 `<subdir>` 为你从 `inspect-probes` 输出中看到的具体子目录（例如 `async_fifo_32x256` 等）。

注意事项:
- 不要在 `.cache`、`.runs`、`.ip_user_files` 或 `.Xil` 等由 Vivado 自动生成的目录中直接编辑自动生成的文件；优先修改源目录下的 `.srcs`、`.xdc`、顶层 tcl。
- Vivado 版本与许可证：CI 或自动化运行需要正确的 Vivado 版本和有效许可（网络/本地许可）。

Redis / 基础设施提示:
- 初步探测显示项目可能与 Redis 相关（早期 `infraHints`），但本次 probe 的 `redisMatches` 为空。
- 建议运行更深的、排除构建产物目录的搜索以确认真实的源代码引用。下面是推荐的 PowerShell 深度搜索命令（在项目根目录运行）：
```
$excludePattern='\\(\\.Xil|\\.cache|\\.runs|\\.ip_user_files)\\'
Get-ChildItem -Recurse -File -ErrorAction SilentlyContinue |
  Where-Object { $_.FullName -notmatch $excludePattern } |
  Select-Object -ExpandProperty FullName |
  Select-String -Pattern 'redis|redis://' -SimpleMatch -CaseSensitive:$false |
  Select-Object Path,LineNumber,Line -First 500
```
如果找到了匹配，请把输出粘贴回给 AI 助手以便进一步分析（定位运行时依赖、环境变量或 Docker/服务仿真需求）。

下一步建议（供你选择）:
- 我可以把这份 runbook 合并到仓库（已写入 `RUNBOOK.md`），并把 `/.github/copilot-instructions.md` 增补为指向此 runbook 的项目特定小节。
- 我也可以帮你运行（或生成）一个更严格的 Redis 搜索并把结果嵌入到说明中。

---
文件已写入仓库根目录：`/RUNBOOK.md`。
