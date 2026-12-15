# Notes for agents

Working notes for coding agents on this repo. The user-facing docs are `README.md` and
the manual in `radiacode.pl` (`./radiacode.pl --man`).

## Talking to the detector

- Pass the device address with `-d`. Do not commit a real address to this repo; use the
  one the user gives you in the session, and write `AA:BB:CC:DD:EE:FF` in any file.
- Read-only actions: `--info`, `--status`, `--spectrum` (add `--accum` for the accumulated
  one), `--energy-calib`, `--alarms`, `--settings`, `--config`, `--buffer`, and `--monitor`.
- Write actions, which change the device and need the user's go-ahead first:
  `--spectrum-reset`, `--set`, `--set-time`, `--set-energy-calib`, `--poweroff`.
- The device holds one running spectrum. `--spectrum-reset` clears it, so save the
  spectrum before resetting. A plain `--spectrum` read has no timestamp or duration in
  the CSV; use `--format text` (it prints `Duration`) if the duration matters.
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
