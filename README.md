# 🔷 8-bit ALU Design | Complete RTL to GDSII Flow (VLSI Project)

## 📌 Overview
This project demonstrates a **complete VLSI design flow (RTL → GDSII)** for an **8-bit Arithmetic Logic Unit (ALU)** implementing **16 arithmetic and logic operations**.  

The project is divided into two major parts:
- **Part 1:** RTL Design, Verification, Synthesis, STA, DFT  
- **Part 2:** Physical Design (Floorplanning → Placement → CTS → Routing)

The goal is to analyze and optimize **Power, Performance, and Area (PPA)** using industry-standard CAD tools.

---

## 📂 Repository Structure


---

# 🔹 PART 1: RTL DESIGN & LOGIC IMPLEMENTATION

## 1️⃣ Design Specification
An **8-bit ALU** capable of performing **16 operations** based on a 4-bit select line.

### Inputs
- `in1` : 8-bit input  
- `in2` : 8-bit input  
- `sel` : 4-bit control signal  
- `clk` : clock  
- `rst` : reset  

### Outputs
- `out1` : 8-bit output  
- `out2` : 8-bit output  

---

## 2️⃣ Operations Implemented

### Arithmetic Operations
- Addition  
- Subtraction  
- Multiplication  
- Division  
- Modulo  

### Logical Operations
- AND  
- NAND  
- OR  
- NOR  
- XOR  
- XNOR  

### Additional Operations
- Vector Reversal  
- Parity Check  
- Sign Detection  
- Bitwise Equality  
- Average Calculation  

---

## 3️⃣ RTL Architecture
- Sequential design using **flip-flops**
- Inputs are latched on clock edge
- Operation selected via `sel`
- Outputs updated synchronously

---

## 4️⃣ Functional Verification

### Testbenches
- Developed **3 different testbenches**
- Covered:
  - All operations
  - Edge cases (division by zero, overflow)

### Coverage Results

| Testbench | Block Coverage | Toggle Coverage | Overall Coverage |
|----------|--------------|----------------|----------------|
| TB1 | 96% | 84.8% | 90.4% |
| TB2 | 100% | 96.9% | 98.48% |
| TB3 | 100% | 100% | 100% |

✅ Achieved **100% functional coverage**

---

## 5️⃣ Synthesis

- Tool: **Cadence Genus**
- Technology: **90nm library**
- Strategies:
  - Minimum Area
  - Best Timing
  - Balanced Constraints

### Outputs Generated
- Gate-level netlist  
- Area report  
- Power report  
- Timing report  

---

## 6️⃣ Formal Verification
- Verified **RTL vs Synthesized Netlist**
- Ensured **functional equivalence**

---

## 7️⃣ Static Timing Analysis (STA)
- Analyzed:
  - Setup Slack
  - Hold Slack
- Across different synthesis constraints

---

## 8️⃣ Design for Testability (DFT)
- Scan chain insertion
- Improved fault detection capability

---

# 🔹 PART 2: PHYSICAL DESIGN (RTL → GDSII)

## 🎯 Objective
To implement **physical design flow** and analyze **PPA trade-offs** using real design constraints.

---

## 1️⃣ Pre-Layout Timing Analysis
- Used:
  - **PBA (Path-Based Analysis)**
  - **GBA (Graph-Based Analysis)**

### Initial Results
- Setup Slack ≈ **-5.375 ns**
- Hold Slack ≈ **-0.138 ns**

---

## 2️⃣ Floorplanning & Placement
- Defined core utilization and layout
- Placement optimizes interconnect delay

### Observations
- Improved timing after placement  
- Slight increase in area  

---

## 3️⃣ Clock Tree Synthesis (CTS)
- Inserted buffers to fix timing violations

### Effects
- Hold violations resolved  
- Increased area  
- Reduced clock skew  

---

## 4️⃣ Routing
- Performed detailed routing using metal layers

### Observations
- Improved setup timing  
- Slight power variation  
- Minimal area change  

---

## 5️⃣ PPA (Power, Performance, Area) Analysis

### Area
- Total Cells: **1312**
- Total Area: **~7172 µm²**

### Power
- Components:
  - Leakage Power  
  - Internal Power  
  - Switching Power  

### Timing
- Progressive improvement across design stages

---

## 6️⃣ Effect of Design Parameters

### Slew Impact
- Higher slew → better setup slack  
- Higher slew → worse hold slack  

### Load Impact
- Increased load → increased delay  
- Degraded timing performance  

---

## 7️⃣ Utilization Study

### Case 1: 0.5 Utilization (Large Die)
- Better timing  
- More area  

### Case 2: 0.8 Utilization (Compact Design)
- Higher density  
- Increased congestion  

---

# 🛠️ Tools & Technologies
- Verilog HDL  
- Cadence Genus (Synthesis)  
- Static Timing Analysis Tools  
- Physical Design Tools  
- TCL Scripting  

---

# 📊 Key Learnings
- Complete **RTL to GDSII flow**
- Understanding **PPA trade-offs**
- Handling:
  - Setup/Hold violations  
  - Clock skew  
  - Load & slew effects  
- Real-world exposure to **EDA tools**

---

# 🚀 How to Run

### RTL Simulation

---

# 👨‍💻 Author
**Rajnesh Kumar**  
M.Tech VLSI  

---

# 📌 Conclusion
This project successfully demonstrates a **complete VLSI design flow**, from RTL design to final physical implementation, highlighting real-world challenges in **timing closure, optimization, and chip design**.

---
