# CIMC Predictive Mirror

**Event:** October 30, 2026  
**Challenge:** Make a mirror that shows a prediction of the next frame instead of only reflecting the present.

This curated source snapshot is based on the event-day synthetic occlusion demonstration milestone, commit `a2d37adb8363d26c1b12a6642dc21ed41fd04487` (2026-10-30 23:01:19 UTC, demo v0). It is deliberately frozen at this milestone, before later event-day and subsequent lab development. The retained source files are byte-for-byte copies; see [source manifest](SOURCE_MANIFEST.json). This README was added when preparing the public archive on December 23, 2026.

## What was built

A deterministic low-resolution synthetic world, a locally recurrent JAX predictor, persistence and velocity baselines, a multi-step occlusion evaluator, and a local webcam viewer showing observed frames, forecasts, errors and internal activity. The webcam-specific residual model trains on observed frame changes.

- [Synthetic occlusion demo](docs/DEMO_V0.md)
- [Live predictive mirror](docs/DEMO.md)
- [Occlusion holdout](docs/OCCLUSION_HOLDOUT.md)
- [Local video training](docs/VIDEO_DEMO.md)

## Reproduce a local demo

The original project specified Python 3.11, JAX 0.9.0.1 and NumPy 2.3.5. Run from this directory in a compatible virtual environment. Pillow is only needed for rendering.

```sh
python -m pip install 'jax==0.9.0.1' 'numpy==2.3.5' Pillow
python -m unittest discover -s tests -v
python -m train --steps 120 --batch-size 8 --output runs/pilot
python -m synthetic_demo --parameters runs/pilot/parameters.npz --output runs/demo-v0
```

This generates a new small checkpoint and renders forecasts for the three synthetic barrier widths. It is NOT the original trained model or a claim that the original demo scores will reproduce with this shorter training run. The original event-day Git tree did not contain trained weights, rendered GIFs or metric JSON in its tracked files. The demo documentation refers to their historical output paths; the archived source supports generating equivalent-format outputs locally.

No webcam or cloud account is required for the synthetic demo. Optional webcam training instructions above use OpenCV; recordings are local and should not be committed.

## Limits

The hidden simulator state is used for scoring and annotations, not as a model input. Prediction is committed before the next application-level camera read; device buffering prevents this from guaranteeing sensor exposure timing. Synthetic visual prediction is not evidence of biological perception or consciousness. Fixed-seed visual demos are not independent validation.

The public snapshot excludes cloud deployment files, CI publishing workflows, broader research roadmaps, non-demo experiments and later research. This subset was syntax-compiled during archive preparation; runtime tests were not executed because JAX was unavailable in that environment.
