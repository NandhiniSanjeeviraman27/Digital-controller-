# Digital Controller (Simulated) – Verilog

Verilog digital controller (y = ~reset & enable & input_a & input_b), verified against a 16-case truth table in ModelSim.

Task 01: Specify logic. The data is a fictional practice case, not a client project.

## Specification
Inputs: `reset`, `enable`, `input_a`, `input_b`. Output: `y`.

**y = (NOT reset) AND enable AND input_a AND input_b**

The output is 1 only when enable, input_a and input_b are 1 and reset is 0. Reset overrides all other inputs.

## Truth table
| Case | reset | enable | input_a | input_b | y |
|---|---|---|---|---|---|
| T01 | 0 | 0 | 0 | 0 | 0 |
| T02 | 0 | 0 | 0 | 1 | 0 |
| T03 | 0 | 0 | 1 | 0 | 0 |
| T04 | 0 | 0 | 1 | 1 | 0 |
| T05 | 0 | 1 | 0 | 0 | 0 |
| T06 | 0 | 1 | 0 | 1 | 0 |
| T07 | 0 | 1 | 1 | 0 | 0 |
| T08 | 0 | 1 | 1 | 1 | **1** |
| T09 | 1 | 0 | 0 | 0 | 0 |
| T10 | 1 | 0 | 0 | 1 | 0 |
| T11 | 1 | 0 | 1 | 0 | 0 |
| T12 | 1 | 0 | 1 | 1 | 0 |
| T13 | 1 | 1 | 0 | 0 | 0 |
| T14 | 1 | 1 | 0 | 1 | 0 |
| T15 | 1 | 1 | 1 | 0 | 0 |
| T16 | 1 | 1 | 1 | 1 | 0 |

## Clock and reset assumptions
- Reset is active-high: reset = 1 forces y = 0.
- The design is combinational: no clock, no stored state.
- The supplied CSV is the complete specification (all 16 input combinations, once each).

## Constraints
- All inputs must be driven to a definite 0 or 1 (x and z are not valid inputs).
- Reset has priority over enable, input_a and input_b.

## Files
| File | Purpose |
|---|---|
| `controller_digital.v` | Design |
| `controller_tb.v` | Testbench for all 16 cases, with waveform |
| `controller_tt.v` | Testbench that prints the truth table |
| `controller_val.v` | Validation cases V1–V5 (normal, missing input, rule violation) |
| `practice-data.csv` | Original supplied input (unchanged) |
| `data-dictionary.csv` | Original field definitions (unchanged) |
| `validation-template.csv` | Test record: expected, observed, evidence |
| `truth_table.png` | Transcript showing the truth table results |
| `waveform.png` | Waveform of the full run (0–160 ns) |
| Report PDF | Full report |
| `CHANGES.md` | Explanation of changes |

## How to run (ModelSim)
Truth table:
```
vlib work
vlog controller_digital.v controller_tt.v
vsim work.truth_table_tb
run -all
```
Waveform:
```
vlog controller_digital.v controller_tb.v
vsim -voptargs=+acc work.controller_tb
add wave -radix binary /controller_tb/*
run -all
wave zoom full
```
Validation cases:
```
vlog controller_digital.v controller_val.v
vsim -voptargs=+acc work.controller_val_tb
run -all
```

## Results
- Truth table: 16 of 16 cases passed. y = 1 only for T08 (reset = 0, enable = 1, input_a = 1, input_b = 1).
- Validation cases: [fill in what ModelSim printed for V1 to V5]

[Truth table transcript](<img width="326" height="228" alt="controller_tt" src="https://github.com/user-attachments/assets/ffca20e7-6400-4210-94f9-e9f46f6f2dc1" />
)
[Waveform](<img width="958" height="406" alt="controller_waveform" src="https://github.com/user-attachments/assets/27bb264f-8a55-45f0-a915-97e7432053b5" />
)

## Inputs and tools
Only the supplied `practice-data.csv` and `data-dictionary.csv` were used. Tool: ModelSim (Questa Starter Edition, free license). No credentials or personal data are included.

## Limitations
- Simulation only: not synthesized and not tested on hardware.
- No clock or timing behaviour is tested, because none is specified.
- Invalid inputs (x or z) are not rejected. The design passes unknown values to the output.
- Expected values in the testbenches were copied by hand from the CSV.
