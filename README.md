# Thermal Plate: System Identification and PID Control (MATLAB/Simulink)

Final project of the Digital Control Lab at the Federal University of Campina Grande (UFCG). The plant is a thermal plate with two heaters (MV1, MV2) and two temperature sensors (PV1, PV2), so it has four transfer functions: G11, G12, G21 and G22. Code comments and the report are in Portuguese.

## Part 1: identification

`Projeto_01_Identificacao_de_Sistemas.m` loads the measured data (`dados_*.mat`), separates the heating and cooling steps, and fits a first-order-plus-dead-time model (gain, time constant, delay) to each loop with the least-squares routine in `parametrosFOPTD.m`. Each model is simulated with `lsim` against the measured response, the mean squared error is computed for heating and cooling, and the two are averaged into one model per loop.

## Part 2: PID control

PID controllers for G11 and G22 are tuned with the SIMC method. The closed loop runs in `Projeto_Final_Simulink.slx`, and the heating and cooling responses are compared by the integral of absolute error (IAE).

The full code and plots are in `pdf/Projeto_Final.pdf`. The digital control labs of the same course are in [digital-control-labs](https://github.com/EdilbertoElias/digital-control-labs).
