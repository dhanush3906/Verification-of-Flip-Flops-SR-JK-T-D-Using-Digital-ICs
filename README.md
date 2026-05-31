# Verification-of-Flip-Flops-SR-JK-T-D-Using-Digital-ICs
## Aim

To design, simulate, and verify the operation of SR, JK, T, and D Flip-Flops using Verilog HDL.

## Apparatus Required
Computer/Laptop
Verilog HDL Simulator (ModelSim/Vivado/Quartus Prime/JDoodle)
Verilog HDL Software
Digital ICs (for hardware verification)
Windows/Linux Operating System
## Theory
SR Flip-Flop

The SR (Set-Reset) Flip-Flop has two inputs: S (Set) and R (Reset).

S=1, R=0 → Set (Q=1)
S=0, R=1 → Reset (Q=0)
S=0, R=0 → No Change
S=1, R=1 → Invalid State
JK Flip-Flop

The JK Flip-Flop eliminates the invalid state of SR Flip-Flop.

J=0, K=0 → No Change
J=0, K=1 → Reset
J=1, K=0 → Set
J=1, K=1 → Toggle
T Flip-Flop

The T (Toggle) Flip-Flop changes state whenever T=1.

T=0 → No Change
T=1 → Toggle
D Flip-Flop

The D (Data) Flip-Flop transfers the input D to output Q on the clock edge.

Q = D
## Program
```
module flipflops;

reg S,R,J,K,T,D,clk;
reg Q_SR,Q_JK,Q_T,Q_D;

initial begin
    clk = 0;
    forever #5 clk = ~clk;
end

// SR Flip-Flop
always @(posedge clk)
begin
    case({S,R})
        2'b00: Q_SR <= Q_SR;
        2'b01: Q_SR <= 0;
        2'b10: Q_SR <= 1;
        2'b11: Q_SR <= 1'bx;
    endcase
end

// JK Flip-Flop
always @(posedge clk)
begin
    case({J,K})
        2'b00: Q_JK <= Q_JK;
        2'b01: Q_JK <= 0;
        2'b10: Q_JK <= 1;
        2'b11: Q_JK <= ~Q_JK;
    endcase
end

// T Flip-Flop
always @(posedge clk)
begin
    if(T)
        Q_T <= ~Q_T;
    else
        Q_T <= Q_T;
end

// D Flip-Flop
always @(posedge clk)
begin
    Q_D <= D;
end

initial
begin

Q_SR=0; Q_JK=0; Q_T=0; Q_D=0;

$display("Verification of Flip-Flops");

S=1; R=0;
J=1; K=0;
T=1;
D=1;

#10;

$display("SR Flip-Flop : Q = %b",Q_SR);
$display("JK Flip-Flop : Q = %b",Q_JK);
$display("T Flip-Flop  : Q = %b",Q_T);
$display("D Flip-Flop  : Q = %b",Q_D);

#10;
$finish;

end

endmodule
```
## Output
<img width="540" height="237" alt="image" src="https://github.com/user-attachments/assets/645caf9a-d495-4df3-b7ec-d3e838c0f179" />

## Result

Thus, the SR, JK, T, and D Flip-Flops were designed, simulated, and verified successfully using Verilog HDL. The outputs obtained matched the expected behavior of each flip-flop.
