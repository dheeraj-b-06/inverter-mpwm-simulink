# Half-Bridge and Full-Bridge Inverter using Multi-Pulse PWM

A MATLAB/Simulink simulation of two single-phase inverters, a half-bridge and a full-bridge, that turn a DC supply into an AC output and drive a resistor-inductor (RL) load.

## What is an inverter?
An inverter changes DC (like a battery) into AC (like a wall socket). It does this by switching transistors on and off very quickly in a controlled pattern.

## What this project does
- Builds a **half-bridge** inverter and a **full-bridge** inverter in Simulink, using MOSFETs as switches.
- Controls the switches with **multi-pulse PWM**: instead of one wide pulse per half-cycle, the output is made of many narrow pulses. A slow reference signal sets the output frequency, and a fast triangle wave (the carrier) decides how many pulses appear.
- Looks at the output voltage and current waveforms to see how each inverter behaves.

## Why many pulses?
Using several pulses per half-cycle reduces unwanted harmonics (the extra frequencies that distort the output). The remaining harmonics sit at higher frequencies, so a smaller and cheaper filter can remove them.

## Setup used
| Item | Value |
|---|---|
| DC supply | 2 V (half-bridge), 4 V (full-bridge) |
| Carrier (triangle) frequency | 20 kHz |
| Output frequency | about 3.33 Hz (0.3 s period) |
| Pulses per half-cycle | 3000 |
| Load | 2 Ω resistor + 0.05 H inductor |
| Switches | Ideal MOSFETs with diodes |

## Results
The simulation produced the expected pulsed voltage waveforms and smooth load currents for both inverters. The measured RMS output voltages were about 2.79 V and 1.41 V. Full results and waveform plots are in the project report.

## Files
- `23JE0253_Project_8.slx`: the Simulink model
- `23JE0253_Project.pdf`: the project report with theory, circuit diagrams, and waveforms

## Author
Budthula Dheeraj, B.Tech Electrical Engineering, IIT (ISM) Dhanbad
