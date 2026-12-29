# 64-bit RISC-V Processor in Verilog

Two versions of the same RISC-V processor, written in Verilog and simulated with Icarus Verilog:

- a **single-cycle** processor, which completes one instruction per clock cycle, and
- a **5-stage pipelined** processor, which works on up to five instructions at the same time.

The pipeline deals with instructions that depend on each other by forwarding results early, stalling only when it has to, and predicting branches.

## At a glance

| Feature | Details |
|---|---|
| Datapath | 64-bit registers, ALU and memory data; 32-bit instructions |
| Instructions | `add`, `sub`, `and`, `or`, `addi`, `ld`, `sd`, `beq` |
| Pipeline stages | Fetch (IF), Decode (ID), Execute (EX), Memory (MEM), Write back (WB) |
| Data hazards | Forwarding into EX, into ID for branches, and from a load to a store |
| Branches | Decided in ID, with a 16-entry branch target buffer |
| Wrong prediction | Costs 1 cycle |

## Single-cycle processor

![Single-cycle datapath](Sequential_Datapath.png)

Every instruction goes through the whole datapath in one clock cycle. This is simple, but the clock has to be slow enough for the longest instruction (`ld`).

| Module | Job |
|---|---|
| PC | Holds the address of the current instruction |
| Instruction memory | Reads the program from `instructions.txt` |
| Control unit | Turns the opcode into control signals |
| Register file | 32 registers of 64 bits; two reads and one write per cycle |
| Immediate generator | Extracts the constant from the instruction and sign-extends it to 64 bits |
| ALU and ALU control | Performs the add, subtract, AND or OR |
| Data memory | Used by `ld` and `sd` |
| Adders | Compute PC + 4 and the branch target |

## Pipelined processor

![Pipelined datapath](PipelinedProcessor.png)

The work is split into five stages with registers between them, so a new instruction can start every cycle. The register file passes a value that is being written straight to its read ports, so an instruction can read it in the same cycle in which it is written back.

### How hazards are handled

| Situation | Example | What the processor does | Extra cycles |
|---|---|---|:---:|
| Result needed by the next instruction | `add x1,x2,x3` → `sub x4,x1,x5` | Forwards it from EX/MEM to EX | 0 |
| Result needed two instructions later | `add x1,…` → *other* → `sub x6,x1,x7` | Forwards it from MEM/WB to EX | 0 |
| Loaded value stored right away | `ld x1,0(x2)` → `sd x1,0(x3)` | Forwards it to the MEM stage | 0 |
| Result needed by a branch | `add x1,x2,x3` → `beq x1,x4,8` | Forwards it to the comparator in ID | 0 |
| Loaded value used right away | `ld x1,0(x2)` → `add x3,x1,x4` | Stalls once, then forwards | 1 |
| Loaded value used by a branch | `ld x1,0(x2)` → `beq x1,x3,8` | Stalls twice | 2 |
| Branch direction or target predicted wrongly | – | Removes the one instruction fetched after it | 1 |

If both EX/MEM and MEM/WB hold the needed register, the newer value (EX/MEM) wins.

### Branch prediction

A 16-entry branch target buffer, indexed by PC bits 5 to 2, stores each branch's target address and a 2-bit state. A new branch is predicted "not taken"; after that, the processor expects the branch to do what it did last time.

With only 16 entries, two branches can end up sharing one. The ID stage therefore checks both the predicted direction and the predicted address, and fetches again from the correct address if either is wrong.

Branches are compared in the ID stage instead of EX. This cuts the cost of a wrong prediction from two cycles to one.

## Run it

Install [Icarus Verilog](https://steveicarus.github.io/iverilog/) (`sudo apt install iverilog` on Ubuntu). The project runs on versions 12 and 13.

```bash
git clone https://github.com/Kowshikh-10/RISC-V-Processor.git
cd RISC-V-Processor/PIPE

iverilog -o pipe_sim pipe_tb.v && vvp pipe_sim    # pipelined processor
iverilog -o seq_sim seq_tb.v && vvp seq_sim       # single-cycle processor
```

Both run the program in `instructions.txt` and write the final registers to `register_file.txt`. The pipeline prints what each cycle fetches and writes back, and ends with:

```text
Pipeline execution complete at cycle 20
Total cycles: 20
```

The warning "Not enough words in the file" is harmless: the program is shorter than the instruction memory.

### The demo program

| Instruction | Result |
|---|---|
| `addi x2, x0, 5` and `addi x3, x0, 10` | x2 = 5, x3 = 10 |
| `add x1, x2, x3` | x1 = 15 |
| `sub x2, x2, x3` | x2 = −5 |
| `and x4, x3, x3` and `and x5, x3, x4` | x4 = 10, x5 = 10 |
| `or x6, x2, x4` and `or x7, x2, x3` | x6 = −5, x7 = −5 |
| `sd` / `ld` pairs | x10 = 15, x11 = −5 |
| `beq x4, x5, 8` | Taken; skips an endless loop |
| `add x13, x1, x10` | x13 = 30 |

### Run your own program

Put the machine code in `instructions.txt`, one byte per line in hex, with the most significant byte first. For example, `addi x2, x0, 5` is `0x00500113`:

```text
00
50
01
13
```

End the program with four `add x0, x0, x0` instructions (`0x00000033`) so that the last results reach the register file before the simulation stops.

### Test single modules

```bash
iverilog -o alu_sim ALU_tb.v && vvp alu_sim
```

The ALU, adder, multiplexer and data memory testbenches print `PASS` for each check. The others print values to compare by eye.

## Folders

| Path | Contents |
|---|---|
| `PIPE/pipe.v` | The pipelined processor, all modules in one file |
| `PIPE/seq.v` | The single-cycle processor, all modules in one file |
| `PIPE/*_tb.v` | Testbenches for both processors and for single modules |
| Other `PIPE/*.v` files | The modules as separate files. Some are earlier versions; `pipe.v` has the final ones |
| `Seq/` | The earlier single-cycle stage of the project, with a separate file and testbench for each module |
| `Report_NRS_I11_processor.pdf` | Pipeline report: design, hazard tests, Fibonacci test |
| `Sequential_RISC_V_Processor_Design _Report.pdf` | Single-cycle report |

## Team

Course project for Introduction to Processor Architecture, IIIT Hyderabad, Spring 2026 (team NRS, I-11).

| Member | Main work |
|---|---|
| **Regalla Krs Kowshikh Reddy** | Control unit, PC, fetch stage, hazard detection unit, integration, test programs and testbenches |
| Ganipisetty Nischal | Decode stage, register file, execute stage, branch hazard unit, testing |
| Batta Venkata Shashank | Data memory, immediate generator, write-back stage, forwarding unit, report |

## Known limits

- The processors run the eight instructions above, plus `andi` and `ori`. There are no interrupts or exceptions.
- The instruction memory holds 4 KB and the data memory 1 KB. A load from outside the data memory returns 0, and a store outside it is ignored.

## References

1. D. A. Patterson and J. L. Hennessy, *Computer Organization and Design, RISC-V Edition*.
2. S. L. Harris and D. Harris, *Digital Design and Computer Architecture, RISC-V Edition*.
