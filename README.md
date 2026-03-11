# MEG Pipeline Demo (MNE)

A minimal, reproducible MEG workflow built on the MNE sample dataset.

## What it does
One command runs an end-to-end sensor-space pipeline:
- load MEG raw
- notch + bandpass filtering
- event detection + epochs + evoked (RMS)
- time–frequency (Morlet)
- ICA artifact removal attempt + PSD before/after
- saves a structured results folder with numbered figures + summary

## Run
```bash
python -m MEG.scripts.run_meg_report
```

## Output

### Creates:

MEG/RESULTS/report_YYYY-MM-DD/
with numbered figures and a summary.txt.

## Requirements

Python 3.10+ with: mne, numpy, scipy, matplotlib