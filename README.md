# csm32rv20-hello

Work-in-progress bare-metal bring-up for the **CSMicro CSM32RV20** (RISC-V RV32IMAC) microcontroller.

> **Status:** Early bring-up / WIP. The project does **not** build yet: [CSM32RV20.svd](./contrib/platform/share/CSM32RV20.svd) is incomplete, platform startup/linker files are not yet added, and [Makefile](./Makefile) / [.vscode/](./.vscode/) still contain template traces from a previous project.

## Repository Structure

- [docs/](./docs/) — Vendor datasheet (`CSM32RV20_数据手册_V1.22.pdf`) and evaluation board schematics ([csm32rv20-evk.pdf](./docs/csm32rv20-evk.pdf)).
- [hardware/](./hardware/) — KiCad project for the `csm32rv20-evk` evaluation board (`CSM32RV20ExxQx`, 24 MHz resonator, USB-C with `CH340X` UART bridge, 10-pin cJTAG/SWD debug header, Arduino-compatible headers, reset button, and power/user LEDs).
- [contrib/platform/share/](./contrib/platform/share/) — WIP CMSIS-SVD definition ([CSM32RV20.svd](./contrib/platform/share/CSM32RV20.svd)) and [CMSIS-SVD.xsd](./contrib/platform/share/CMSIS-SVD.xsd) schema.
- [contrib/platform/share/JLinkDevices/CSM/](./contrib/platform/share/JLinkDevices/CSM/) — J-Link device definition ([JLinkDevices.xml](./contrib/platform/share/JLinkDevices/CSM/JLinkDevices.xml)), init script ([CSM32RV20.JLinkScript](./contrib/platform/share/JLinkDevices/CSM/CSM32RV20.JLinkScript)), and flash loader ([CSM32RV20.FLM](./contrib/platform/share/JLinkDevices/CSM/CSM32RV20.FLM)), adapted from cjacker's repository for SEGGER J-Link v9.90 (cJTAG).
- [contrib/svdconv/](./contrib/svdconv/) & [contrib/irqn/](./contrib/irqn/) — Git submodules used to generate C register headers and interrupt handler definitions from the SVD file into `contrib/platform/include/` (git-ignored).
- [Makefile](./Makefile) & [.vscode/](./.vscode/) — Build system (`riscv-none-elf-gcc`, `-march=rv32imac_zicsr -mabi=ilp32`) and VS Code `cortex-debug` J-Link configuration.

## Getting Started

Clone with submodules:

```sh
git clone --recursive <repo-url>
```

### Toolchain & Debug Probe

- **Compiler:** `riscv-none-elf-gcc` (RV32IMAC / ILP32)
- **Header Generation:** Python 3 (runs `contrib/svdconv/svdconv.py` and `contrib/irqn/irqn.py`)
- **Debugger:** SEGGER J-Link v9.90+ using the device files in [contrib/platform/share/JLinkDevices/CSM/](./contrib/platform/share/JLinkDevices/CSM/) over `cjtag`

## License

Licensed under the BSD 3-Clause License — see [LICENSE.md](./LICENSE.md).
