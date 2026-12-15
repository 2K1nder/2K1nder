# Automation, control and network security

I study Automation and Control. I’m interested in how engineers decide which signals need attention, from a tank level reading to a network intrusion alert.

## Projects

| Project | What I work on |
| --- | --- |
| [Flow Watch](https://github.com/2K1nder/ml-ids) | Network flow classification and explainable alerts with Python, Scapy and scikit-learn |
| [Structured Text](https://github.com/2K1nder/structured-text-projects) | PLC programming for industrial automation using IEC 61131-3 Structured Text |
| [Process control](https://github.com/2K1nder/process-control-projects) | Level and pressure control, pumps, valves, sensors and automated sequences |

## Inside Flow Watch

I built a Python application that groups packets into bidirectional flows, classifies each flow with a Random Forest and shows how individual features contributed to a prediction.

**How many alerts would an analyst have to review?** In a grouped offline evaluation on CIC-IDS2017, the model detected 394 of 407 web attacks. It also flagged 749 benign flows and one port scan as web attacks. That gave me 96.81% recall and 34.44% precision for the same class.

I now compare missed attacks and false alerts together. My next step is to measure false alerts per hour in an independently labeled network lab.

[Evaluation](https://github.com/2K1nder/ml-ids/blob/main/docs/evaluation.md) · [Decision explanation](https://github.com/2K1nder/ml-ids/blob/main/docs/explanation.png) · [Model selection](https://github.com/2K1nder/ml-ids/blob/main/docs/validation.md) · [CI](https://github.com/2K1nder/ml-ids/actions)

<a href="https://github.com/2K1nder/ml-ids"><img src="https://raw.githubusercontent.com/2K1nder/ml-ids/main/docs/dashboard-demo.png" width="540" alt="Flow Watch dashboard with selected CIC-IDS2017 demo records"></a>
