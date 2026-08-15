# Remote HPC Operations Skill

A Codex skill for safe, reproducible remote HPC work. It gives Codex explicit guardrails for connecting to clusters, staging job files, adapting CPU/GPU submission wrappers, probing scheduler resources, and checking or submitting jobs without overloading login nodes or touching the wrong workspace.

This repository contains only the skill package. It does not contain cluster credentials, private hostnames, user paths, or site-specific job templates.

## What This Skill Does

- Preserve exact remote paths and avoid broad scans over large shared filesystems.
- Keep heavy compute off login nodes; use compute-node smoke jobs for real tests.
- Adapt user-provided `subcpujob.sh` and `subgpujob.sh` templates with minimal edits.
- Keep each task directory self-contained by default: submission wrapper, inputs, logs, generated scheduler script, and outputs stay together.
- Support Slurm, PBS/Torque, and LSF without assuming a scheduler from the hostname.
- Probe CPU/GPU resources through lightweight scheduler commands.
- Handle shared-account HPC environments where several members use one login account.
- Download external resources locally first, then upload them to HPC systems that may not have internet access.
- Separate preparation from submission: "prepare" means no job submission.

## Repository Layout

```text
remote-hpc-operations/
  SKILL.md
  agents/
    openai.yaml
  references/
    templates.md
```

`SKILL.md` contains the operational rules loaded by Codex. `references/templates.md` contains scheduler-specific wrapper fragments and resource-probe guidance that Codex loads only when generating or adapting job scripts.

## Installation

Install the skill into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills
git clone <repository-url> ~/.codex/skills/remote-hpc-operations
```

Then start a new Codex session so the skill metadata is discovered.

## Typical Prompts

Prepare CPU jobs without submitting:

```text
Use remote-hpc-operations to prepare 32 CPU submission scripts on hpc-alias.
Use the existing subcpujob.sh template in the run directory.
Each job should use 8 CPU cores. Prepare only; do not submit.
```

Prepare a one-GPU job:

```text
Use remote-hpc-operations to prepare a GPU smoke test on hpc-alias.
Request one GPU. Derive the CPU count per GPU from scheduler node information.
Do not run anything on the login node.
```

Check progress only:

```text
Use remote-hpc-operations to check the status of the jobs under this exact remote path.
Do not submit new jobs or modify files.
```

Handle a shared account:

```text
This HPC account is shared by several group members.
Before creating files, confirm which subdirectory is my project root.
```

## Information To Provide

Codex works best when the request includes:

- SSH alias, such as `hpc-alias`.
- Exact remote run root.
- Scheduler family, if known: Slurm, PBS/Torque, or LSF.
- CPU/GPU resource request and wall time.
- Existing `subcpujob.sh` or `subgpujob.sh` template path, if available.
- Whether the task is preparation, smoke testing, full submission, progress checking, or cleanup.
- Whether the login account is shared and what subdirectory belongs to the user.

## Default HPC Task Layout

By default, prepare remote jobs as self-contained task directories:

```text
run_root/
  task_A/
    subcpujob.sh
    input files
    run outputs
  task_B/
    subgpujob.sh
    input files
    run outputs
```

Submit from inside each task directory, for example `cd task_A && bash subcpujob.sh`. Results should remain in that current task directory unless the user explicitly names another output root.

## Safety Model

The skill intentionally treats remote HPC systems as production systems.

- Login nodes are for lightweight inspection, file staging, queue commands, and text checks.
- Real compute must run through the scheduler on compute nodes.
- External resources, models, datasets, repositories, and packages should be fetched locally first, verified, then uploaded to the exact remote target. Do not assume HPC nodes can access the internet.
- Destructive actions require an exact user request.
- Existing templates should be copied and minimally edited rather than rewritten from scratch.
- Default job outputs should stay under the current task directory, not a parent-level `outputs/` or `results/` tree, unless the user requests that layout.
- Scheduler-generated files and logs should be kept for diagnosis.
- A task described as "prepare" must stop before submission.

## Scheduler Notes

The skill is scheduler-neutral by default.

- Slurm: use `sbatch`, `squeue`, `sinfo`, and `scontrol` when available.
- PBS/Torque: use `qsub`, `qstat`, and `pbsnodes` when available.
- LSF: use `bsub` and `bjobs` when available.

Some clusters expose scheduler commands only in a login shell or through site modules. If a plain SSH command cannot find the scheduler, Codex should retry with the same shell mode users normally use for production work, for example a login shell, before deciding the scheduler is unavailable.

## GPU Defaults

Unless the user says otherwise, one GPU task means one GPU. When the GPU node layout is discoverable, the default CPU allocation for one GPU task is:

```text
cpus_per_gpu = floor(total_cpu_cores_on_node / total_gpu_cards_on_node)
```

For Slurm, `CPUTot` from node details is the default CPU numerator. `CfgTRES` is treated as a sanity check or site limit unless the user or template explicitly requires it.

## Validation

Validate the skill folder after edits:

```bash
python /path/to/quick_validate.py /path/to/remote-hpc-operations
```

For release hygiene, also scan the repository for private hostnames, usernames, absolute paths, credentials, and site-specific queue names before publishing.

## Intended Use

This skill is for Codex-assisted research workflows where job preparation and remote operations need to be reproducible, conservative, and auditable. It is not a replacement for local site documentation or cluster administrator policies; when a site template conflicts with generic examples, prefer the site template and preserve its scheduler syntax.
