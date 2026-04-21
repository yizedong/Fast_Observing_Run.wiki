# Reduction Pipeline

The `reduction_pipeline/` directory in the [main repo](https://github.com/yizedong/Fast_Observing_Run) contains scripts for reducing FAST spectra. The pipeline is based on IRAF, so you will need to set up your environment first.

- `ingest.py` — pull raw frames from the FLWO observer account via rsync
- `reduction.py` — full reduction: bias/dark/flat, extraction, wavelength & flux calibration, output to ASCII and PDF

## Usage

**Step 1 — Ingest raw data:**
```bash
python ingest.py 2026.0320
```

**Step 2 — Reduce:**
```bash
python reduction.py 2026.0320
python reduction.py 2026.0320 -f                        # force rerun from scratch
python reduction.py 2026.0320 --redo 2026fvx            # redo one target
python reduction.py 2026.0320 --redo 2026fvx --interactive  # redo with interactive apall
```
