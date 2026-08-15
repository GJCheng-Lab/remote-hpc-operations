# Remote HPC Submission Templates

Load this reference only when generating or adapting `subcpujob.sh`, `subgpujob.sh`, or resource discovery commands.

## Template Adaptation Checklist

1. Prefer a user-provided `subcpujob.sh` or `subgpujob.sh`.
2. Preserve scheduler directives, module loads, conda activation, account/partition names, and site environment variables.
3. Put the wrapper in the same directory as the task inputs and outputs by default, for example `task_A/subcpujob.sh`.
4. Submit from that task directory, for example `cd task_A && bash subcpujob.sh`; keep scheduler stdout/stderr and results under that directory unless the user specifies another output root.
5. Edit only task directory, job name, resource counts, task list, and command body unless the user asks for broader changes.
6. Keep generated scheduler files such as `SUB.sh` or `SUB_00.sh` next to the wrapper unless the template does otherwise.
7. Escape heredoc variables that must expand inside the scheduler job: `\$TASK_DIR`, `\${PYTHONPATH:-}`, `\$SLURM_JOB_ID`, `\$CUDA_VISIBLE_DEVICES`.
8. Run `bash -n subcpujob.sh` or `bash -n subgpujob.sh` locally or remotely as a syntax check.
9. If the request is "prepare", stop after staging and checks. Submit only when the user asks to submit or run.

## Scheduler-Neutral Wrapper Skeleton

Use this as the outer shape when no template exists. Fill `submit_cmd` and scheduler directives after detecting the scheduler.

```bash
#!/bin/bash

script_dir="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
TASK_DIR="$script_dir"

node=1
ncore=8
usetime=120
jobname="JOB_00"
submit_cmd="sbatch"   # or qsub, bsub, etc.

subScript="$TASK_DIR/SUB.sh"
cat >$subScript <<EOF
#!/bin/bash

# scheduler directives go here

set -euo pipefail

TASK_DIR="$TASK_DIR"

# modules / conda activation go here

cd "\$TASK_DIR"
python -u run_task.py

EOF

chmod +x $subScript
errcode=$?
if [ $errcode -eq 0 ]; then
  $submit_cmd $subScript
fi
```

## Slurm CPU Fragment

Use only when Slurm is confirmed by template or `command -v sbatch`.

```bash
#SBATCH --job-name=$jobname
#SBATCH --nodes=$node
#SBATCH -n $ncore
#SBATCH -t $usetime:00:00
#SBATCH --partition=$partition
#SBATCH --output=$script_dir/job_00-%j.out
#SBATCH --error=$script_dir/job_00-%j.err
```

Submission and status:

```bash
sbatch "$subScript"
squeue -j "$job_id"
```

## Slurm GPU Fragment

Default to one GPU unless the user asks otherwise. If the template uses `--gpus`, `--gres`, or a site wrapper, preserve that form.

```bash
#SBATCH --job-name=$jobname
#SBATCH --nodes=1
#SBATCH --gres=gpu:1
#SBATCH --cpus-per-gpu=$cpus_per_gpu
#SBATCH -t $usetime:00:00
#SBATCH --partition=$partition
#SBATCH --output=$script_dir/gpu_00-%j.out
#SBATCH --error=$script_dir/gpu_00-%j.err
```

Inside the job:

```bash
export OPENBLAS_NUM_THREADS=$cpus_per_gpu
export MKL_NUM_THREADS=$cpus_per_gpu
export OMP_NUM_THREADS=$cpus_per_gpu
export NUMEXPR_NUM_THREADS=$cpus_per_gpu
echo "CUDA_VISIBLE_DEVICES=\${CUDA_VISIBLE_DEVICES:-unset}"
nvidia-smi -L || true
```

Do not hard-code `CUDA_VISIBLE_DEVICES=0` unless the site template does so.

## Slurm Resource Discovery

Use lightweight scheduler queries on the login node:

```bash
command -v sbatch
sinfo -o "%N %P %c %m %G %t"
sinfo -Nel
scontrol show partition
scontrol show node <gpu-node>
```

When a likely GPU node is known, parse `scontrol show node <node>` fields:

- `CPUTot=<n>`: total CPU cores seen by Slurm.
- `Gres=gpu:<type>:<n>` or `Gres=gpu:<n>`: configured GPU count.
- `CfgTRES=cpu=<n>,...,gres/gpu=<n>`: allocatable CPU and GPU resources; use it as a sanity check, not the default CPU numerator.

Compute:

```text
cpus_per_gpu = floor(total_cpu_cores_on_node / total_gpu_cards_on_node)
```

Prefer `CPUTot` from `scontrol show node <gpu-node>` for the default ratio. If `CPUTot` is missing, fall back to `CfgTRES cpu` only with a note in the report. If several GPU node types appear, use the type matching the requested partition/constraint; otherwise use the smallest computed `cpus_per_gpu`.

If login-node resource data are unavailable or ambiguous, submit a compute-node probe job:

```bash
hostname
nproc
lscpu | sed -n '1,25p'
echo "CUDA_VISIBLE_DEVICES=\${CUDA_VISIBLE_DEVICES:-unset}"
nvidia-smi -L
```

## PBS/Torque Fragments

Use only when `qsub`/`qstat` or a PBS template is present. Site GPU syntax varies; preserve template syntax.
If the user states that a host uses PBS but `qsub` is missing from the default SSH shell, first check site modules, shell startup files, or the user's existing PBS wrapper. Do not switch to Slurm or LSF merely because their generic commands are easier to find.
Some PBS/Torque sites add `/opt/.../torque/bin` or `/opt/.../pbs/bin` only from `/etc/profile`; validate with a login shell such as `bash -lc 'command -v qsub && qstat -Q'` before reporting PBS unavailable.

CPU-style directives often look like:

```bash
#PBS -N $jobname
#PBS -l nodes=1:ppn=$ncore
#PBS -l walltime=$usetime:00:00
#PBS -o $script_dir/job_00.out
#PBS -e $script_dir/job_00.err
```

GPU-style examples can be any of these depending on site policy:

```bash
#PBS -l select=1:ncpus=$cpus_per_gpu:ngpus=1
#PBS -l nodes=1:ppn=$cpus_per_gpu:gpus=1
```

Submission and status:

```bash
qsub "$subScript"
qstat "$job_id"
```

## LSF Fragments

Use only when `bsub`/`bjobs` or an LSF template is present. Preserve site GPU syntax.

```bash
#BSUB -J $jobname
#BSUB -n $ncore
#BSUB -W $usetime:00
#BSUB -o $script_dir/job_00.%J.out
#BSUB -e $script_dir/job_00.%J.err
```

GPU syntax is often site-specific, for example:

```bash
#BSUB -gpu "num=1"
```

Submission and status:

```bash
bsub < "$subScript"
bjobs "$job_id"
```

## Thread Environment

For one CPU job or one GPU task, set thread variables consistently with allocated CPU resources unless the application has its own MPI or worker pool.

```bash
export OPENBLAS_NUM_THREADS=$ncore
export MKL_NUM_THREADS=$ncore
export OMP_NUM_THREADS=$ncore
export NUMEXPR_NUM_THREADS=$ncore
export LOKY_MAX_CPU_COUNT=$ncore
```

For GPU jobs, use `$cpus_per_gpu` as `$ncore` unless the user specifies a different CPU count.
