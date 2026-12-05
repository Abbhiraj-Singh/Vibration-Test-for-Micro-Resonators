# Automated Dynamic Characterization System for Micro-Cantilever Resonators

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Signal Processing](https://img.shields.io/badge/Signal%20Processing-SciPy%20%7C%20NumPy-013243?logo=numpy&logoColor=white)
![Metrology](https://img.shields.io/badge/Metrology-Laser%20Displacement%20%26%20Piezo-2ea44f)
![Scope](https://img.shields.io/badge/Repository-System%20Architecture%20%26%20Methodology-blue)

An end-to-end electromechanical testbench and automated Python signal-processing pipeline designed to characterize the transient step response, resonant frequency, and internal damping of thin-film and cantilever micro-resonators.

---

## System Architecture

The testbench integrates precision piezoelectric excitation, non-contact optical displacement metrology, and synchronized multi-channel data acquisition to capture sub-micron dynamic oscillations without mechanical loading of the specimen.

```text
┌─────────────────────┐      ┌──────────────────────┐      ┌─────────────────────────┐
│  Function Generator │─────▶│   Piezo Controller   │─────▶│  Piezoactuator & Jig    │
│  (Square-Wave Step) │      │    & Servo Drive     │      │ (Controlled Clamping)   │
└─────────────────────┘      └──────────────────────┘      └────────────┬────────────┘
                                                                        │ Mechanical
                                                                        ▼ Excitation
┌─────────────────────┐      ┌──────────────────────┐      ┌─────────────────────────┐
│  Python Analysis    │◀─────│  Multi-Channel DAQ   │◀─────│ Laser Displacement      │
│  Pipeline (2 kHz)   │      │ (Voltage & Position) │      │ Sensor (Non-Contact)    │
└─────────────────────┘      └──────────────────────┘      └─────────────────────────┘
```

---

## Hardware & Mechanical Fixture Engineering

* **Controlled Impulse & Step Excitation:** A piezoelectric actuator driven by a precision servo amplifier delivers repeatable step-up and step-down square-wave excitation pulses across multi-cycle test sequences.
* **Non-Contact Optical Metrology:** A high-resolution laser displacement sensor (Keyence LC-2420) mounted on a multi-axis micrometer stage tracks tip deflection at a an adjustable sampling frequency (50 kHz maximum). Specimens are prepared with a ~100 nm sputtered reflective metallic target pad to maximize optical signal-to-noise ratio (SNR) without altering specimen stiffness.
* **Boundary-Condition & Noise Isolation:** Clamping compliance and fixture micro-slip strongly distort measured damping ratios in low-stiffness resonators. Through iterative mechanical root-cause testing, parasitic frame resonances and high-frequency measurement noise were eliminated by combining rigid adhesive mounting, polyimide (Kapton) interface isolation, and a mechanical preload washer between the clamping fastener and actuator housing.

---

## Automated Signal Processing & Feature Extraction Pipeline

Raw time-series logs (synchronized command voltage $V_{\text{cmd}}(t)$ and tip displacement $x(t)$) are processed automatically in Python to extract both forced transient metrics and free-vibration decay parameters:

### 1. Automated Cycle Segmentation
* Detects rising edges (**Step-Up / Attack Profile**) and falling edges (**Step-Down / Relax Profile**) from the actuator command voltage channel.
* Applies pre-trigger baseline averaging to remove DC thermal or stage drift prior to each excitation event.

### 2. Transient Step-Response Analysis (Attack Profile)
* **Response Latency ($\Delta t_{\text{resp}}$):** Measures mechanical propagation delay from actuator trigger ($t = 0$) to initial cantilever deflection threshold.
* **Time-to-Peak ($t_p$) & Overshoot Amplitude ($A_{\text{os}}$):** Quantifies transient dynamic stiffness and peak deflection during step-up actuation.

### 3. Free-Vibration Ring-Down Analysis (Relax Profile)
* **Steady-State Offset Removal:** Isolates pure alternating free-decay oscillation around the post-step equilibrium position.
* **Envelope Peak Detection ($1/e$ Window):** Extracts local oscillation maxima within the primary exponential decay window ($A(t) \ge A_0 / e$) to avoid low-amplitude noise floor bias.
* **Log-Linear Regression & Damping Extraction:** Fits a linear regression to $\ln(A_n)$ versus oscillation cycle index $n$ to compute the logarithmic decrement ($\delta$), internal friction / mechanical loss factor ($Q^{-1}$), damped natural frequency ($f_n$), and damping convergence time:

$$Q^{-1} = \tan\delta = \frac{1}{\pi(n - m)} \ln\left(\frac{V_m}{V_n}\right)$$

---

## Modular Software Structure

```text
Vibration-Test-for-Micro-Resonators/
├── acquisition/             # DAQ channel parsing, timestamp alignment, and 2 kHz resampling
├── processing/
│   ├── segmentation.py      # Step-up / step-down edge detection and cycle windowing
│   ├── transient.py         # Baseline correction, response latency, and overshoot extraction
│   └── ringdown.py          # Envelope peak detection and log-linear Q^-1 / frequency regression
├── reporting/
│   ├── plots.py             # Automated cycle overlays, decay envelopes, and regression diagnostics
│   └── stats.py             # Multi-cycle repeatability aggregation (mean, std dev, outlier checks)
└── README.md
```

---

## Repository Scope & Confidentiality Notice

This public repository documents the **instrumentation architecture, mechanical fixture design, and signal-processing methodology** developed for dynamic resonator testing. To respect industrial collaboration confidentiality, raw measurement logs, proprietary specimen specifications, and material characterization datasets are maintained in a private repository.

---

## Author

**Abbhiraj Singh** — Master's Student in Nanomechatronics Engineering, Kyoto University of Advanced Science  
[LinkedIn](https://www.linkedin.com/in/abbhiraj-singh04) | [Email](mailto:abbhiraj04@gmail.com)
