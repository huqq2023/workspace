**Repository Guidance**
- **Purpose:**: 为 AI 代码代理提供快速入门步骤与安全边界，以便在本仓库中发现构建、仿真与运行线索。
- **Primary files:**: `RUNBOOK.md` — 包含 Vivado/XSIM 示例命令与本地运行步骤；`scripts/inspect-repo.ps1` — 本地探测器，生成 JSON 报告。

**How To Inspect**
- **Run probe:**: 在仓库根目录运行 `.	ools\run-inspect.ps1` 或直接运行 `.	ools\run-inspect.ps1 -DeepProbe`（若脚本存在）。如果没有该封装，运行 `scripts/inspect-repo.ps1`。
- **Output files:**: 探测结果写入 `inspect-result.json` 与（可选）`inspect-probes.json`。把这些 JSON内容粘回聊天窗口供人工/AI 进一步分析。

**Project-specific notes (HIAF_BRPSMS02_FPGA_F1D_20250419)**
- **Runbook:**: 参见仓库根的 `RUNBOOK.md` 获取 Vivado GUI、批处理合成/实现和 XSIM 仿真的具体命令样例。
- **Redis check:**: 我已对代码库执行了案例不敏感的深度搜索。匹配项仅出现在 Xilinx IP 的 VHDL/Vendor 数据块（看起来像嵌入的二进制/编码文本），并无发现明显的运行时依赖（例如 `redis://`、`redis-cli`、`redis-server` 或外部部署配置）。因此当前结论：**没有可操作的 Redis 运行时依赖**，这是对先前启发式提示的否定确认。

**Safety & Editing rules for agents**
- **Do not edit generated directories:**: 请避免修改或提交 `.Xil`, `.cache`, `*.runs`, `*.sim`, `*.ip_user_files` 等自动生成目录下的文件。
- **Prefer source folders:**: 优先在 `*.srcs/*/sources_1`、顶层 `*.xpr` 和顶层 Tcl 脚本中查找可维护的源码与入口。

**If you need more checks**
- **Redis deeper scan:**: 在本地运行（已在 `RUNBOOK.md` 中列出）:
```powershell
Get-ChildItem -Path . -Recurse -File | Where-Object { $_.FullName -notmatch '\(\\.Xil|\\.cache|\\.ip_user_files|\\.runs)\\' -and $_.Name -notmatch '\.log$|\.jou$' } |
  Select-String -Pattern 'redis|redis://' -AllMatches | Select-Object Path,LineNumber,Line | ConvertTo-Json -Depth 3 | Tee-Object -FilePath .\inspect-redis.json
```

**Next actions for humans**
- **If you want a PR:**: 我可以把 `RUNBOOK.md` 与本文件一并提交并创建一个 PR；请明确是否需要我代为提交。
- **If you want broader scans:**: 我可以添加一个 `scripts/find-redis.ps1` 工具并把检查加入仓库工具集中。
