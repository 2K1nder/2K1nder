![Bekzat Kairbulatov · Industrial automation and control · KBTU](assets/industrial.svg)

I study **Automation and Control** at Kazakh-British Technical University. I write PLC programs, design operator screens and use recorded signals to check how a control system responds.

[LinkedIn](https://www.linkedin.com/in/bekzat-kairbulatov-928291393/) · [YouTube](https://www.youtube.com/@Vexryn-1) · [Engineering reports](https://github.com/2K1nder/process-control-projects) · [Structured Text exercises](https://github.com/2K1nder/structured-text-projects)

## Industrial automation

| [Siemens S7-1200 · Water pumping station](https://github.com/2K1nder/s7-1200-pumping-station) | [Modicon M241 · Pump and drive](https://github.com/2K1nder/m241-modbus-pump-control) |
| --- | --- |
| [![WinCC operator screen for two pumps](https://raw.githubusercontent.com/2K1nder/s7-1200-pumping-station/main/docs/hmi.png)](https://github.com/2K1nder/s7-1200-pumping-station/tree/main/plc) | [![Harmony interface for a single pump](https://raw.githubusercontent.com/2K1nder/m241-modbus-pump-control/main/docs/hmi.png)](https://github.com/2K1nder/m241-modbus-pump-control/tree/main/plc) |
| Our team compared PID tuning methods for a two-pump station. In simulation, the selected controller settled in **1.28 s** with zero reported overshoot. | Our team connected the controller, an ATV630 drive and a Harmony panel. We recorded the pressure and drive frequency in MATLAB over **OPC UA**. |
| [SCL blocks](https://github.com/2K1nder/s7-1200-pumping-station/tree/main/plc/blocks) · [Simulink scripts](https://github.com/2K1nder/s7-1200-pumping-station/tree/main/matlab) | [PLCopen XML](https://github.com/2K1nder/m241-modbus-pump-control/tree/main/plc) · [Signal table](https://github.com/2K1nder/m241-modbus-pump-control/blob/main/data/10_Variable_table.csv) |

### A closer look at the M241 run

[![Simulated pressure and setpoint over 51.25 seconds](assets/trend.svg)](https://github.com/2K1nder/m241-modbus-pump-control/blob/main/data/SIS3_MATLAB_OPCUA.csv)

The pump ran in manual mode. With the drive at **35 Hz**, pressure stabilized at **1.53 bar**, below the **2.50 bar** setpoint. [Explore the recorded signals](https://github.com/2K1nder/m241-modbus-pump-control/blob/main/docs/trace.svg)

## Robotics

[**RoArm-M2-S drawing robot**](https://github.com/2K1nder/roarm-drawing-robot) · Python and OpenCV

Our team turned images into pen trajectories. On one test image, tracing the center of thin lines reduced the planned path from **946 mm to 522 mm**. [Watch the arm draw](https://github.com/2K1nder/roarm-drawing-robot#readme) · [Try the offline example](https://github.com/2K1nder/roarm-drawing-robot#reproduce-an-offline-example)

I also explore **cybersecurity** through [SOCQuest](https://github.com/2K1nder/SOCQuest) and [Flow Watch](https://github.com/2K1nder/ml-ids).
