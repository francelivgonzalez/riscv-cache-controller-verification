# RISC-V Cache Controller & Agentic AI Verification

> RISC-V write-back data cache controller with SystemVerilog RTL verification and a locally deployed, retrieval-augmented AI agent for simulation failure analysis and fault diagnosis.

**Status:** Planned  
**Timeline:** December 2026 to May 2027  
**Hardware Target:** Digilent Cora Z7-07S

## Project Overview

This project consists of two interconnected components:

- A SystemVerilog write-back data cache controller for a RISC-V-style load/store interface.
- A locally deployed AI agent that analyzes RTL simulation failures and identifies potential root causes using design specifications, source code, and simulation results.

The cache controller will serve as an experimental platform for evaluating AI-assisted hardware verification.

## Cache Controller Design

A write-back cache was selected because it introduces verification challenges involving dirty-bit management, memory backpressure, cache eviction, and finite state machine transitions.

### Proposed Specifications

| Parameter | Specification |
|---|---|
| Architecture | RISC-V RV32-style interface |
| Cache capacity | 4 KiB |
| Cache line size | 16 bytes |
| Associativity | Direct-mapped |
| Write policy | Write-back |
| Allocation policy | Write-allocate |
| Address width | 32 bits |
| Cache lines | 256 |

Specifications are subject to change during development.

### Verification Scenarios

- Dirty and clean cache evictions.
- Byte, halfword, and word stores.
- Variable memory stalls.
- Processor requests arriving while the cache is busy.
- Write-back address and data integrity.
- FSM transitions and reset behavior.

### Initial Test

1. Store `0xDEADBEEF` at address A.
2. Access a conflicting address to force eviction.
3. Stall memory for seven clock cycles.
4. Verify the accepted write-back address and data.
5. Read address A and confirm data integrity.

The same test will be performed without memory stalls to compare behavior.

## Agentic AI Verification

The AI agent will use retrieval-augmented generation (RAG) and simulation tools to investigate functional RTL failures.

The system will run locally to avoid dependence on external LLM APIs and explore the feasibility of AI-assisted debugging in environments containing proprietary hardware designs.

### Agent Workflow

1. Identify a failed simulation or assertion.
2. Retrieve relevant RTL code and design documentation.
3. Analyze simulation logs and signal behavior.
4. Identify potential root causes.
5. Run additional verification tests when necessary.
6. Recommend a correction or debugging procedure.

### Evaluation

Controlled defects will be introduced into the RTL to compare four configurations:

| Configuration | Approach |
|---|---|
| Baseline 1 | Local LLM |
| Baseline 2 | Local LLM + RAG |
| Experiment 1 | Local LLM + simulation tools |
| Experiment 2 | RAG + tool-enabled AI agent |

Performance will be measured using root cause identification accuracy, fault localization accuracy, diagnostic execution time, and computational resource usage.

## Technology Stack

**Hardware and Verification**
- SystemVerilog
- SystemVerilog Assertions
- Verilator
- cocotb
- GTKWave
- AMD Vivado
- Digilent Cora Z7-07S

**Artificial Intelligence**
- Python
- LangChain
- LangGraph
- Ollama
- Local LLM
- Sentence Transformers
- FAISS
- LangSmith (optional)

**Software Infrastructure**
- Git / GitHub
- Linux
- Docker
- pytest

## Development Timeline

| Month | Hardware | Artificial Intelligence |
|---|---|---|
| December | Research and architecture | Research and problem definition |
| January | HDL and RTL fundamentals | Local LLM experimentation |
| February | Cache controller implementation | RAG development |
| March | Verification and fault injection | Agent and simulation integration |
| April | Regression testing and synthesis | Experimental evaluation |
| May | FPGA validation | Final integration and documentation |

## Repository Structure

- `rtl/`: Cache controller and supporting modules.
- `tb/`: Testbench, memory model, and scoreboard.
- `sva/`: SystemVerilog Assertions.
- `tests/`: Verification scenarios.
- `fault_injection/`: Controlled RTL defects.
- `ai_agent/`: Agent architecture, retrieval, and tools.
- `evaluation/`: AI experiments and performance metrics.
- `vivado/`: FPGA scripts and constraints.
- `docs/`: Design specifications and documentation.
- `results/`: Waveforms, test results, and experimental findings.

## Expected Deliverables

- Functional SystemVerilog write-back cache controller.
- Reproducible RTL verification framework.
- FPGA demonstration on the Cora Z7.
- Locally deployed AI debugging agent.
- Comparative evaluation of AI debugging approaches.
- Documented experimental results and limitations.

## Research Question

Can a locally deployed, retrieval-augmented AI agent improve RTL fault localization and root cause identification through access to hardware specifications and simulation evidence?
