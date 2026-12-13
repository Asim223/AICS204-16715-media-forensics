# AICS-204 Case Findings Template

- Student ID: [enter student ID]
- Case ID: 16715
- Date, time (WAT) and analyst: 2026-12-08 21:15 WAT onward (report dated 2026-12-10); analyst Asim Shayan Khan
- Evidence source and authorization: Academy-supplied synthetic training package (casefiles.zip, nine files E01-E09); authorised for this assessment; no real persons or cloned voices
- Original filename, hash, size: see `results/hash_inventory.csv` and `worksheets/Chain_of_Custody.csv` (e.g. image_reference.png, 746d8a6050aa4d0a9d7c7e8261fccef18e54e91b4406057ec3bd137bb84f4189, 17,489 bytes)
- Acquisition and storage: casefiles.zip copied by scp from the Linux workstation (192.168.36.132) to the Ubuntu Server (192.168.36.138), kept unmodified in the home directory, extracted to ~/AICS204/casefiles
- Preservation actions and tools: baseline SHA-256 inventory (hash_inventory.py) before analysis; provenance_check.py against training_manifest.json (PASSED 9 records); chain-of-custody CSV; non-root account, SSH key login, NAT network
- Hypothesis and alternative explanations: E05 has a localised composited edit; E04 (JPEG recompression) and E03 (contrast change) are benign. Alternatives: legitimate annotation, design-tool re-export, tool sensitivity to edges; audio: legitimate edit or generator artefact; video: re-encoding, frame padding, freeze-frame
- Examination steps and exact commands: see `commands.log` and report Appendix B (ffprobe, exiftool, image_triage.py, audio_triage.py, video_triage.py, validation_metrics.py, tamper test)
- Observed metadata and artifacts: images carry no EXIF/XMP (JPEG has JFIF only); audio WAV 16 kHz mono 3.0 s with no tags; videos H.264 800x480 6 fps 36 frames, same encoder, no device tags
- Reference comparison evidence: mean pixel difference edited 3.607, recompressed 1.312, contrast 4.961; edited image differs in one rectangle (x 415-725, y 190-265); audio RMS difference non-zero only at 1.50, 1.75 (0.293, peak) and 2.00 s; video 35 of 36 frames differ by hash
- Synthetic media indicators and counter-indicators: indicators - localised region, localised audio window; counter-indicators - benign contrast change scores higher than the real edit, residual maps outline all edges, video hash difference inflated by lossy re-encoding
- Reliability and false-positive considerations: single thresholds fail (contrast control); ELA is edge-sensitive; frame hashing is brittle; a passing unsigned manifest is not authenticity; detector metrics use only 12 synthetic scores (FPR 0.667 / 0.333 / 0.000 at thresholds 0.30 / 0.50 / 0.75)
- Confidence level (with rationale): image E05 high and audio E02 high within the controlled lab (clear localised difference vs known reference); video E09 medium (edit not localised, re-encoding overstates difference)
- Conclusion: original, edited, inconclusive or insufficient evidence: E05 edited; E04 and E03 benign processing; E02 spliced; E09 probable temporal edit (not localised). No evidence of AI generation or voice cloning
- Escalation and recommended verification: obtain signed provenance (C2PA), source recordings and editing logs; run consecutive-frame comparison on E09; keep evidence read-only; analyse copies only. Integrity incident: unit tests overwrote video files and manifest on 2026-12-09 19:06 UTC; restore from original ZIP and re-verify against baseline inventory
