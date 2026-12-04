# WearWatch — Predictive Maintenance for CNC Machines.

**Live demo:** https://shadenalsaif-creator.github.io/tool-wear-anomaly-detection/

An interactive demo of an anomaly-detection model that flags a worn cutting tool from CNC machine sensor data. The trained model runs entirely in the browser.

## The problem

A worn tool damages parts before anyone notices. Labelled examples of worn tools are rare, so the model learns only what *normal* machining looks like and flags anything that does not fit.

## Approach

- **Data:** CNC mill tool-wear experiments with 39 sensor signals (motor power, current, position, spindle).
- **Model:** attention-based ConvLSTM autoencoder, trained only on normal machining runs (experiments 1, 2, 3, 5, 11, 17).
- **Scoring:** signals are scaled per feed rate, turned into multi-scale feature images (1 s, 3 s and 6 s windows), and scored by reconstruction error. An experiment is flagged when enough of its sequences pass the threshold.
- **Deployment:** the model is exported to ONNX and runs in the browser with ONNX Runtime Web (WebAssembly).

## Results on 12 unseen experiments

| Group | Outcome |
| --- | --- |
| Worn tools at higher feed rates (15–20) | 4 of 4 flagged |
| Normal runs | 0 false alarms |
| Worn tools at lower feed rates (3–12) | Missed: a known limitation |

## What the demo shows

1. **Control room:** stream an experiment and watch the anomaly score live.
2. **Inside the model:** compare the real and predicted feature images and see which sensors drive the alarm.
3. **Normal vs worn:** the same feed rate with a normal and a worn tool.
4. **All results:** every test experiment, and where the system works and where it does not.

## Run locally

Serve the folder with any static web server, for example:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Team

Built as a five-person university team project. Shaden Alsaif presented the live demo.
