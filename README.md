# burn_bundle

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
