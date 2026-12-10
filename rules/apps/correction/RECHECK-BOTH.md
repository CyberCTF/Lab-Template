# Correction recheck on both editions

Correction must re-run validations on both editions (Docker and VM) after fixes.

## Mandatory behavior
- After applying fixes per `.ctf/REVIEW.md`, run `isoloom generate`, then re-run the full
  validation on BOTH editions:
  - Docker: `.github/scripts/docker_checks.sh` (up, then
    every check)
  - VM: `vagrant up` in `.isoloom/vagrant/`, then run `build/check/check.sh` from a machine
- `isoloom validate` must pass (`.isoloom/` is generated from `isoloom.yml`, never committed).
- Parity: same machines, ports, data and evidence placement on both editions.
- Only when both pass and pytest (including evidence extraction) passes, append success to
  `.ctf/REVIEW.md`; otherwise record failures with precise categories.
