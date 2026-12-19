[![Bekzat Kairbulatov · Automation and Control at KBTU · Pressure trend from a simulated M241 pump run](assets/m241-pressure.svg)](https://github.com/2K1nder/m241-modbus-pump-control/blob/main/data/SIS3_MATLAB_OPCUA.csv)

I study **Automation and Control** at Kazakh-British Technical University. I write PLC logic, model how pumps respond to changing demand and build tools for reviewing network alerts.

[LinkedIn](https://www.linkedin.com/in/bekzat-kairbulatov-928291393/) · [YouTube](https://www.youtube.com/@Vexryn-1) · [TryHackMe](https://tryhackme.com/p/Bekzat322)

## Industrial automation

| [Siemens S7-1200 · Water pumping station](https://github.com/2K1nder/s7-1200-pumping-station) | [Modicon M241 · Pump control](https://github.com/2K1nder/m241-modbus-pump-control) |
| --- | --- |
| [![WinCC operator screen for two pumps](https://raw.githubusercontent.com/2K1nder/s7-1200-pumping-station/main/docs/hmi.png)](https://github.com/2K1nder/s7-1200-pumping-station/tree/main/plc) | [![Harmony operator screen for the Modicon pump](https://raw.githubusercontent.com/2K1nder/m241-modbus-pump-control/main/docs/hmi.png)](https://github.com/2K1nder/m241-modbus-pump-control/tree/main/plc) |
| Our team compared PID tuning methods in MATLAB. The selected controller settled in **1.28 s** with zero reported overshoot in simulation. | Our team connected the PLC, drive and HMI. The graph above shows the first 20 seconds of a **160-sample** OPC UA recording from a simulated manual run. |
| [SCL blocks](https://github.com/2K1nder/s7-1200-pumping-station/tree/main/plc/blocks) · [Simulink scripts](https://github.com/2K1nder/s7-1200-pumping-station/tree/main/matlab) | [PLCopen XML](https://github.com/2K1nder/m241-modbus-pump-control/tree/main/plc) · [Full trace](https://github.com/2K1nder/m241-modbus-pump-control/blob/main/docs/trace.svg) |

[Structured Text exercises](https://github.com/2K1nder/structured-text-projects) · [Process control reports](https://github.com/2K1nder/process-control-projects)

## Robotics

### [RoArm-M2-S drawing robot](https://github.com/2K1nder/roarm-drawing-robot)

Our KBTU team used Python and OpenCV to turn images into pen strokes. On one test image, tracing the centre of thin lines reduced the planned path from **946 mm to 522 mm**. We then measured how the drawing changed as the arm moved across the paper.

[Watch the arm draw](https://github.com/2K1nder/roarm-drawing-robot#readme) · [Run the offline example](https://github.com/2K1nder/roarm-drawing-robot#reproduce-an-offline-example)

## Network security and privacy

### [Flow Watch](https://github.com/2K1nder/ml-ids)

How many alerts would an analyst need to review? In my grouped CIC-IDS2017 evaluation, the Random Forest detected **394 of 407** web attacks. It also classified 749 benign flows and one port scan as web attacks. That gave this class **96.81% recall** and **34.44% precision**. My next measurement is false alerts per hour in an independently labeled lab.

[![Flow Watch dashboard with selected CIC-IDS2017 demo records](https://raw.githubusercontent.com/2K1nder/ml-ids/main/docs/dashboard-demo.png)](https://github.com/2K1nder/ml-ids)

[Evaluation](https://github.com/2K1nder/ml-ids/blob/main/docs/evaluation.md) · [Decision explanation](https://github.com/2K1nder/ml-ids/blob/main/docs/explanation.png) · [Model selection](https://github.com/2K1nder/ml-ids/blob/main/docs/validation.md) · [CI](https://github.com/2K1nder/ml-ids/actions)

### [MetadataCleaner](https://github.com/2K1nder/MetadataCleaner)

I built a local tool to inspect and remove metadata from photos, video, audio and documents. Try the sample photo to see its location on an offline map, then remove the GPS tags while keeping the camera details.

[Open the web app](https://2k1nder.github.io/MetadataCleaner/) · [Desktop downloads](https://github.com/2K1nder/MetadataCleaner/releases/latest) · [CLI examples](https://github.com/2K1nder/MetadataCleaner#cli)
