# Gen AI Threats and Digital Forensics Investigation

**ICDFA AICS-204 Practical Laboratory Assessment | Case ID: 16715 | Analyst: Asim Shayan Khan**

A controlled forensic examination of nine **synthetic** training artefacts (images, audio, video, detector scores) using reference comparison, hash-based integrity checks and provenance analysis. All media are clearly labelled training material; no real persons or cloned voices are involved.

## Environment
| Item | Detail |
|---|---|
| Host | Windows 11, VMware Workstation (NAT network 192.168.36.0/24) |
| Forensic server | Ubuntu Server 24.04.1 LTS, `ubuntu-server`, 192.168.36.138, 2 vCPU / 4 GB / 25 GB |
| Analyst workstation | Ubuntu Desktop, `asim-virtual-machine`, 192.168.36.132, 2 vCPU / 2 GB / 25 GB |
| Tools | Python 3.12.3, Pillow 12.3.0, FFmpeg 6.1.1-3ubuntu5, ExifTool 12.76, OpenSSH |

## Repository layout
```
README.md               this file
commands.log            commands used, in order
casefiles/              evidence (E01-E09) and training_manifest.json
labtools/  tests/       supplied scripts (unmodified)
results/                hash inventory, provenance, image/audio/video/metrics outputs
worksheets/             chain of custody, media analysis matrix, findings, checklist
screenshots/            numbered screenshots (16715_Sxx_*.png)
16715_report.pdf        final report
```

## How to reproduce
```bash
# Workstation: copy evidence to the server over SSH
scp casefiles.zip asim@192.168.36.138:~/
# Server
unzip casefiles.zip -d AICS204 && cd AICS204
python3 -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt
python labtools/hash_inventory.py && python labtools/provenance_check.py   # baseline BEFORE analysis
python labtools/image_triage.py --reference casefiles/image_reference.png --query casefiles/image_edited.png
python labtools/audio_triage.py
python labtools/video_triage.py
python labtools/validation_metrics.py --threshold 0.50
```
Optional tunnel check: server `python labtools/status_server.py`; workstation `ssh -L 8765:127.0.0.1:8765 asim@192.168.36.138` then `curl http://127.0.0.1:8765/health`. See `commands.log` for the full sequence.

## Key findings (controlled lab only)
- Integrity: 9/9 baseline SHA-256 hashes matched the manifest (2026-12-08).
- Image: edit confined to one region (x 415-725, y 190-265); the benign contrast change scores higher (4.961) than the real edit (3.607).
- Audio: difference only at 1.50-2.25 s (peak RMS 0.293 at 1.75 s).
- Video: 35 of 36 frames differ by hash; overstated by lossy re-encoding, confidence medium.
- No evidence establishes AI generation, voice cloning or authorship; the unsigned manifest proves integrity, not origin.

## Integrity incident
Running `python -m unittest` in the evidence directory executes `generate_casefiles.py`, which rewrote `casefiles/` on 2026-12-09 19:06 UTC. Two video files and the manifest received new hashes. Baseline hashes are preserved in `results/hash_inventory.csv` and the chain-of-custody log. Corrective action: restore from the original ZIP and run tests only in a copy.

## Change log
- No supplied script was modified.
- Added a supplementary Pillow pixel-difference measurement (documented in the report, Appendix B).
- Chain-of-custody times corrected to server-logged times (WAT = UTC+1); Case ID set to 16715.
- Worksheets completed; README, `commands.log` and screenshots added.

## Notes
Do not commit private SSH keys or the `.venv` folder. AI assistance (Claude, Anthropic) was used for analysis and drafting and is disclosed in the report.
