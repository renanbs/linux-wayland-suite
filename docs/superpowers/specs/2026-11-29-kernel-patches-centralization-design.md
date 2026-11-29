# Design: Centralize the Uniwill patch workflow in `kernel-patches`

Date: 2026-11-29
Status: approved design; implementation plan pending

## Goal

Create one home for the upstream Uniwill WMI EC patch workflow and retarget its existing Orca automation so the scheduled check is self-contained. The AUR package stays where it is. The automation never sends email.

## Current state

- `~/src/uniwill-patches/`: cover letter, PATCH 1/2, PATCH 2/2, `monitor.sh`, `send.sh`.
- `~/src/uniwill-upstream/`: driver source snapshots and `for-next/` copies.
- `~/src/uniwill-test/`: build artifacts and `run-test.sh` with a hardcoded module path.
- `~/src/linux-pdx86/`: shallow git checkout used by `monitor.sh` for `git fetch`/`git log`.
- `~/.local/state/uniwill-patch/`: `lore` and `pdx` state files; no `pw` file yet.
- `~/src/aur/uniwill-ec-hwmon-dkms/`: out of scope, remains in place.
- Orca automation `f3b2014c-07e3-45cf-911b-20e503a3a53a` ("Uniwill patch monitor"): enabled, daily 09:30 America/Sao_Paulo, absolute precheck path, existing-workspace run context in `linux-wayland-suite`, report-only prompt. Scheduled runs with no detected change are recorded as `skipped_precheck`.

## Success criteria

1. Every workflow directory listed above except the AUR package lives under `~/src/kernel-patches/`.
2. `monitor.sh`, `send.sh`, and `run-test.sh` derive their paths from their own location; no absolute `$HOME/src/...` paths remain in those scripts.
3. `lore` and `pdx` state migrate to the new state directory, preserving `--check` comparisons against prior values.
4. The Orca automation keeps its id, schedule, and run history; it runs in a folder workspace rooted at the central directory with a relative precheck and a report-only prompt.
5. Verification passes: `monitor.sh --once` and `--check` from the new root, `automations show`, and one manual automation run. No email is sent; the AUR package and kernel source are not edited.

## Design

### Layout

```text
~/src/kernel-patches/
  patches/        # cover letter + the two patches
  scripts/        # monitor.sh, manual/send.sh
  snapshots/      # former uniwill-upstream
  build/          # former uniwill-test, including run-test.sh
  linux-pdx86/    # existing shallow checkout, moved intact
  state/          # lore, pdx, and any future pw cache
```

The directory is registered with Orca as a folder project (not a git repo) and used as an existing workspace, so `state/` persists between runs.

### Script contracts

- `scripts/monitor.sh` sets `ROOT` from `BASH_SOURCE[0]`, `STATE=$ROOT/state`, `KERNEL=$ROOT/linux-pdx86`. Existing detection logic, state format, and `--once`/`--check`/`--watch` modes are unchanged.
- `build/run-test.sh` derives `MOD` from its own directory instead of a hardcoded path.
- `scripts/manual/send.sh` fixes its patch glob path and stays manual-only. The automation never invokes it and the prompt retains the no-email guard.

### Orca automation

Register `~/src/kernel-patches` with `orca repo add --kind folder`, create its folder workspace, and read the exact `folder:<id>` selector from Orca rather than guessing it. Then edit automation `f3b2014c…` in place:

- `--workspace folder:<id>` and `--workspace-mode existing`
- `--precheck "bash scripts/monitor.sh --check"` (prechecks run with `cwd` = workspace root)
- prompt rewritten to relative paths, keeping Patchwork/lore/for-next checks, the root Message-ID and thread URL, and the explicit "never send email / never reply to lore or mailing list / never run git send-email / never modify kernel tree or AUR package / draft and ask Renan first" guard
- schedule, timezone, id, and run history preserved; automation remains enabled

### Data flow

Scheduled tick → Orca precheck in the central workspace → exit 0 triggers an agent run; exit 1 records `skipped_precheck`. The agent runs `scripts/monitor.sh --once` and reports Patchwork states, lore replies, and whether the patch reached pdx86 for-next. No reply or send path is reachable from the prompt.

### Error handling

- Patchwork fetch failure keeps the prior state and prints the existing transient-failure warning; it does not overwrite caches.
- Lore or for-next fetch failure leaves the corresponding state untouched.
- A missing or stale folder-workspace selector is resolved from Orca output before editing; no guessed selector is used.
- `send.sh` remains outside the automation path; no email is sent during verification.

## Verification

1. Run `bash scripts/monitor.sh --once` from the new root; confirm state files appear in `state/` and output matches the prior checks.
2. Run `bash scripts/monitor.sh --check` from the new root; confirm unchanged state exits 1 and emits the same check output.
3. `orca automations show f3b2014c… --json` confirms prompt, relative precheck, folder workspace, and preserved schedule.
4. Run `orca automations run f3b2014c… --json` once to confirm a report-only run in the new workspace.
5. Confirm the AUR package and kernel source files are unchanged.

## Risks

- Moving the shallow `linux-pdx86` checkout carries its `.git` metadata with it; `git fetch --depth=1` still updates only refs. No external references to the old paths were found outside kernel build artifacts.
- Orca's folder-workspace selector must come from `repo add`/`worktree` output; selecting the wrong workspace would leave the automation pointed at the old project.
- Precheck `cwd` behavior is verified in Orca's `precheck-runner.ts`; a direct `--check` run from the new root is still required before retargeting.
