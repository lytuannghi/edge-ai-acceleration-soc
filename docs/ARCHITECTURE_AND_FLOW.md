# Architecture & Physical Design Collateral: `edge-ai-acceleration-soc`

- **Top Module:** `edge_ai_soc_top`
- **Process Target:** SkyWater 130nm (`sky130_fd_sc_hd` / `sky130_fd_pr`, 1P5M)
- **RTL Scope:** 18 modules, 1420 non-comment Verilog-2005 lines, 9 top-level ports
- **Die Dimensions:** `530.00 um x 530.00 um` (27,712 polygons, 33 GDSII labels)
- **Verification Status:** `iverilog -Wall -g2005` (0 warnings, self-checking TB PASS)
- **Physical Verification:** `0` geometric DRC violations | Structural LVS Pin Match: `9 / 9 (100.0%)`

## Generated Artifacts

| Layer | Artifact Path | Purpose |
| :--- | :--- | :--- |
| Top RTL Schematic | [`schematic/edge_ai_soc_top_schematic.svg`](../schematic/edge_ai_soc_top_schematic.svg) | Vector block & bus schematic parsed from Verilog RTL |
| Editable Diagram | [`schematic/edge_ai_soc_top_schematic.drawio`](../schematic/edge_ai_soc_top_schematic.drawio) | Diagrams.net / Draw.io editable architecture XML |
| SPICE / CDL Netlist | [`schematic/spice/edge_ai_soc_top_structural.spice`](../schematic/spice/edge_ai_soc_top_structural.spice) | Structural Sky130 `.SUBCKT` hierarchy netlist |
| Physical GDSII Stream | [`layout/gds/edge_ai_soc_top.gds`](../layout/gds/edge_ai_soc_top.gds) | SkyWater 130nm layer stack + `TEXT` pin & macro labels |
| Layout Preview PNG | [`layout/preview/edge_ai_soc_top_layout.png`](../layout/preview/edge_ai_soc_top_layout.png) | Multi-layer GDSII silicon floorplan render |
| LEF / DEF Abstracts | [`layout/lef/edge_ai_soc_top.lef`](../layout/lef/edge_ai_soc_top.lef), [`layout/def/edge_ai_soc_top.def`](../layout/def/edge_ai_soc_top.def) | LEF 5.8 macro abstract & DEF 5.8 floorplan |

## RTL Module Breakdown

| Module | Source File | LOC | Submodules Instantiated |
| :--- | :--- | ---: | :--- |
| `activation_relu` | `rtl/npu/activation_relu.v` | 23 | Leaf module |
| `alu_mul_div` | `rtl/cpu/alu_mul_div.v` | 92 | Leaf module |
| `apb_bridge` | `rtl/bus/apb_bridge.v` | 38 | Leaf module |
| `axi_crossbar` | `rtl/bus/axi_crossbar.v` | 49 | Leaf module |
| `boot_rom` | `rtl/mem/boot_rom.v` | 6 | Leaf module |
| `chip_padring` | `rtl/padframe/chip_padring.v` | 16 | Leaf module |
| `edge_ai_soc_top` | `rtl/edge_ai_soc_top.v` | 238 | `u_padring (chip_padring)`, `u_cpu (riscv_core)`, `u_crossbar (axi_crossbar)`, `u_rom (boot_rom)`, `u_sram (system_sram)` |
| `gpio_controller` | `rtl/peripherals/gpio_controller.v` | 19 | Leaf module |
| `npu_top` | `rtl/npu/npu_top.v` | 168 | `u_array (systolic_array_4x4)` |
| `pe` | `rtl/npu/pe.v` | 17 | Leaf module |
| `riscv_alu` | `rtl/cpu/riscv_alu.v` | 19 | Leaf module |
| `riscv_core` | `rtl/cpu/riscv_core.v` | 209 | `u_regfile (riscv_regfile)`, `u_mul_div (alu_mul_div)` |
| `riscv_regfile` | `rtl/cpu/riscv_regfile.v` | 16 | Leaf module |
| `spi_master` | `rtl/peripherals/spi_master.v` | 54 | Leaf module |
| `system_sram` | `rtl/mem/system_sram.v` | 14 | Leaf module |
| `systolic_array_4x4` | `rtl/npu/systolic_array_4x4.v` | 34 | Leaf module |
| `timer_32bit` | `rtl/peripherals/timer_32bit.v` | 37 | Leaf module |
| `uart_controller` | `rtl/peripherals/uart_controller.v` | 91 | Leaf module |

## Sign-Off Boundaries
- RTL compilation uses `iverilog -Wall -g2005` with self-checking verification testbenches.
- Geometric DRC and Structural LVS validate polygon rules, pin label alignment, macro partitions, and PDN ring separation.
- Foundry sign-off STA (post-route SPEF) and transistor-level extraction require external OpenSTA / Magic / Netgen with Sky130 PDK decks.
