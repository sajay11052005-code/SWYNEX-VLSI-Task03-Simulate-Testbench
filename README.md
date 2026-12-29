# SWYNEX VLSI Design Internship - Task 03
## Simulate Testbench

### Tools
- Google Colab
- Verilog
- Icarus Verilog
- Python and Pandas

### Input Data
Used the supplied practice-data.csv containing 16 fictional test records.

### Design Assumption and Limitation
The original Task 02 Verilog source was unavailable.
A baseline controller was reconstructed from the supplied expected outputs.
It is not verified against the original Task 02 design.

### Validation
- T01 to T16: Normal test cases.
- T17: Simulated unknown input (x), not an actual missing CSV field.
- T18: Value 2 (2'b10), outside the documented logical practice-value set {0,1}. This is a valid 2-bit encoding.

All 16 normal cases and both additional simulation checks passed.

### Simulation Commands
iverilog -o simulation design.v testbench.v
vvp simulation

### Limitations
The simulation demonstrates the testbench workflow using supplied practice data.
It does not independently verify the original Task 02 design.
