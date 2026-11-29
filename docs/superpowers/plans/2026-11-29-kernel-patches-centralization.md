# Kernel-Patches Centralization Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Move the Uniwill patch workflow into a self-contained `~/src/kernel-patches` folder project and retarget the existing Orca automation to it without changing email or AUR behavior.

**Architecture:** A plain folder workspace holds the patches, scripts, snapshots, build artifacts, kernel checkout, and persistent state. `monitor.sh` derives all paths from its own location; Orca runs a relative precheck in that workspace and an existing-workspace agent session that only reports upstream status.

**Tech Stack:** Bash, Orca CLI (`/home/renan/.config/orca/linux-orca-cli-shim/orca`), Patchwork/Lore/for-next checks via the existing script, filesystem moves.

**Spec:** `docs/superpowers/specs/2026-11-29-kernel-patches-centralization-design.md`

## Global Constraints

- AUR package stays at `~/src/aur/uniwill-ec-hwmon-dkms`; never edit or move it.
- Never send email, never reply to the mailing list or lore, never run `git send-email`.
- Never modify kernel source files; `monitor.sh` may continue its shallow `git fetch --depth=1 origin for-next` ref update.
- Preserve automation id `f3b2014c-07e3-45cf-911b-20e503a3a53a`, daily 09:30 America/Sao_Paulo, enabled state, and run history.
- Preserve root Message-ID `<20261123210554.3357528-1-renan.biegel@gmail.com>` and thread `https://lore.kernel.org/all/20261123210554.3357528-1-renan.biegel@gmail.com/` in the prompt.
- Persistent state lives in `~/src/kernel-patches/state` with existing `lore` and `pdx` values.
- Prechecks run with `cwd` equal to the workspace root, so `bash scripts/monitor.sh --check` is valid.
- Tasks that only touch the folder project have no git commit step; the target is not a git repository.

## Review Focus

- **Invocation from a foreign cwd:** `monitor.sh` must still find `state/` and `linux-pdx86/`; pinned by Task 2's `/tmp` run.
- **Stale build path:** `run-test.sh` must point at the moved `.ko`; pinned by Task 3's path assertion.
- **Stale send path:** `send.sh` must still glob the moved patches without executing `git send-email`; pinned by Task 3's file assertion.
- **State continuity:** migrated `lore`/`pdx` values must keep `--check` from treating the move as a new change; pinned by Task 4's `--check` exit 1 and state dump.
- **Wrong Orca target:** the automation must show the new workspace and relative precheck, not the old `linux-wayland-suite` context; pinned by Task 5's `automations show` and Task 6's final grep.

---

### Task 1: Create the central layout and move the workflow directories

**Files:**
- Create: `~/src/kernel-patches/{patches,scripts/manual,snapshots,build,state}`
- Move: `~/src/uniwill-patches/*`, `~/src/uniwill-upstream/*`, `~/src/uniwill-test/*`, `~/src/linux-pdx86/`, `~/.local/state/uniwill-patch/{lore,pdx}`

**Interfaces:**
- Consumes: current paths documented in the spec.
- Produces: `~/src/kernel-patches/` with the exact tree used by Tasks 2–6.

- [ ] **Step 1: Move files and directories**

Run:

```bash
set -euo pipefail
ROOT=/home/renan/src/kernel-patches
[ ! -e "$ROOT" ] || { echo "target already exists: $ROOT" >&2; exit 1; }
mkdir -p "$ROOT/patches" "$ROOT/scripts/manual" "$ROOT/snapshots" "$ROOT/build" "$ROOT/state"
mv /home/renan/src/uniwill-patches/0000-cover-letter.patch "$ROOT/patches/"
mv /home/renan/src/uniwill-patches/0001-*.patch "$ROOT/patches/"
mv /home/renan/src/uniwill-patches/0002-*.patch "$ROOT/patches/"
mv /home/renan/src/uniwill-patches/monitor.sh "$ROOT/scripts/"
mv /home/renan/src/uniwill-patches/send.sh "$ROOT/scripts/manual/"
mv /home/renan/src/uniwill-upstream/. "$ROOT/snapshots/"
mv /home/renan/src/uniwill-test/. "$ROOT/build/"
mv /home/renan/src/linux-pdx86 "$ROOT/linux-pdx86"
mv /home/renan/.local/state/uniwill-patch/lore "$ROOT/state/"
mv /home/renan/.local/state/uniwill-patch/pdx "$ROOT/state/"
rmdir /home/renan/src/uniwill-patches /home/renan/src/uniwill-upstream /home/renan/src/uniwill-test /home/renan/.local/state/uniwill-patch
```

Expected: no errors; old directories no longer exist.

- [ ] **Step 2: Verify the layout and migrated state**

Run:

```bash
find /home/renan/src/kernel-patches -maxdepth 2 -type d | sort
git -C /home/renan/src/kernel-patches/linux-pdx86 rev-parse --is-inside-work-tree
cat /home/renan/src/kernel-patches/state/lore /home/renan/src/kernel-patches/state/pdx
```

Expected: the six target directories exist, the kernel checkout is still a git work tree, and state prints `3` then `61c0dac95`.

- [ ] **Step 3: No commit**

The folder project is not a git repository; no commit step applies.

### Task 2: Make `monitor.sh` location-independent

**Files:**
- Modify: `~/src/kernel-patches/scripts/monitor.sh:13-14`

**Interfaces:**
- Consumes: existing `MID`, `SUBMITTER`, `PW_URL`, `ATOM_URL`, `PATCH_SUBJECT`, `PEEK`, `CHANGED`, and all check functions.
- Produces: `ROOT`, `KERNEL=$ROOT/linux-pdx86`, `STATE=$ROOT/state`; every `--once`/`--check`/`--watch` mode unchanged.

- [ ] **Step 1: Replace the hardcoded paths**

Replace exactly:

```bash
KERNEL="$HOME/src/linux-pdx86"
STATE="$HOME/.local/state/uniwill-patch"
```

with:

```bash
ROOT="$(cd -- "$(dirname -- "${BASH_SOURCE[0]}")/.." && pwd)"
KERNEL="$ROOT/linux-pdx86"
STATE="$ROOT/state"
```

- [ ] **Step 2: Check syntax**

Run: `bash -n /home/renan/src/kernel-patches/scripts/monitor.sh`
Expected: exit 0, no output.

- [ ] **Step 3: Run from a foreign cwd**

Run:

```bash
cd /tmp
bash /home/renan/src/kernel-patches/scripts/monitor.sh --check
echo "exit=$?"
```

Expected: the same check output as before (Patchwork/Lore/pdx lines), `exit=1` when nothing changed, and no attempt to read `~/.local/state/uniwill-patch`.

- [ ] **Step 4: No commit**

The script lives outside the git repo.

### Task 3: Fix `run-test.sh` and `send.sh` paths

**Files:**
- Modify: `~/src/kernel-patches/build/run-test.sh:5`
- Modify: `~/src/kernel-patches/scripts/manual/send.sh:5`

**Interfaces:**
- Consumes: new layout from Task 1.
- Produces: `MOD` pointing at the moved module; `send.sh` changing into `patches/` relative to its own location.

- [ ] **Step 1: Update the module path**

Replace:

```bash
MOD=/home/renan/src/uniwill-test/uniwill_laptop.ko
```

with:

```bash
MOD="$(cd -- "$(dirname -- "${BASH_SOURCE[0]}")" && pwd)/uniwill_laptop.ko"
```

- [ ] **Step 2: Update the send script working directory**

Replace:

```bash
cd "$(dirname "$0")"
```

with:

```bash
cd "$(dirname "$0")/../../patches"
```

Do not run the script; `git send-email` is forbidden.

- [ ] **Step 3: Verify both paths without sending anything**

Run:

```bash
bash -n /home/renan/src/kernel-patches/build/run-test.sh
bash -n /home/renan/src/kernel-patches/scripts/manual/send.sh
test -f /home/renan/src/kernel-patches/build/uniwill_laptop.ko
(
  cd /home/renan/src/kernel-patches/scripts/manual
  test -f ../../patches/0000-cover-letter.patch
  test -f ../../patches/0001-platform-x86-uniwill-add-read-only-WMI-EC-backend.patch
  test -f ../../patches/0002-platform-x86-uniwill-document-the-WMI-EC-fallback.patch
)
```

Expected: all commands exit 0; no email is sent.

- [ ] **Step 4: No commit**

Both scripts live outside the git repo.

### Task 4: Verify monitor behavior with migrated state

**Files:**
- Read: `~/src/kernel-patches/state/{lore,pdx}`

**Interfaces:**
- Consumes: Task 1 state, Task 2 script.
- Produces: confidence that `--check` still means "no change" after the move.

- [ ] **Step 1: Run the full check from the new root**

Run:

```bash
cd /home/renan/src/kernel-patches
bash scripts/monitor.sh --once
```

Expected: the Patchwork/Lore/for-next report; pdx86 for-next still reports `ainda não aplicado`; no new notification about Lore or Patchwork changes.

- [ ] **Step 2: Confirm unchanged-state semantics**

Run:

```bash
cd /home/renan/src/kernel-patches
bash scripts/monitor.sh --check
echo "exit=$?"
cat state/lore state/pdx
```

Expected: `exit=1`, state still `3` and `61c0dac95` (Patchwork may transiently fail to fetch; that leaves state untouched).

- [ ] **Step 3: No commit**

State files are runtime data, not repo content.

### Task 5: Register the folder project and retarget the Orca automation

**Files:**
- Modify: Orca automation `f3b2014c-07e3-45cf-911b-20e503a3a53a` (in place)
- Create: Orca folder project and folder workspace for `/home/renan/src/kernel-patches`

**Interfaces:**
- Consumes: central layout from Tasks 1–4.
- Produces: automation run context rooted at the central workspace, relative precheck, report-only prompt, same id/schedule/history.

- [ ] **Step 1: Register the folder project**

Run:

```bash
ORCA=/home/renan/.config/orca/linux-orca-cli-shim/orca
"$ORCA" repo add --path /home/renan/src/kernel-patches --kind folder --json
```

Expected: `ok: true` and a repo id for `kernel-patches`.

- [ ] **Step 2: Create the folder workspace and read its exact selector**

Run:

```bash
ORCA=/home/renan/.config/orca/linux-orca-cli-shim/orca
repo_id="$("$ORCA" repo list --json | jq -r '.result.repos[] | select(.path=="/home/renan/src/kernel-patches") | .id')"
[ -n "$repo_id" ] || { echo "repo not registered" >&2; exit 1; }
"$ORCA" worktree create --repo "id:$repo_id" --name kernel-patches --no-parent --json
"$ORCA" worktree ps --json | jq -r '.result.worktrees[] | select(.path=="/home/renan/src/kernel-patches") | {worktreeId, workspaceKind, folderId, address}'
```

Expected: a workspace row for the new path. Step 3 reads its selector from the same command output; no selector is guessed.

- [ ] **Step 3: Edit the existing automation in place**

Run:

```bash
ORCA=/home/renan/.config/orca/linux-orca-cli-shim/orca
selector="$("$ORCA" worktree ps --json | jq -r '.result.worktrees[] | select(.path=="/home/renan/src/kernel-patches") | (if .folderId then "folder:" + .folderId else "id:" + .worktreeId end)' | head -1)"
[ -n "$selector" ] || { echo "workspace selector not found" >&2; exit 1; }
"$ORCA" automations edit f3b2014c-07e3-45cf-911b-20e503a3a53a \
  --workspace "$selector" \
  --workspace-mode existing \
  --precheck "bash scripts/monitor.sh --check" \
  --prompt "Report only. From this kernel-patches workspace, run scripts/monitor.sh --once and summarize exactly what changed in the upstream Uniwill WMI EC patch series: Patchwork states, new lore replies (root Message-ID <20261123210554.3357528-1-renan.biegel@gmail.com>, thread https://lore.kernel.org/all/20261123210554.3357528-1-renan.biegel@gmail.com/), and whether the patch reached pdx86 for-next. Never send email, never reply to the mailing list or lore, never run git send-email, and never modify the kernel tree or the AUR package. If a reply or review response is needed, draft it in this chat and ask Renan for explicit approval before sending anything." \
  --json
```

Expected: `ok: true`; id, daily 09:30 America/Sao_Paulo, and enabled state unchanged.

- [ ] **Step 4: Confirm the saved automation**

Run:

```bash
ORCA=/home/renan/.config/orca/linux-orca-cli-shim/orca
"$ORCA" automations show f3b2014c-07e3-45cf-911b-20e503a3a53a --json | jq '{id: .result.automation.id, enabled: .result.automation.enabled, rrule: .result.automation.rrule, prompt: .result.automation.prompt, precheck: .result.automation.precheck, workspaceId: .result.automation.workspaceId, mode: .result.automation.workspaceMode}'
```

Expected: new prompt and relative precheck, `workspaceId` containing `/home/renan/src/kernel-patches`, mode `existing`, original rrule and enabled status.

- [ ] **Step 5: No commit**

Orca automation state is external to the git repo.

### Task 6: End-to-end verification and old-path audit

**Files:**
- Read: central scripts and automation state only.

**Interfaces:**
- Consumes: all previous tasks.
- Produces: final proof that the automation runs from the new workspace and no stale paths remain.

- [ ] **Step 1: Manual automation run**

Run:

```bash
ORCA=/home/renan/.config/orca/linux-orca-cli-shim/orca
"$ORCA" automations run f3b2014c-07e3-45cf-911b-20e503a3a53a --json
```

Expected: a completed report-only run in the `kernel-patches` workspace; no email sent; output names Patchwork, lore, and pdx86 status.

- [ ] **Step 2: Audit for stale absolute paths**

Run:

```bash
grep -nE 'src/(uniwill-patches|uniwill-upstream|uniwill-test|linux-pdx86)|\.local/state/uniwill-patch' \
  /home/renan/src/kernel-patches/scripts/monitor.sh \
  /home/renan/src/kernel-patches/scripts/manual/send.sh \
  /home/renan/src/kernel-patches/build/run-test.sh || true
```

Expected: no matching lines.

- [ ] **Step 3: Confirm AUR and old directories**

Run:

```bash
test -d /home/renan/src/aur/uniwill-ec-hwmon-dkms
for d in /home/renan/src/uniwill-patches /home/renan/src/uniwill-upstream /home/renan/src/uniwill-test /home/renan/.local/state/uniwill-patch; do
  [ ! -e "$d" ] || { echo "old path remains: $d" >&2; exit 1; }
done
```

Expected: AUR directory present; all four old paths absent.

- [ ] **Step 4: No commit**

No tracked repo files changed in this task; the spec commit from the design phase already exists.
