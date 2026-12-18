# Notes for agents

Working notes for coding agents on this repo. The user-facing docs are `README.md` and
the manual in `radiacode.pl` (`./radiacode.pl --man`).

## Talking to the detector

- Pass the device address with `-d`. Do not commit a real address to this repo; use the
  one the user gives you in the session, and write `AA:BB:CC:DD:EE:FF` in any file.
- Read-only actions: `--info`, `--status`, `--spectrum` (add `--accum` for the accumulated
  one), `--energy-calib`, `--alarms`, `--settings`, `--config`, `--buffer`, and `--monitor`.
  `--try-calib A0,A1,A2` (with `--spectrum` or `--accum`) relabels the keV column only,
  for testing a calibration. It does not write to the device and does not change counts.
- Write actions, which change the device and need the user's go-ahead first:
  `--spectrum-reset`, `--set`, `--set-time`, `--set-energy-calib`, `--poweroff`.
- The device holds one running spectrum. `--spectrum-reset` clears it, so save the
  spectrum before resetting. A plain `--spectrum` read has no timestamp or duration in
  the CSV; use `--format text` (it prints `Duration`) if the duration matters.
- The `Duration` in `--format text` is seconds since the last reset. Use it to confirm a
  reset: after `--spectrum-reset` it reads a few seconds, and it keeps rising if no reset
  has happened. Do not trust a reset without checking it this way.
- A background run is a read with no source present. Take a read after a reset, then
  later reads, and subtract the earlier read from the later one to get the counts in
  between. Do not read a reset spectrum as background unless it has run long enough.
- Only one host can be connected at a time. Close the phone app first.

## Monitor logs

- `--monitor --spectrum-every N` writes three files per day to `radiacode-data/`
  (git-ignored): `rates-DATE.csv` (every few seconds), `events-DATE.csv` (only when the
  device logs an event) and `spectrogram-DATE.csv` (every N seconds).
- Spectrogram rows are per-interval counts, not running totals. The monitor reads the
  device's cumulative spectrum and writes the difference from the previous read, as
  `time,a0,a1,a2,ch0..ch1023`. Do not subtract consecutive rows.
- A decrease in the device's spectrum means it was reset. The monitor then logs
  `spectrum reset detected` and starts a new baseline, with no row for that read.
  Do not infer resets from the spectrogram rows themselves.
- Run the monitor in the background and record its PID. Stop only the process you
  started, by PID.

## Analysing spectra

- `tools/rcspg-analyze.pl` reads `spectrogram-DATE.csv`, `.rcspg` and `.zrcspg` input. It
  does not read a plain `--spectrum` CSV.
- A plain `--spectrum` CSV holds the full device spectrum and no time information. Keep
  its duration in the filename or in a note.
- Check the calibration (`--energy-calib`) before trusting a peak position.
- K-40 has one useful gamma line, at 1460.8 keV (about 10.7%). A single line cannot check
  a calibration. Use room background lines (Tl-208 583 and 2614 keV, Bi-214 609 and
  1764 keV) or a second known source line.
- Do not fit a calibration to one peak, and do not change `--set-energy-calib` to move a
  peak onto an identification. Test a trial calibration with `--try-calib` first.

## Measurements

- 2026-12-17 21:11: spectrum reset. The KCl salt (K-40, 3 g, 66% KCl) was placed on the
  detector after this reset, so the spectrum from this reset holds the salt data.
- 2026-12-18 16:32: spectrum reset with the salt removed, starting a background run.
  Saved spectrum from before this reset: `radiacode-data/spectrum-20261218-1632-before-background-reset.csv`.
