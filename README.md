# burn_bundle
> **已冻结（FROZEN）｜freeze-20261111｜2026-11-11**
>
> 本仓库于 2026-11-11 冻结，仅保留历史与只读参考，不再接收功能变更、新的使用入口或依赖升级。
> 冻结标记：annotation tag `freeze-20261111`（NOAH-45 云端 Skill 库治理 / NOAH-58 执行）。
> 现状：纯离线相关资产，仅保留原始跨平台 UART 烧录工具载荷；历史设备依赖只作审计说明，不再作为烧录主入口。
> 冻结不删除仓库、分支、历史提交与各节点本机副本；解冻需郑保山明确批准并在 issue 留痕后执行。

`burn_bundle` is the raw cross-platform UART burn tool payload extracted from `Trisolaris`.

This repository keeps only the original platform tool directories:

- `linux/`
- `windows/`

It intentionally does **not** include the project-level wrapper scripts from `tools/burn_bundle/` in `Trisolaris`, such as:

- `run_fan_burn.ps1`
- `run_fan_burn.sh`
- `run_fan_burn.bat`
- `install_burn_bundle.py`

Those files are local integration wrappers for the Trisolaris workflow, not the original burn bundle payload.

## Included content

### `windows/`

Windows-side native burn tool payload and original launch scripts, including the UART burn executable and the batch / PowerShell scripts that belong to the Windows bundle.

### `linux/`

Linux-side native burn tool payload and original shell scripts used by the Linux bundle.

## Not tracked here

The following runtime artifacts are intentionally excluded from the repository:

- staged `app.bin`
- local burn logs such as `burn.log`
- local tool logs such as `burn_tool.log`

These files are generated during actual burn execution and should remain local runtime artifacts rather than source-controlled files.

## Typical usage model

This repository is meant to serve as the clean platform payload source.

In `Trisolaris`, local wrapper scripts copy the target firmware into the bundle staging area, rename it to `app.bin`, and then call the appropriate platform bundle entry.

## Source context

Exported from:

- `D:\revolution4s\Trisolaris\tools\burn_bundle`

Repository name follows the directory name rule:

- `burn_bundle`
