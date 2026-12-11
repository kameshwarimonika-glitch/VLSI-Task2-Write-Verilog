# VLSI Design Internship – Task 2

## Project Title
Digital Controller Using Verilog HDL

## Objective
To design and simulate a digital logic controller using Verilog Hardware Description Language (HDL).

## Design Description
The circuit uses four inputs:
- Reset
- Enable
- Input A
- Input B

It produces one output based on the input conditions.

## Boolean Expression
Y = NOT Reset AND Enable AND Input A AND Input B

## Tools Used
- Verilog HDL
- EDA Playground
- Icarus Verilog Simulator

## Files Included
- Source_Code/design.sv
- Testbench/testbench.sv
- Evidence/ – Simulation screenshots

## Simulation
The testbench checks all 16 possible input combinations.

## EDA Playground Project
https://edaplayground.com/x/VEeU

## Result
The Verilog design was simulated using Icarus Verilog. The output is HIGH only when Reset is LOW and Enable, Input A, and Input B are HIGH.

