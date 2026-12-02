# LTspice Simulation Files

[← Documentation index](../docs/README.md) · Strategy: [05 — LTspice Simulation](../docs/05_LTspice_Simulation.md) · Results: [06 — Simulation Results](../docs/06_Simulation_Results.md)

One folder per design stage, in the order the chain was built. Each `.asc` sits next to its own `.raw` / `.log`, which are tracked on purpose: they are the evidence behind every simulated figure in `docs/`.

| Folder | Benches | Analysis | Op-amp |
|---|---|---|---|
| [`benches/01_filter/`](benches/01_filter/) | `AFE_Filter_01_RC`, `AFE_SallenKey_E_Source`, `AFE_SallenKey_OP1177_2` | `.ac` | none / ideal VCVS / OP1177 |
| | `AFE_SallenKey_OP1177_Transient` | `.tran` | OP1177 |
| | `AFE_SallenKey_R1p5k_test`, `AFE_SallenKey_R1p6k_baseline_check` | `.ac` (prepared, no stored results) | see file |
| | `AFE_SallenKey_R1p5k_DCstep_test`, `AFE_SallenKey_R1p6k_DCstep_baseline` | `.tran` (prepared, no stored results) | see file |
| [`benches/02_gain_stage/`](benches/02_gain_stage/) | `AFE_Amplifier` | `.tran` | OP1177 |
| [`benches/03_level_shifter/`](benches/03_level_shifter/) | `AFE_LevelShifter` | `.tran` | OP1177 |
| [`benches/04_integration_op1177/`](benches/04_integration_op1177/) | `AFE_Integration` (stages 1–2), `AFE_IntegrationComplete` (stages 1–4) | `.tran`, `.op` | OP1177 |
| [`benches/05_integration_tl082/`](benches/05_integration_tl082/) | **`AFE_Integration_TL082`** (current full chain) | `.dc` | TL082 |
| [`models/`](models/) | `TL082.lib` | | |
| [`archive/`](archive/) | `Draft2.*`, `AFE_SallenKey_OP1177.*` | results whose `.asc` no longer exists | |

**Paths.** The TL082 bench loads its model with the relative directive `.lib ../../models/TL082.lib`, so it runs from any clone. The `.log` files still show the directory the runs were made in (`LTSpice_Simulation\`); they are original records and were not edited.

**Known issues** (topology of the TL082 filter section, OP1177 reference bench) are described in [05 §5](../docs/05_LTspice_Simulation.md).
