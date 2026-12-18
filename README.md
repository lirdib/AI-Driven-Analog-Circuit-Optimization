# AI-Driven-Analog-Circuit-Optimization

## Overview

This project explores the use of Artificial Intelligence and
Reinforcement Learning (RL) to automate the design and optimization
of analog integrated circuits.

Developed as part of a Computer-Aided Design (CAD) project at
KU Leuven, it focuses on optimizing a two-stage operational
amplifier using circuit simulations and machine learning.

The objective is to find circuit configurations that satisfy
performance requirements while minimizing power consumption
and silicon area.

## Technologies Used

- Python
- NGSpice
- PyTorch
- Reinforcement Learning
- Twin Delayed DDPG (TD3)
- Soft Actor-Critic (SAC)
- Model Context Protocol (MCP)
- Matplotlib
- NumPy and SciPy

## Project Structure

The repository is organized into three main directories:

### CAD
Contains the analog circuit design and optimization environment,
including NGSpice simulations and reinforcement learning components.

### LLM Workflow
Contains the workflow for integrating Large Language Models (LLMs)
with the CAD environment using the Model Context Protocol (MCP).

### Solutions
Contains implementations and solutions developed throughout
the project.

## Main Features

### 1. Circuit Simulation

NGSpice is used to simulate a two-stage operational amplifier.

Python scripts extract important circuit characteristics,
including:

- DC Gain
- Unity-Gain Bandwidth (UGBW)
- Phase Margin
- Power Consumption
- Circuit Area

### 2. Reinforcement Learning Optimization

Reinforcement learning algorithms are used to explore different
transistor configurations and improve circuit performance.

The project investigates:

- TD3 (Twin Delayed Deep Deterministic Policy Gradient)
- SAC (Soft Actor-Critic)

The algorithms are evaluated based on their ability to optimize
circuit performance while satisfying design constraints.

### 3. Multi-Objective Optimization

The project investigates trade-offs between circuit area and
current consumption.

Pareto-front analysis is used to identify circuit configurations
that provide favorable compromises between competing objectives.

### 4. LLM Integration

An MCP server enables interaction between an AI assistant
and the CAD environment.

This integration supports workflows such as:

- Running circuit simulations
- Executing optimization tasks
- Monitoring training progress
- Retrieving and analyzing simulation results

## Optimization Workflow

1. Initialize the circuit parameters.
2. Generate an updated NGSpice netlist.
3. Simulate the circuit using NGSpice.
4. Extract circuit performance metrics.
5. Evaluate the design against the required specifications.
6. Update transistor parameters using reinforcement learning.
7. Repeat the process to improve circuit performance.

## Project Objectives

- Automate analog circuit optimization.
- Apply reinforcement learning to transistor sizing.
- Compare TD3 and SAC optimization approaches.
- Investigate current-area trade-offs.
- Integrate LLM-based tools into circuit design workflows.

## Academic Context

Developed as part of a Computer-Aided Design project
at KU Leuven.

The repository contains coursework implementations,
experiments, and supporting development tools.
