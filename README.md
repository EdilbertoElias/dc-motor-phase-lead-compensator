# Phase-Lead Compensator for a DC Motor (MATLAB/Simulink)

Final project of the Analog Control Lab, Electrical Engineering, Federal University of Campina Grande (UFCG). Code comments are in Portuguese.

The script starts from the state-space model of a DC motor (inputs: armature voltage and load torque; states: armature current and speed) and:

1. computes the four transfer functions of the model with `ss2tf`;
2. draws their Bode diagrams and gain and phase margins;
3. computes the static error constants (Kp, Kv, Ka) and the steady-state error of each one;
4. designs a phase-lead compensator for the voltage-to-speed transfer function, with a gain chosen for a 5 % steady-state error and a target phase margin of 50°;
5. checks the open loop with the compensator in Bode and compares the step responses with and without it.

## Files

- `Projeto_Analise_de_Frequencia_CODE.m`: analysis and compensator design
- `Projeto_Analise_de_Frequencia_SIMULINK.slx`: Simulink model used in the project

Author: Edilberto Elias Xavier Junior
