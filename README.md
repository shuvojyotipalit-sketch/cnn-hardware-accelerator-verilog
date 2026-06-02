# FPGA-Based CNN Accelerator

Implementation of fundamental CNN inference operations using Verilog HDL and Xilinx Vivado.

## Features

- 3×3 Convolution Module
- ReLU Activation Module
- 2×2 Max Pooling Module
- Top-Level CNN Integration
- Functional Verification using Testbench
- Synthesizable RTL Design

## Architecture

Input Image
    |
    v
3×3 Convolution
    |
    v
ReLU
    |
    v
Max Pooling
    |
    v
Output Feature

## Tools Used

- Verilog HDL
- Xilinx Vivado
- Vivado Simulator

## Project Structure

rtl/
tb/
screenshots/

## Results

Successfully simulated and synthesized CNN processing modules in Vivado.

## Future Improvements

- BRAM-based weight storage
- MNIST image classification
- Fully Connected Layer
- FPGA deployment on hardware board

## Author

Shuvojyoti Palit
