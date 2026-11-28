Interactive CPU Pipeline & Cache Mapping Visualizer
An interactive web-based educational simulator designed to visualize the 5-Stage RISC CPU Pipeline with hazard handling and Cache Address Mapping Schemes (Direct-Mapped, N-Way Set Associative, and Fully Associative). Built as a submission for Cabaran Simulator FTSM.

1. Project Overview
Computer architecture concepts like instruction pipelining and cache memory hierarchies are often abstract and difficult to grasp from static textbook diagrams. The CPU Pipeline & Cache Mapping Visualizer bridges this gap by offering a dynamic, zero-dependency visual workbench where students can observe clock-cycle-by-clock-cycle instruction flow and memory address decomposition in real-time.
Key Learning Objectives

Instruction Pipeline Execution: Observe how instructions move through the classic 5-stage RISC datapath (IF, ID, EX, MEM, WB).
Pipeline Hazards & Resolution: Analyze Data Hazards (Read-After-Write) and Control Hazards, and compare resolution mechanisms: ALU result forwarding vs. stall cycle insertion (bubbles).
Cache Bit Decomposition: Calculate exact Tag, Index, and Offset bit widths from total physical memory address size, cache capacity, and block size.
Cache Associativity Comparisons: Simulate memory reads across Direct-Mapped, N-Way Set Associative, and Fully Associative cache topologies to visualize hits, misses, and tag matching.


2. Interactive Modules & Features
Module A: 5-Stage RISC CPU Pipeline Visualizer
The pipeline module provides a step-by-step animation of instruction execution through the datapath.

5-Stage Visualization:

IF (Instruction Fetch): Fetches the instruction from memory and updates the Program Counter.
ID (Instruction Decode): Reads source registers and decodes the opcode.
EX (Execute): Performs ALU operations or calculates memory addresses.
MEM (Memory Access): Performs data memory read/write operations.
WB (Write Back): Writes the result back to the register file.


Hazard Handling & Detection:

RAW (Read-After-Write) Hazards: Automatically identifies dependent register reads following uncommitted writes.
Load-Use Interlocks: Detects memory load dependencies that require stall cycles even with forwarding enabled.


Mitigation Toggles:

Forwarding Unit (Bypass): Routes ALU results directly from EX/MEM or MEM/WB pipeline registers to EX stage inputs.
Stall Insertion: Injects NOP bubbles into the pipeline when forwarding is disabled or when resolving load-use hazards.


Clock Cycle Matrix: Displays a dynamically updated timeline table tracking instruction positions per clock cycle ($C_1, C_2, \dots, C_n$).

Module B: Cache Address Mapping Calculator & Access Simulator
The cache module allows users to configure cache geometry and observe how physical memory addresses are routed into cache lines.

Supported Cache Mapping Schemes:

Direct-Mapped Cache: 1 line per set. Simple indexing with a single comparator per lookup.
N-Way Set Associative Cache: N lines per set (2-way, 4-way, 8-way). Parallel tag comparisons within a set to mitigate conflict misses.
Fully Associative Cache: 1 set containing all cache lines. Maximum flexibility with zero index bits; requires parallel search across all tags.


Address Bit Calculator:
Dynamic recalculation of address fields based on user-defined system parameters:

Address Space Size (bits, e.g., 16-bit or 32-bit)
Cache Size (Bytes or KB)
Block/Line Size (Bytes)
Set Associativity (N-way)


Live Memory Access Simulator:

Input custom hexadecimal or binary memory addresses (e.g., 0x1A4F).
Instant visual breakdown showing extracted Tag, Index, and Offset bit ranges.
Live cache table highlighting matching sets, line valid bits, tag comparisons, and Cache Hit / Cache Miss outcomes.




3. Architecture & Bit Allocation Formulas
The simulator enforces strict architectural bit partitioning for memory address structures.
Bit Width Formulations


Offset Bits ($b$):
$$ext{Offset Bits} = \log_2(	ext{Block Size in Bytes})$$


Total Cache Lines ($L$):
$$L = rac{	ext{Cache Capacity in Bytes}}{	ext{Block Size in Bytes}}$$


Number of Sets ($S$):
$$S = rac{L}{N} = rac{	ext{Cache Capacity}}{	ext{Block Size} 	imes N}$$
(Where $N = 1$ for Direct-Mapped, $N = L$ for Fully Associative, and $N$ is the set size for $N$-Way Set Associative).


Index Bits ($i$):
$$ext{Index Bits} = \log_2(S)$$
(Note: For Fully Associative caches, $S = 1$, so $	ext{Index Bits} = 0$).


Tag Bits ($t$):
$$ext{Tag Bits} = 	ext{Total Address Bits} - (	ext{Index Bits} + 	ext{Offset Bits})$$



4. Quickstart & Local Installation
This project is built using vanilla HTML5, CSS3, and JavaScript, requiring no external frameworks, dependencies, or build tools.
Running Locally

Clone the repository:
git clone https://github.com/<your-username>/cpu-pipeline-cache-visualizer.git
Navigate into the directory:
cd cpu-pipeline-cache-visualizer
Open index.html in any web browser.


6. Cabaran Simulator FTSM Deliverables Checklist
Deliverable ItemStatusDetails / LocationGitHub Pages LinkReadyHosted live web simulator URLGitHub Repository LinkReadySource code repositoryDemo Video (2-3 mins)PlannedWalkthrough of pipeline hazards & cache address mappingDocumentation (README.md)IncludedComplete system overview and mathematical formulas


7. License
This project is released under the MIT License.
