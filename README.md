# Verilog Shift Register Designs

Implementation and simulation of the four fundamental shift register architectures using Verilog HDL, developed and verified in **Xilinx Vivado** via behavioral simulation and waveform analysis.

---

## Register Types at a Glance

| Type | Full Name | Input | Output | Latency | Typical Use |
|------|-----------|-------|--------|---------|-------------|
| **SISO** | Serial In Serial Out | Serial | Serial | 4 cycles | Delay lines, pipelines |
| **SIPO** | Serial In Parallel Out | Serial | Parallel | 4 cycles | UART receive (serial → data bus) |
| **PISO** | Parallel In Serial Out | Parallel | Serial | 1 load + 4 shift | UART transmit (data bus → serial) |
| **PIPO** | Parallel In Parallel Out | Parallel | Parallel | 1 cycle | Registers, data buffers |

---

## 1. SISO — Serial In Serial Out

Bits enter one at a time and exit one at a time after passing through all four stages. There is an inherent **4-cycle delay** between input and output.

### Verilog

```verilog
module siso(
    input clk,
    input reset,
    input serial_in,
    output serial_out
);

reg [3:0] shift_reg;

always @(posedge clk or posedge reset)
begin
    if (reset)
        shift_reg <= 4'b0000;
    else
        shift_reg <= {shift_reg[2:0], serial_in};
end

assign serial_out = shift_reg[3];

endmodule
```

### Testbench

```verilog
`timescale 1ns / 1ps

module siso_tb;

reg clk, reset, serial_in;
wire serial_out;

siso uut(
    .clk(clk), .reset(reset),
    .serial_in(serial_in),
    .serial_out(serial_out)
);

always #5 clk = ~clk;

initial begin
    clk = 0; reset = 1; serial_in = 0;
    #10; reset = 0;
    serial_in = 1; #10;
    serial_in = 0; #10;
    serial_in = 1; #10;
    serial_in = 1; #10;
    #40; $finish;
end

endmodule
```

### Register State Trace

Input sequence: `1 → 0 → 1 → 1`

| Cycle | serial_in | shift_reg | serial_out |
|-------|-----------|-----------|------------|
| 0 | — | `0000` | `0` |
| 1 | `1` | `0001` | `0` |
| 2 | `0` | `0010` | `0` |
| 3 | `1` | `0101` | `0` |
| 4 | `1` | `1011` | `1` ← first input bit emerges |

### Waveform

![SISO Waveform](siso/waveform.png)

---

## 2. SIPO — Serial In Parallel Out

Bits are clocked in serially. After 4 cycles the complete word is available simultaneously on all four output lines.

### Verilog

```verilog
module sipo(
    input clk,
    input reset,
    input serial_in,
    output reg [3:0] parallel_out
);

always @(posedge clk or posedge reset)
begin
    if (reset)
        parallel_out <= 4'b0000;
    else
        parallel_out <= {parallel_out[2:0], serial_in};
end

endmodule
```

### Testbench

```verilog
`timescale 1ns / 1ps

module sipo_tb;

reg clk, reset, serial_in;
wire [3:0] parallel_out;

sipo uut(
    .clk(clk), .reset(reset),
    .serial_in(serial_in),
    .parallel_out(parallel_out)
);

always #5 clk = ~clk;

initial begin
    clk = 0; reset = 1; serial_in = 0;
    #10; reset = 0;
    serial_in = 1; #10;
    serial_in = 0; #10;
    serial_in = 1; #10;
    serial_in = 1; #10;
    #20; $finish;
end

endmodule
```

### Register State Trace

Input sequence: `1 → 0 → 1 → 1`

| Cycle | serial_in | parallel_out (hex) | parallel_out (bin) |
|-------|-----------|-------------------|-------------------|
| 0 | — | `0x0` | `0000` |
| 1 | `1` | `0x1` | `0001` |
| 2 | `0` | `0x2` | `0010` |
| 3 | `1` | `0x5` | `0101` |
| 4 | `1` | `0xB` | `1011` ← full word ready |

### Waveform

![SIPO Waveform](sipo/waveform.png)

---

## 3. PISO — Parallel In Serial Out

A full 4-bit word is loaded in one cycle when `load = 1`. With `load = 0`, the register shifts left on each clock edge and outputs one bit per cycle from MSB to LSB.

### Verilog

```verilog
module piso(
    input clk,
    input reset,
    input load,
    input [3:0] parallel_in,
    output reg serial_out
);

reg [3:0] shift_reg;

always @(posedge clk or posedge reset)
begin
    if (reset)
        shift_reg <= 4'b0000;
    else if (load)
        shift_reg <= parallel_in;
    else
        shift_reg <= {shift_reg[2:0], 1'b0};
end

always @(*)
    serial_out = shift_reg[3];

endmodule
```

### Testbench

```verilog
`timescale 1ns / 1ps

module piso_tb;

reg clk, reset, load;
reg [3:0] parallel_in;
wire serial_out;

piso uut(
    .clk(clk), .reset(reset),
    .load(load),
    .parallel_in(parallel_in),
    .serial_out(serial_out)
);

always #5 clk = ~clk;

initial begin
    clk = 0; reset = 1; load = 0;
    parallel_in = 4'b0000;
    #10; reset = 0;
    load = 1; parallel_in = 4'b1011; #10;  // load
    load = 0;                               // start shifting
    #50; $finish;
end

endmodule
```

### Register State Trace

Parallel input loaded: `1011`

| Cycle | load | shift_reg | serial_out |
|-------|------|-----------|------------|
| 0 | `1` | `1011` | `1` ← MSB |
| 1 | `0` | `0110` | `0` |
| 2 | `0` | `1100` | `1` |
| 3 | `0` | `1000` | `1` ← LSB |

Output sequence: `1 → 0 → 1 → 1`

### Waveform

![PISO Waveform](piso/waveform.png)

---

## 4. PIPO — Parallel In Parallel Out

All four input bits are captured and appear on the output lines simultaneously on the very next positive clock edge. No serial shifting occurs.

### Verilog

```verilog
module pipo(
    input clk,
    input reset,
    input [3:0] parallel_in,
    output reg [3:0] parallel_out
);

always @(posedge clk or posedge reset)
begin
    if (reset)
        parallel_out <= 4'b0000;
    else
        parallel_out <= parallel_in;
end

endmodule
```

### Testbench

```verilog
`timescale 1ns / 1ps

module pipo_tb;

reg clk, reset;
reg [3:0] parallel_in;
wire [3:0] parallel_out;

pipo uut(
    .clk(clk), .reset(reset),
    .parallel_in(parallel_in),
    .parallel_out(parallel_out)
);

always #5 clk = ~clk;

initial begin
    clk = 0; reset = 1;
    parallel_in = 4'b0000;
    #10; reset = 0;
    parallel_in = 4'b1011; #10;  // 0xB
    parallel_in = 4'b1100; #10;  // 0xC
    parallel_in = 4'b0110; #10;  // 0x6
    parallel_in = 4'b1111; #10;  // 0xF
    $finish;
end

endmodule
```

### Register State Trace

| Cycle | parallel_in (hex) | parallel_out (hex) | Note |
|-------|------------------|--------------------|------|
| 0 | `0x0` | `0x0` | reset |
| 1 | `0xB` | `0xB` | transferred in 1 cycle |
| 2 | `0xC` | `0xC` | |
| 3 | `0x6` | `0x6` | |
| 4 | `0xF` | `0xF` | |

### Waveform

![PIPO Waveform](pipo/waveform.png)

---

## Applications

- **UART / SPI communication** — SIPO for receive path, PISO for transmit path
- **Data storage and buffering** — PIPO as a general-purpose register
- **Pipeline delay lines** — SISO introduces a fixed, predictable delay
- **FPGA and embedded design** — all four types are building blocks in larger digital systems

---

## Tools

- **HDL:** Verilog
- **Simulator:** Xilinx Vivado (behavioral simulation)
- **Verification:** Waveform analysis via Vivado's integrated logic analyzer
