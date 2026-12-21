# Heracles Cluster Monitoring Stack

Systems Engineer Internship, Parallel Distributed Systems Lab, University of Colorado Denver, May to August 2026

**Chiranth Ajjamane Manohar**, MS Computer Science. Advisor: Professor Gita Alaghband.

I inventoried an 18-machine HPC cluster, selected a replacement for its Ganglia monitoring, and deployed **node_exporter, nvidia_gpu_exporter, Prometheus and Grafana** entirely in user space, with no root access.

![CPU load test on node10, seen in Grafana](03%20Run%20Books/1%20Original%20Docs/Source/images/q3_one_job_all_nodes_node10.jpg)

*A 48-worker CPU load on node10: runnable processes peak at 49.*

## Key results

- **The scheduler was wrong about a GPU node.** SLURM lists node18 as 4 × L40S. The hardware is 4 × Tesla P100, an older architecture with 16 GB per GPU. [Evidence](01%20Hardware%20Inventory/1%20Original%20Docs/Source/18.Node18-Verification-Worksheet.md)
- **17 of 19 node_exporter targets up.** node17 is not in SLURM's configuration and node18 was unavailable. [Run Book 2](03%20Run%20Books/1%20Original%20Docs/Source/Run%20Book%202%20-%20Connecting,%20Launching%20and%20Validating%20the%20Monitoring%20Stack.md)
- **A documented tool choice.** Four findings about Ganglia and the project goals became seven requirements, applied to each layer of the stack. [Tool Decision](02%20Tool%20Decision/1%20Original%20Docs/Source/01.Tool-Decision-Document.md)

## Architecture

![Monitoring layers](02%20Tool%20Decision/1%20Original%20Docs/Source/images/monitoring-layers.png)

| Component | Port | Runs on | Started by |
|---|---|---|---|
| node_exporter | 9101 | Control node, node1 to node16 | `systemd --user` on the control node, `srun` elsewhere |
| nvidia_gpu_exporter | 9835 | GPU nodes | `srun` job holding the GPUs |
| Prometheus | 9090 | Control node | `systemd --user` |
| Grafana | 3080 | Control node | By hand |

The Tool Decision documents show the default ports, 9100 and 3000. The deployed stack uses the ports above.

## Contents

| Folder | What is in it |
|---|---|
| [01 Hardware Inventory](01%20Hardware%20Inventory/) | One verification worksheet per machine |
| [02 Tool Decision](02%20Tool%20Decision/) | The tool decision and an architecture deep dive |
| [03 Run Books](03%20Run%20Books/) | Setup, then launch, load test and release |

## Dates

The internship ran from May to August 2026. Some checks and documents are later: the worksheets were validated from 2026-09-30 to 2026-10-02, the tool decision was written up on 2026-10-20, and the GPU exporter version shown was installed on 2026-11-04.

## Limits

- Exporters on compute nodes run as jobs tied to a login session, so this suits test windows and not permanent monitoring.
- The run books are drafts. Run Books 3 and 4, mentioned in Run Book 1, are not included.
- The launch and load-test scripts are not in this repository yet.

## Credits

Prometheus, Grafana and the exporters are existing open-source projects.
