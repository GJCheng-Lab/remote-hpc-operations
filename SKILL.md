---
name: remote-hpc-operations
description: Safe, reproducible remote HPC operations for Codex. Use when connecting to or operating on remote clusters; preparing, auditing, syncing, or submitting CPU/GPU jobs; writing subcpujob.sh or subgpujob.sh wrappers; probing node resources; respecting login-node boundaries; handling shared-account workspaces; or using user-provided HPC submission templates without assuming a specific scheduler.
---

# Remote HPC Operations

Use this skill for remote HPC work where mistakes can waste allocation, corrupt a run directory, or overload a login node. Treat the remote cluster as a production system.

For concrete CPU/GPU wrapper snippets, scheduler-specific fragments, and resource-probe commands, read [references/templates.md](references/templates.md) when generating or adapting `subcpujob.sh` / `subgpujob.sh`.

## Core Boundaries

- Preserve the exact remote path named by the user. Do not broaden work to a nearby parent directory unless explicitly asked.
- On shared-account HPC systems, the login user's home directory may contain multiple members' workspaces. Before creating, syncing, deleting, or submitting anything under such a home tree, confirm the user's own root directory or use an exact user-provided path. Do not infer ownership from nearby directory names.
- Assume HPC login and compute nodes may have no external internet access. When resources, models, datasets, repositories, or packages must be downloaded, download them locally first, verify them, then upload or sync them to the exact remote target. Do not run `wget`, `curl`, `git clone`, `pip install`, or similar network fetches on the HPC unless the user explicitly says the cluster has network access and approves that action.
- Never run heavy compute, material screening, DFT, ML inference, data conversion over many files, or benchmark loops on a login node.
- Use the login node only for lightweight inspection, directory creation, small file sync, queue submission, queue status, and small text checks.
- If a test requires actual compute, submit a tiny batch job to a compute node.
- Do not delete, overwrite, or reorganize existing remote results unless the user explicitly requests that exact path and operation.
- Prefer creating a new timestamped or user-named run directory over modifying an active one.
- Keep helper scripts local first when the user asks for no remote file creation. Only sync remote scripts after approval or when the request explicitly asks to prepare/submit remote jobs.
- For remote edits, stage locally, run local syntax/static checks, then sync to the exact remote target.
- Record enough evidence to report what was submitted: remote root, job IDs, script names, task counts, resource settings, and output paths.
- If the user asks to prepare scripts or files, do not submit jobs. Submit only when the user explicitly asks to submit, run, launch, or start the jobs.

## Connection Rules

- Use the configured SSH host alias exactly as the user names it, for example `ssh hpc-alias`.
- If the connection fails, diagnose in this order: SSH config, tunnel/proxy, authentication, hostname, remote shell startup, then filesystem permissions.
- Avoid broad remote scans such as `find` over large result trees on slow login nodes. Prefer fixed paths, max-depth checks, or scheduler/accounting commands.
- Treat remote command output as live state that can change. Re-check before destructive or expensive follow-up actions.
- Treat remote locale warnings such as `LC_ALL` or `C.UTF-8` warnings as non-blocking unless the underlying SSH, rsync, or scheduler command actually fails.

## Filesystem Rules

- Treat remote path ownership as part of the safety boundary. If the account or home directory appears shared, first ask which subdirectory is the user's root, or limit all work to the exact path already supplied by the user.
- Keep each task self-contained by default. The submission wrapper, task input files, runtime logs, generated scheduler script, and outputs should live in the same task directory unless the user explicitly requests a shared output tree.
- Submit a task from its own directory. For example, use `cd task_A && bash subcpujob.sh` or `cd task_A && bash subgpujob.sh`; do not submit from a parent directory while relying on relative paths inside a child task.
- Default outputs should be written only under the current task directory. Do not redirect results to a central `outputs/`, `results/`, or parent-level directory unless the user specifies that layout.
- Work in a single remote run root. A good default layout is:

```text
run_root/
  README.md
  resources.json
  submit_all_jobs.sh       # loops over task_* directories and submits inside each one
  task_A/
    subcpujob.sh           # or subgpujob.sh
    input files
    run outputs
    intermediate subdirectories
  task_B/
    subcpujob.sh
    input files
    run outputs
    intermediate subdirectories
```

- Put task lists inside the task directory if a task needs one.
- Put per-material inputs, logs, intermediate files, and outputs under that material's own task directory.
- Keep generated scheduler scripts such as `SUB.sh` or `SUB_00.sh` next to their wrapper unless the user's template does otherwise.
- Use per-job summary files, for example `job_00.summary.csv/jsonl`, so partial progress survives failures.

## Submission Wrapper Pattern

When adapting a cluster template, prefer the user's `subcpujob.sh` or `subgpujob.sh` if provided. Preserve local conventions such as partition names, modules, conda activation, and `cat >$subScript <<EOF`.

Template adaptation rules:

- Copy the template first, then make the smallest needed edits.
- Change only job name, run root, task list, resource counts, and command body unless the user asks for more.
- Preserve scheduler directives, module loads, conda activation, queue/partition/account fields, and site-specific environment variables.
- Keep wrapper-local relative paths relative to the task directory. The scheduler job should `cd` to that same directory before running the workload.
- Run local shell syntax checks such as `bash -n` on generated wrappers when possible.
- Use dry-run or generated-script inspection before submission.

When generating a wrapper from scratch, use this shape and adjust scheduler directives to the site:

```bash
#!/bin/bash

script_dir="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
TASK_DIR="$script_dir"

partition="queue-or-partition"
node=1
ncore=8
usetime=120
jobname="JOB_00"
submit_cmd="scheduler-submit-command"

subScript="$TASK_DIR/SUB.sh"
cat >$subScript <<EOF
#!/bin/bash

# scheduler directives here

set -euo pipefail

TASK_DIR="$TASK_DIR"

# modules / conda activation here

cd "\$TASK_DIR"
python -u run_task.py

EOF

chmod +x $subScript
errcode=$?
if [ $errcode -eq 0 ]; then
  $submit_cmd $subScript
fi
```

Inside the heredoc, escape variables that must remain for runtime expansion, such as `\$TASK_DIR`, `\${PYTHONPATH:-}`, and `\$SLURM_JOB_ID`. Do not escape values that should be substituted while generating the scheduler script.

## Scheduler Independence

- Do not assume Slurm unless the remote template or environment confirms it.
- Treat an explicit user statement about the scheduler, for example "this host uses PBS", as authoritative unless live evidence directly contradicts it.
- Detect scheduler lightly: `command -v sbatch`, `qsub`, `bsub`, `squeue`, `qstat`, or site documentation in the run directory.
- Run scheduler detection in the same shell mode that exposes the site's production environment. If a plain non-login SSH command misses scheduler tools, retry with a login shell such as `ssh <host> 'bash -lc "command -v qsub || command -v sbatch || command -v bsub"'` or inspect `/etc/profile`/site modules before concluding the tools are unavailable.
- For Slurm use `sbatch`/`squeue`; for PBS/Torque use `qsub`/`qstat`; for LSF use `bsub`/`bjobs`.
- Keep the wrapper concept scheduler-neutral: user template creates a scheduler script, then submits it.
- If SSH works but the default shell exposes no scheduler commands, do not infer a scheduler from the hostname. If the user has named the scheduler, keep that scheduler family and diagnose PATH/module/profile setup or ask for a site `subcpujob.sh`/`subgpujob.sh` template.
- If the queue system is unknown, prepare files and ask before submitting.
- When scheduler-specific syntax is needed, use the fragments in [references/templates.md](references/templates.md) instead of inventing directives.

## Resource Discovery

Run only lightweight resource discovery on the login node:

```bash
sinfo -Nel
scontrol show nodes
scontrol show node <gpu-node>
sinfo -o "%N %c %m %G %f %t"
command -v nvidia-smi
```

Use whichever commands exist on the cluster. For Slurm, prefer node-detail commands such as `scontrol show node <node>` when the user or queue output identifies a GPU node, because they expose fields such as `CPUTot`, `Gres`, and `CfgTRES`. If node details are unavailable or stale, submit a compute-node probe job rather than running GPU checks on the login node.

## CPU Job Defaults

- Use the user's requested CPU core count when specified.
- If unspecified, copy the existing project/template setting rather than inventing a larger allocation.
- Set thread environment variables consistently with the allocation:

```bash
export OPENBLAS_NUM_THREADS=$ncore
export MKL_NUM_THREADS=$ncore
export OMP_NUM_THREADS=$ncore
export NUMEXPR_NUM_THREADS=$ncore
export LOKY_MAX_CPU_COUNT=$ncore
```

- For many serial materials inside one batch job, cap BLAS threads to avoid over-subscription if the inner program already uses MPI or per-material parallelism.

## GPU Job Defaults

- Unless the user states otherwise, request one GPU per GPU task.
- Discover GPU-node CPU and GPU counts when possible. The default CPU allocation per one-GPU task is:

```text
cpus_per_gpu = floor(total_cpu_cores_on_node / total_gpu_cards_on_node)
```

- For Slurm, use `CPUTot` from `scontrol show node <gpu-node>` as the total CPU core count. Treat `CfgTRES` as a sanity check or site limit only; do not let it override `CPUTot` unless the user or site template explicitly says CPU allocation must follow `CfgTRES`.
- If node-level discovery returns multiple GPU node types, choose the node type matching the requested partition/constraint; otherwise use the most conservative `cpus_per_gpu`.
- In Slurm, prefer `--gres=gpu:1` or site-specific equivalents from the template. For schedulers that support it, use `--cpus-per-gpu=$cpus_per_gpu`; otherwise set `-n`/`--cpus-per-task` consistently.
- Set GPU visibility only inside the scheduler allocation. Do not hard-code `CUDA_VISIBLE_DEVICES=0` unless the site template requires it; schedulers often set this automatically.
- For one GPU task, set CPU threading to the computed CPU-per-GPU value unless the application needs fewer threads.
- If the user provides a GPU template, trust its GPU request syntax over generic examples and only adjust CPU count after confirming the node resource ratio.

## Smoke Tests

- If a workflow is new or substantially changed, submit a compute-node smoke job before full submission when practical.
- The smoke job should run one small task, write a summary/status file, and use the same modules, conda environment, and command line as the full job.
- Do not use a login-node smoke test for real compute, even if the workload seems small.
- If the user explicitly asks to submit full jobs immediately, at minimum run local syntax checks and remote staging checks before submitting.

## Submission Audit

Before submission:

- Verify task counts, duplicate-free task lists, and expected file counts.
- Run local syntax checks for scripts, for example `python -m py_compile`.
- Run remote staging checks that only read files.
- Dry-run submission scripts when available.
- For large remote trees, avoid repeated broad `find`; use fixed-depth counts, manifest files, or a small set of sentinel hashes.

After submission:

- Capture job IDs and queue state.
- Confirm dependency jobs show the correct dependency reason.
- Report final output locations and progress-check commands.
- Do not claim results are complete until output files exist and have been parsed.

## Failure Handling

- Prefer row-level or material-level status files so one failed material does not kill the whole campaign.
- Make full-run wrappers resumable: skip completed successful material outputs unless `--force` is explicitly requested.
- Keep failed logs in place. Do not auto-delete logs, scheduler scripts, or failed intermediate files before diagnosing.
- For environment changes, make the smallest targeted change. Do not upgrade major libraries such as PyTorch unless the user explicitly approves.
- When strict remote parity matters, verify by file counts and hashes. Do not treat `rsync -n` metadata differences alone as proof of content mismatch. Use `rsync --delete` only when the user explicitly wants the target to mirror the source.
